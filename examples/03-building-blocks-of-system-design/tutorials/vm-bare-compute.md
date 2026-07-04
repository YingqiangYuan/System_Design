# Virtual Machines and Bare-Metal Compute: A Computer That's Entirely Yours to Manage

## 1. Starting With a Scenario

Imagine you're responsible for infrastructure at an early-stage startup, with the product launch two months out. The team has written the backend code, and now there's a basic question to answer: what machine is this code actually going to run on. At launch, the product might only have a few hundred users, but if it ever gets featured in an app store, traffic could jump tenfold overnight. The team doesn't want to keep a large batch of machines idle year-round just in case that low-probability event happens, but they also don't want to be caught scrambling and waiting for new machines to show up the moment traffic actually spikes.

Before cloud computing's on-demand virtual machines existed, teams essentially had two options to solve this, and neither was comfortable:

- **Buy physical servers yourself and host them in a data center**: you first have to estimate next year's capacity needs, then pay upfront for a batch of servers, and it often takes weeks or even months from ordering to actually having the server racked and usable. Underestimate, and the machines can't handle a traffic surge; overestimate, and a chunk of the budget turns into idle metal sitting in a data center, still racking up depreciation and electricity costs.
- **Rent shared hosting**: several websites share the resources of the same physical machine, which is cheap, but the OS version, what software can be installed, and how many processes can run are entirely up to the hosting provider. If the team wants to run a runtime the host doesn't pre-install, or tweak a kernel parameter, there's often nothing they can do — and if a neighboring tenant hogs too many resources, your own programs slow down too. This is the classic "noisy neighbor" problem.

At the root of it, the problem is that obtaining compute power has always been tightly bound to the procurement cycle and operational responsibility of physical hardware: getting more compute means either stockpiling hardware far in advance, or giving up control over the runtime environment. Neither path lets compute be consumed on demand, like electricity or water, and discarded the moment you're done with it.

---

## 2. How It Solves the Problem

The idea behind virtual machines is to use software to slice a single physical server into multiple isolated virtual servers, each of which presents itself externally as a complete, independent computer — with its own virtual CPU, memory, disk, and network interface, capable of running any operating system and any program. Cloud providers turn these virtual machines into an on-demand, pay-as-you-go resource: a user sends a request through a console or an API, and within minutes gets a usable machine, without ever having to buy an entire piece of hardware outright ahead of time.

```mermaid
flowchart LR
Dev[Developer] -->|1 call API to request instance| API[Cloud Control Plane]
API -->|2 select physical host| Host[(Physical Host Machine)]
Host -->|3 hypervisor carves out isolated instance| VM[(Virtual Machine)]
VM -->|4 allocate vCPU, memory, disk, network| API
API -->|5 return login info for the instance| Dev
Dev -->|6 log in and deploy application| VM
Client[User Requests] -->|7 subsequent production traffic| VM
```

Requesting an instance and releasing an instance are the two most basic operations in this model, and their requests and responses look roughly like this:

```json
{
"action": "RunInstances",
"request": {
"image_id": "ami-0c94855ba95c71c99",
"instance_type": "m5.large",
"count": 1
},
"response": {
"instance_id": "i-0a1b2c3d4e5f6g7h8",
"state": "running",
"private_ip": "10.0.4.23",
"public_ip": "54.210.88.12"
}
}
```

```json
{
"action": "TerminateInstances",
"request": {
"instance_ids": ["i-0a1b2c3d4e5f6g7h8"]
},
"response": {
"instance_id": "i-0a1b2c3d4e5f6g7h8",
"previous_state": "running",
"current_state": "shutting-down"
}
}
```

With this layer in place, the way teams approach capacity planning changes: instead of forecasting traffic months in advance and buying hardware in one lump sum, how much compute you need becomes a variable you can adjust at any time via an API call. When traffic rises, request more instances; when it recedes, release them — budget and actual usage can track each other much more closely. As for which OS version to install, which runtime to run, how many processes to spawn — all of that is still entirely up to you. A virtual machine's only job is to carve out a dedicated, isolated slice of the underlying hardware for you; everything above that is fully under the user's control.

---

## 3. Under the Hood

Slicing up a physical machine relies on a hypervisor (virtual machine monitor), which comes in two common flavors:

- **Type 1, bare-metal**: runs directly on physical hardware with no underlying OS needed, incurring minimal performance overhead. Cloud providers use this heavily internally — AWS's in-house Nitro is one example — and open-source KVM also falls into this category, serving as the underlying technology for self-hosted virtualization platforms like Proxmox.
- **Type 2, hosted**: runs on top of an already-existing operating system, like desktop virtualization software installed on a laptop. Performance overhead is more noticeable, and it's mostly used for development and testing scenarios, rarely in production.

Once you have a virtual machine, how you pay for it is another layer of trade-offs that directly affects cost and elasticity:

