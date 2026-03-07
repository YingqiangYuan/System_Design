# System Design Building Blocks 全景索引

## Overview — 这份文档是什么？

System Design 面试的本质，是考察你能不能像一个有经验的工程师一样，**把一个复杂问题拆解成若干标准模块，再把这些模块拼装成一个合理的系统**。这个过程就像搭乐高——你不需要发明新积木，你只需要知道每块积木是干什么的，以及在什么场景下用哪一块。

这份文档就是那本**积木手册**。

**文档结构说明：**

- **Level 1（大类）**：按功能职责划分的系统模块分组，例如"计算"、"存储"、"消息通信"等。每个大类代表系统设计中一个相对独立的关注域。
- **Level 2（具体模块）**：每个大类下的具体技术模块，对应一类可以直接"拿来用"的 building block。每个模块包含：通用名称、代表性技术/服务、以及一段200字左右的人话解释。

**适用人群**：应届生到5年经验的软件工程师（SDE、MLE、Data Engineer、DevOps、Cloud Architect 均适用）。

**技术选型原则**：优先列出知名开源软件（可迁移、不绑定云厂商），再辅以 AWS 生态的对应服务作为参考实现。

---

## 1. 计算 (Compute)

计算层是整个系统的"发动机"，负责真正执行你的业务代码。从最经典的虚拟机，到容器化部署，再到完全不需要管服务器的无服务器架构，计算模型的演进本质上是在**弹性、运维成本和冷启动延迟**之间做权衡。理解不同计算形态的适用场景，是做好系统设计的地基。比如高并发突发流量适合 Lambda，长期稳定运行的服务适合容器，批量离线任务适合 Batch——选错了既浪费钱又影响性能。

### 虚拟机 Virtual Machine (VM)
**代表技术**：AWS EC2 / Azure VM / GCP Compute Engine

虚拟机是最基础的计算单元，本质上是在物理服务器上用软件模拟出来的一台"假电脑"。你可以完全控制操作系统、网络、存储，部署任何软件。优点是灵活、隔离性好；缺点是启动慢（分钟级）、运维重——你需要自己打补丁、管扩容。在现代架构中，VM 通常作为容器或其他服务的底层基础，直接在 VM 上跑业务的场景越来越少。面试中提到 VM，重点是理解它和容器的区别：VM 虚拟化的是整个硬件，容器虚拟化的是操作系统进程，所以容器更轻量。

---

### 容器平台 Container Platform
**代表技术**：Kubernetes (K8s) / AWS ECS + Fargate / Docker Swarm

容器把你的代码和它运行所需的一切（依赖库、配置、运行时）打包成一个标准镜像，做到"在我机器上能跑，在你机器上也能跑"。Kubernetes 是目前业界最主流的容器编排系统，负责管理成百上千个容器的部署、扩缩容、健康检查和滚动升级。AWS ECS 是亚马逊自己的容器调度服务，配合 Fargate 可以实现"无服务器容器"——你只管提交镜像，底层机器完全不用操心。容器是现代微服务架构的标配，面试中几乎所有"如何部署你的服务"的问题，答案都离不开容器。

---

### 函数计算 Function as a Service (FaaS)
**代表技术**：AWS Lambda / Google Cloud Functions / Azure Functions

FaaS 是无服务器（Serverless）架构的核心代表。你只需要写一个函数，上传代码，剩下的——服务器在哪、扩容缩容、操作系统维护——全部由云平台负责。计费方式是"按调用次数和执行时长"付费，没有请求就不花钱。Lambda 特别适合**事件驱动**的场景：比如上传一张图片到 S3 自动触发压缩函数，或者 API 请求量忽高忽低的服务。缺点是有冷启动延迟（第一次调用较慢），以及执行时间有上限（Lambda 最长15分钟）。面试中设计事件触发的轻量任务时，Lambda 是标准答案。

---

### 批处理计算 Batch Processing / Job Scheduling
**代表技术**：AWS Batch / Apache Airflow / Celery

批处理是指把大量任务攒在一起，在特定时间集中处理，而不是来一个处理一个。典型场景包括：每天凌晨跑报表、定期处理大量图片、训练机器学习模型。AWS Batch 会自动根据任务队列的长度来启动和回收计算资源，不用时不花钱。Apache Airflow 则是一个工作流调度工具，通过编写 DAG（有向无环图）来定义任务之间的依赖关系和执行顺序，是数据工程师的最爱。面试中如果遇到"定时任务"、"离线处理"的需求，批处理架构是首先要提的方案。

---

### 工作流编排 Workflow Orchestration
**代表技术**：AWS Step Functions / Apache Airflow / Temporal

当一个业务流程需要多个步骤串联执行，并且每步之间有条件判断、重试、回滚逻辑时，你需要一个工作流编排系统来管理整个过程的状态。比如电商下单流程：创建订单 → 扣库存 → 发起支付 → 通知仓库发货，任何一步失败都需要做对应的补偿操作。AWS Step Functions 用可视化的状态机来定义流程，支持错误处理和并行执行。Temporal 是开源替代品，支持更复杂的长时间运行工作流。面试中涉及多步骤业务流程、Saga 模式时，工作流编排是关键答案。

---

## 2. 网络与流量入口 (Networking & Traffic Ingress)

这一层决定了外部的请求如何找到你的系统、如何被分发到正确的服务实例。它是系统对外的"门面"，也是高可用架构的第一道防线。一个设计良好的流量入口层可以实现负载均衡、SSL 终止、流量限速、灰度发布、DDoS 防护等能力，而这些能力往往不需要改动业务代码就能获得。理解这一层对于回答"你的系统怎么支撑百万并发"类问题至关重要。

### 负载均衡 Load Balancer
**代表技术**：AWS ALB / AWS NLB / Nginx / HAProxy

负载均衡器坐在你的服务前面，把进来的请求均匀（或按规则）分发到后端多个服务实例上，避免某一台机器被压垮。分两种：**L4（传输层）负载均衡**基于 IP 和端口转发，速度快，适合 TCP/UDP 流量（如游戏、实时通信）；**L7（应用层）负载均衡**能理解 HTTP，可以按 URL 路径、请求头来路由，功能更丰富（AWS ALB 就是 L7 的）。Nginx 是最流行的开源反向代理和负载均衡器，几乎所有公司都在用。面试中谈到水平扩展（horizontal scaling），负载均衡是必提的第一个组件。

---

### API 网关 API Gateway
**代表技术**：AWS API Gateway / Kong / Apigee / Nginx

API 网关是微服务架构中所有外部 API 请求的统一入口，它像一个"前台接待"——把请求路由到正确的后端服务，同时统一处理认证鉴权、限流、日志记录、请求/响应转换等横切关注点。没有 API 网关的话，每个微服务都要自己实现这些逻辑，代码大量重复。Kong 是目前最流行的开源 API 网关，通过插件机制支持各种扩展。AWS API Gateway 则是全托管的，和 Lambda 搭配是标准的 Serverless 架构。面试中只要涉及微服务对外暴露接口，API 网关几乎是必然要提的组件。

---

### 内容分发网络 CDN (Content Delivery Network)
**代表技术**：AWS CloudFront / Cloudflare / Akamai

CDN 的核心思路是：把静态内容（图片、视频、JS/CSS 文件）缓存到全球各地的边缘节点上，让用户就近访问，而不是每次都回源到你的主服务器。一个北京的用户访问存在美国的图片，没有 CDN 延迟可能超过200ms，有了 CDN 可能只需要10ms。CDN 同时还能扛住大流量攻击（DDoS），因为攻击流量会被分散到全球节点上。Cloudflare 是目前最知名的 CDN 服务商，免费套餐就很强大。面试中只要涉及到"全球用户访问"、"静态资源加速"、"视频流媒体"等场景，CDN 是标准答案之一。

---

### DNS 服务 DNS
**代表技术**：AWS Route 53 / Cloudflare DNS

