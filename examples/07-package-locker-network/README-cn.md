# 实战二，包裹自提柜：从一个站点到一座城市的柜网

> 这是实战段第二篇，难度中等。**题目还是上一篇那道自提柜，use case 一个字没变**：快递员存包裹、收件人凭码取。变的只有范围，从一个站点放大到**一座城市的几百个站点**。就这一个边界条件松动，一串新问题接连冒出来：快递员出发前怎么预留格口、两个快递员抢同一个格口怎么办、没人取的包裹怎么清、投取怎么通知。这一篇专门对付这些。第 06 篇已经把底层函数和两层结构立好了，这一篇在它上面加，不推翻。

---

## 1. 澄清与定界：这一版加了什么

**讲师：** 上一篇把范围摁在单站点。现在松开成一座城市几百个站点。光这一个改动，会牵出哪些新问题？

**学生：** 快递员送件前得知道哪个站点还有空格口，不然白跑。而且几个快递员可能同时往一个站点送，会抢格口。

**讲师：** 这是第一个核心难点。所以要加一个新动作：快递员出发前**预留**一个格口。站点一多、包裹一多，还会怎样？

**学生：** 总有一批包裹放着没人取，格口被占死。得有清退机制。

**讲师：** 把这一版新增的边界钉清楚：一，多站点；二，投件前先预留格口，且要处理并发抢占；三，超时未取的包裹、超时未投的预留都要自动清退；四，投件和取件都要通知收件人；五，快递员要能查到附近哪个站点有空位。模型不动老的，在上面加。

---

## 2. 建数据模型：在旧模型上加两块

**讲师：** 第 06 篇的 Compartment、Package、PickupCode 全保留，只是 Compartment 现在要归属到某个站点。新增两个实体。

```mermaid
erDiagram
    STATION ||--o{ COMPARTMENT : "拥有"
    COMPARTMENT ||--o| PACKAGE : "当前存放"
    COMPARTMENT ||--o| RESERVATION : "被预留"
    PACKAGE ||--|| PICKUPCODE : "凭以取件"
```

新增实体的字段，每个一句话：

**Station（站点）**

| 字段 | 类型 | 含义 |
|------|------|------|
| id | int | 站点唯一编号 |
| name | str | 站点名称，如"橡树街 12 号" |
| district | str | 所在城区，用于按区域找附近站点 |

**Reservation（预留）**

| 字段 | 类型 | 含义 |
|------|------|------|
| id | int | 预留唯一编号 |
| courier_id | int | 发起预留的快递员 |
| compartment_id | int | 预留锁定的具体格口 |
| status | str | 状态，active 生效、used 已投件、expired 已超时 |
| expires_at | datetime | 预留过期时间，过期未投件则作废 |
| package_size | Size | 预留时就确定的包裹尺寸，投件时据它建包裹 |

Compartment 也加一个字段，把它和站点、预留连起来：

| 新增字段 | 类型 | 含义 |
|------|------|------|
| station_id | int | 所属站点 |
| status | str | 扩成三态，free 空闲、reserved 已预留、occupied 已占用 |

**讲师：** 一个关键判断：预留锁到**具体某个格口**，还是只锁"某尺寸一个名额"？我们选锁具体格口，因为它把并发问题简化成"这一个格口只能被预留一次"，好推理。利用率的优化留作深挖点。

---

## 3. 从模型长出 API（底层原子操作）

**讲师：** 第 06 篇那批底层函数大多复用。这一版的关键，是一个新的底层函数，它是整篇的心脏。先看它。

```python
class TryReserveResult(BaseModel):
    success: bool                    # 是否抢到这个格口
    compartment_id: int | None = None

def try_reserve_compartment(compartment_id: int) -> TryReserveResult:
    # step 1: 执行一条带条件的更新：
    #         UPDATE compartment SET status='reserved'
    #         WHERE id = compartment_id AND status = 'free'
    # step 2: 看这条更新影响的行数
    #         影响 1 行  -> 抢到了，success=True
    #         影响 0 行  -> 别人已经先抢走，success=False
    # step 3: 只改格口状态、不建预留；预留记录由业务层 reserve 来建，
    #         这样预留能一并存下 courier、package_size 等完整信息
    ...
```

