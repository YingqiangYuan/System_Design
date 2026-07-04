# PaaS: Hand Off Your Code Without Managing Servers Yourself

## 1. Starting From a Scenario

Imagine you and two or three friends have just built the first version of a small web app and want to get it live as fast as possible to see how the market responds. The code is written, but the questions pile up immediately: what machine should the app run on, who installs the operating system, how do you get the runtime and dependencies set up correctly, who restarts the process when it crashes, how do you add machines when traffic grows, how do requests get routed to those new machines once added, how do you configure the domain and certificate. The team has no dedicated ops person, so all of this lands on whoever is writing the business code.

Before a platform existed to "take over the runtime environment," teams generally had two options, and both cost something disproportionate to the team's size:

- **Buy or rent your own virtual machines and build the entire runtime environment from scratch.** OS patches, language runtime versions, process supervision, log rotation, firewall rules — every one of these needs manual configuration and ongoing maintenance. A single machine acting up can take hours to debug, and none of this work has anything to do with the actual user problem the product is trying to solve.
- **Jump straight into a container orchestration system.** Orchestration genuinely solves scaling and scheduling problems, but it has a steep learning curve — configuring the cluster, networking, storage volumes, and rolling-release strategy all require specialized knowledge. For a small team, investing in it leaves no energy left to polish the actual product — this level of complexity is overkill for a team that's just getting started.

At bottom, the problem isn't whether the code is well-written — it's that "getting code to run and keep running reliably" requires an entire body of expertise unrelated to business logic, and for most standard web applications, that expertise can actually be highly standardized and taken over uniformly by a platform.

---

## 2. How It Solves the Problem

Platform-as-a-Service's approach is to turn the entire runtime-environment layer from "something you have to build and maintain yourself" into "something you just declare what you want." Developers no longer deal with individual machines — they just push code to the platform, which automatically detects the language and dependencies the project uses, packages the code into a runnable artifact, brings up the appropriate number of running instances, and routes external traffic to those instances. Throughout this whole process, developers never perceive which specific machine underlies it, which OS version, or whether patches have been applied.

```mermaid
flowchart LR
Dev[Developer] -->|1 git push| Platform[(PaaS Platform)]
Platform -->|2 detect language, auto-build| Build[Build Artifact]
Build -->|3 create/update running instances| Instances[Application Instance Pool]
User[End User] -->|4 HTTP request| Router[Platform Routing Layer]
Router -->|5 forward to healthy instance| Instances
Instances -->|6 process & respond| Router
Router -->|7 return result| User
```

The interaction between developer and platform is essentially a repeated declaration of "I want to deploy this code," which the platform translates into concrete build and run actions. Here's roughly what feedback from the platform looks like on a successful deployment versus a failed one:

```json
{
"deploy_id": "d-20260703-114",
"source": "git:main@f4a1c9e",
"status": "succeeded",
"detected_runtime": "python-3.12",
"process_types": ["web", "worker"],
"web_instances": 4,
"url": "https://my-app.platform.example.com"
}
```

```json
{
"deploy_id": "d-20260703-115",
"source": "git:main@9b2d0f1",
"status": "failed",
"stage": "build",
"error": "no matching runtime detected, missing requirements.txt or package.json",
"rolled_back_to": "d-20260703-114"
}
```

With this layer in place, the team's day-to-day work becomes: edit code, commit, push — and the platform takes care of detecting the language, installing dependencies, starting instances, and taking on traffic. Scaling out is usually just changing a number or dragging a slider, rather than buying machines, installing an OS, and configuring load balancing all over again.

---

## 3. Digging Into the Mechanics

The way a platform figures out "how to run this code" usually relies on a mechanism called a buildpack: the platform checks, in a set order, whether the project contains characteristic files like `requirements.txt` or `package.json`, infers the language and framework from that, and then installs dependencies, compiles, and packages everything into a runnable artifact following a standard process. Different roles of processes inside an application (say, a web process handling HTTP requests, and a worker process consuming a background task queue) are usually distinguished by a declaration file, and the platform manages the instance count for each process type separately according to that declaration — this is also the basic granularity of PaaS scaling: not "add machines" in a blanket sense, but adding instances for one specific process type at a time.

Choosing which tier of managed hosting to use ultimately comes down to a tradeoff among flexibility, onboarding cost, and operational burden:

| Hosting model | What you manage | Flexibility | Typical use case |
|---|---|---|---|
| Bare virtual machines | OS, runtime, deployment scripts, scaling, load balancing | Highest — full freedom to change low-level configuration | Teams with dedicated ops who need deep customization |
| Container orchestration | Container images, orchestration config, the cluster's own operations | High, but with a high learning and maintenance cost too | Mid-to-large teams with many microservices needing fine-grained scheduling |
| PaaS | The application code itself, plus a small amount of declarative config | Moderate, constrained by the platform's conventions for how things run | Small teams, standard web applications, prioritizing fast time-to-launch |
| Serverless functions | The logic of a single function | Lowest — you don't even manage the process model | Event-driven tasks with volatile traffic and short execution times |