DNS（Domain Name System）是互联网的"电话簿"，把人类可读的域名（如 www.example.com）翻译成机器可识别的 IP 地址。在系统设计中，DNS 不只是简单的域名解析，还能用于**流量路由策略**：按地理位置路由（中国用户访问亚洲机房）、加权路由（灰度发布，5%流量走新版本）、故障转移（主机房挂了自动切到备份机房）。AWS Route 53 支持所有这些路由策略，并且与 AWS 服务深度集成。面试中涉及多区域部署、灾备切换时，DNS 层的路由策略是重要设计点。

---

### VPC 与网络基础 VPC & Networking Fundamentals
**代表技术**：AWS VPC / Subnet / Security Group / NAT Gateway / VPN / Direct Connect

VPC（Virtual Private Cloud）是你在云上的"私有局域网"，你的所有服务默认运行在这个隔离的网络环境中，外部无法直接访问。核心概念包括：**Subnet（子网）**——把 VPC 划分为公有子网（可被互联网访问）和私有子网（只能内部访问）；**Security Group**——类似防火墙规则，控制哪些 IP/端口可以进出；**NAT Gateway**——让私有子网中的服务能主动访问互联网，但互联网不能主动访问它们；**VPN/Direct Connect**——把公司内网与云上 VPC 打通。面试中任何涉及"安全部署"的问题，数据库放私有子网、应用服务器放私有子网、只有负载均衡在公有子网，是标准三层架构。

---

### 防火墙与安全防护 WAF & DDoS Protection
**代表技术**：AWS WAF / AWS Shield / Cloudflare WAF

WAF（Web Application Firewall）工作在应用层，专门过滤恶意 HTTP 请求，比如 SQL 注入、XSS 跨站脚本攻击、爬虫等。它通过规则匹配来识别并拦截异常请求，可以部署在 CDN 层或负载均衡前。AWS Shield 专门用来防护 DDoS 攻击，Standard 版免费，Advanced 版提供专业的攻击响应团队。在面试中设计面向公众的系统时，提到 WAF 和 DDoS 防护会展示你对安全的全面考量——这在 senior 级别的面试中尤其加分。注意 WAF 和 Security Group 的区别：Security Group 是网络层的 IP 控制，WAF 是应用层的内容过滤。

---

## 3. 系统集成与消息通信 (System Integration & Messaging)

在分布式系统中，服务之间不能总是同步调用——如果每个操作都要等待下游服务返回才能继续，系统的耦合度就会很高，一个服务慢了整条链路都会卡住。消息通信层提供了**异步解耦**的能力：上游服务把消息丢进队列就可以继续干别的，下游服务按自己的节奏来消费。这一层是构建高可用、高弹性系统的核心基础设施，也是微服务架构和事件驱动架构的血管。

### 消息队列 Message Queue
**代表技术**：AWS SQS / RabbitMQ / ActiveMQ

消息队列是最经典的异步解耦工具。生产者把消息发送到队列，消费者从队列里取消息处理，两者完全独立运行。队列的核心价值有三个：**削峰填谷**（秒杀活动瞬间来了100万请求，队列可以把压力缓冲下来，让后端按处理能力慢慢消费）；**解耦**（下游服务挂了，消息不会丢，等它恢复后继续消费）；**可靠投递**（消息不会因为网络抖动而丢失）。SQS 是 AWS 的全托管消息队列，有标准队列（高吞吐、可能乱序）和 FIFO 队列（严格顺序、精确一次）两种模式。RabbitMQ 是最流行的开源消息队列，支持更复杂的路由规则。

---

### 发布订阅 Pub/Sub
**代表技术**：AWS SNS / Google Cloud Pub/Sub / Redis Pub/Sub

Pub/Sub 和消息队列的区别在于：消息队列是**点对点**（一条消息只能被一个消费者处理），而 Pub/Sub 是**广播**（一条消息可以同时被多个订阅者收到）。比如"用户下单成功"这个事件，需要同时通知：库存服务扣库存、通知服务发短信、积分服务加积分。用 Pub/Sub 只需要发一条消息，三个服务各自订阅即可。AWS SNS 就是这个模式，可以把消息同时推送到多个 SQS 队列、Lambda 函数、HTTP Endpoint。SNS + SQS 的组合（Fan-out 模式）是 AWS 架构中极其常见的标准搭配，面试必须掌握。

---

### 流处理平台 Streaming Platform
**代表技术**：Apache Kafka / AWS Kinesis / AWS MSK

Kafka 是目前最主流的分布式流处理平台，可以理解为一个**高吞吐的持久化消息队列**，但它远比普通队列强大：消息可以被多个消费者组独立消费（互不影响）；消息有序且带偏移量，消费者可以回溯历史消息；单集群可以支持每秒百万级消息的写入。Kafka 的核心概念：**Topic**（消息的分类）、**Partition**（每个 Topic 分成多个分区以实现并行）、**Consumer Group**（同一组消费者分摊消费一个 Topic）。适合实时日志收集、用户行为流分析、数据库变更捕获（CDC）等场景。面试中涉及实时数据管道的设计，Kafka 几乎是标准答案。

---

### 事件总线 Event Bus
**代表技术**：AWS EventBridge / Apache Kafka / Redis Streams

事件总线是一种更高层次的事件路由机制，专注于**基于事件内容进行智能路由**。不同于简单的 Pub/Sub，事件总线可以根据事件的具体内容（比如事件类型是"订单取消"、金额大于1000元）来决定路由到哪些目标。AWS EventBridge 是 AWS 生态中的事件总线，可以接收来自100多个 AWS 服务、SaaS 应用的事件，然后按规则路由到 Lambda、SQS、SNS 等目标，实现复杂的事件驱动工作流。它特别适合做**系统集成**——把来自不同来源的事件统一汇聚和分发，是现代 Serverless 架构的重要组成部分。

---

### 实时双向通信 WebSocket / Server-Sent Events
**代表技术**：AWS API Gateway WebSocket / Socket.io / Pusher

HTTP 是"一问一答"的协议——客户端发请求，服务器才能回应。但有些场景需要服务器**主动推送**数据给客户端，比如聊天消息、实时股票价格、在线协作文档的更新。WebSocket 建立的是持久的双向连接，客户端和服务器可以随时互相发消息，延迟极低。Server-Sent Events (SSE) 是单向的服务器推送，比 WebSocket 更简单，适合只需要服务器推送的场景（如进度条更新）。Socket.io 是对 WebSocket 的封装，提供了断线重连、房间管理等高级功能，是构建聊天室、实时通知系统的常用工具。面试中设计 IM、通知系统时是必考点。

---

## 4. 存储 (Storage)

不是所有数据都适合存在数据库里。根据数据的形态——是非结构化的文件、需要随机读写的块数据，还是需要多台服务器共享的文件——应该选择不同的存储方案。理解各类存储的特性和适用场景，是系统设计中数据层选型的基础。

### 对象存储 Object Storage ⭐
**代表技术**：AWS S3 / Google Cloud Storage / MinIO（开源）

对象存储是用来存放**非结构化文件**的最佳方案：图片、视频、PDF、日志文件、备份数据、模型文件等。每个文件被当作一个"对象"存储，通过唯一的 URL 访问，不需要文件系统的目录层级。S3 的核心优势是：**近乎无限的存储容量**（PB 级别）、**极低的成本**（比数据库便宜100倍以上）、**极高的持久性**（11个9，即 99.999999999%）、以及**直接通过 HTTPS 提供访问**（可配合 CDN）。除了存文件，S3 还是数据湖的标准基础层，大量数据分析和 ML 训练任务都以 S3 作为数据来源。MinIO 是开源的 S3 兼容对象存储，可以自己部署。面试必提。

---

### 块存储 Block Storage
**代表技术**：AWS EBS / Google Persistent Disk / Ceph（开源）

