# 实战五，订阅管理：把定时任务和通知请回来

> 这是实战段最后一题，难度中等，又是一道全新的、生活里天天遇到的题：现代人手里一堆订阅，Netflix、Spotify、iCloud、健身房，自动扣费还常常忘。这一篇设计一个帮你**归集所有订阅、到期前提醒、涨价了报警**的系统，就是 Rocket Money 那类 App。它规模比分账那题大得多，几百万用户、每人一堆订阅，于是第 09 篇几乎用不到的两样东西又回来了：定时任务和通知。你会看到它们在一个和自提柜完全不同的场景里，怎么再次派上用场。

---

## 1. 澄清与定界

**讲师：** 新题，"设计一个订阅管理与账单提醒 App"。先澄清。

**学生：** 角色应该就是用户。核心功能我猜是：把用户的订阅都记下来，快扣费了提醒他，还有涨价了提醒他。

**讲师：** 对，三件事：归集、到期提醒、涨价检测。补一个澄清点，订阅信息是用户手动录入，还是我们自动去银行账单里抓？

**学生：** 自动抓账单是另一个大工程，涉及银行对接。这一版先做手动录入吧？

**讲师：** 对，这一版假设订阅由用户录入或从一份已解析好的账单导入，我们不做银行对接。扣费本身也是外部真实发生的，我们只负责**记录和提醒**，不真的扣钱。规模上给个量级：几百万用户，人均十来个订阅，也就是几千万条订阅，每天有一批到期。

**学生：** 那范围钉一下：用户录入订阅、到期前提醒、涨价报警、看一个总览。不做银行对接、不做真实扣费。规模到千万级订阅。

**讲师：** 好。这题的难点不在单个操作，在**每天要在几千万条订阅里，高效捞出快到期的那一批去提醒**，以及**把提醒可靠地发出去**。这两件事，一个是定时批处理，一个是通知。

---

## 2. 建数据模型

**学生：** 名词有用户、订阅。涨价检测要比较历史扣费，所以还得记每一次扣费。我立三个实体：User、Subscription、ChargeRecord。一个用户多个订阅，一个订阅多条扣费记录。

```mermaid
erDiagram
    USER ||--o{ SUBSCRIPTION : "拥有"
    SUBSCRIPTION ||--o{ CHARGE_RECORD : "产生"
```

字段说明。

**User（用户）**

| 字段 | 类型 | 含义 |
|------|------|------|
| id | int | 用户唯一编号 |
| name | str | 显示名 |
| email | str | 发提醒用的联系方式 |

**Subscription（订阅）**

| 字段 | 类型 | 含义 |
|------|------|------|
| id | int | 订阅唯一编号 |
| user_id | int | 属于哪个用户 |
| service_name | str | 服务名，如 Netflix |
| amount | Decimal | 当前每期费用 |
| billing_cycle | str | 计费周期，monthly 或 yearly |
| next_charge_date | date | 下次扣费日期，提醒和扫描都靠它 |
| status | str | active 生效或 canceled 已取消 |

**ChargeRecord（扣费记录）**

| 字段 | 类型 | 含义 |
|------|------|------|
| id | int | 记录唯一编号 |
| subscription_id | int | 属于哪个订阅 |
| amount | Decimal | 这一次实际扣了多少 |
| charged_at | date | 这一次扣费的日期 |

**讲师：** 金额同样用 `Decimal`。这里有个字段是全篇的枢纽，你看出是哪个吗？

**学生：** `next_charge_date`。提醒要靠它找"快到期的"，扫描性能也全看它。

**讲师：** 对，记住它，第 6 节选型时它会决定我们建什么索引。

---

## 3. 从模型长出 API（底层原子操作）

```python
from datetime import date
from decimal import Decimal
from pydantic import BaseModel

class Subscription(BaseModel):
    id: int
    user_id: int
    service_name: str
    amount: Decimal
    billing_cycle: str               # "monthly" | "yearly"
    next_charge_date: date
    status: str                      # "active" | "canceled"

class ChargeRecord(BaseModel):
    id: int
    subscription_id: int
    amount: Decimal
    charged_at: date
```

