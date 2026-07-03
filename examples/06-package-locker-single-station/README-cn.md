# 实战一，包裹自提柜：先把一个站点做透

> 这是「学系统设计」实战段的第一篇，难度是最轻的一档。从这一篇起，我们不再单讲理论，而是用一段「学生提问、讲师回答」的对话，把第 05 篇的七步框架真正用到一道题上，而且每一步都落到能执行的产出上，不停在嘴上。题目是"设计一个快递包裹自提柜"，就是你在公寓楼下、超市门口见过的那种 Amazon Locker。这一版先做最简单的形态：只有一个站点。第 07、08 篇会用同一道题，一路加码到城市级平台。

---

## 1. 澄清与定界

**讲师：** 题目就一句话，"设计一个快递包裹自提柜"。别急着画架构，先走第一步。你来问，我来答。

**学生：** 这个系统要管几种角色？我想到快递员和收件人。

**讲师：** 就这两种。快递员投件，收件人凭码取件，管理员先不考虑。

**学生：** 做几个站点？一个小区一组柜子，还是一整座城市的柜网？

**讲师：** 这个问题直接决定难度。这一版只做**一个站点**，一组柜子、几十个格口。多站点和跨城调度是后面的事。

**学生：** 要不要管支付？有的柜子超时要收费。

**讲师：** 不做支付，也不做超时收费。这一版就聚焦最核心的一件事：把包裹安全地存进去，再让对的人取出来。

**学生：** 那范围我钉一下：一个站点、若干格口、快递员投件、收件人凭码取件，不做支付、不做多站点。

**讲师：** 还有一个关键细节你没问：格口有大小吗？

**学生：** 应该有，信封和大箱子不能放进一样大的格口。

**讲师：** 对。格口分大中小三种，包裹也有大小，投件时要放进**装得下的最小空格口**。这条约束记下来，它是这道简单题里唯一有点技术含量的地方。

这一步的产出，是一份钉死的范围加一条关键约束：单站点、三种尺寸的格口、投取两个动作，尺寸匹配且不超订。

---

## 2. 建数据模型

**学生：** 我按第 02 篇的习惯先找实体，不碰架构。名词有格口、包裹、取件码。

**讲师：** 从名词出发，很好。给每个定几个属性，关系怎么连？

**学生：** 一个包裹放进一个格口，占用期间一对一；一个包裹对一个取件码，也是一对一。取件码我犹豫要不要单独立实体。

**讲师：** 单独立出来更清楚，因为码有自己的生命周期，会过期、会被用掉。第 02 篇说过，有独立状态和生命周期的东西就值得当实体。

```mermaid
erDiagram
    COMPARTMENT ||--o| PACKAGE : "当前存放"
    PACKAGE ||--|| PICKUPCODE : "凭以取件"
```

三个实体的字段，每个都给一句话说明：

**Compartment（格口）**

| 字段 | 类型 | 含义 |
|------|------|------|
| id | int | 格口唯一编号 |
| size | Size | 格口尺寸，small / medium / large |
| status | str | 当前状态，free 空闲或 occupied 占用 |
| current_package_id | int \| None | 当前存放的包裹编号，空闲时为 None |

**Package（包裹）**

| 字段 | 类型 | 含义 |
|------|------|------|
| id | int | 包裹唯一编号 |
| size | Size | 包裹尺寸，决定能放进哪种格口 |
| recipient_phone | str | 收件人手机号，用于发取件通知 |
| status | str | 包裹状态，stored 在柜里或 picked_up 已取走 |
| compartment_id | int \| None | 所在格口编号，取走后为 None |

**PickupCode（取件码）**

| 字段 | 类型 | 含义 |
|------|------|------|
| code | str | 随机生成的取件码，收件人凭它开门 |
| package_id | int | 这个码对应哪个包裹 |
| expires_at | datetime | 过期时间，过期后作废 |
| used | bool | 是否已被用过，取件后置为 True |

**讲师：** 注意 Package 和 Compartment 的一对一是"占用期间"的一对一。包裹取走后格口空出来，还能装下一个，所以这层关系靠 Compartment 的 status 和 current_package_id 动态表达，不是永久绑定。

---

## 3. 从模型长出 API（底层原子操作）

**讲师：** 模型立好，先写**底层函数**，也就是对模型的简单操作封装。每个只做一件原子的事，输入输出都用 pydantic 定义，函数体只写注释步骤，不写实现。先把共享的数据结构定下来。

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

然后是几个底层原子函数。

```python
class FindFreeCompartmentRequest(BaseModel):
    package_size: Size

class FindFreeCompartmentResult(BaseModel):
    compartment: Compartment | None  # 找不到合适的返回 None

def find_free_compartment(req: FindFreeCompartmentRequest) -> FindFreeCompartmentResult:
    # step 1: 从 status == free 的格口里，筛出尺寸装得下 package_size 的
    # step 2: 在候选里挑"装得下的最小尺寸"，避免大格口被小包裹占用
    # step 3: 同尺寸有多个时任取一个；一个都没有则 compartment = None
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
    # step 1: 新建一条 Package，status = "stored"
    # step 2: compartment_id 指向所在格口
    # step 3: 返回新包裹
    ...

def generate_pickup_code(package_id: int) -> PickupCode:
    # step 1: 生成一串足够长的随机码，不可自增、不可预测
    # step 2: 设过期时间，例如 3 天后
    # step 3: used = False，保存并返回
    ...
```

