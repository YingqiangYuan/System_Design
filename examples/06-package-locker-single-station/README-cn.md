# 实战一, 包裹自提柜: 先把一个站点做透

> 这是「学系统设计」实战段的第一篇, 难度是最轻的一档. 从这一篇起, 我们不再单讲理论, 而是还原一场模拟面试: 面试官提问, 我们作为候选人 (对话里标作 "学生") 应答, 中间穿插旁白讲解, 把第 05 篇的七步框架真正用到一道题上, 而且每一步都落到能执行的产出上, 不停在嘴上. 题目是 "设计一个快递包裹自提柜", 就是你在公寓楼下, 超市门口见过的那种 Amazon Locker. 这一版先做最简单的形态: 只有一个站点. 第 07, 08 篇会用同一道题, 一路加码到城市级平台.

---

## 1. 澄清与定界

题目只有一句话, "设计一个快递包裹自提柜". 老手的第一反应不是画架构, 而是先把这句模糊的话问清楚, 把范围划死. 下面就走这第一步, 由面试官抛题和约束, 学生来澄清.

面试官:

> 题目就一句话, "设计一个快递包裹自提柜". 别急着画架构, 先走澄清这一步. 你来问, 我来定.

学生:

> 这个系统要管几种角色? 我想到快递员和收件人.

面试官:

> 就这两种. 快递员投件, 收件人凭码取件, 管理员先不考虑.

学生:

> 做几个站点? 一个小区一组柜子, 还是一整座城市的柜网?

面试官:

> 这个问题直接决定难度. 这一版只做一个站点, 一组柜子, 几十个格口. 多站点和跨城调度是后面的事.

学生:

> 要不要管支付? 有的柜子超时要收费.

面试官:

> 不做支付, 也不做超时收费. 这一版就聚焦最核心的一件事: 把包裹安全地存进去, 再让对的人取出来.

学生:

> 那范围我钉一下: 一个站点, 若干格口, 快递员投件, 收件人凭码取件, 不做支付, 不做多站点.

范围收敛得干净. 但还有一个决定数据模型的细节没被问到, 面试官主动抛出来.

面试官:

> 还有一个关键细节你没问: 格口有大小吗?

学生:

> 应该有, 信封和大箱子不能放进一样大的格口.

面试官:

> 对. 格口分大中小三种, 包裹也有大小, 投件时要放进装得下的最小空格口. 这条约束记下来, 它是这道简单题里唯一有点技术含量的地方.

这一步的产出, 是一份钉死的范围加一条关键约束: 单站点, 三种尺寸的格口, 投取两个动作, 尺寸匹配且不超订. 范围显式收敛 (明说只做单站点, 不做支付), 是为了避免面试里最常见的分歧来源, 也就是双方对 "做到哪" 的默认理解不一致.

---

## 2. 建数据模型

范围钉死后, 第二步是从题面里捞实体, 定属性, 连关系, 先不碰任何架构. 这是 "数据模型先行" 的落地.

学生:

> 我按第 02 篇的习惯先找实体, 不碰架构. 名词有格口, 包裹, 取件码.

面试官:

> 从名词出发, 很好. 给每个定几个属性, 关系怎么连?

学生:

> 一个包裹放进一个格口, 占用期间一对一; 一个包裹对一个取件码, 也是一对一. 取件码我犹豫要不要单独立实体.

面试官:

> 你倾向哪种, 理由是什么?

学生:

> 我倾向单独立出来. 因为码有自己的生命周期, 会过期, 会被用掉, 有独立状态的东西值得当实体.

学生的判断踩在第 02 篇那条准则上: 有独立状态和生命周期的东西就值得当实体. 取件码正是这样, 于是三个实体定型, 关系画成一张 ER 图.

```mermaid
erDiagram
COMPARTMENT ||--o| PACKAGE : "当前存放"
PACKAGE ||--|| PICKUPCODE : "凭以取件"
```

三个实体的字段, 每个都给一句话说明:

**Compartment (格口)**

| 字段 | 类型 | 含义 |
|------|------|------|
| id | int | 格口唯一编号 |
| size | Size | 格口尺寸, small / medium / large |
| status | str | 当前状态, free 空闲或 occupied 占用 |
| current_package_id | int \| None | 当前存放的包裹编号, 空闲时为 None |