**学生：** 我明白了，把"查有没有空 → 再改成预留"这两步，合并成一条"只有还空闲才改得动"的更新，靠影响行数判断成没成。

**讲师：** 对，这就是并发抢资源最顺手的一把钥匙。还有一个第 06 篇的函数在这一版**必须改签名**：`find_free_compartment`。第 06 篇它只认一个 `package_size`、只返回单个格口；现在有了多站点，它得认站点，还要返回一批候选，交给 `reserve` 逐个去抢。其余底层函数补充如下，逻辑都和第 06 篇一脉相承：

```python
class FindFreeCompartmentsRequest(BaseModel):
    station_id: int
    package_size: Size

def find_free_compartment(req: FindFreeCompartmentsRequest) -> list[Compartment]:
    # step 1: 在 station_id 这个站点里，筛出 status==free 且装得下 package_size 的格口
    # step 2: 按"装得下的最小尺寸"排序，返回候选列表（可能多个，也可能为空）
    ...

def release_reservation(reservation_id: int) -> None:
    # step 1: 把 Reservation.status 改成 expired
    # step 2: 对应格口 status 从 reserved 改回 free，并把该站点该尺寸空闲数 +1
    ...

def get_station_free_counts(station_id: int) -> "FreeCountBySize":
    # step 1: 统计该站点 status == free 的格口，按 size 分组计数
    # step 2: 返回每种尺寸的空闲数量（这个结果会被缓存）
    ...
```

投件、取件用到的 `create_package`、`occupy_compartment`、`release_compartment`、`generate_pickup_code`、`validate_pickup_code`、`mark_package_picked` 沿用第 06 篇，签名不变。

---

## 4. 串起核心流程（业务级动作）

**讲师：** 业务函数这层，多了预留和清退，投件也要改成凭预留投。先看预留，它要在抢不到时自动换一个再试。

```python
class ReserveRequest(BaseModel):
    station_id: int
    package_size: Size
    courier_id: int

class ReserveResult(BaseModel):
    success: bool
    reservation_id: int | None = None
    compartment_id: int | None = None
    message: str | None = None

def reserve(req: ReserveRequest) -> ReserveResult:
    # step 1: find_free_compartment(station_id, package_size) 拿到候选空格口列表
    # step 2: 逐个调 try_reserve_compartment 去抢，直到某个返回 success=True
    # step 3: 抢到后，业务层建一条 Reservation，存下 courier_id、compartment_id、
    #         package_size、expires_at，拿到 reservation_id；
    #         同时把缓存里该站点该尺寸的空闲数减 1
    # step 4: 返回 success=True、reservation_id、compartment_id
    # step 5: 候选全被别人抢光 -> 返回 success=False, message="该站点已满"
    ...
```

```python
class DropOffRequest(BaseModel):
    reservation_id: int
    recipient_phone: str

def drop_off(req: DropOffRequest) -> DropOffResult:
    # step 1: 按 reservation_id 找到预留，校验它 active 且未过期
    # step 2: create_package 建包裹，尺寸取预留里存的 package_size，
    #         落到预留锁定的那个格口
    # step 3: occupy_compartment 把格口从 reserved 改成 occupied
    # step 4: 预留 status 改成 used
    #         step 2 3 4 同一个事务
    # step 5: generate_pickup_code 生成取件码
    # step 6: 把通知消息投进消息队列（异步发给收件人）
    # step 7: 返回格口号和取件码
    ...
```