块存储是为虚拟机提供的"虚拟硬盘"，表现和普通磁盘完全一样——可以格式化成文件系统、安装操作系统、随机读写任意位置的数据。AWS EBS 挂载到 EC2 虚拟机上，就像给服务器插了一块 SSD。块存储的特点是**低延迟、高 IOPS**（每秒读写次数），适合数据库这类对 IO 性能要求极高的场景。注意 EBS 有一个关键限制：一个 EBS 卷默认只能挂载到一台 EC2（如同一块硬盘不能同时插两台电脑）。面试中提到在 EC2 上自建数据库，底层存储就是 EBS。

---

### 共享文件系统 Shared File System (NFS)
**代表技术**：AWS EFS / Google Filestore / NFS（开源协议）

当多台服务器需要**同时访问同一批文件**时，就需要共享文件系统。比如多个应用服务器实例需要读取同一个配置文件目录，或者多个 ML 训练节点需要访问同一份训练数据集。AWS EFS 是托管的 NFS（网络文件系统），可以同时挂载到数百台 EC2 上，容量自动伸缩，按实际使用量付费。和对象存储相比，EFS 支持标准的文件系统接口（open/read/write），适合需要 POSIX 文件操作的应用，直接迁移现有代码无需修改。但它比对象存储贵很多，应该按需选用。

---

### SFTP 文件传输服务
**代表技术**：AWS Transfer Family / vsftpd（开源）

SFTP（SSH File Transfer Protocol）文件服务器主要用于与**外部企业系统的文件交换**——比如银行系统、供应链系统、政府系统等传统行业，很多合作伙伴只支持通过 FTP/SFTP 上传数据文件。AWS Transfer Family 托管了 SFTP/FTPS/FTP 三种协议，接收到的文件直接存入 S3，无需自建和维护 SFTP 服务器。这个模块在系统设计面试中不算常见，但在金融、医疗、零售等 B2B 集成场景中是真实需求。了解即可，不需要深入。

---

## 5. 数据库 — 关系型 (Relational Database)

关系型数据库是最经典、使用最广泛的数据存储方案。它用表格（行和列）来组织数据，通过 SQL 进行查询，支持 ACID 事务（原子性、一致性、隔离性、持久性）。几乎所有需要强一致性、复杂关联查询、多表事务的业务场景，都应该优先考虑关系型数据库。它是整个数据层选型的"默认答案"，只有当它无法满足需求时，才考虑 NoSQL。

### 托管关系数据库 Managed RDBMS
**代表技术**：AWS RDS (PostgreSQL / MySQL / Oracle / MSSQL) / 自建 PostgreSQL / MySQL

RDS 是 AWS 的托管关系数据库服务，支持主流的几种数据库引擎。"托管"意味着自动备份、自动打补丁、主从复制、故障切换这些运维工作全部由 AWS 负责，你只需要关注数据模型和查询优化。PostgreSQL 和 MySQL 是最常用的两种开源引擎：PostgreSQL 功能更强大（支持 JSON、地理信息等），MySQL 生态更成熟。RDS 支持**多可用区部署**（Multi-AZ）：主节点写入，自动同步到备节点，主节点挂了几十秒内自动切换，实现高可用。面试中的大多数业务系统设计，关系数据库都是数据层的核心。

---

### 云原生分布式关系数据库 Cloud-native Distributed RDBMS
**代表技术**：AWS Aurora / Google Cloud Spanner / CockroachDB（开源）

当业务量大到单台数据库无法承受，但又不想放弃 SQL 和事务的时候，云原生分布式关系数据库就是答案。AWS Aurora 兼容 MySQL/PostgreSQL 语法，但底层是重新设计的分布式存储引擎，读取性能比标准 MySQL 高5倍。Aurora Serverless 还支持自动扩缩容，适合流量不稳定的场景。Google Spanner 更进一步，实现了全球分布的强一致性事务，是处理全球化业务的终极武器（但价格昂贵）。CockroachDB 是开源版的 Spanner 替代品，适合自建。面试中涉及"数据量大但需要保留 SQL 能力"的场景，Aurora 是标准答案。

---

## 6. 数据库 — NoSQL

NoSQL 不是"不用 SQL"，而是"Not Only SQL"——一大类为特定数据模型和访问模式优化的非关系型数据库。当关系型数据库成为瓶颈时（超高并发写入、数据模型经常变化、需要横向扩展到多台机器），NoSQL 提供了各种替代方案。每种 NoSQL 数据库都为特定场景而生，选型时要匹配访问模式而非数据形态。

### 键值存储 Key-Value Store ⭐
**代表技术**：AWS DynamoDB / Redis / etcd

键值存储是最简单也最高效的数据库模型——给一个 key，返回对应的 value，就这么简单。DynamoDB 是 AWS 的全托管键值数据库，单表可以存储无限量数据，每秒支持数百万次读写，且延迟稳定在个位数毫秒。它的核心设计哲学是：你必须明确定义访问模式（查询方式），通过精心设计 Partition Key 和 Sort Key 来支撑高效查询。DynamoDB 适合用户会话（Session）、购物车、游戏排行榜、IoT 数据等场景。注意它不支持复杂的 JOIN 操作，如果需要多维度查询，需要配合索引或搜索引擎。面试中高并发、大规模的 KV 场景，DynamoDB 是首选。

---

### 缓存 Cache ⭐
**代表技术**：Redis / Memcached / AWS ElastiCache

缓存的核心价值是：把昂贵（慢、费钱）的操作结果存在一个访问极快的地方，下次直接取。Redis 是目前最流行的内存数据库，数据存在 RAM 里，读写延迟在0.1ms级别，比磁盘数据库快100倍以上。Redis 不只是缓存，还支持列表、集合、有序集合等复杂数据结构，可以用来做：热点数据缓存、Session 存储、排行榜（Sorted Set）、分布式锁（SETNX）、限流计数器。常见缓存策略：**Cache-Aside**（先查缓存，没有再查库并回填）、**Write-Through**（写库同时写缓存）。缓存的核心挑战是**缓存穿透、缓存击穿、缓存雪崩**，面试中必须能解释这三个问题及解决方案。

---

### 文档数据库 Document Database
**代表技术**：MongoDB / AWS DocumentDB / CouchDB

文档数据库以 JSON 格式存储数据，每条记录（文档）可以有不同的字段，不需要预先定义表结构（Schema-free）。这对于**数据结构多变**的场景非常友好：比如用户资料（不同用户有不同的填写项）、商品详情（不同类目的商品属性完全不同）、CMS 内容管理。MongoDB 是业界最知名的文档数据库，支持丰富的查询语法和索引类型，并内置了水平分片（Sharding）能力。AWS DocumentDB 是 MongoDB 兼容的托管版本。文档数据库适合读多写少、数据结构灵活的业务场景，但不适合需要跨文档事务的强一致性场景（虽然 MongoDB 4.0+ 已经支持多文档事务，但性能有代价）。

---

### 宽列存储 Wide-Column Store
**代表技术**：Apache Cassandra / AWS Keyspaces / HBase

宽列存储可以理解为"超级 Excel 表"——每行可以有不同的列，列的数量可以达到数百甚至数千个，且不同行的列完全可以不同。Cassandra 设计之初就是为了**极限的写入性能和水平扩展**，适合写远多于读、需要跨多个数据中心复制的场景：IoT 传感器数据、用户行为日志、时序类业务数据。Cassandra 的核心设计原则：没有单点故障（所有节点对等）、写入延迟极低但查询模式受限（必须按分区键查询）。Netflix 和 Apple 都用 Cassandra 管理海量数据。面试中遇到"高写入、多数据中心、要求高可用"的场景，Cassandra 是有力的答案。

---

### 搜索数据库 Search Engine
**代表技术**：Elasticsearch / AWS OpenSearch / Apache Solr

