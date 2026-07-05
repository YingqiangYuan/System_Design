# 学系统设计: 一个可以"吃透"的完整课程

这个仓库教一件事: **系统设计** —— 怎么把一句模糊的开放式问题 ("设计一个朋友分账 App", "设计一个赛事比分实时推送系统"), 一步步变成一个能扛住真实规模的架构. 它不是让你背题解, 而是让你练成 "面对没见过的问题也能自己推下去" 的框架. 课程本体是 `examples/` 下的 21 章 (理论 + 十道实战题 + 面试复盘), 外加四个可以立刻上手的 agent 陪练 (`/sd-problem`, `/sd-tutor`, `/sd-mock`).

而这份 README 教你**怎么学这个仓库** —— 用下面六个交互式技能, 把它从 "读过" 变成 "吃透", 最后变成你 GitHub 上的作品集.

## 这是什么 —— 30 秒讲清方法论

这是一个 "learn-this-project" 仓库: 一个刻意收窄范围的小项目, 把一项纵向技能端到端讲透. 重点不是把代码跑起来交差, 而是**通过运行它, 读它, 能为每一个设计选择辩护, 最后在你自己的 GitHub 上留下一个作品集版本**来真正吸收这项技能.

整个过程由六个交互式技能组成:

- **`/learn-this-project-absorb`** —— 这个仓库的随叫随到导师. 多模式: Orient (给你全局地图 + 一份 "该读的文件" vs "该动手跑的东西" 清单), Context-dive (你带着某个具体点来, 它就地拆解), Next-step (下一步学什么), Build (帮你在仓库上做扩展). 它是导师, 不是流水线课程 —— 需要帮助时再叫它, 别拿它当线性教程从头坐到尾.
- **`/learn-this-project-quiz`** —— 讨论式问答. 每个回答按三段标准打分: **去哪儿看 + 是什么 + 为什么**. 一句话说对事实不算过关. 两种模式: 预置题库 (下限保证) 和开放模式 (你点一个主题, 它现场出新题).
- **`/learn-this-project-elevate`** —— 这个仓库现状之外还能往哪走. 每个升级方向它都带你走一遍: 现状 → 资深目标 → 备选方案 → 前置知识, 并**收敛成一个具体的起步交付物**, 你可以拿回 Absorb 的 Build 模式真正动手做出来.
- **`/learn-this-project-interview`** —— 把这个项目当作品, 做一场带 pushback 的完整模拟面试. 检验你能不能对陌生人把这套东西讲明白, 扛得住追问.
- **`/learn-this-project-demo`** —— 给你的现场讲解排练脚本; 最有价值的部分是那份 "别把教学痕迹露在屏幕上" 的红线清单.
- **`/learn-this-project-publish`** —— 把这个教学仓库变成你自己 GitHub 上的作品集版本. 删掉教学痕迹, 生成一份让你复制粘贴的 commit 清单, 用你自己的口吻和你共写 README, 最后跑一遍 "敌意扫描" 审计.

**推荐顺序**: absorb → quiz → elevate → interview → demo → publish. 这些技能是随叫随到的导师 —— 需要定位, 需要拆解, 需要帮忙时再叫. 不是一条线性课程.

> 一个容易混的点: `/sd-mock` 是拿一道**系统设计题**面你 (画白板 + 复盘), 属于课程内容; `/learn-this-project-interview` 是拿**这个项目本身**面你 (当作品集讲). 两者不是一回事.

## 仓库里有什么

```
learn_system_design/
├── examples/                       课程本体 (21 章, 建议按顺序读)
│   ├── README.md                   课程索引和导读 (从这里开始)
│   ├── 01-05                       理论: 三层抽象 → 数据建模 → 建筑块 → 需求 → 七步框架
│   ├── 06-10                       实战·入门: 建模 + 接口 (Practice 1-5)
│   ├── 11                          换挡章: 从 junior 到 mid 的思路转变
│   ├── 12-16                       实战·进阶: 完整系统设计 (Practice 6-10)
│   ├── 17-21                       复盘: 面试临场技巧 + 从面试到工程
│   ├── system_design_interview_example_standard.md   实战题的写作规范 (八段结构)
│   └── 03-.../tutorials/           35 篇建筑块深潜 (按需查阅)
├── .claude/skills/
│   ├── sd-problem / sd-tutor / sd-mock / sd-build-problem-pool   四个陪练技能
│   └── learn-this-project-*        本套六个学习技能 (你正在用)
├── docs/learn-this-project/        知识库 (六个学习技能的数据来源, 也可直接读)
├── mise.toml / pyproject.toml      工具链 (Python 3.12 + uv)
└── CLAUDE.md                       项目约定 (例子一律用北美的 app)
```

