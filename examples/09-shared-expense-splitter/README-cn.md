# 实战四，朋友分账：一道回到简单档的新题

> 实战段前三篇是自提柜那条主线，一路加码到平台级。从这一篇起换全新的题，难度也回到简单档，让你看到同一套框架、同样的两层函数写法，换一道题照样好使。这一篇的题是"设计一个朋友之间 AA 分账的 App"，就是 Splitwise、Venmo 里"这顿饭我先付、回头大家平摊"那类功能。它几乎没有并发和规模压力，重心全在数据建模和一点结算算法上，正好放松一下，也印证框架的通用性。

---

## 1. 澄清与定界

**讲师：** 新题，"设计一个朋友 AA 分账 App"。老规矩，先澄清。你来问。

**学生：** 角色是谁？我想是用户，还有一群一起分账的人。

**讲师：** 对，用户加群组。一次旅行、一次合租，就是一个 Group，里面有若干成员。

**学生：** 要不要真的把钱转出去？还是只记账、算谁欠谁？

**讲师：** 只记账、只算账，不碰真实转账和支付。算清楚"谁该给谁多少"就够了，划钱是用户自己去 Venmo 做的事。

**学生：** 分摊方式呢？平摊，还是能按比例、按份数？

**讲师：** 这一版支持"每个人分摊多少"由记账的人指定，平摊只是其中一种情形（每人相等）。按比例、按份数这些花样先不做，留作深挖点。也不做多币种，全用一种货币。

**学生：** 那范围钉一下：用户、群组、记一笔支出并指定各人分摊、随时查谁欠谁、给出怎么还最省事。不做真实支付、不做多币种。

**讲师：** 干净。再补一个边界：群组成员的加入和退出这一版从略，假设群成员已经建好，我们只做记账和结算。这题的技术含量不在架构，在两处：一是把"谁付了、谁分摊"建模对，二是把一堆零散债务**简化成最少的几笔转账**。

---

## 2. 建数据模型

**学生：** 名词有用户、群组、支出。一个群组有多个成员，一个成员也可以在多个群组，User 和 Group 是多对多，得有连接实体。一笔支出属于一个群组，有一个付款人。

**讲师：** 支出怎么记"谁分摊多少"？

**学生：** 一笔支出拆成多条分摊，每条是"某个人在这笔里承担多少"。支出一对多分摊。

```mermaid
erDiagram
    GROUP ||--o{ GROUP_MEMBER : "包含"
    USER ||--o{ GROUP_MEMBER : "加入"
    GROUP ||--o{ EXPENSE : "发生"
    USER ||--o{ EXPENSE : "付款"
    EXPENSE ||--o{ SPLIT : "拆成"
    USER ||--o{ SPLIT : "承担"
```

字段说明。

**User（用户）**

| 字段 | 类型 | 含义 |
|------|------|------|
| id | int | 用户唯一编号 |
| name | str | 显示名 |

**Group（群组）**

| 字段 | 类型 | 含义 |
|------|------|------|
| id | int | 群组唯一编号 |
| name | str | 群组名，如"东京旅行" |

**GroupMember（成员关系）**

| 字段 | 类型 | 含义 |
|------|------|------|
| group_id | int | 属于哪个群组 |
| user_id | int | 哪个用户 |

**Expense（支出）**

| 字段 | 类型 | 含义 |
|------|------|------|
| id | int | 支出唯一编号 |
| group_id | int | 发生在哪个群组 |
| payer_id | int | 谁先垫付了这笔钱 |
| amount | Decimal | 支出总金额 |
| description | str | 花在什么上，如"晚餐" |
| created_at | datetime | 记账时间 |

**Split（分摊）**

| 字段 | 类型 | 含义 |
|------|------|------|
| expense_id | int | 属于哪笔支出 |
| user_id | int | 这一份由谁承担 |
| share_amount | Decimal | 这个人在这笔支出里该摊多少 |

**讲师：** 金额一律用 `Decimal`，不用 float。钱的计算差一分都不行，float 的二进制小数会引入误差，这是记账类系统的铁律。

---

## 3. 从模型长出 API（底层原子操作）

**讲师：** 底层就是几个对这些实体的原子读写。

