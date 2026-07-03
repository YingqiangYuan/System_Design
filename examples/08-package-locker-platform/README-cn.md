# 实战三，包裹自提柜：做成一座城市的开放平台

> 这是实战段第三篇，难度高级，也是自提柜这条主线的收官。**题目仍是那道自提柜，use case 还是存包裹、取包裹**。这一次松开最后一层边界：不再是一家快递公司的柜网，而是一个**开放平台**，聚合全城多家快递公司共用同一批柜子；用户下单那一刻就要被推荐一个又近又有空位的站点；柜机会断网，断网时也得能开门取件。前两篇攒下的模型、函数、深挖点，这一篇继续往上加，不推翻。

---

## 1. 澄清与定界：最后一层边界

**讲师：** 前两篇从单站点走到了城市柜网。这一篇变成开放平台。"开放"两个字会带来什么根本变化？

**学生：** 柜子不再只服务一家快递公司。多家都往同一批柜子投件，得分清哪个包裹是哪家的，还要跟各家对账。

**讲师：** 这是第一个新维度，多承运商聚合。第二个，规模：全城几千个站点、每天上百万个包裹，你上一篇"按城区查附近站点"还够用吗？

**学生：** 不够了，得有真正的地理检索，不能按城区粗筛。

**讲师：** 第三个最有意思。柜机装在小区、地铁口，网络不稳，随时断网几分钟。断网时收件人站在柜子前，能不能开门？

**学生：** 如果开门要连后端验码，断网就取不了，体验很差；可不连后端，怎么保证码是真的？

**讲师：** 这就是这一篇的技术核心。把新边界钉清楚：一，多承运商聚合与对账；二，下单时动态推荐并预留最优站点，需要地理检索加容量择优；三，柜机离线也能验码开门，靠最终一致收敛；四，全城尺度的格口均衡与削峰。

---

## 2. 建数据模型：加承运商，加地理，加操作日志

**讲师：** 前两篇的实体全保留。新增三样：承运商、柜机操作日志，外加给站点补上真正的地理坐标。

```mermaid
erDiagram
    CARRIER ||--o{ PACKAGE : "投递"
    STATION ||--o{ COMPARTMENT : "拥有"
    STATION ||--o{ LOCKER_LOG : "产生"
    COMPARTMENT ||--o| PACKAGE : "当前存放"
```

**Carrier（承运商）**

| 字段 | 类型 | 含义 |
|------|------|------|
| id | int | 承运商唯一编号 |
| name | str | 快递公司名称 |
| api_key_ref | str | 该承运商对接凭证的引用，指向密钥管理，不明文存 |

**LockerLog（柜机操作日志）**

| 字段 | 类型 | 含义 |
|------|------|------|
| id | int | 日志唯一编号 |
| station_id | int | 产生这条日志的站点（本篇一站一台柜机，直接用 station_id 标识柜机） |
| package_id | int | 涉及的包裹 |
| action | str | 操作类型，opened 开门、picked_up 已取走 |
| occurred_at | datetime | 操作在柜机上真实发生的时间 |
| synced | bool | 是否已回传平台，断网期间为 False |

Station 补两个字段，Package 补一个：

| 实体新增字段 | 类型 | 含义 |
|------|------|------|
| Station.latitude | float | 站点纬度，用于地理检索 |
| Station.longitude | float | 站点经度，用于地理检索 |
| Package.carrier_id | int | 这个包裹属于哪家承运商 |

**讲师：** 经纬度只存下来还不够。要能"查我附近三公里、还有空大格口的站点"，普通的经纬度范围条件在几千站点上会慢。所以位置不是一个普通字段，它需要一种**能按邻近度检索的索引**，下一节的地理检索函数就建在它上面。

还要先说清一件事，免得后面概念含糊：这一版**一个站点就是一台柜机控制器**，我们直接用 station_id 标识它，不单独建 Locker 实体，所以 LockerLog、离线开门里认的都是 station_id。将来若一个站点要装多台独立柜机，再把 Locker 拆成实体、让日志挂到 Locker 下也不迟。

---

## 3. 从模型长出 API（底层原子操作）