传统数据库的 LIKE 查询对全文搜索来说又慢又弱，搜索数据库专门解决这个问题。Elasticsearch 基于 Apache Lucene，通过**倒排索引**实现毫秒级的全文搜索，支持模糊匹配、同义词、相关度排序、多字段联合查询等能力。它不只能搜文本，还能做日志分析（ELK Stack 的 E）、业务数据的复杂过滤（电商的多条件筛选商品）。AWS OpenSearch 是 Elasticsearch 的 AWS 托管版本（因为授权问题，AWS fork 了独立版本）。搜索数据库通常不单独使用，而是作为主数据库（MySQL/DynamoDB）的搜索副本，数据双写到两边：主库保证强一致，搜索库负责全文搜索。

---

### 时序数据库 Time-Series Database
**代表技术**：InfluxDB / AWS Timestream / TimescaleDB / Prometheus

时序数据库专门为**按时间顺序产生的大量数据**优化：服务器 CPU 每5秒一个指标、用户每次点击的行为记录、股票每毫秒的价格变动。这类数据有共同特征：写多读少、时间是最重要的查询维度、历史数据可以降精度（一年前的数据不需要精确到秒）。时序数据库针对这些特征做了专门优化，比通用数据库在这类场景下快10倍以上，存储成本也低得多。Prometheus 是监控领域最常用的时序数据库，和 Grafana 搭配是目前最流行的监控方案。面试中设计监控系统、IoT 数据平台、金融交易系统时，时序数据库是值得一提的组件。

---

### 图数据库 Graph Database
**代表技术**：Neo4j / AWS Neptune / JanusGraph

图数据库把数据建模为**节点（Node）和边（Edge）**，天生适合表达实体之间的复杂关系。最典型的场景：社交网络（用户-关注-用户）、知识图谱、推荐系统（"买了 A 也买了 B"）、欺诈检测（资金流转关系）。在图数据库里，"查找某用户的二度好友"这样的多跳关系查询非常高效，而在关系数据库里需要多次 JOIN，随着关系深度增加性能会急剧下降。Neo4j 是最知名的开源图数据库，使用 Cypher 查询语言。AWS Neptune 是托管版本。图数据库场景比较垂直，面试中如果遇到社交图谱、关系网络的设计，提到图数据库是加分项，但它不是通用选型。

---

### 向量数据库 Vector Database
**代表技术**：Pinecone / Weaviate / pgvector（PostgreSQL 插件）/ Milvus（开源）

向量数据库是 AI 时代的新兴必备组件。当你用 OpenAI 或其他模型生成了文本/图片的 Embedding（一个高维浮点数向量）之后，需要一个专门的数据库来存储和**高效检索最相似的向量**（ANN，近似最近邻搜索）。传统数据库无法高效做这种计算。典型应用：RAG 架构（检索增强生成，让 LLM 能回答基于私有文档的问题）、以图搜图、语义搜索、个性化推荐。pgvector 是 PostgreSQL 的扩展插件，适合数据量较小的场景；Pinecone 是全托管的向量数据库服务，适合生产环境；Milvus 是功能最完整的开源向量数据库。对于 MLE 方向的候选人，这是必须掌握的模块。

---

## 7. 数据仓库与分析平台 (Data Warehouse & Analytics)

OLTP（在线事务处理）数据库为高并发的单行读写优化，而 OLAP（在线分析处理）数据库为扫描大量数据做聚合分析而优化。数据仓库和分析平台就是 OLAP 的代表，它们是数据驱动决策的基础设施——支撑着 BI 报表、业务指标分析、数据科学探索等工作。数据工程师和数据科学家的日常工作大多在这一层发生。

### 数据仓库 Data Warehouse
**代表技术**：AWS Redshift / Google BigQuery / Snowflake / ClickHouse（开源）

数据仓库是专为分析查询设计的数据库，采用**列式存储**——把同一列的所有值存在一起，而不是一行存在一起。这样在做"统计过去一年所有订单的 GMV"这类聚合查询时，只需要读取"金额"这一列的数据，而不是读取整张表，速度极快。BigQuery 和 Snowflake 是目前最流行的云数仓，按查询扫描的数据量付费，无需管理服务器，PB 级数据的查询可以在秒级完成。ClickHouse 是开源列式数据库，在大数据实时分析场景下性能极为出色。面试中只要涉及数据分析平台、报表系统的设计，数据仓库是必提的核心组件。

---

### 数据湖 Data Lake
**代表技术**：AWS S3 + Glue / Databricks Delta Lake / Apache Iceberg / Apache Hudi

数据湖是以**原始格式**存储海量数据的中央存储库，通常以 S3（或 HDFS）为底层，存放结构化、半结构化和非结构化数据，在查询时才定义 Schema（Schema on Read）。数据湖解决了数仓的一个痛点：数仓要求数据先经过 ETL 清洗才能入库，数据湖则先存起来再说。Apache Iceberg 和 Delta Lake 是新一代"数据湖表格式"，在数据湖上提供了类似数仓的 ACID 事务、时间旅行（查看历史版本数据）等能力，形成所谓的 **Lakehouse 架构**，试图融合数据湖和数据仓库的优点。这是当前数据工程领域最热门的架构方向。

---

### 流批处理引擎 Stream & Batch Processing Engine
**代表技术**：Apache Spark / Apache Flink / AWS EMR / AWS Glue

Spark 是目前最主流的大数据处理框架，用于对海量数据（TB 到 PB 级别）进行批量计算：比如每天凌晨跑的数据清洗、特征工程、用户行为聚合分析。它把计算任务分发到集群的多台机器上并行执行，比在单机上跑快几十倍到几百倍。Flink 则专注于**流处理**，数据一到达立刻处理，延迟可以做到毫秒级，适合实时风控、实时推荐等场景。Spark 也支持流处理（Spark Streaming），但延迟比 Flink 高（秒级）。AWS EMR 是托管的 Hadoop/Spark 集群，AWS Glue 是 Serverless 的 Spark ETL 服务。

---

### ETL / 数据管道 ETL Pipeline
**代表技术**：Apache Airflow / dbt / AWS Glue / Fivetran

ETL（Extract-Transform-Load）是把数据从源系统取出、清洗转换、再加载到目标系统的过程，是数据工程的核心工作。Apache Airflow 负责**编排**——定义任务的依赖关系和执行顺序，确保每天的数据流水线按时正确执行。dbt（data build tool）负责**转换**——用 SQL 定义数据转换逻辑，自动管理依赖关系，生成数据血缘文档，是现代数据栈的标配工具。Fivetran 是托管的数据集成工具，专门负责把各种 SaaS 应用（Salesforce、HubSpot 等）的数据同步到数据仓库，免去大量的接口对接工作。

---

### 变更数据捕获 CDC (Change Data Capture)
**代表技术**：Debezium（开源）/ AWS DMS / AWS Database Migration Service

CDC 技术通过监听数据库的事务日志（如 MySQL 的 binlog、PostgreSQL 的 WAL），**实时捕获数据库的增删改变更事件**，并把这些变更发布到消息队列（通常是 Kafka）中，供下游系统消费。它解决了一个核心问题：如何把 OLTP 数据库中的实时数据变化，低延迟地同步到数仓、搜索引擎、缓存等其他系统。和定期全量导出相比，CDC 是增量的、实时的（延迟在秒级），且对源数据库性能影响极小。Debezium 是目前最主流的开源 CDC 工具，支持 MySQL、PostgreSQL、MongoDB 等主流数据库。面试中设计数据同步、缓存一致性方案时，CDC 是加分答案。

---

### 数据目录与治理 Data Catalog & Governance
**代表技术**：Apache Atlas / DataHub（开源）/ AWS Glue Data Catalog

数据目录是数据资产的"元数据管理系统"——记录公司里有哪些数据集、每个字段的含义是什么、数据从哪里来经过了哪些处理（数据血缘）、谁有权限访问。随着公司数据量和数据系统数量的增长，"这份数据是什么意思、可不可以用、从哪里找"这些问题会变得极其痛苦，数据目录就是解决这个问题的。DataHub 是 LinkedIn 开源的数据目录平台，目前是业界最活跃的开源项目之一。在系统设计面试中，这个模块主要出现在"设计数据平台"或"数据治理"的高级题目中，面试3年以上的 DE 角色会被问到。