**Package (包裹)**

| 字段 | 类型 | 含义 |
|------|------|------|
| id | int | 包裹唯一编号 |
| size | Size | 包裹尺寸, 决定能放进哪种格口 |
| recipient_phone | str | 收件人手机号, 用于发取件通知 |
| status | str | 包裹状态, stored 在柜里或 picked_up 已取走 |
| compartment_id | int \| None | 所在格口编号, 取走后为 None |

**PickupCode (取件码)**

| 字段 | 类型 | 含义 |
|------|------|------|
| code | str | 随机生成的取件码, 收件人凭它开门 |
| package_id | int | 这个码对应哪个包裹 |
| expires_at | datetime | 过期时间, 过期后作废 |
| used | bool | 是否已被用过, 取件后置为 True |

这里有个关系上的细节值得点破: Package 和 Compartment 的一对一是 "占用期间" 的一对一. 包裹取走后格口空出来, 还能装下一个, 所以这层关系靠 Compartment 的 status 和 current_package_id 动态表达, 不是永久绑定.

---

## 3. 从模型长出 API (底层原子操作)

模型立好, 第三步是从模型上长出接口. 先写底层函数, 也就是对模型的简单操作封装: 每个只做一件原子的事, 输入输出都用 pydantic 定义, 函数体只写注释步骤, 不写实现. 共享的数据结构在这一节开头统一定下来, 后面复用.

```python
from datetime import datetime
from enum import Enum
from pydantic import BaseModel

class Size(str, Enum):
small = "small"
medium = "medium"
large = "large"

class Compartment(BaseModel):
id: int
size: Size
status: str                      # "free" | "occupied"
current_package_id: int | None = None

class Package(BaseModel):
id: int
size: Size
recipient_phone: str
status: str                      # "stored" | "picked_up"
compartment_id: int | None = None

class PickupCode(BaseModel):
code: str
package_id: int
expires_at: datetime
used: bool = False
```

然后是几个底层原子函数.

```python
class FindFreeCompartmentRequest(BaseModel):
package_size: Size

class FindFreeCompartmentResult(BaseModel):
compartment: Compartment | None  # 找不到合适的返回 None

def find_free_compartment(req: FindFreeCompartmentRequest) -> FindFreeCompartmentResult:
# step 1: 从 status == free 的格口里, 筛出尺寸装得下 package_size 的
# step 2: 在候选里挑 "装得下的最小尺寸", 避免大格口被小包裹占用
# step 3: 同尺寸有多个时任取一个; 一个都没有则 compartment = None
...
```

```python
class OccupyCompartmentRequest(BaseModel):
compartment_id: int
package_id: int

def occupy_compartment(req: OccupyCompartmentRequest) -> Compartment:
# step 1: 把该格口 status 从 free 改成 occupied
# step 2: current_package_id 指向 package_id
# step 3: 返回更新后的格口
...

def release_compartment(compartment_id: int) -> Compartment:
# step 1: status 改回 free
# step 2: current_package_id 清成 None
# step 3: 返回更新后的格口
...
```

```python
class CreatePackageRequest(BaseModel):
size: Size
recipient_phone: str
compartment_id: int

def create_package(req: CreatePackageRequest) -> Package:
# step 1: 新建一条 Package, status = "stored"
# step 2: compartment_id 指向所在格口
# step 3: 返回新包裹
...

def generate_pickup_code(package_id: int) -> PickupCode:
# step 1: 生成一串足够长的随机码, 不可自增, 不可预测
# step 2: 设过期时间, 例如 3 天后
# step 3: used = False, 保存并返回
...
```

```python
class ValidatePickupCodeResult(BaseModel):
package_id: int | None           # 无效时为 None
reason: str | None = None        # 无效原因

def validate_pickup_code(code: str) -> ValidatePickupCodeResult:
# step 1: 按 code 查 PickupCode, 查不到则无效
# step 2: used 已为 True 则无效 (已经取过)
# step 3: expires_at 已过则无效 (已过期)
# step 4: 都通过则返回对应 package_id
...
```

```python
def mark_package_picked(package_id: int) -> Package:
# step 1: 包裹 status 改成 picked_up, compartment_id 清空
# step 2: 对应 PickupCode.used 置 True
# step 3: 返回更新后的包裹
...
```