**讲师：** 这一版有两个全新的底层能力，是前两篇没有的：签名取件码，和地理检索。先看签名码，它是"离线也能开门"的钥匙。

```python
class SignedCode(BaseModel):
    payload: str                     # 编码了 package_id、compartment_id、expires_at
    signature: str                   # 平台用私钥对 payload 的签名

def generate_signed_pickup_code(package_id: int, compartment_id: int,
                                expires_at: datetime) -> SignedCode:
    # step 1: 把 package_id、compartment_id、expires_at 打包成 payload
    # step 2: 用平台私钥对 payload 签名
    # step 3: 返回 payload + signature，两者一起就是给收件人的取件码
    ...

class LocalVerifyResult(BaseModel):
    valid: bool
    compartment_id: int | None = None
    reason: str | None = None

def verify_signed_code_locally(code: SignedCode, now: datetime) -> LocalVerifyResult:
    # 这个函数跑在柜机本地，不连后端
    # step 1: 用柜机预置的平台公钥验 signature，验不过说明是伪造码
    # step 2: 解出 payload 里的 expires_at，若已过 now 则无效
    # step 3: 通过则返回 payload 里的 compartment_id，柜机据此开门
    ...
```

```python
class GeoQuery(BaseModel):
    latitude: float
    longitude: float
    radius_km: float
    package_size: Size

def find_stations_by_geo(q: GeoQuery) -> list[Station]:
    # step 1: 用地理索引，圈出 (lat, lng) 半径 radius_km 内的站点
    # step 2: 过滤出还有装得下 package_size 的空格口的站点
    # step 3: 按距离从近到远排序返回
    ...

def append_locker_log(station_id: int, package_id: int, action: str,
                      occurred_at: datetime) -> None:
    # step 1: 在柜机本地追加一条 LockerLog，synced = False
    # step 2: 联网时由同步任务批量回传
    ...
```

预留那把钥匙 `try_reserve_compartment`、以及建包裹、占格口等，全部沿用第 06、07 篇。

---

## 4. 串起核心流程（业务级动作）

**讲师：** 业务层新增三个动作：下单时的地理推荐加预留、柜机侧的离线取件、日志回传对账。先看推荐加预留，它把上一篇的"预留"和这一篇的"地理检索"组合起来。

```python
class RecommendReserveRequest(BaseModel):
    recipient_lat: float
    recipient_lng: float
    package_size: Size
    courier_id: int

def recommend_and_reserve(req: RecommendReserveRequest) -> ReserveResult:
    # step 1: find_stations_by_geo 圈出收件人附近、有合适空格口的站点，按距离排序
    # step 2: 从最近的站点开始，先用 find_free_compartment(station_id, package_size)
    #         找该站点的候选空格口，再逐个 try_reserve_compartment 去抢
    # step 3: 抢到就由业务层建预留、把缓存计数减 1，返回；最近的满了就退到次近的
    # step 4: 附近一圈都满 -> 返回 success=False, message="附近暂无可用格口"
    ...
```

**讲师：** 还有一处必须改：从这一篇起，投件发的是**签名码**，不再是第 07 篇那个要回数据库查的随机码，否则柜机断网时没法本地验真。`drop_off` 其余沿用第 07 篇，只换发码这一步。

```python
def drop_off(req: DropOffRequest) -> DropOffResult:
    # step 1-4: 同第 07 篇，凭预留建包裹、占格口、预留标已用，同一个事务
    # step 5: 改调 generate_signed_pickup_code(package_id, compartment_id, expires_at)
    #         expires_at 取投件时刻起的保管期，例如 3 天后；
    #         签成的自包含码发给收件人，它能被柜机离线验真，正是 offline_pickup 的前提
    # step 6-7: 同第 07 篇，通知入队、返回格口号和签名码
    ...
```