---

## 8. 缓存与加速 (Caching & Acceleration)

缓存的本质是**空间换时间**：用更快（但通常更小更贵）的存储，保存热数据的副本，避免每次都去访问慢的数据源。从数据库前的分布式缓存，到应用内的本地缓存，再到数据库专属的加速层，缓存贯穿了整个系统架构。缓存策略的选择（读策略、写策略）和缓存失效的处理是系统设计面试中高频的深入考点。

### 分布式缓存 Distributed Cache ⭐
**代表技术**：Redis / Memcached / AWS ElastiCache

（见 NoSQL 章节的缓存模块，此处不重复展开）Redis 作为分布式缓存的核心价值：多个服务实例可以共享同一份缓存数据，保持一致性。ElastiCache 是 AWS 的托管 Redis/Memcached 服务。

---

### 应用内本地缓存 In-process Local Cache
**代表技术**：Guava Cache / Caffeine（Java）/ functools.lru_cache（Python）

本地缓存存在于应用进程的内存中，访问速度比 Redis 还快（没有网络开销），但缓存数据不能跨实例共享。适合**读多写极少、数据一致性要求不高**的场景：比如配置信息、权限规则、静态码表。Caffeine 是 Java 生态中性能最好的本地缓存库，支持自动过期、最大容量限制。设计时需要注意：多实例部署时，每个实例的本地缓存是独立的，如果数据发生变化，需要有机制通知所有实例失效（通常通过 Redis Pub/Sub 广播失效消息）。

---

### 数据库专属加速 Database Accelerator
**代表技术**：AWS DAX (DynamoDB Accelerator) / AWS RDS Proxy

DAX 是专门为 DynamoDB 设计的内存缓存层，API 和 DynamoDB 完全兼容（代码几乎不用改），可以把 DynamoDB 的读取延迟从毫秒级降低到微秒级。RDS Proxy 则是 RDS 的连接池代理，解决高并发场景下数据库连接数被打爆的问题（Lambda 函数每次调用都建新连接，1万个并发就是1万个连接，数据库会崩）。这类专属加速工具的价值在于对业务代码透明，侵入性极低。面试中如果选用了 DynamoDB 并且有极致低延迟需求，DAX 是值得提的优化手段。

---

## 9. 身份认证与安全 (Identity, Auth & Security)

安全不是系统设计完成后"贴上去"的一层，而应该从架构设计阶段就融入进去。这一层涵盖了"谁是你"（认证，Authentication）和"你能做什么"（授权，Authorization）两大核心问题，以及密钥管理、数据加密等安全基础设施。面试中提到安全相关设计，会显著提升候选人的 senior 形象。

### 身份与访问管理 IAM (Identity and Access Management)
**代表技术**：AWS IAM / Keycloak（开源）/ HashiCorp Boundary

IAM 是云平台中管理"谁能访问哪些资源、能做什么操作"的权限系统。AWS IAM 的核心概念：**User**（具体的人或程序）、**Role**（可以被临时扮演的权限集合，EC2/Lambda 通过扮演 Role 来访问其他 AWS 资源）、**Policy**（JSON 格式的权限规则，精确到哪个 AWS 服务的哪个操作）。最佳实践是**最小权限原则（Least Privilege）**——每个实体只给刚好够用的权限，不多给。这在系统设计中体现为：Lambda 函数只能读取特定 S3 桶、数据库只能被特定服务访问。面试中提到安全设计，IAM 是最基础的答案。

---

### 用户认证服务 User Authentication / Identity Provider
**代表技术**：AWS Cognito / Auth0 / Keycloak（开源）/ Firebase Auth

用户认证服务解决"如何管理你的应用用户的登录注册"问题，让你不需要自己写用户名密码存储、OAuth 对接、MFA 多因素认证等复杂逻辑。AWS Cognito 提供：用户池（User Pool）——管理用户的注册、登录、密码重置；身份池（Identity Pool）——让用户通过 Google/Facebook 等第三方登录（Federation）后，获得临时 AWS 权限。Auth0 是独立的托管 IDaaS 服务，支持更复杂的企业级 SSO 场景。Keycloak 是最强大的开源 Identity Provider，支持 OAuth2、OIDC、SAML 协议，自建部署不依赖云厂商。

---

### 密钥与凭证管理 Secret & Key Management
**代表技术**：AWS Secrets Manager / AWS KMS / HashiCorp Vault（开源）

绝对不要把数据库密码、API Key 明文写在代码里或配置文件里——这是新手最常见的安全错误。Secrets Manager 专门用来存储和自动轮换各类凭证（数据库密码、第三方 API Key），应用启动时从 Secrets Manager 动态获取，不在代码仓库里留下任何敏感信息。KMS（Key Management Service）负责管理加密密钥，提供加解密 API，应用只需要调用 KMS 接口，密钥本身永远不会暴露给应用代码。HashiCorp Vault 是功能最全的开源密钥管理工具，支持动态生成临时数据库凭证（用完即毁，极大减小泄露风险）。

---

### 单点登录与联合身份 SSO / OAuth2 / OIDC
**代表技术**：Okta / AWS Cognito / Keycloak / LDAP + SAML

SSO（Single Sign-On）解决企业内部员工"一套账号密码登录所有内部系统"的问题。OAuth2 是授权框架（让第三方应用能访问用户数据而不暴露密码），OIDC（OpenID Connect）是在 OAuth2 上加了身份认证的标准协议——"用 Google 账号登录"背后就是 OIDC。面试中设计面向企业客户（B2B）的系统时，支持 SAML 或 OIDC 的 SSO 几乎是必须的功能；设计面向消费者（B2C）的系统时，第三方社交登录（Google、Apple、微信）则是标配。理解 OAuth2 的授权码流程（Authorization Code Flow）是后端工程师的基础知识点。

---

## 10. 可观测性 (Observability)

你无法管理你看不见的东西。可观测性（Observability）是指通过系统产生的外部信号来了解系统内部状态的能力，通常由三大支柱构成：**Logs（日志）、Metrics（指标）、Traces（链路追踪）**。一个没有可观测性的系统就像在黑暗中飞行——出了问题不知道在哪、不知道为什么、不知道影响范围。这一层不直接为业务产生价值，但它是保障系统稳定运行的眼睛。

### 日志系统 Logging
**代表技术**：ELK Stack（Elasticsearch + Logstash + Kibana）/ Grafana Loki / AWS CloudWatch Logs

日志记录了程序执行过程中发生的事情，是排查问题的第一手资料。在分布式系统中，一个请求可能经过10个微服务，日志会分散在多台机器上——你需要一个集中式日志系统把所有日志汇聚到一起，并提供搜索和分析能力。ELK Stack 是最经典的开源日志方案：Logstash/Filebeat 收集日志 → Elasticsearch 存储和索引 → Kibana 提供搜索 UI。Grafana Loki 是更轻量的替代品，只对日志的标签（label）建索引，不对全文建索引，成本低得多。结构化日志（输出 JSON 格式，包含 request_id、user_id 等字段）是现代系统的最佳实践，可以极大提升日志的可查询性。

---

### 指标监控 Metrics & Monitoring
**代表技术**：Prometheus + Grafana / Datadog / AWS CloudWatch

指标是系统运行状态的数字化描述：QPS（每秒请求数）、P99 延迟、错误率、CPU 利用率、内存使用量等。Prometheus 是最流行的开源指标收集系统，通过"拉取"方式定期从各服务的 /metrics 端点抓取数据，并提供强大的 PromQL 查询语言。Grafana 是最主流的可视化面板，把 Prometheus 的数据画成漂亮的图表。这两个工具组合（Prometheus + Grafana）是目前业界最广泛使用的监控方案。Datadog 是企业级的全托管监控 SaaS，功能更强大但价格昂贵。面试中设计高可用系统，提到"通过监控指标触发自动扩缩容"会是很好的设计亮点。

---