```python
class ValidatePickupCodeResult(BaseModel):
    package_id: int | None           # 无效时为 None
    reason: str | None = None        # 无效原因

def validate_pickup_code(code: str) -> ValidatePickupCodeResult:
    # step 1: 按 code 查 PickupCode，查不到则无效
    # step 2: used 已为 True 则无效（已经取过）
    # step 3: expires_at 已过则无效（已过期）
    # step 4: 都通过则返回对应 package_id
    ...
```

```python
def mark_package_picked(package_id: int) -> Package:
    # step 1: 包裹 status 改成 picked_up，compartment_id 清空
    # step 2: 对应 PickupCode.used 置 True
    # step 3: 返回更新后的包裹
    ...
```

**讲师：** 这些函数各自都很笨，就是几行改动。它们是积木，本身不懂"投件""取件"这种业务。业务在下一节把它们拼起来。

---

## 4. 串起核心流程（业务级动作）

**讲师：** 现在写**业务函数**，也就是用户真正发起的动作。形式一样，但函数体是上一节那些底层函数的排列组合。先看投件。

```python
class DropOffRequest(BaseModel):
    package_size: Size
    recipient_phone: str

class DropOffResult(BaseModel):
    success: bool
    compartment_id: int | None = None
    pickup_code: str | None = None
    message: str | None = None       # 失败原因，如"站点已满"

def drop_off(req: DropOffRequest) -> DropOffResult:
    # step 1: find_free_compartment 找一个装得下的最小空格口
    # step 2: 找不到 -> 返回 success=False, message="没有合适的空格口"
    # step 3: create_package 建包裹（status=stored），落到该格口
    # step 4: occupy_compartment 把格口标占用、指向该包裹
    #         step 3 和 4 放在同一个数据库事务里，
    #         保证不会出现"占了格口却没建包裹"或反过来的半截状态
    # step 5: generate_pickup_code 生成取件码
    # step 6: 异步发通知（把手机号和码交给通知服务，不阻塞返回）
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
    # step 1: validate_pickup_code 校验码（存在、未用、未过期）
    # step 2: 无效 -> 返回 success=False, message=无效原因
    # step 3: 查出包裹所在格口，返回 compartment_id 给柜机开锁
    # step 4: mark_package_picked 标记已取走、码作废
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
    # step 1: 按 size 分组，统计 status == free 的格口数
    # step 2: 返回每种尺寸的空闲数量
    ...
```

**学生：** 我看懂这层分工了。`drop_off` 自己不碰数据库，它只是按顺序调 `find_free_compartment`、`create_package`、`occupy_compartment`、`generate_pickup_code`，把业务串起来。

**讲师：** 对，这就是两层函数的意义：底层管"怎么改一条数据"，业务管"一件事分几步、按什么顺序、哪几步要在一个事务里"。把投件这条画成时序图：

```mermaid
sequenceDiagram
    participant 快递员
    participant 业务层 as drop_off
    participant 底层 as 原子操作
    快递员->>业务层: drop_off(尺寸, 手机号)
    业务层->>底层: find_free_compartment
    业务层->>底层: create_package + occupy_compartment（同一事务）
    业务层->>底层: generate_pickup_code
    业务层-->>快递员: 返回格口号与取件码
    业务层-)通知服务: 异步发短信
```

---

## 5. 挂上需求

这一节不写代码，用嘴把需求过一遍，并指出每条需求靠上一节哪个函数、哪一步兜住。

先看**功能需求**。核心就投件、取件、查空位三件，分别是 `drop_off`、`pick_up`、`list_free_compartments`，已经全部落到函数上了。尺寸匹配这条规则，藏在 `find_free_compartment` 的 step 1 和 step 2 里，装得下的最小格口就是在那里挑的。

再看**非功能需求**，这题规模极小，真正在意的只有两条。

一是**正确性，绝不超订**。同一个格口不能同时装两个包裹，也不能占了格口却没建包裹。这靠 `drop_off` 的 step 4：`create_package` 和 `occupy_compartment` 在同一个事务里，要么都成、要么都不成。取件侧同理，`pick_up` 的 step 5 把"标记已取"和"释放格口"放在一个事务，避免格口被提前放出去。单站点几乎不并发，一个数据库事务就足够，不需要更重的手段。

二是**取件码安全**。码不能被猜到，也不能被重复用。生成侧靠 `generate_pickup_code` 的 step 1 和 step 2，随机、够长、有时效；校验侧靠 `validate_pickup_code` 的 step 2 和 step 3，用过的、过期的一律挡掉。