这些函数各自都很笨, 就是几行改动. 它们是积木, 本身不懂 "投件""取件" 这种业务. 业务在下一节把它们拼起来.

---

## 4. 串起核心流程 (业务级动作)

第四步把底层积木按业务顺序拼起来, 写业务函数, 也就是用户真正发起的动作. 形式和上一节一样 (pydantic 输入输出加注释步骤), 本质区别在于: 业务函数体是对底层函数的排列组合, 注释里要点明每一步调用哪个底层函数, 哪几步必须在同一个事务里. 先看投件.

```python
class DropOffRequest(BaseModel):
package_size: Size
recipient_phone: str

class DropOffResult(BaseModel):
success: bool
compartment_id: int | None = None
pickup_code: str | None = None
message: str | None = None       # 失败原因, 如 "站点已满"

def drop_off(req: DropOffRequest) -> DropOffResult:
# step 1: find_free_compartment 找一个装得下的最小空格口
# step 2: 找不到 -> 返回 success=False, message="没有合适的空格口"
# step 3: create_package 建包裹 (status=stored), 落到该格口
# step 4: occupy_compartment 把格口标占用, 指向该包裹
#         step 3 和 4 放在同一个数据库事务里,
#         保证不会出现 "占了格口却没建包裹" 或反过来的半截状态
# step 5: generate_pickup_code 生成取件码
# step 6: 异步发通知 (把手机号和码交给通知服务, 不阻塞返回)
# step 7: 返回 success=True, 格口号, 取件码
...
```

```python
class PickUpRequest(BaseModel):
code: str

class PickUpResult(BaseModel):
success: bool
compartment_id: int | None = None
message: str | None = None

def pick_up(req: PickUpRequest) -> PickUpResult:
# step 1: validate_pickup_code 校验码 (存在, 未用, 未过期)
# step 2: 无效 -> 返回 success=False, message= 无效原因
# step 3: 查出包裹所在格口, 返回 compartment_id 给柜机开锁
# step 4: mark_package_picked 标记已取走, 码作废
# step 5: release_compartment 释放格口
#         step 4 和 5 放在同一个事务里
# step 6: 返回 success=True, 格口号
...
```

```python
class FreeCountBySize(BaseModel):
small: int
medium: int
large: int

def list_free_compartments() -> FreeCountBySize:
# step 1: 按 size 分组, 统计 status == free 的格口数
# step 2: 返回每种尺寸的空闲数量
...
```

学生:

> 我看懂这层分工了. `drop_off` 自己不碰数据库, 它只是按顺序调 `find_free_compartment`, `create_package`, `occupy_compartment`, `generate_pickup_code`, 把业务串起来.

面试官:

> 那你说说, 这样分两层, 到底买来了什么?

学生:

> 底层管 "怎么改一条数据", 业务管 "一件事分几步, 按什么顺序, 哪几步要在一个事务里". 改动一个原子操作不会牵动业务顺序, 读业务函数也能一眼看清事务边界.

正是这个两层分工, 让 "改数据" 和 "编排业务" 各自独立. 把投件这条流程画成时序图, 两层的调用关系就一目了然:

```mermaid
sequenceDiagram
participant 快递员
participant 业务层 as drop_off
participant 底层 as 原子操作
快递员->> 业务层: drop_off(尺寸, 手机号)
业务层->> 底层: find_free_compartment
业务层->> 底层: create_package + occupy_compartment (同一事务)
业务层->> 底层: generate_pickup_code
业务层-->> 快递员: 返回格口号与取件码
业务层-) 通知服务: 异步发短信
```

---

## 5. 挂上需求

前四步搭出了模型和两层函数, 第五步要把需求逐条挂回去, 证明设计真的接得住. 这一节不写代码, 靠对话把功能与非功能需求过一遍, 每一条都对账到上一节某个函数的某一步.

面试官:

> 先说功能需求. 这个系统对外一共要提供哪几件事, 各自落在哪个函数上?

学生:

> 核心就三件: 投件, 取件, 查空位, 分别是 `drop_off`, `pick_up`, `list_free_compartments`, 已经全部落到函数上了. 尺寸匹配这条规则藏在 `find_free_compartment` 的 step 1 和 step 2 里, "装得下的最小格口" 就是在那里挑的.