```python
class OfflinePickupRequest(BaseModel):
    code: SignedCode
    station_id: int

def offline_pickup(req: OfflinePickupRequest) -> PickUpResult:
    # 这个动作跑在柜机边缘，断网也能完成
    # step 1: verify_signed_code_locally 本地验签、验过期，不连后端
    # step 2: 无效 -> 返回失败
    # step 3: 查本地日志，若这个 code 已在本站开过门，拒绝重复开
    #         （签名码本身不带"已用"状态，断网期内靠本地日志去重）
    # step 4: 打开 payload 里 compartment_id 对应的柜门
    # step 5: append_locker_log 在本地记一条 picked_up 日志（synced=False）
    # step 6: 返回成功；平台此刻还不知道，等联网回传
    ...
```

```python
def sync_and_reconcile(station_id: int) -> None:
    # 柜机联网后调用
    # step 1: 取出本地所有 synced=False 的日志，批量回传平台
    # step 2: 平台按日志把包裹状态收敛：
    #         对 picked_up 日志，用条件更新把包裹标 picked_up、释放格口，
    #         且以日志为准，即使平台之前误判它还在柜里也要修正过来
    # step 3: 回传成功的日志标 synced=True
    # step 4: 对账：把日志和各承运商声称的投递/取件做批量核对，对不上的挑出来
    ...
```

离线取件加事后回传的时序，是这一篇的心脏：

```mermaid
sequenceDiagram
    participant 收件人
    participant 柜机
    participant 平台
    Note over 柜机,平台: 断网窗口
    收件人->>柜机: 输入签名取件码
    柜机->>柜机: 本地验签、验过期、开门
    柜机->>柜机: append_locker_log(picked_up, synced=False)
    Note over 柜机,平台: 恢复联网
    柜机->>平台: sync_and_reconcile 回传日志
    平台->>平台: 以日志为准，包裹置 picked_up、释放格口
```

---

## 5. 挂上需求

功能需求，多承运商投递、地理推荐预留、离线取件、回传对账，分别落在 Package.carrier_id、`recommend_and_reserve`、`offline_pickup`、`sync_and_reconcile` 上。

非功能需求逐条对账。

**可用性，取件不能停。** 靠 `offline_pickup`：柜机用本地验签开门，断网、甚至平台某个区域故障，取件都照常。这是这一版把可用性顶上去的关键动作。

**一致性，分两层看。** 平台内部的预留和格口占用仍是强一致，靠 `recommend_and_reserve` 里那条条件更新，和前两篇一样不超发。柜机和平台之间是**最终一致**：断网窗口里两边短暂不一致，靠 `sync_and_reconcile` 的 step 2 收敛，而且明确**以柜机日志为权威**，因为柜门的实际动作才是事实，平台状态只是它的副本。这是最终一致里最容易错的地方，谁是权威必须定死。

**性能，地理推荐要快。** 用户下单时等不了几秒，靠 `find_stations_by_geo` 的地理索引快速圈候选，而不是全表算距离。

**削峰，热门站点不爆满。** 靠 `recommend_and_reserve` 的 step 1 到 step 3 的择优：主动把包裹往稍远但空的站点引导，把负载在空间上摊开，而不是硬扛峰值。

---

## 6. 为每个需求选建筑块

**主存储：仍选关系数据库（PostgreSQL / RDS）**，管站点、格口、预留、包裹、承运商，保证预留强一致。理由同前两篇，不再展开。

**地理检索：选带地理索引的存储（PostGIS，或 Elasticsearch 的 geo 类型）。** 为什么选它：它对"附近半径内的点"有专门的空间索引，几千站点也能毫秒级圈出候选。为什么不用普通经纬度加范围条件直接查主库：那是全表算距离，站点一多就慢，还会拖累主库的事务负载。为什么不用 Redis 的 geo 命令：它能算附近点，但还要再回去关系库过滤"有没有空格口"，多一跳，用一个能同时带业务字段过滤的地理存储更顺。

**柜机日志：选消息流（Kafka）。** 为什么选它：几千个柜机不断回传操作日志，量大、要按柜机有序、还可能要重放做对账，这正是日志流擅长的。为什么不用上一篇的 SQS：SQS 适合简单任务分发，不保证分区内严格有序、也不便重放，扛不住这里的日志规模和对账重放需求。