```python
from datetime import datetime
from decimal import Decimal
from pydantic import BaseModel

class Expense(BaseModel):
    id: int
    group_id: int
    payer_id: int
    amount: Decimal
    description: str
    created_at: datetime

class Split(BaseModel):
    expense_id: int
    user_id: int
    share_amount: Decimal
```

```python
class CreateExpenseRequest(BaseModel):
    group_id: int
    payer_id: int
    amount: Decimal
    description: str

def create_expense(req: CreateExpenseRequest) -> Expense:
    # step 1: 新建一条 Expense，created_at 取当前时间
    # step 2: 返回新支出
    ...

def add_split(expense_id: int, user_id: int, share_amount: Decimal) -> Split:
    # step 1: 为某笔支出新增一条分摊记录
    # step 2: 返回该分摊
    ...
```

```python
def list_group_expenses(group_id: int) -> list[Expense]:
    # step 1: 返回该群组的所有支出
    ...

def list_expense_splits(expense_id: int) -> list[Split]:
    # step 1: 返回某笔支出的所有分摊
    ...
```

---

## 4. 串起核心流程（业务级动作）

**讲师：** 业务层三个动作：记一笔账、看余额、给还款建议。记账是底层的组合。

```python
class ShareItem(BaseModel):
    user_id: int
    share_amount: Decimal

class AddExpenseRequest(BaseModel):
    group_id: int
    payer_id: int
    amount: Decimal
    description: str
    shares: list[ShareItem]          # 每个人分摊多少

class AddExpenseResult(BaseModel):
    success: bool
    expense_id: int | None = None
    message: str | None = None

def add_expense(req: AddExpenseRequest) -> AddExpenseResult:
    # step 1: 校验所有 shares 的 share_amount 之和等于 amount，不等就拒绝
    #         （payer 和各 user 均假设为本群成员，成员校验本版从略，见第 1 节）
    # step 2: create_expense 建这笔支出
    # step 3: 对每个 ShareItem 调 add_split
    #         step 2 和 3 放在同一个事务里，避免建了支出却漏了分摊
    # step 4: 返回 expense_id
    ...
```

看余额，是这题的第一个重点。每个人的净额，等于他垫付的总额减去他该分摊的总额。

```python
class UserBalance(BaseModel):
    user_id: int
    net: Decimal                     # 正数别人欠他，负数他欠别人

def compute_balances(group_id: int) -> list[UserBalance]:
    # step 1: list_group_expenses 取该群组所有支出
    # step 2: 每笔支出，payer 的净额加上 amount
    # step 3: 对每笔支出调 list_expense_splits 取其分摊，
    #         每条 split 让对应 user 的净额减去 share_amount
    # step 4: 汇总每个人的净额返回；所有人净额之和必然为 0
    ...
```

给还款建议，是这题的第二个重点，也是唯一的算法。一群人两两之间可能欠来欠去，直接照着还会有一大堆碎转账。我们把它简化成最少的几笔。

```python
class Transfer(BaseModel):
    from_user: int                   # 谁付
    to_user: int                     # 付给谁
    amount: Decimal

def suggest_settlement(group_id: int) -> list[Transfer]:
    # step 1: compute_balances 拿到每个人的净额
    # step 2: 分成两堆，欠钱的（净额为负）和该收钱的（净额为正）
    # step 3: 贪心配对：让欠得最多的人，转给该收最多的人，
    #         金额取两者绝对值的较小者，冲抵后更新两人余额
    # step 4: 重复 step 3，直到所有人净额归零
    # step 5: 返回这组转账，笔数已被压到很少
    ...
```

**学生：** 我发现这两个函数其实没碰任何"写"，全是读了再算。真正改数据的只有 `add_expense`。

**讲师：** 对，这题的形状就是"写很轻、算稍重"。余额和结算都是纯计算，不落库，每次实时算出来即可。

---

## 5. 挂上需求

功能需求，记账、看余额、还款建议，分别是 `add_expense`、`compute_balances`、`suggest_settlement`，都落到函数上了。

非功能需求这题很轻，逐条对账。