功能需求一一对上号, 没有悬空的需求. 接下来是非功能需求. 这题规模极小, 面试官要逼学生分清 "哪些真在意, 哪些可以坦然不做".

面试官:

> 这个系统你最在意哪几个非功能需求? 别面面俱到, 挑真正重要的.

学生:

> 真正在意的只有两条. 一是正确性, 绝不超订; 二是取件码安全.

面试官:

> 先说正确性. 同一个格口不能同时装两个包裹, 你靠什么保证?

学生:

> 靠 `drop_off` 的 step 4: `create_package` 和 `occupy_compartment` 在同一个事务里, 要么都成, 要么都不成, 不会出现 "占了格口却没建包裹". 取件侧同理, `pick_up` 的 step 5 把 "标记已取" 和 "释放格口" 放在一个事务, 避免格口被提前放出去. 单站点几乎不并发, 一个数据库事务就足够, 不需要更重的手段.

面试官:

> 再说取件码安全, 具体怕两件事: 被猜到, 被重复用. 分别怎么挡?

学生:

> 生成侧靠 `generate_pickup_code` 的 step 1 和 step 2, 随机, 够长, 有时效, 让码猜不到; 校验侧靠 `validate_pickup_code` 的 step 2 和 step 3, 用过的, 过期的一律挡掉, 防重复使用.

两条真正在意的需求都对账到了具体函数的具体步骤. 剩下的非功能维度, 面试官要确认学生敢不敢明说 "不做".

面试官:

> 那性能, 可扩展性, 可用性呢?

学生:

> 这一版都不敏感. 一个站点几十个格口, 一天投取各几百次, 摊到每秒 QPS 远小于 1.

认清这一点很重要: 正因为规模这么小, 我们才有底气不加缓存, 不分库, 不上队列, 把复杂度省下来. 这里也要守一条纪律, 就是不把没解决的问题说成已解决. 格口分配的并发缝隙这一版只是 "几乎不并发所以先不堵", 它留到了第 7 节的深挖点, 所以这里不能声称已经兜住, 两处口径必须一致.

---

## 6. 为每个需求选建筑块

需求清楚了, 第六步给每个需求挑组件. 规矩是每样都要说清三件事: 选什么, 为什么选它, 为什么不选常见的同类替代品. 面试官逐个追问, 讲解落在旁白里.

面试官:

> 主存储你选什么, 为什么不用别的?

学生:

> 选关系数据库, PostgreSQL, 托管用 RDS. 因为 `drop_off` 和 `pick_up` 都要对多条记录做原子更新 (建包裹加占格口), 关系库的事务天生管这个, 一行 `BEGIN...COMMIT` 就锁住了正确性.

面试官:

> 为什么不用键值或文档库, 比如 DynamoDB, MongoDB?

学生:

> 它们跨多条记录的事务要么不支持, 要么很受限, 格口占用这种多行一致性用它们得自己造轮子. 而这题又没有海量数据或水平扩展的压力, NoSQL 的长处一个都用不上.

面试官:

> 那干脆拿 Redis 当主存, 全放内存, 不是更快?

学生:

> 不行. 格口和包裹状态必须持久, 断电绝不能丢, 纯内存做主存扛不住这条.

主存储的三件事都说全了: 选关系库, 因为多行事务, 不选 NoSQL 和纯内存各有硬理由. 接着是通知.

面试官:

> 通知怎么发? 为什么不在 `drop_off` 里同步把短信发了?

学生:

> 选托管的推送 / 短信服务, 异步发, 比如 SNS. 投件写完库就该立刻返回, 短信慢, 还可能失败, 得从主流程里踢出去异步做. 要是在 `drop_off` 里同步调短信 API, 就把投件拖到和短信一样慢, 短信服务一抖动, 投件跟着失败.

面试官:

> 通知这块要不要上 Kafka 这种消息队列?

学生:

> 不用. 这题通知量极小, Kafka 的分区, 消费组, 集群运维全是杀鸡用牛刀, 一个托管的 SNS 一步到位.

选型到这里, 还剩最能体现判断力的一步: 敢于说 "这里不需要什么".

面试官:

> 缓存, 微服务, 定时任务, 这些要加吗?

学生:

> 一律不加. 不引入缓存, 因为读量小, 直接查库毫无压力; 不拆微服务, 一个服务就够; 不上定时任务, 因为这一版不做超时清退.