**密钥与设备配置：选密钥管理加配置中心（KMS / Secrets Manager 加配置服务）。** 为什么是刚需：离线验签的整条信任链都挂在密钥上，柜机预置的公钥、平台的私钥、各承运商的对接凭证都要安全下发和轮换。为什么不把密钥写在代码或数据库明文里：一旦泄露，伪造取件码就能开所有柜门，这是这一版最致命的攻击面。

**对账：选离线批处理（定时任务加数据仓库）。** 为什么放离线：对账天然容忍延迟，逐日核对即可。为什么不塞进实时链路：会拖慢主流程，而且实时也没必要，钱和责任按天结清足够。

---

## 7. 画出架构，标出深挖点

```mermaid
flowchart TB
    User[用户/收件人] --> API[平台服务]
    Courier[各承运商快递员] --> API
    API --> DB[(关系库<br/>站点/格口/预留/包裹/承运商)]
    API --> Geo[(地理检索<br/>附近有空位的站点)]
    API --> Cache[(容量/热点缓存)]
    Locker[柜机边缘终端] -->|操作日志| Stream[消息流 Kafka]
    Stream --> Ingest[日志入库与状态收敛]
    Ingest --> DB
    Sched[定时清退/对账] --> DB
    KeyCfg[密钥管理与配置中心] --> Locker
    API -.通知.-> MQ[消息队列] --> Notify[通知服务]
```

比前两篇多出的每一块，都对应一条被顶起来的需求。**平台服务**仍是业务入口，`recommend_and_reserve` 在这里把地理检索和预留组合起来。**地理检索存储**专门回答"附近哪个站点有空位"，把这类查询从主库卸走。**柜机**是分布式边缘终端，它的 `offline_pickup` 不依赖平台就能开门，产生的日志走**消息流**回到平台，由**日志入库**环节按"以柜机为权威"的规则收敛状态。**密钥管理与配置中心**给柜机下发验签公钥和承运商凭证，是整条离线信任链的根。对账在**离线批处理**里逐日进行，不碰实时链路。

一次带离线的取件数据流：平台在投件时用私钥签出一个自包含的取件码发给收件人；收件人到柜机输码，柜机哪怕断着网，也能用预置公钥本地验签、验过期、开门，并在本地记一条日志；柜机一联网，日志经消息流回传，平台以这条日志为准把包裹标为已取、释放格口，即便它之前误以为包裹还在柜里，也照日志修正。整条链里，"可信"被放进了码本身，"事实"以柜机动作为准，这两点是离线一致的支点。

**深挖点**（这一篇先标出，具体展开留到后续补充）：一，离线开门的最终一致，签名码怎么设计、断网窗口里的不一致怎么收敛、以谁为权威；二，地理推荐加预留，地理索引怎么选、"近"和"有空位"怎么择优、预留失败怎么退；三，削峰，怎么把投件负载在空间和时间上摊开；四，多承运商对账，日志和各家声称对不上时怎么裁定。面试里你说一句"我觉得离线一致这块最有意思，可以先展开"，就把节奏握在了自己手里。

---

## 8. 小结：一道题的三级台阶

三篇走完，回头看这条路会很清楚。**同一道自提柜题，use case 从头到尾没变过**，我们只做了一件事：一层层把边界条件加回去。

- 06 把范围摁在单站点，于是它是一道纯数据建模题：三个实体、两层函数、一个关系库。
- 07 松开成城市柜网，冒出并发预留和异步清退，它变成一道并发加异步的题，加了缓存、队列、定时。
- 08 松开成开放平台，又叠上多方聚合、地理检索、离线最终一致、削峰对账，它成了一道完整的架构题。

而且每一级，我们都没有推翻上一级：模型在长、函数在加、建筑块在多，但底座一直是第 06 篇那三个实体和两层函数。这正是真实面试的样子，面试官很少换题，他会**盯着一道题不停追问、不停加码**，看你的设计能不能跟着长大。你现在应该体会到第 05 篇那句话的分量了，框架是脚手架不是流水线，同一副脚手架，撑得起单站点，也撑得起全城平台。

自提柜这条主线到此结束。下一篇我们换一道全新的题，一个朋友之间 AA 分账的系统，回到简单档，你会看到同一套框架、同样的两层函数写法，照样好用。