```python
class CreateSubscriptionRequest(BaseModel):
    user_id: int
    service_name: str
    amount: Decimal
    billing_cycle: str
    next_charge_date: date

def create_subscription(req: CreateSubscriptionRequest) -> Subscription:
    # step 1: 新建一条 Subscription，status = "active"
    # step 2: 返回新订阅
    ...

def record_charge(subscription_id: int, amount: Decimal, charged_at: date) -> ChargeRecord:
    # step 1: 新增一条 ChargeRecord
    # step 2: 返回该记录
    ...
```

```python
def find_active_due_within(days: int) -> list[Subscription]:
    # step 1: 查 status=active 且 next_charge_date 在未来 days 天内的订阅
    # step 2: 这条查询走 next_charge_date 上的索引，不能全表扫
    # step 3: 返回这批即将扣费的订阅
    ...

def get_recent_charges(subscription_id: int, n: int) -> list[ChargeRecord]:
    # step 1: 按 charged_at 倒序取该订阅最近 n 条扣费记录
    ...

def advance_next_charge_date(subscription_id: int) -> Subscription:
    # step 1: 按 billing_cycle 把 next_charge_date 往后推一个周期
    # step 2: 返回更新后的订阅
    ...
```

---

## 4. 串起核心流程（业务级动作）

**讲师：** 业务层四个动作：录订阅、扫描发提醒、记扣费并查涨价、看总览。先看用户直接发起的两个。

```python
class AddSubscriptionRequest(BaseModel):
    user_id: int
    service_name: str
    amount: Decimal
    billing_cycle: str
    first_charge_date: date

def add_subscription(req: AddSubscriptionRequest) -> Subscription:
    # step 1: create_subscription 建这条订阅，next_charge_date 取 first_charge_date
    # step 2: 返回订阅
    ...

class DashboardItem(BaseModel):
    service_name: str
    amount: Decimal
    next_charge_date: date

class Dashboard(BaseModel):
    items: list[DashboardItem]
    monthly_total: Decimal           # 所有订阅折算到每月的总花费

def get_dashboard(user_id: int) -> Dashboard:
    # step 1: 取该用户所有 active 订阅
    # step 2: 把 yearly 的费用折算成每月，和 monthly 的一起求和
    # step 3: 返回订阅清单和每月总花费
    ...
```

接下来是这题的核心，两个业务动作，但**触发方式不同**：一个由定时任务周期性调用（到期扫描），一个由"记一次扣费"的事件触发（涨价检测）。先看到期提醒，它由定时任务驱动，是一次典型的 fan-out。

```python
def scan_and_send_reminders() -> None:
    # 每天由定时任务调用一次
    # step 1: find_active_due_within(3) 捞出未来 3 天内要扣费的订阅（走索引）
    # step 2: 逐条构造一条提醒消息，消息里带 user_id 和订阅信息
    #         （"你的 Netflix 3 天后将扣 $15.99"）；收件邮箱不在这里查，
    #         留给通知服务发送前用 user_id 解析，扫描只管快速产消息
    # step 3: 把每条提醒投进消息队列，由通知服务异步发邮件
    #         不在这里同步发邮件，几十万条会把任务拖死、也不好重试
    ...
```

再看涨价检测。它不是定时跑的，而是**由外部上报一笔扣费来触发**。第 1 节说过，扣费是外部真实发生、我们只负责记录，所以每当一笔扣费被上报进来，就调下面这个函数记一笔、顺带比价。换句话说，它本身就是"上报一笔扣费"的入口，调用来源是外部账单事件，不是定时调度。