```python
def reclaim_expired() -> None:
    # 由定时任务周期性调用
    # step 1: 找出所有 expires_at 已过、status 仍为 active 的预留，
    #         逐个 release_reservation（格口放回 free）
    # step 2: 找出所有存了超过 N 天、status 仍为 stored 的包裹，
    #         用带条件的更新标成待清退：
    #         UPDATE package SET status='to_reclaim'
    #         WHERE id = ? AND status = 'stored'
    #         若收件人恰好刚取走（status 已是 picked_up），更新影响 0 行，
    #         自动落空，避免和取件打架
    # step 3: 对标成待清退的包裹，投一条通知让快递员回收
    ...
```

`pick_up` 和第 06 篇几乎一样，只多一件事：取件成功后把缓存里该站点该尺寸空闲数加 1。查附近站点则补一个业务查询：

```python
class FindNearbyStationsRequest(BaseModel):
    district: str
    package_size: Size

def find_nearby_stations(req: FindNearbyStationsRequest) -> list[Station]:
    # step 1: 按 district 圈出同城区的站点
    # step 2: 读缓存里每个站点该尺寸的空闲数，过滤掉没空位的
    # step 3: 返回还有空位的站点列表
    ...
```

预留撞上并发的时序，是这一篇最该看清的一张图：

```mermaid
sequenceDiagram
    participant 快递员A
    participant 快递员B
    participant 服务
    participant DB as 关系库
    快递员A->>服务: reserve(某站点, 大格口)
    快递员B->>服务: reserve(同站点, 大格口)
    服务->>DB: A: UPDATE 该格口 SET reserved WHERE 仍 free
    服务->>DB: B: UPDATE 同格口 SET reserved WHERE 仍 free
    DB-->>服务: A 影响 1 行（抢到）
    DB-->>服务: B 影响 0 行（换下一个候选再试）
```

---

## 5. 挂上需求

功能需求这边，预留、投件、取件、清退、查附近，分别是 `reserve`、`drop_off`、`pick_up`、`reclaim_expired`、`find_nearby_stations`，都落到函数上了。

非功能需求，这一版明显重了，逐条对账。

**并发一致性，预留绝不超发。** 靠 `reserve` 里对 `try_reserve_compartment` 的调用，那条 `WHERE status='free'` 的条件更新保证同一个格口只可能被一个人抢到，其余人影响 0 行、自动换下一个。这是全篇最关键的一条，正是第 06 篇里被我轻描淡写带过、这一篇原地放大的那道缝。

**及时清退，格口不被占死。** 靠 `reclaim_expired`，由定时任务周期性调用，超时预留放回空闲、超时包裹标记待清退。清退和取件的竞态，靠 step 2 的条件更新兜住：谁先改成功以谁为准，不会把已取走的包裹又标回去。

**通知可靠，投取都通知到人。** 靠 `drop_off` 的 step 6，通知走消息队列异步发，失败能重试，不会因为一条短信没发出去就阻塞或丢失投件。

**读性能，查附近站点要快。** 这是这一版的热点，快递员和收件人都在查。靠 `find_nearby_stations` 读缓存里的站点空闲数，而不是每次实时数据库聚合。写侧不是瓶颈，几百站点每天几万包裹，每秒写只有个位到几十。

---

## 6. 为每个需求选建筑块

**主存储：仍选关系数据库（PostgreSQL / RDS）。** 理由和第 06 篇一致，预留、投件、清退都要多行原子更新和条件更新，事务是刚需。为什么不换成 NoSQL：多站点没有把数据量顶到关系库扛不住的地步，几百站点的格口总量还很小，没必要为了水平扩展牺牲事务。

**容量缓存：选内存缓存（Redis / ElastiCache）。** 为什么选它：查附近站点空闲数是高频读，每次实时聚合数据库太贵，把每站点每尺寸的空闲计数放缓存，读一次就好。为什么不直接查库不加缓存：读量大时聚合查询会拖垮主库。为什么不用本地进程内缓存：服务多实例部署时各实例缓存不一致，某台减了计数另一台不知道。这里要点破一个取舍：缓存的数字可能和数据库短暂偏差，但**正确性由数据库那条条件更新保证，缓存只负责让"找哪个站点"变快，不承担不超发**，各司其职。