`examples/` 是要**读**的; 四个 `/sd-*` 技能是要**动手跑**的 —— 边读边用 `/sd-problem` 抽题, 用 `/sd-mock` 自测, 用 `/sd-tutor` 对答案. 种子 id (如 `C13-01`) 能把同一道题在三个技能间串起来: `/sd-problem C13-01` → `/sd-mock C13-01` → `/sd-tutor C13-01`.

## 技术栈和启动

这是一个**内容 + agent 技能**仓库, 没有要跑的服务, 也没有运行时依赖 (`pyproject.toml` 里 `dependencies = []`). 工具链只是为了统一环境:

- **Python 3.12**, 通过 **mise** 管理版本, 用 **uv** 建虚拟环境.
- 从仓库根目录执行:

  ```bash
  mise install          # 装 mise 声明的工具 (Python 3.12, uv, gh, claude)
  mise run venv-create  # uv venv, 建 .venv/
  mise run inst         # uv sync --all-extras
  ```

- 真正要 "用" 这个课程, 其实只需要在仓库根目录打开一个 Claude Code 会话, 让 `.claude/skills/` 里的技能可用, 然后读章节 + 敲 `/sd-problem`, `/sd-mock` 这些斜杠命令即可.

## 推荐学习流程

按 **absorb → quiz → elevate → interview → demo → publish** 走一遍, 但记住它们是导师不是课程, 卡住或需要方向时再叫:

1. **`/learn-this-project-absorb`** 先跑 Orient 拿到地图和 "读 / 跑" 清单; 之后带着具体的章节或概念用 Context-dive.
2. **`/learn-this-project-quiz`** 用题库模式清一遍下限 (一轮十题不出现 ⚠️ / ❌), 再用开放模式针对薄弱主题加练.
3. **`/learn-this-project-elevate`** 挑一两个升级方向 (比如给 `/sd-mock` 加一份跨会话的学习台账, 或把某道设计题真正搭出来), 收敛成一个能动手的起步交付物.
4. **`/learn-this-project-interview`** 做一场完整模拟面试, 复盘里的三个薄弱点回到 quiz / absorb 补齐.
5. **`/learn-this-project-demo`** 至少排练 5 分钟版本, 走一遍 "不能露出的教学痕迹" 清单.
6. **`/learn-this-project-publish`** 收尾时把它转成作品集仓库.

## 发布: 变成你自己的作品集

学完之后, 用 `/learn-this-project-publish` (Transform 模式) 把这个教学仓库转成你自己 GitHub 上的作品集版本. 它会带你走完:

- 删掉真正被 git 跟踪的教学痕迹 (所有 `-cn.md` 和 `README-ORIGINAL.md`), 生成一份依赖顺序排好的 commit 速查表让你自己复制粘贴 (技能从不替你跑 git).
- 用你自己的口吻和你共写一份新的 `README.md`.
- 最后跑一遍敌意扫描审计, 确认没有残留.

红线只有一条: **不能被看出这是个教学项目**. 四个 `/sd-*` 技能和英文 `examples/` 章节是你可以说成自己作品的核心 (前提是你真的吃透了它们, 能为每个设计辩护).

## 学到什么程度算吃透

当你能对着一句从没见过的开放式问题, 用七步框架从澄清范围一路推到能辩护的架构; 能读出面试官想要的抽象层次; 能一个人扛完一场 `/sd-mock` 并看懂复盘; 能在 conditional update, define-the-authority, idempotency 这些反复出现的模式之间自如取用 —— 这时候你就不只是 "读过一门课", 而是把那套 "任何问题我都能自己推下去" 的框架变成了肌肉记忆.