明确说出 "不需要什么", 和说出 "需要什么" 一样重要, 它证明你是按需求选型, 不是按流行度堆组件. 小问题就该配小架构.

---

## 7. 画出架构, 标出深挖点

前六步把模型, 函数, 需求, 选型都想清楚了, 第七步把它们拼成一张架构图. 到这一步架构几乎是自己浮现的.

学生:

> 前六步想清楚了, 架构几乎是自己浮现的, 就这三个角色, 三块组件.

```mermaid
flowchart LR
Courier[快递员 App] --> Svc[自提柜服务]
Locker[柜机] --> Svc
Recipient[收件人] --> Svc
Svc --> DB[(关系库<br/>Compartment / Package / PickupCode)]
Svc -. 异步.-> Notify[通知服务 SNS]
Notify --> SMS[收件人短信]
```

面试官:

> 把这张图讲开: 每块组件各管什么, 为什么这么摆?

学生:

> 自提柜服务是唯一的业务入口, 第 4 节那几个业务函数就跑在它上面. 快递员 App 调 `drop_off`, 柜机在收件人输码时调 `pick_up`, 两条路径都汇到这一个服务. 关系库是唯一的事实来源, 三个实体的所有状态都在这里, 投件取件的事务也在这里保证. 通知服务挂在主流程旁边, 投件成功后服务把 "给谁发什么码" 丢给它就不管了, 短信在后台发, 发慢发失败都不影响投件本身已经成功的事实.

面试官:

> 那走一遍一次投件的数据流, 再走一遍取件, 让我看清请求怎么在组件间流动.

学生:

> 一次投件: 快递员 App 发来尺寸和手机号, 服务调 `drop_off`, 在库里一个事务内挑格口, 建包裹, 占格口, 生成码落库, 然后把通知丢给 SNS, 最后把格口号和码返回给 App, 柜机开对应的门让快递员放包裹. 取件反过来: 收件人在柜机输码, 服务调 `pick_up`, 校验通过后返回格口号让柜机开门, 再在一个事务里把包裹标已取, 格口放回空闲.

这张图只有三个角色和三块组件, 但每一块的职责和每一次请求的走向都说得清楚: 一个业务服务收口所有入口, 一个关系库兜正确性, 一个旁挂的通知服务异步发短信. 到这里主体架构完整了, 最后一步是主动标出深挖点, 作为 "我知道这里水有多深" 的信号.

面试官:

> 画完主动标深挖点, 这是体现深度的地方. 这一版你挑几个?

学生:

> 三个. 一是格口分配的并发安全: 单站点几乎不并发, 但如果两个快递员几乎同时投件抢同一个空格口, `find_free_compartment` 和 `occupy_compartment` 之间有个缝, 需要事务或加锁兜住. 二是取件码的生成与校验细节: 多长算够长, 过期设多久, 要不要限制错误尝试次数. 三是分配策略的取舍: 小格口用完时, 小包裹要不要降级去占大格口, 占了会不会让大包裹无处可放.

面试官:

> 挑得准. 记住第一个, 因为它在下一篇会原地放大. 单站点你可以说 "几乎不并发所以不用操心", 可一旦有几百个站点, 快递员出发前就要抢先预留格口, "两个包裹抢一个格口" 会从一个边角问题变成每天真实发生的故障, 你现在轻描淡写带过的那道缝, 下一篇要专门堵.

面试官的这句提醒, 正是递进系列的伏笔: 同一道题, 同一套模型, 边界一松, 某个今天可以轻描淡写的缝, 明天就会被放大成必须正面解决的核心问题.

---

## 8. 小结

这一版我们把一道自提柜题做到了最干净的形态: 三个实体, 两层函数, 两条业务流程, 一个关系库加一点异步通知. 它简单, 但七步一步没少, 而且每一步都落到了实处, 模型有字段说明, 接口有函数签名, 需求对得上实现, 选型说得出为什么.

它之所以简单, 只因为范围被死死摁在了单站点. 正是这个假设让并发, 调度, 规模全部消失, 只剩最纯的数据建模和分配逻辑. 下一篇, 我们把这个假设拿掉: 一座城市几百个站点, 快递员出发前要预留格口, 包裹超时要清退, 投取都要通知. 你会看到同一道题, 同一套模型, 边界一松, 难度立刻上一个台阶.