### 分布式链路追踪 Distributed Tracing
**代表技术**：Jaeger（开源）/ Zipkin（开源）/ AWS X-Ray / OpenTelemetry

在微服务架构中，一次用户请求可能串联了十几个服务的调用。当这次请求响应慢或失败时，链路追踪可以告诉你：**每一跳花了多少时间、在哪个服务出了问题**。每个请求有一个全局唯一的 Trace ID，贯穿所有服务；每个服务内的操作是一个 Span，记录开始和结束时间，以及和其他 Span 的父子关系。OpenTelemetry 是目前最重要的可观测性开放标准，提供统一的 SDK 来收集 Traces、Metrics、Logs，不绑定特定后端。Jaeger 是最流行的开源链路追踪系统，由 Uber 开源。面试中能提到分布式追踪，说明你对微服务的运维有深入理解。

---

### 告警系统 Alerting
**代表技术**：PagerDuty / AWS CloudWatch Alarms / Grafana Alerting / Opsgenie

监控的价值需要通过告警来兑现——当某个指标超过阈值（错误率 > 1%，P99 延迟 > 2秒），应该立即通知值班工程师。PagerDuty 是业界最主流的告警和事件响应平台，支持多种通知渠道（电话、短信、Slack）、告警升级策略（15分钟没响应自动升级到下一级）和值班排班管理。Grafana Alerting 是开源方案，可以直接对 Prometheus 指标设置告警规则。好的告警设计原则：**减少噪音**（告警要有意义，避免告警疲劳）、**告警可操作**（收到告警知道该做什么）、**与 Runbook 挂钩**（告警带上处理手册链接）。

---

## 11. DevOps 与部署 (DevOps & Deployment)

DevOps 是"开发（Development）"和"运维（Operations）"的结合，目标是通过自动化流水线让代码从开发者的电脑安全、快速地到达生产环境，并能随时回滚。这一层的成熟度决定了团队的发布频率和事故恢复速度，是工程效率的核心基础设施。

### CI/CD 流水线 Continuous Integration / Continuous Deployment
**代表技术**：GitHub Actions / Jenkins / AWS CodePipeline / GitLab CI / CircleCI

CI（持续集成）是每次代码提交后自动运行测试、代码扫描、构建镜像，确保代码质量。CD（持续部署）是自动把通过测试的代码部署到各个环境（Dev → Staging → Production）。GitHub Actions 是目前最流行的 CI/CD 工具，直接集成在 GitHub 仓库里，用 YAML 文件定义流水线，几乎不需要额外搭建服务器。好的 CI/CD 流水线应该包括：单元测试、集成测试、安全扫描、构建 Docker 镜像、推送到镜像仓库、更新 K8s 部署。面试中提到"如何保证系统稳定上线"，CI/CD 是必答内容。

---

### 容器镜像仓库 Container Registry
**代表技术**：AWS ECR / Docker Hub / GitHub Container Registry / Harbor（开源自建）

容器镜像仓库是存储和分发 Docker 镜像的地方，就像 npm registry 之于 JavaScript 包，PyPI 之于 Python 包。CI/CD 流水线构建好镜像后推送到镜像仓库，Kubernetes 或 ECS 在部署时从仓库拉取镜像。AWS ECR 和 AWS 生态深度集成，有 IAM 权限控制和镜像漏洞扫描。Docker Hub 是最大的公共镜像仓库，大多数开源软件的官方镜像都发布在这里。企业通常选择私有镜像仓库以保护代码安全，Harbor 是最流行的开源私有仓库。

---

### 基础设施即代码 IaC (Infrastructure as Code)
**代表技术**：Terraform / AWS CloudFormation / Pulumi / Ansible

IaC 的核心思想是：用代码来描述你的基础设施（服务器、网络、数据库等），而不是手动在控制台点点点。好处是：**可重复**（一套代码在多个环境创建完全相同的基础设施）、**可审查**（基础设施变更走代码 Review）、**可回滚**（像回滚代码一样回滚基础设施变更）。Terraform 是最流行的 IaC 工具，支持多云，使用 HCL 语言描述资源，通过 state file 追踪已部署的实际状态。面试中涉及"如何管理多套环境（开发/测试/生产）"时，IaC 是最佳答案。

---

### 配置管理 Configuration Management
**代表技术**：AWS Systems Manager Parameter Store / HashiCorp Consul / Kubernetes ConfigMap

应用的配置（数据库连接地址、功能开关、超时参数等）不应该硬编码在代码里，而应该外部化管理，这样修改配置不需要重新部署代码。AWS SSM Parameter Store 提供层级化的配置存储，可以把不同环境（dev/prod）的配置分开管理，并通过 IAM 控制访问权限。Consul 是 HashiCorp 的服务发现和配置管理工具，支持配置的实时推送（应用不重启就能感知配置变化）。Kubernetes 的 ConfigMap 和 Secret 是 K8s 生态中管理应用配置的标准方式。

---

### GitOps 工具 GitOps
**代表技术**：ArgoCD / Flux

GitOps 是一种 Kubernetes 部署实践：把期望的 K8s 资源状态（Deployment、Service 等 YAML 文件）存在 Git 仓库里，由 GitOps 工具持续监控 Git 仓库的变化，并自动将集群状态同步到 Git 中定义的期望状态。ArgoCD 是目前最流行的 GitOps 工具，提供可视化界面展示当前集群状态和期望状态的差异，支持自动同步和手动审批。GitOps 的优势是：Git 是唯一的事实来源，所有变更都有审计记录，可以很容易地回滚到任意历史版本。这是 Kubernetes 生产环境的最佳部署实践。

---

### 安全扫描与合规 Security Scanning / DevSecOps
**代表技术**：Snyk / SonarQube（开源）/ AWS Security Hub / Trivy（开源）

DevSecOps 是把安全检查嵌入到 CI/CD 流水线中，"左移"安全——在代码提交阶段就发现问题，而不是上线后才修复。Snyk 扫描代码依赖中的已知漏洞（比如你用的某个 npm 包有 CVE 漏洞），SonarQube 做静态代码分析（发现代码质量问题和安全隐患），Trivy 扫描 Docker 镜像中的系统包漏洞。AWS Security Hub 则是 AWS 生态的安全态势管理中心，汇聚来自各个 AWS 安全服务的发现（Findings）。在设计面向金融、医疗等高合规要求行业的系统时，提到安全扫描机制会让面试官印象深刻。

---

## 12. 服务发现与治理 (Service Discovery & Governance)

在微服务架构中，服务实例的 IP 地址是动态变化的（容器重启、扩缩容等），服务之间不能写死 IP。服务治理层解决了微服务架构中的几个核心运维问题：服务如何找到彼此（服务发现）、如何防止雪崩（熔断限流）、如何管理服务间的通信（服务网格）。

### 服务注册与发现 Service Registry & Discovery
**代表技术**：Consul（开源）/ etcd / AWS Cloud Map / Eureka / Kubernetes DNS

服务注册中心是微服务架构的"电话簿"：每个服务启动时向注册中心登记自己的地址，其他服务通过服务名查询注册中心来找到可用的实例地址，而不是写死 IP。Consul 是功能最全的开源服务注册工具，同时支持健康检查（自动摘除不健康的实例）、DNS 接口和配置管理。在 Kubernetes 环境中，服务发现是内置的——K8s 的 CoreDNS 组件自动为每个 Service 提供稳定的内部 DNS 名称，Pod 之间通过服务名通信，由 K8s 负责解析到正确的 IP。

---

### 限流与熔断 Rate Limiting & Circuit Breaker
**代表技术**：Resilience4j（开源）/ AWS WAF / Nginx rate limiting / Hystrix

**限流**是保护服务不被过多请求压垮的机制——超过设定阈值的请求直接拒绝。常见算法：令牌桶（Token Bucket，允许短暂突发）、滑动窗口（平滑限制每秒请求数）。**熔断器（Circuit Breaker）**是防止分布式系统雪崩的关键模式：当下游服务的错误率超过阈值时，熔断器"断开"，后续请求直接快速失败而不是排队等待，避免资源耗尽拖垮整个系统。Resilience4j 是 Java 生态最流行的熔断限流库，提供注解式的简洁 API。这两个模式是系统设计面试中几乎必考的高可用设计点，理解其原理和适用场景至关重要。