Once teams get used to PaaS, there are a few pitfalls that come up repeatedly in both practice and interviews:

- **Local disk is ephemeral**: application instances can be recreated at any time due to scaling or platform maintenance, and files written to local disk are very likely to be gone the next time around. The fix is to always put data that needs persistence into external object storage or a database, rather than relying on the instance's own file system.
- **Vendor lock-in**: the platform's proprietary deployment method, configuration declarations, and add-on service interfaces all bind you deeply to that one platform — migrating to a different platform or self-hosted infrastructure later carries real cost. The fix is to keep the business code itself as platform-agnostic as possible, confining platform-specific pieces to a thin adapter layer.
- **Cost scales non-linearly with growth**: PaaS bills by instance count and size — at small scale this is more convenient and cheaper than buying your own machines, but once the business grows, the same amount of compute purchased through PaaS is often noticeably more expensive than self-managed virtual machines. Many teams' path is to use PaaS early on to trade for speed, then migrate some core services to self-managed container orchestration once the scale justifies it.
- **Limited low-level customization**: OS versions, kernel parameters, and special network configurations aren't exposed for users to change on the platform. When a component has this kind of special requirement, it often has to be deployed separately, outside the platform.
- **Add-on service connectivity is relatively fixed**: supporting capabilities like databases, caches, and message queues are usually offered as add-on services in the platform's marketplace — easy to integrate, but the specific version, parameters, and scaling method also follow the platform's own pace, not entirely under your control.

---

## 4. Case Study: Zapier

Zapier is an online automation platform that lets users connect an event happening in one web app to an action in another app without writing code — for example, "automatically add a row to a spreadsheet whenever a new email arrives." A single automation rule like this is called a Zap in Zapier. In its early days, Zapier was a small team that still needed to integrate with and maintain thousands of third-party app integrations at once — product iteration speed was a matter of survival. Because of this, the team chose for a long time to run its entire product on Heroku, a PaaS, focusing only on writing code rather than managing servers or data centers themselves.

```mermaid
flowchart TB
subgraph eng["Zapier Engineering Team"]
Dev[Engineer] -->|git push| Pipeline[Heroku Build Pipeline]
end
Pipeline --> WebDyno[Web Process Instance]
Pipeline --> WorkerDyno[Worker Process Instance]
WebDyno -->|read/write| Addon1[(Heroku Postgres<br/>Zap Config & User Data)]
WorkerDyno -->|consume task queue| Addon2[(Heroku Redis<br/>Queue & Cache)]
User[Zapier User] -->|configure Zap, trigger webhook| WebDyno
WorkerDyno -->|call third-party APIs to execute actions| ThirdParty[(Thousands of Third-Party Apps<br/>Email, Spreadsheets, Messaging, etc.)]
```

In this diagram, the engineering team pushing through Heroku's build pipeline is the upstream — every code push gets automatically built by the platform into a new running instance. Downstream, on one side, are end users making configuration and trigger requests against the web process; on the other, the worker process pulls tasks off a queue to call the APIs of thousands of third-party apps on the user's behalf, carrying out the specific actions defined inside a Zap. This architecture delivered clear value for Zapier over a long stretch of time:

- **Letting a small team move fast from the start**: in the early days, the team didn't need to hire dedicated ops, or build and manage their own data center or virtual machines — nearly all their energy could go into polishing the product and expanding third-party integrations, a decisive advantage for an automation platform that wins on the sheer number of integrations it supports.
- **Scaling web and worker independently**: traffic to the pages where users configure Zaps and the volume of background tasks actually executing Zap actions follow different patterns of fluctuation. Adjusting instance counts independently by process type at the platform level lets each handle its own traffic peaks, without having to add machines to one workload just to keep up with the other.
- **Assembling infrastructure from the add-on marketplace**: supporting capabilities like databases, caches, and queues were plugged in directly through Heroku's add-ons, without needing to operate these stateful components themselves — especially critical while the team was still small and lacked dedicated infrastructure engineers.
- **The tradeoff as scale grew**: as Zap execution volume kept growing, the limitations of relying purely on a single PaaS platform in terms of cost and fine-grained scheduling gradually surfaced too. This is also the typical growth trajectory for this tier of hosting: use it early on to buy extremely fast product iteration, and once the business is large enough, gradually migrate the most core, most resource-intensive parts to infrastructure the team controls more directly.

This is exactly the value PaaS delivers at its most typical in a real startup: trading away some flexibility for the resource a team is scarcest on early — putting as much of its limited engineering energy as possible into the product itself, rather than into the runtime environment.