| Purchase model | How it works | Trade-offs and fit |
|---|---|---|
| On-Demand | Pay for what you use, start and release anytime, no upfront commitment required | Highest per-unit price, good for unpredictable or short-term bursty workloads |
| Reserved | Commit to one to three years of usage in exchange for a discount well below on-demand pricing | Lowest per-unit price but no flexibility, good for long-term, stable baseline load |
| Spot | Use a cloud provider's idle capacity, priced 70-80% below on-demand, but the provider may reclaim the instance at very short notice | Lowest cost but subject to preemption, good for batch or stateless workloads that can tolerate interruption |

There are a few common pitfalls around using virtual machines that come up constantly in interviews and in practice:

- **Storing stateful data on an instance's local disk**: if the instance itself fails and gets replaced, or gets reclaimed by an auto-scaling mechanism, whatever's on the local disk disappears along with it. The fix is to put anything that genuinely needs to persist onto an independent block storage volume or object storage, and treat the virtual machine itself as a stateless role that can be destroyed and rebuilt at any time.
- **Permanently reserving resources at peak capacity**: to handle extreme traffic spikes, keeping a peak-sized number of instances running around the clock, when resource utilization is low most of the time — wasting a lot of budget on idle capacity. The fix is to pair instances with an auto-scaling group, letting instance count rise and fall automatically with real-time load.
- **Instance configuration drifting by hand over time**: logging into an instance and manually installing software or changing configuration. Over time, no two machines end up in quite the same state, and problems become nearly impossible to reproduce — this is the so-called "snowflake server" problem. The fix is to script the installation and configuration process, or bake it into an image, and when a change is needed, replace the whole instance with one built from a new image rather than logging in and editing a machine that's currently running.

Virtual machines sit right in the middle of the spectrum of compute options: one layer below is physical bare metal, where the user gets an entire physical machine with zero virtualization overhead; one layer above is containers, which slice a single machine further into even lighter-weight isolated units. Virtual machines are more flexible than bare metal but offer stronger isolation than containers, though at a heavier cost — which is exactly why, even today, a large number of early-stage projects and workloads with high demands on environment control still run directly on virtual machines.

---

## 4. Case Study: Airbnb

Airbnb is an internationally known short-term rental booking platform, where hosts list their properties and users search, compare prices, and book — covering the full range of listing display, search ranking, checkout and payment, and messaging.

In its early days, Airbnb was a single monolithic application deployed together as one unit. As the business grew, the team gradually broke the monolith apart into dozens of microservices divided by business responsibility — for example, the listings service, the booking service, and the search service each became independent. These newly split-out services didn't share the same pool of machines — each one owns its own dedicated pool of EC2 virtual machine instances: a given service's code only runs on the batch of instances that belong to it, and scaling and deployment happen independently, service by service, without interfering with each other.

```mermaid
flowchart TB
subgraph Deployment and Orchestration
Deploy[Deployment Pipeline] -->| release new version| ASG[Auto Scaling Group]
end
User[User Requests] --> LB[Load Balancing Layer]
LB --> Listing[(Listings Service<br/>EC2 Instance Pool)]
LB --> Booking[(Booking Service<br/>EC2 Instance Pool)]
LB --> Search[(Search Service<br/>EC2 Instance Pool)]
ASG -.->| scale instances by load| Listing
ASG -.->| scale instances by load| Booking
ASG -.->| scale instances by load| Search
Listing --> Store[(Each Service's Own Data Store)]
Booking --> Store
Search --> Store
```

In this diagram, the deployment pipeline and the auto scaling group are upstream, responsible for shipping new code to a given service's instance pool and adjusting each service's instance count based on real-time load. The data store behind each service is downstream — the listings service, booking service, and search service each read and write their own data. User requests first pass through a shared load-balancing layer before being routed to the specific pool of virtual machine instances for the relevant service. This deployment approach delivered clear value for Airbnb:

- **Independent scaling**: the booking service can scale up on its own during a checkout surge, without needing to scale up the search service or listings service along with it — resources go exactly where they're actually needed.
- **Independent deployment**: the listings service can ship a new version without waiting on the booking service's or search service's release cadence — the pace of iteration across dozens of services is no longer tied together.
- **Fault isolation**: if a problem hits one service's own instance pool — say, a deployment introduces a memory leak — only that group of machines is affected, without dragging down services running in other instance pools.

This service-by-service deployment model, where each service owns its own dedicated set of virtual machines, also introduced new complexity of its own: with dozens of services, each backed by a pool of instances that could scale up or down at any moment, instance counts and IPs are constantly in flux. For one service to find out which instances of another service are currently running, and which address to send a request to, maintaining that list by hand is completely unrealistic. This new problem is exactly what later drove Airbnb to build its own service discovery solution. And as the most fundamental compute substrate underneath these dozens of services, virtual machines remain focused on solving the most basic problem of all: putting an independently controllable slice of compute directly into each team's hands, at the granularity of a single service.