---

### 服务网格 Service Mesh
**代表技术**：Istio / AWS App Mesh / Linkerd

服务网格通过在每个服务实例旁部署一个**轻量代理（Sidecar）**，把服务间的所有网络通信都经过这个代理，从而在**不修改业务代码**的情况下，统一提供：流量管理（灰度发布、A/B 测试）、mTLS 加密通信、链路追踪、限流熔断等能力。Istio 是最知名的服务网格实现，功能强大但学习曲线陡峭，运维复杂度较高。服务网格是进阶话题，主要在大型微服务集群（几十个以上服务）中才真正需要。面试中提到服务网格会展示出较高的系统架构深度，但不是初中级候选人的必答项。

---

## 13. ML 平台 (ML Platform)

ML 平台是支撑机器学习全生命周期的基础设施体系，从数据处理、模型训练、实验追踪，到模型部署和线上服务。它是 MLE（机器学习工程师）的核心工作领域，也是数据科学家和研究员将实验结果落地生产的关键桥梁。

### 模型训练平台 ML Training Platform
**代表技术**：AWS SageMaker / Google Vertex AI / Databricks / Kubeflow（开源）

模型训练平台提供了按需启动 GPU/TPU 集群进行模型训练的能力，并管理训练作业的生命周期。SageMaker 是 AWS 的全托管 ML 平台，覆盖从数据标注、训练、调参到部署的完整流程，内置对主流框架（TensorFlow、PyTorch、XGBoost）的支持，并提供 Spot 实例训练（成本降低70%）。Kubeflow 是基于 Kubernetes 的开源 ML 平台，适合希望掌控基础设施的团队。面试中涉及"如何构建 ML 训练基础设施"，分布式训练、GPU 资源调度、训练作业管理是核心话题。

---

### 特征存储 Feature Store
**代表技术**：Feast（开源）/ AWS SageMaker Feature Store / Tecton / Hopsworks

特征（Feature）是机器学习模型的输入，特征工程通常是 ML 项目中最耗时的部分。特征存储解决了几个核心问题：**特征复用**（不同模型可以共享同一份特征，避免重复计算）；**训练-服务一致性**（训练时用的特征和线上推断时用的特征保持一致，避免 Training-Serving Skew）；**特征版本管理**（记录特征的历史版本，支持时间旅行回溯）。Feast 是 LinkedIn/Gojek 开源的特征存储，支持离线（Parquet/BigQuery）和在线（Redis/DynamoDB）两种存储后端。这是 MLE 面试的高频设计题。

---

### 实验追踪 Experiment Tracking
**代表技术**：MLflow（开源）/ Weights & Biases（W&B）/ Neptune.ai

每次训练实验都有不同的超参数（学习率、批次大小、模型架构等）和对应的结果指标（准确率、AUC、损失值）。实验追踪工具自动记录每次实验的所有配置和结果，支持多次实验的对比，帮助研究者找到最优的超参数组合。MLflow 是目前最广泛使用的开源实验追踪工具，同时支持模型注册和版本管理。W&B 是更强大的商业工具，提供丰富的可视化（训练曲线、混淆矩阵等）和团队协作功能。在设计 ML 平台时，实验追踪是必不可少的组件，没有它就意味着没有任何实验记录，无法复现结果。

---

### 模型注册与版本管理 Model Registry
**代表技术**：MLflow Model Registry / AWS SageMaker Model Registry / DVC

模型注册中心是管理模型全生命周期的中央仓库，记录每个模型版本的：训练数据、训练代码版本、超参数、评估指标、审批状态（Staging → Production）。它解决了"谁知道线上跑的是哪个版本的模型、这个模型是用什么数据训练的"这类问题。一个好的模型注册中心应该支持：模型版本的晋级和回滚、与 CI/CD 集成（代码合并自动触发训练和评估）、模型血缘追踪（模型从哪些数据和代码产生）。DVC（Data Version Control）是专注于数据和模型版本管理的开源工具，可以把大文件的版本管理集成进 Git 工作流。

---

### 模型推理服务 Model Serving & Inference
**代表技术**：AWS SageMaker Endpoint / NVIDIA Triton Inference Server / BentoML（开源）/ TorchServe

把训练好的模型部署成 API 服务，供线上系统调用，这个过程叫模型服务化（Model Serving）。关键挑战在于：**低延迟**（推荐系统要求 <100ms）、**高吞吐**（批量请求合并处理，GPU 利用率最大化）、**多模型管理**（数百个模型版本的并发部署）。分为两种模式：**在线推理（Online Inference）**——实时响应单条请求，延迟优先；**批量推理（Batch Inference）**——对大量数据批量跑推断，吞吐优先。Triton 是 NVIDIA 开源的高性能推理服务器，支持 TensorFlow、PyTorch、ONNX 等多种模型格式，并提供 GPU 资源的最优利用。MLE 面试必考模块。

---

### 向量数据库 Vector Database
（见 NoSQL 章节，MLE 必须深入理解）
**代表技术**：Pinecone / Weaviate / Milvus（开源）/ pgvector

向量数据库是 LLM 应用（RAG 架构）和语义搜索的核心基础设施，在 MLE 的工作中频繁出现。

---

## 14. 高可用与灾备 (High Availability & Disaster Recovery)

高可用（HA）是指系统在部分组件故障时仍能继续提供服务；灾备（DR）是指当整个数据中心或区域发生重大故障时，系统能够恢复的能力。这是所有 Senior 系统设计面试的必考维度——不谈高可用的设计是不完整的设计。

### 核心概念 SLA / RTO / RPO
**概念说明**（无单一代表技术）

**SLA（Service Level Agreement）**：服务等级协议，通常用可用性来度量。99.9%（"三个9"）= 每年故障时间不超过8.7小时；99.99%（"四个9"）= 每年不超过52分钟；99.999%（"五个9"）= 每年不超过5分钟。**RTO（Recovery Time Objective）**：灾难发生后，系统恢复服务所需的最长时间。**RPO（Recovery Point Objective）**：系统能容忍丢失多长时间内的数据（最近一次备份到故障发生之间的时间）。设计系统时，首先要和业务方确认 RTO 和 RPO 的需求，再决定技术方案——RTO=0/RPO=0 意味着 Active-Active，成本极高；RTO=1小时/RPO=1小时 就可以用定时备份方案，便宜很多。

---

### 多可用区部署 Multi-AZ Deployment
**代表技术**：AWS Multi-AZ / 跨 AZ 的 Load Balancer + Auto Scaling

可用区（Availability Zone）是同一个 AWS Region 内物理隔离的数据中心，彼此之间有独立的电力、网络和冷却系统，某个 AZ 故障不会影响其他 AZ。Multi-AZ 部署是指把你的服务、数据库、缓存等组件分别部署在多个 AZ 中，当一个 AZ 发生故障时，负载均衡自动把流量切到其他 AZ 的实例上，实现故障自动转移。对于大多数系统，Multi-AZ 是高可用的最基础要求，增加的成本约为实例数量翻倍，但可用性从约99.5%提升到99.99%。面试中几乎任何涉及高可用的问题，Multi-AZ 都是第一个要说的答案。

---

### 多区域部署 Multi-Region Deployment
**代表技术**：AWS Global Accelerator / Route 53 故障转移路由 / Aurora Global Database

当一个 Region（如 AWS us-east-1）整体发生故障（极其罕见但有历史案例），或业务需要为全球用户提供低延迟访问时，就需要多 Region 部署。有三种模式：**Pilot Light**（备用 Region 只运行最小核心组件，故障时快速扩展，RTO 约几小时）；**Warm Standby**（备用 Region 运行缩减版的完整系统，故障时快速扩容，RTO 约几分钟）；**Active-Active**（多 Region 同时处理流量，故障时无缝切换，RTO 接近0，但数据一致性设计最复杂）。Aurora Global Database 支持在5个 Region 之间自动同步，跨 Region 复制延迟 <1秒。