**正确性，账不能算错。** 两道防线。一是 `add_expense` 的 step 1，分摊之和必须等于总额，从源头堵住"记进去的账本身就不平"。二是金额全程用 `Decimal`，杜绝浮点误差。有了这两条，`compute_balances` 里"所有人净额之和为 0"这个恒等式就一定成立，它也是你自检算对没算对的最好断言。

**一致性，一笔支出和它的分摊要么全进要么全不进。** 靠 `add_expense` 的 step 3 把建支出和建分摊放在一个事务里。

**规模和并发，几乎不存在。** 一个群组几个人、几十上百笔支出，一天没几次写。余额实时算也毫无压力。所以这一版**不加缓存、不预存余额、不分库**，实时计算最简单也最不容易错。唯一要留意的并发，是同一个群组两个人同时记账，但两笔支出各自独立插入，互不冲突，普通事务就够。

---

## 6. 为每个需求选建筑块

**主存储：选关系数据库（PostgreSQL / RDS）。** 为什么选它：数据天然是规整的多表关系（群组、成员、支出、分摊），`add_expense` 又要支出和分摊同进同出的事务，关系库两样都天生擅长。为什么不选文档库（MongoDB）：你可能想把一笔支出连同它的分摊塞成一个文档，读着方便，但算余额要横跨整个群组的所有支出做聚合，文档模型反而要把每个文档拆开来累加，不如关系库一条聚合查询顺;而且这题也没有非结构化或超大规模数据去发挥文档库的长处。为什么不选键值库：余额计算是典型的按多个维度聚合，键值库只认单 key 存取，做不了。

**结算算法：不需要任何额外建筑块。** `suggest_settlement` 是一段纯内存计算，输入是几十个人的净额，跑个贪心就出结果，既不用搜索引擎也不用专门的计算服务。**认清"这里不需要组件、写几行代码就够"，本身就是一种选型判断**，别为了让架构显得丰富就硬塞一个。

**其余一律不加。** 不上缓存（实时算够快）、不上消息队列（没有异步动作）、不上定时任务（没有周期性活儿）。这题就是一个服务加一个库。

---

## 7. 画出架构，标出深挖点

**学生：** 这题的架构可能是整个实战段最简单的。

```mermaid
flowchart LR
    App[分账 App] --> Svc[分账服务]
    Svc --> DB[(关系库<br/>Group / Member / Expense / Split)]
```

一个客户端、一个服务、一个库，没有第四块。**分账服务**承载第 4 节那三个业务函数，`add_expense` 走一次带事务的写，`compute_balances` 和 `suggest_settlement` 走纯读加内存计算。**关系库**存下四张表的所有事实，是唯一的数据来源。整条链里没有任何异步、缓存、外部依赖，因为需求那一节已经论证了这题不需要它们。一次记账的数据流短到一句话：App 传来"谁付了多少、各人分摊多少"，服务校验分摊之和、在一个事务里插入支出和分摊、返回成功；查余额则是服务把该群组的支出和分摊全读出来、在内存里累加成每人净额、再跑一遍贪心得出还款建议。

**这题的价值恰恰在"简单"本身。** 它提醒你，不是每道系统设计题都要堆一屏组件；当需求真的不大时，敢于交出一个一服务一库的方案，比硬凑分布式更能体现判断力。

**深挖点**（本篇标出，展开留待后续）：一，分摊规则的扩展，按份数、按比例、有人不参与某笔，怎么在 Split 模型上自然容纳；二，最少转账的算法，贪心给出的解够不够好、要不要追求理论最优；三，金额精度与舍入，平摊除不尽时那一分钱算谁的；四，并发编辑同一群组账本时的读一致性。

---

## 8. 小结

换了一道全新的题，你会发现框架一点没变：还是澄清、建模、长 API、串流程、挂需求、选块、画架构那七步，还是底层原子函数加业务编排那两层。变的只是这题的形状，写很轻、算稍重、规模极小，于是我们敢于把架构收到最简，把力气花在"账建得对不对、债简化得好不好"上。

下一篇是实战段最后一题，一个订阅管理和账单提醒的系统，难度回到中等。它会把这一篇几乎用不到的两样东西重新请回来：定时任务和通知，你会看到它们在一个和自提柜完全不同的场景里，怎么再次派上用场。
