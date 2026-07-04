# File Storage / Shared Filesystem: multiple machines sharing one directory tree

## 1. Starting from a scenario

Imagine you're maintaining a backend batch processing system responsible for generating export archives for users. A single export job can be huge: it needs to walk hundreds of thousands of records, split them into many small files by category, and finally package everything into a compressed archive for the user to download. To avoid letting the job run for hours, the team splits it into many subtasks, handed off to a batch of worker instances to process in parallel — each instance handles only a slice of the data and generates its own output files. There also needs to be a step that gathers everything all the instances produced and packages it into the final archive.

The problem shows up at that "gather" step. These worker instances are typically stateless compute instances that can be scaled up or replaced at any time, and their local disks are completely isolated from one another. A file one instance writes to its own local disk is completely invisible to another instance, and the instance responsible for the final packaging has no way to directly read the partial outputs produced by the other instances.

Before dedicated shared storage solutions existed, teams usually had a few fallback options, none of them great:

- **Process the entire job serially on a single instance.** This eliminates the need to share files across instances, but loses the speed advantage of parallelism — once the job gets large enough, runs of several hours, or timeout failures, become common.
- **Have each instance transfer its output files directly to the instance responsible for aggregation, over the network.** For example, using SCP, FTP, or a homegrown lightweight file transfer service. This does allow parallelism, but effectively means the team has reinvented its own file transfer and directory management protocol from scratch, and now has to handle edge cases like retrying failed transfers and partially missing files — a high maintenance cost.
- **Upload each shard file individually as an object to object storage.** The aggregation instance then downloads these objects one by one and assembles them. This does solve the cross-instance sharing problem, but object storage only supports writing and reading an object whole — it doesn't support appending at an offset the way a local file does, renaming in place, or listing still-in-progress files through a standard directory interface. Many off-the-shelf command-line tools (archiving tools, for instance) default to operating on local filesystem paths, and forcing them onto object storage is either awkward or simply unsupported.

At the root of the problem: computation is distributed, with multiple instances collaborating to produce the same batch of files, but they're missing a shared plot of land that everyone can mount at the same time and use ordinary filesystem operations — open, read, write, rename, list directory — to directly see each other's progress.

---

## 2. How it solves the problem

File storage (a shared filesystem) works by providing a network storage volume that can be mounted by multiple machines simultaneously. Once mounted, every machine sees the exact same directory tree, and uses the most familiar filesystem interface: open a file, read, write, create a directory, list a directory, rename, delete. A file written by one machine can be read by another almost immediately through the same path, with no need to build a separate transfer protocol on top.

For the user, the mental model is nearly identical to operating a local disk — the only difference is that behind this "disk" is a network file server (or an entire cluster) that supports hundreds or thousands of machines mounting and reading/writing simultaneously. Here's roughly what the whole collaboration process looks like:

```mermaid
flowchart LR
W1[Worker instance 1] -->|1 Mount| FS[(Shared filesystem)]
W2[Worker instance 2] -->|1 Mount| FS
W3[Aggregator instance] -->|1 Mount| FS
W1 -->|2 Write shard file a| FS
W2 -->|2 Write shard file b| FS
W3 -->|3 List directory, confirm all shards present| FS
FS -->|4 Read all shards| W3
W3 -->|5 Write final archive| FS
```

Each worker instance writes the portion of data it's responsible for into an agreed-upon path in the shared filesystem, without interfering with the others. The aggregator instance periodically (or upon notification) lists that directory, checks whether all the expected shard files are present, and once they are, reads them out in order and assembles the final result. Throughout this whole process, the "shared filesystem" plays the role of a single hard drive shared by every instance.

Here's roughly what the read/write interface looks like in two typical scenarios. First, a worker instance writing its assigned shard to the shared directory:

```json
{
"operation": "write",
"mount_path": "/mnt/exports/job-88231/part-007.jsonl.gz",
"instance_id": "export-worker-7",
"bytes_written": 4194304,
"status": "ok"
}
```

Second, the aggregator instance listing the directory to check whether all shards have finished writing:

```json
{
"operation": "readdir",
"path": "/mnt/exports/job-88231/",
"entries": [
{"name": "part-001.jsonl.gz", "size_bytes": 1048576, "complete": true},
{"name": "part-002.jsonl.gz", "size_bytes": 917504, "complete": true},
{"name": "part-007.jsonl.gz", "size_bytes": 4194304, "complete": false}
]
}
```

With this shared filesystem layer in place, the team no longer needs to build that whole cross-instance file transfer and state synchronization logic themselves. Who wrote what, and how far along they are, is expressed directly through the files themselves and filename conventions, and collaboration is achieved with standard filesystem calls.

---

## 3. Digging into the mechanics

A shared filesystem's place in the storage family sits between block storage and object storage. The trade-offs among all three are easiest to see in a table:

| Dimension | Block storage | File storage / shared filesystem | Object storage |
|---|---|---|---|
| Access interface | Raw disk, OS-level random read/write | Standard filesystem interface: directories, paths, open-write-close | Whole key-value get/put, no directory or partial-write semantics |
| Number of machines that can mount it | Usually only one machine | Supports multiple machines mounting and reading/writing simultaneously | Naturally shared by many parties, but it's not "mounting" — it's API calls |
| Typical latency | Lowest, close to local disk | Higher than block storage, adds a network protocol layer | Usually the highest, but wins on near-unlimited scalability |
| Consistency model | Single-machine local, strongly consistent | Depends on the protocol; commonly "close-to-open" visibility | Mostly eventual consistency or read-your-writes, depends on the vendor |
| Typical use case | Database files, system disks | Shared user-upload directories across instances, shared config, batch-processing intermediate output | Images/video, backups, data-lake-scale large files |