```python
class RecordChargeResult(BaseModel):
    price_hiked: bool
    old_amount: Decimal | None = None
    new_amount: Decimal | None = None

def record_and_detect_hike(subscription_id: int, amount: Decimal,
                           charged_at: date) -> RecordChargeResult:
    # step 1: get_recent_charges(subscription_id, 1) 取上一次扣费额
    # step 2: record_charge 记下这一次
    # step 3: advance_next_charge_date 把下次扣费日往后推一个周期
    # step 4: 若没有上一笔（这是首次扣费），不算涨价，直接返回
    # step 5: 否则比价，这次比上一次高就把订阅 amount 更新成新价，
    #         并投一条"涨价了"的提醒进消息队列
    # step 6: 返回是否涨价
    ...
```

**学生：** 我注意到 `scan_and_send_reminders` 和 `record_and_detect_hike` 都没有直接发邮件，只是把消息投进队列。

**讲师：** 对，这是这题最关键的一个决定。提醒的**产生**（扫描、检测）和提醒的**发送**（发邮件）被队列隔开了。产生侧只管快速捞数据、丢消息，发送侧慢慢消费、失败重试。一次到期扫描的时序看得更清楚：

```mermaid
sequenceDiagram
    participant 定时调度
    participant 扫描任务 as scan_and_send_reminders
    participant DB as 关系库
    participant MQ as 消息队列
    participant 通知 as 通知服务
    定时调度->>扫描任务: 每天触发
    扫描任务->>DB: find_active_due_within(3)（走 next_charge_date 索引）
    DB-->>扫描任务: 一批即将扣费的订阅
    扫描任务->>MQ: 逐条投递提醒消息
    MQ->>通知: 异步消费、发邮件、失败重试
```

---

## 5. 挂上需求

功能需求，录订阅、看总览、到期提醒、涨价检测，分别是 `add_subscription`、`get_dashboard`、`scan_and_send_reminders`、`record_and_detect_hike`，都落到函数上了。

非功能需求这一版明显比分账那题重，逐条对账。

**扫描性能，每天从千万订阅里捞出快到期的一批。** 靠 `find_active_due_within` 的 step 2：查询走 `next_charge_date` 上的索引，只碰未来几天那一小段，绝不全表扫。这条索引是这题性能的命根子，直接决定每天那次扫描是几秒还是几小时。

**通知可靠且能扛量。** 靠 `scan_and_send_reminders` 的 step 3 和 `record_and_detect_hike` 的 step 5：提醒一律投进消息队列异步发。几十万条提醒同步发会把定时任务拖垮，邮件服务一抖动还会连累扫描；走队列则产生和发送解耦，失败自动重试，一条发不出去不影响其余。

**涨价检测的正确性。** 靠 `record_and_detect_hike` 的 step 1 和 step 5：拿上一次扣费额和这次比，高了才报警并更新记录价。用 `Decimal` 保证比较不受浮点误差干扰。

**周期性推进不出错。** 靠 `record_and_detect_hike` 里的 `advance_next_charge_date`，每记一次扣费就把下次日期按周期往后挪，让订阅进入下一个计费周期。要说清楚它的边界：这只保证扣费记录后不再按旧日期计算，**并不能保证提醒不重复**。扫描每天捞未来 3 天内到期的，同一条订阅在到期前会连着几天被捞到，去重是另一件事，列在第 7 节的深挖点里，不在这一版解决。

---

## 6. 为每个需求选建筑块

**主存储：选关系数据库（PostgreSQL / RDS），并在 `next_charge_date` 上建索引。** 为什么选它：数据是规整的用户、订阅、扣费三层关系，扫描又高度依赖"按日期范围取一段"，关系库的 B 树索引对范围查询正是强项。为什么不选键值库（DynamoDB）：它按单 key 存取很快，但"取未来三天内到期的所有订阅"是个跨大量记录的范围扫描，键值库要靠额外设计二级索引才能勉强做，不如关系库一个索引来得直接。为什么不把订阅塞进文档库：没有必要，数据结构固定、关系清晰，文档模型的灵活性在这里用不上，还牺牲了范围索引的顺手。

**定时调度：选托管的定时触发（如 EventBridge 每天定时）驱动扫描任务。** 为什么选它：到期提醒天生是"每天跑一次"的批处理。为什么不用实时轮询（每分钟查一遍谁快到期了）：浪费、且没必要，提醒精确到天就够。为什么不在用户请求里顺带扫：请求和"全库扫描"是两码事，绝不能把几千万行的扫描塞进某个用户的接口调用里。