---

### 自动扩缩容 Auto Scaling
**代表技术**：AWS Auto Scaling / Kubernetes HPA (Horizontal Pod Autoscaler) / KEDA

自动扩缩容根据实时负载自动增减服务实例数量：流量高时自动加机器，流量低时自动缩减以节省成本。AWS Auto Scaling 支持基于 CPU 使用率、自定义 CloudWatch 指标、定时规则等多种触发策略。K8s 的 HPA 根据 CPU/内存或自定义指标自动调整 Pod 副本数，KEDA 扩展了 HPA，支持基于 Kafka 消息积压量等外部指标来扩缩容。预测性扩缩容（Predictive Scaling）通过历史数据预测未来负载，提前扩容而不是等到 CPU 已经高了才扩，避免扩容延迟导致的性能下降。

---

### 数据备份与恢复 Backup & Recovery
**代表技术**：AWS Backup / RDS 自动备份 / Velero（K8s 备份，开源）

备份是最后一道防线。AWS RDS 自动每天全量备份，并持续记录事务日志，支持恢复到任意时间点（Point-in-Time Recovery）。S3 的版本控制（Versioning）可以保留每个对象的历史版本，误删除后可以恢复。AWS Backup 是统一管理各类 AWS 资源备份策略的服务，支持跨 Region 备份（防止单个 Region 灾难性故障）。设计时要考虑：备份频率（多久备份一次）、保留时间（保留多久的备份）、恢复测试（定期演练备份恢复，避免需要时才发现备份是坏的）。

---

## 15. 分布式系统设计模式 (Distributed System Patterns)

这一类不是具体的软件产品，而是解决分布式系统中常见问题的**设计模式**。面试中考查这些模式，是在考察候选人是否真正理解分布式系统的本质挑战，以及是否有足够的工程经验来驾驭这些挑战。

### 分布式锁 Distributed Lock
**代表技术**：Redis SETNX / Redlock / Zookeeper / AWS DynamoDB 条件写

在分布式系统中，多个服务实例可能同时竞争同一个共享资源（如库存数量、任务领取），分布式锁确保同一时刻只有一个实例能操作。Redis 的 SETNX 命令（Set if Not Exists）是最常用的分布式锁实现方式，简单高效。Redlock 是 Redis 官方推荐的跨多个 Redis 实例的分布式锁算法，解决单点 Redis 故障导致锁不安全的问题。Zookeeper 基于 ZAB 协议提供更强一致性保证的分布式锁，但性能较低。面试中涉及秒杀、任务分配、防止重复执行的场景，分布式锁是必须提到的方案。

---

### 幂等性设计 Idempotency
**代表技术**：唯一请求 ID（Idempotency Key）/ 数据库唯一约束 / 分布式事务

幂等性是指同一个操作执行一次和执行多次，结果完全相同。在分布式系统中，因为网络不可靠，同一个请求可能会被重试多次——比如支付请求发出去后没有收到响应（超时），客户端重试，但其实第一次已经成功了，就会导致重复扣款。解决方案是让每个请求携带唯一的 Idempotency Key（幂等键），服务端记录已处理过的请求 ID，对于重复请求直接返回之前的结果而不是重新处理。这是构建可靠支付、订单系统的基础设计要求。面试中几乎所有涉及"如何保证消息不被重复处理"的问题，幂等性都是核心答案。

---

### 分布式事务 Distributed Transaction
**代表技术**：Saga Pattern / Two-Phase Commit (2PC) / TCC (Try-Confirm-Cancel)

当一个业务操作需要跨多个微服务、多个数据库原子性地完成时，就需要分布式事务。2PC（两阶段提交）是传统数据库的分布式事务协议，保证强一致性，但性能差且存在阻塞问题，不适合高并发场景。Saga 模式是微服务架构中更实用的方案：把一个长事务分解成多个本地事务，每步成功后发布事件触发下一步；如果某步失败，通过**补偿事务（Compensating Transaction）**回滚之前的操作。Saga 有两种实现：编排式（每个服务知道下一步调用谁）和协同式（由工作流引擎统一调度）。面试中设计跨服务的复杂业务流程，Saga 是现代推荐方案。

---

### 一致性哈希 Consistent Hashing
**代表技术**：应用于 Redis Cluster / Cassandra / 负载均衡 / CDN 路由

一致性哈希是分布式系统中**数据分片**的核心算法。把所有节点和数据 Key 都映射到一个虚拟的"哈希环"上，数据存储到顺时针方向最近的节点。最大优点是：**增减节点时，只有相邻节点的数据需要迁移，其余节点不受影响**，而普通取模哈希（key % N）在 N 变化时需要迁移几乎所有数据。Redis Cluster 和 Cassandra 都基于一致性哈希原理来分配数据分片。面试中涉及"如何设计可扩展的分布式缓存"、"分布式存储如何分片"时，一致性哈希是标准答案。

---

### 读写分离与分库分表 Read Replica & Sharding
**代表技术**：MySQL 主从复制 / AWS RDS Read Replica / Vitess（开源）

**读写分离**：数据库主节点（Master）负责写入，一个或多个从节点（Read Replica）负责读取，利用异步复制同步数据。适合读多写少的业务（大多数互联网应用都是），可以把读流量分散到多个从节点，大幅提升整体吞吐。**分库分表（Sharding）**：当单个数据库实例无法容纳所有数据或处理所有写入时，把数据按某个维度（如用户 ID 的哈希值）分散到多个数据库实例上。Vitess 是 YouTube 开源的 MySQL 分库分表中间件，是 PlanetScale 的技术基础。面试中遇到"数据库面临写入瓶颈"的场景，分库分表的设计思路是进阶必备内容。

---

## 16. 边缘计算与客户端推送 (Edge & Client Notifications)

这一层处理的是"最后一公里"问题——如何把计算能力推到离用户最近的地方，以及如何主动触达用户的设备。

### 边缘计算 Edge Computing / Serverless at Edge
**代表技术**：AWS Lambda@Edge / Cloudflare Workers / Vercel Edge Functions

边缘计算把代码部署到全球的 CDN 边缘节点上执行，而不是集中在某个数据中心。用户的请求在最近的边缘节点就被处理，延迟可以降低到个位数毫秒。典型用例：A/B 测试（在边缘节点根据 Cookie 决定返回哪个版本）、请求认证（在边缘节点验证 JWT Token，不合法的请求不进入源站）、个性化响应（根据地理位置修改响应内容）、图片实时处理（根据设备分辨率动态压缩图片）。Cloudflare Workers 是目前最强大的边缘计算平台，全球300多个边缘节点，使用 JavaScript/WebAssembly 编写逻辑。

---

### 移动端推送通知 Mobile Push Notification
**代表技术**：AWS SNS Mobile Push / Firebase Cloud Messaging (FCM) / APNs（苹果）

移动端推送通知是 App 触达用户的核心手段，但不能直接从服务器推——必须通过各平台的官方推送网关：Android 设备通过 FCM（Firebase Cloud Messaging，即之前的 GCM），iOS 设备通过 APNs（Apple Push Notification service）。AWS SNS 在这些平台之上提供了统一的抽象层，你只需要调用一个 SNS API，它负责根据设备类型路由到对应的平台网关。设计大规模推送系统（比如给1亿用户推送营销消息）时，需要考虑：消息批量化、推送频率控制（防止用户关闭通知）、个性化内容的动态渲染、以及推送结果的回执处理。

---

*— 文档结束 —*

> **使用建议**：这份文档是 System Design 学习的全景地图，不要试图一次性记住所有内容。建议以大类为单位，配合实际的系统设计练习，逐步深入每个模块。每个 Level 2 模块都会有独立的深度文章展开讲解。