Choosing this over the other two options is essentially asking one question: does this data actually need to be read and written by multiple machines simultaneously with filesystem semantics? If only one machine will use it, block storage is faster and cheaper; if you can live with whole-object get/put and don't need directory or partial-write semantics, object storage is cheaper and scales more freely; only when you genuinely need multi-machine sharing and can't do without the filesystem interface does a shared filesystem become the right call.

There are a few unavoidable pitfalls in practice:

- **The consistency model is not strong consistency — don't assume it is.** Most shared filesystems use the NFS protocol, whose default is "close-to-open" semantics: once a machine finishes writing a file and explicitly closes it, other machines are guaranteed to see the latest content — but intermediate state during the write is not guaranteed to be visible to other machines. Design your collaboration flow around this: for example, have each instance write to a temporary filename, then atomically rename it to the final filename after closing it, so that "the file exists under the correct name" itself becomes the signal that "this data is fully written."
- **Multiple instances writing to the same file at once is an easy way to get burned.** The filesystem itself typically offers locking mechanisms (like `flock`), but lock semantics and performance in a distributed setting are less reliable than on a single machine. A safer approach is to design around avoiding multiple writers sharing the same file in the first place — have each instance write only to a filename it exclusively owns, then read and assemble everything during the aggregation phase, which is exactly the approach in the example above.
- **It doesn't have an unlimited performance ceiling.** Behind the scenes, there's ultimately one file server (or a cluster of them) handling the network requests from every mounted instance. Once the number of instances and concurrency grows large enough, the server's own throughput and connection count become the bottleneck. Managed cloud offerings (such as ones supporting multi-availability-zone replication) mitigate single points of failure, but throughput still has a ceiling — it's not suited as a general-purpose storage layer for high-frequency random reads and writes over huge numbers of small files; that scenario is usually better served by object storage or a database.
- **It costs more than you'd expect.** Shared file storage, billed by storage volume, is usually priced noticeably higher per unit than object storage, and requires every client to be on the same network (such as the same private network) in order to mount it — network configuration and permission management are also more complex than calling an object storage API. It's only worth paying for when you genuinely need multi-machine shared filesystem semantics; once the job is done and the data no longer needs cross-instance collaboration, the final result usually still gets moved back to cheaper object storage for long-term retention.

Mainstream implementations split into two paths. Managed cloud offerings — for example, NFS-protocol-based services aimed at the Linux ecosystem, plus dedicated variants for Windows workloads and high-performance computing scenarios; for self-hosting, common open-source options include NFS, GlusterFS, and CephFS, which are broadly similar in principle — all of them expose a directory tree over a network protocol for multiple clients to mount.

---

## 4. Case study: Slack

Slack is a well-known North American team collaboration chat application, where companies and teams organize communication by channel, send messages, share files, and integrate bots. A workspace admin can kick off a workspace data export, packaging historical messages and files into an archive for compliance or backup purposes. This kind of export job is often up against a large workspace that's been active for years, with a substantial volume of messages and channels.

Completing a large workspace export in a reasonable amount of time isn't realistic with a single instance processing serially — the more sensible approach is to split the export job into many pieces, hand them to a batch of worker instances to process in parallel, with each instance handling a set of channels and writing its results into a shared filesystem mounted by all instances together. A dedicated aggregator instance then assembles all the shards into the final archive the user can download:

```mermaid
flowchart TB
Admin[Workspace admin] -->|1 Initiate export request| API[Export service API]
API -->|2 Split into tasks| Queue[Task queue]
Queue --> W1[Export worker instance 1]
Queue --> W2[Export worker instance 2]
Queue --> W3[Export worker instance N]
W1 -->|3 Write channel shard file| FS[(Shared filesystem)]
W2 -->|3 Write channel shard file| FS
W3 -->|3 Write channel shard file| FS
FS -->|4 List directory, read all shards| Assembler[Archive assembly service]
Assembler -->|5 Package and compress, write back| FS
Assembler -->|6 Upload final archive| Store[(Object storage for download)]
Store -->|7 Download link| Admin
```

In this diagram, the export service API and task queue are upstream of the shared filesystem, responsible for splitting one export request into many independent subtasks and dispatching them to the worker instances. The archive assembly service is downstream — it doesn't care which specific instance produced a given shard or when, it just needs to mount the same shared filesystem, use standard operations like listing directories and reading files to confirm all shards are present, assemble the final result, and then move the final archive to object storage and hand back a download link to the admin. This design delivers direct value:

- **Parallel speedup**: exporting a large workspace is split into many pieces processed in parallel, and the number of worker instances can be scaled elastically as needed, so total time doesn't grow linearly into an unacceptable wait as the workspace grows.
- **Collaboration achieved through the filesystem's own semantics**: which shards have finished writing and which are still missing can be determined just from filenames and file existence in the directory, with no need to build a separate cross-instance state synchronization service.
- **Fault-tolerance friendly**: if a worker instance fails partway through, only the shards it was responsible for need to be rerun — it doesn't affect files already written by other instances, and the whole job doesn't need to restart from scratch.
- **Each storage type does what it's best at**: the shared filesystem only plays the role of multi-instance collaborative read/write during job processing; once the job finishes, the final output moves to cheaper object storage that's better suited for long-term storage of large files.

This is exactly where a shared filesystem delivers its most characteristic value in real distributed batch-processing scenarios: letting a batch of temporary, parallel-working compute instances collaborate on producing the same set of files as if they were operating on the same local disk.