**通知：选托管消息队列（SQS）加独立的通知服务。** 为什么选它：提醒量大、要异步、要失败重试，队列天生管这些，还能把发送的压力从扫描任务上卸下来。为什么不同步发邮件：扫描任务会被邮件延迟拖成几小时，邮件服务故障还会让整批提醒失败。为什么不用 Kafka：这里是简单的"提醒任务分发给消费者发送"，不需要 Kafka 的高吞吐日志和重放，SQS 更省心；这一点和第 08 篇正好相反，那里柜机日志要有序、要重放才上 Kafka，可见选型是跟着需求走的，不是越重越好。

**看总览是否要缓存：这一版先不加。** 用户看 dashboard 时实时聚合他那十几条订阅，代价很小。等到有"全平台每月总营收"这类跨全体用户的重聚合时再引缓存不迟。这里同样是**先判断需不需要，而不是默认加一层**。

---

## 7. 画出架构，标出深挖点

```mermaid
flowchart LR
    App[订阅管理 App] --> Svc[订阅服务]
    Svc --> DB[(关系库<br/>User / Subscription / ChargeRecord<br/>next_charge_date 索引)]
    Sched[定时调度] --> Scan[到期扫描任务]
    Scan --> DB
    Scan --> MQ[消息队列 SQS]
    Svc -.涨价提醒.-> MQ
    MQ --> Notify[通知服务 邮件]
```

比分账那题多出三块，每块都对应一条被顶起来的需求。**订阅服务**承载用户直接发起的动作，录订阅走一次写，看总览走一次小聚合读。**关系库**存三层数据，那条 `next_charge_date` 索引是整个提醒链的性能地基。**到期扫描任务**独立在用户请求之外，由**定时调度**每天唤起一次，它只做一件事：走索引捞出快到期的订阅、把提醒逐条丢进队列。**消息队列**同时接住扫描产生的到期提醒和记扣费时产生的涨价提醒，**通知服务**在另一头慢慢消费、发邮件、失败重试。

把两条提醒链走一遍：到期提醒是"拉"出来的，定时调度触发扫描，扫描按日期索引拉出目标订阅、投递消息、通知服务发出；涨价提醒是"推"出来的，一次扣费被 `record_and_detect_hike` 记录时，顺手和上次比价，涨了就当场投一条消息。两条链最终都汇进同一个队列、同一个通知服务，产生方式不同，发送通道复用。这种"多个产生点、一条统一发送通道"的结构，是通知类系统很常见的骨架。

**深挖点**（本篇标出，展开留待后续）：一，扫描任务的规模化，千万级订阅怎么分片扫、扫描任务本身要不要并行；二，通知的去重与幂等，扫描重跑或消息重投时，同一条提醒不能发两遍；三，`next_charge_date` 的时区问题，"3 天后到期"对分布在不同时区的用户意味着不同的绝对时刻；四，自动抓取银行账单这条被我们砍掉的大边界，一旦要做会怎样重塑整个系统。

---

## 8. 小结

订阅管理这题，形状和分账正相反：分账是"写轻、算重、规模小"，敢把架构收到一服务一库;这题是"规模大、要定时扫、要可靠通知"，于是定时调度、消息队列、索引优化又都回来了。但请你回头看，框架还是那七步，两层函数还是那个写法，变的只是需求的分布，而需求决定了哪些建筑块该上、哪些不该上。

到这里，实战段五篇就走完了。自提柜的三级递进让你看到同一道题怎么长大，分账和订阅这两道独立题让你看到框架换个场景照样好用。更重要的是，你应该已经把那套动作练成了一点肌肉记忆：拿到任何一道题，先澄清、再建模、长出 API、串起流程、挂上需求、按需选块、最后画架构，而不是一上来就堆组件。后面的复盘段会带你跳出具体题目，谈谈怎么把这套能力用在真实的面试现场。