**通知：选托管消息队列（SQS）。** 为什么选它：通知不能丢、又要异步，队列天生管"投进去、慢慢消费、失败重试"。为什么不同步调短信 API（第 06 篇的做法）：单站点量小时同步够用，几百站点几万包裹时，同步会让投件被短信拖慢、被短信故障连累。为什么不用 Kafka：这里只是简单的任务分发，不需要 Kafka 的高吞吐日志和重放能力，SQS 更省心。

**定时清退：选托管的定时调度（如 EventBridge 定时触发）加一个后台任务。** 为什么选它：清退是典型的周期性批处理，跟主流程解耦。为什么不在每次请求里顺带扫一遍过期：会把用户请求拖慢，而且没请求时就没人清。为什么不用一个自己写的常驻轮询进程：托管调度更省运维、不怕进程挂了没人拉起。

---

## 7. 画出架构，标出深挖点

```mermaid
flowchart LR
    Courier[快递员 App] --> Svc[自提柜服务]
    Recip[收件人/柜机] --> Svc
    Svc --> DB[(关系库<br/>站点/格口/预留/包裹)]
    Svc --> Cache[(容量缓存<br/>每站点每尺寸空闲数)]
    Svc -.投递通知.-> MQ[消息队列 SQS]
    MQ --> Notify[通知服务]
    Sched[定时调度] --> Reclaim[清退任务]
    Reclaim --> DB
```

比起第 06 篇，这张图多了三块：容量缓存、消息队列、定时清退，各自对应一条被放大的需求。**自提柜服务**仍是唯一业务入口，`reserve`、`drop_off`、`pick_up` 都跑在这里；它对**关系库**做所有强一致的写，同时把空闲计数的读挪到**容量缓存**上，写库时顺手更新缓存。**消息队列**接住所有通知，让投件写完库就返回。**清退任务**独立在主流程之外，由**定时调度**周期性唤起，只和数据库打交道。

一次预留的数据流：快递员在 App 选定站点和尺寸，服务调 `reserve`，先从库里找出该站点的候选空格口，再逐个用条件更新去抢，抢到就建预留、把缓存计数减一，返回预留号；快递员到站后用预留号调 `drop_off`，在一个事务里建包裹、占格口、把预留标已用，生成码落库，通知投进队列。整条路径里，只有"抢格口"这一步涉及并发，而它被那条条件更新彻底管住了。

**深挖点**（这一篇先标出，具体展开留到后续补充）：一，预留并发一致性，条件更新加候选重试，抢不到时的退避策略；二，清退任务与取件的竞态，靠条件更新以先改者为准；三，容量缓存与数据库的一致性边界，谁保正确、谁保速度；四，预留锁具体格口带来的利用率损失，高峰期可能有零散空位却预留不到合适的。第四点连同真正的地理检索，是下一篇的事。

---

## 8. 小结

同一道自提柜题，范围从一个站点放大到一座城市，难度就从"纯建模"跳到了"建模加并发加异步"。但你注意到没有，**我们没推翻第 06 篇的任何东西**：底层函数照用，只在模型上加了 Station 和 Reservation，在业务层加了预留、清退、通知，多挂了缓存、队列、定时三块建筑块。框架还是那七步。

这一篇最该带走的一件事，是那把钥匙：**抢共享资源时别"先查再改"，要"带条件地改，用返回行数判断成没成"**。预留格口用它，清退防竞态也用它。

下一篇，我们把最后一层边界也拿掉：不再是一家公司的柜网，而是一个**开放平台**，聚合全城多家快递公司的柜子；下单时就要智能推荐最近又有空位的站点；柜机会断网，断网也得能开门。难度到那一篇会真正上到高级。