至于性能、可扩展性、可用性，这一版都不敏感：一个站点几十个格口，一天投取各几百次，QPS 个位数。认清这一点很重要，它让我们有底气**不加缓存、不分库、不上队列**，把复杂度省下来。

---

## 6. 为每个需求选建筑块

**讲师：** 需求清楚了，选组件。每样都要说清楚选什么、为什么选它、为什么不选常见的替代品。

**主存储：选关系数据库（PostgreSQL，托管用 RDS）。** 为什么选它：`drop_off` 和 `pick_up` 都要对多条记录做原子更新（建包裹加占格口），关系库的事务天生管这个，一行 `BEGIN...COMMIT` 就锁住了正确性。为什么不选键值或文档库（DynamoDB、MongoDB）：它们跨多条记录的事务要么不支持、要么很受限，格口占用这种多行一致性用它们得自己造轮子，而这题又没有海量数据或水平扩展的压力，NoSQL 的长处一个都用不上。为什么不选纯内存（拿 Redis 当主存）：格口和包裹状态必须持久，断电绝不能丢。

**通知：选托管的推送 / 短信服务，异步发（如 SNS）。** 为什么选它：投件写完库就该立刻返回，短信慢、还可能失败，得从主流程里踢出去异步做。为什么不在 `drop_off` 里同步调短信 API：那会把投件拖到和短信一样慢，短信服务一抖动，投件跟着失败。为什么不上重型消息队列或流（Kafka）：这题通知量极小，Kafka 的分区、消费组、集群运维全是杀鸡用牛刀，一个托管的 SNS 一步到位。

**其余一律不加。** 不引入缓存，因为读量小，直接查库毫无压力；不拆微服务，一个服务就够；不上定时任务，因为这一版不做超时清退。**明确说出"不需要什么"，和说出"需要什么"一样重要**，它证明你是按需求选型，不是按流行度堆组件。

---

## 7. 画出架构，标出深挖点

**学生：** 前六步想清楚了，架构几乎是自己浮现的。

```mermaid
flowchart LR
    Courier[快递员 App] --> Svc[自提柜服务]
    Locker[柜机] --> Svc
    Recipient[收件人] --> Svc
    Svc --> DB[(关系库<br/>Compartment / Package / PickupCode)]
    Svc -.异步.-> Notify[通知服务 SNS]
    Notify --> SMS[收件人短信]
```

这张图只有三个角色和三块组件，但每一块的职责都说得清。**自提柜服务**是唯一的业务入口，第 4 节那几个业务函数就跑在它上面；快递员 App 调 `drop_off`，柜机在收件人输码时调 `pick_up`，两条路径都汇到这一个服务。**关系库**是唯一的事实来源，三个实体的所有状态都在这里，投件取件的事务也在这里保证。**通知服务**挂在主流程旁边，投件成功后服务把"给谁发什么码"丢给它就不管了，短信在后台发，发慢发失败都不影响投件本身已经成功的事实。

一次投件的数据流是这样：快递员 App 发来尺寸和手机号，服务调 `drop_off`，在库里一个事务内挑格口、建包裹、占格口，生成码落库，然后把通知丢给 SNS，最后把格口号和码返回给 App，柜机开对应的门让快递员放包裹。取件反过来：收件人在柜机输码，服务调 `pick_up`，校验通过后返回格口号让柜机开门，再在一个事务里把包裹标已取、格口放回空闲。

**讲师：** 画完主动标深挖点，这是体现深度的地方。这一版你挑几个？

**学生：** 三个。一是**格口分配的并发安全**：单站点几乎不并发，但如果两个快递员几乎同时投件抢同一个空格口，`find_free_compartment` 和 `occupy_compartment` 之间有个缝，需要事务或加锁兜住。二是**取件码的生成与校验细节**：多长算够长、过期设多久、要不要限制错误尝试次数。三是**分配策略的取舍**：小格口用完时，小包裹要不要降级去占大格口，占了会不会让大包裹无处可放。

**讲师：** 挑得准。记住第一个，因为它在下一篇会**原地放大**。单站点你可以说"几乎不并发所以不用操心"，可一旦有几百个站点、快递员出发前就要抢先预留格口，"两个包裹抢一个格口"会从一个边角问题变成每天真实发生的故障，你现在轻描淡写带过的那道缝，下一篇要专门堵。

---

## 8. 小结

这一版我们把一道自提柜题做到了最干净的形态：三个实体、两层函数、两条业务流程、一个关系库加一点异步通知。它简单，但七步一步没少，而且每一步都落到了实处，模型有字段说明，接口有函数签名，需求对得上实现，选型说得出为什么。

它之所以简单，只因为**范围被死死摁在了单站点**。正是这个假设让并发、调度、规模全部消失，只剩最纯的数据建模和分配逻辑。下一篇，我们把这个假设拿掉：一座城市几百个站点，快递员出发前要预留格口，包裹超时要清退，投取都要通知。你会看到同一道题、同一套模型，边界一松，难度立刻上一个台阶。
