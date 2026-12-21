# Agent System

**A personal multi-agent operating system: one coordinator agent, specialist AIs for study and growth, and persistent "Spaces" that hold state so plans actually get executed.**

一套由多个 AI 分工协作、由持久化「空间（Spaces）」承载状态的个人学习与生活操作系统。聊天是流动的，空间是落地的：每个长期事项都有一个可勾选、可计时、可录入的空间，agent 通过 actions 读写同一份状态，而不是靠记忆猜进度。

> 本仓库只记录结构、规则与流程，不含任何真实成绩、截止日期、账号等个人数据。目标是让另一个 agent 读完后能快速理解并复刻这套体系。

## 这套体系解决什么问题

- **AI 工具越用越多，分工越用越乱**：同一个作业交两遍、每个 AI 都不知道其他 AI 做过什么。这里主 agent 只做秘书总台（记事、提醒、追踪、归档、排期），学习、成长、批改、系统复习各归一个专长 AI，交接用固定格式的交接块。
- **计划做得很好，执行总是掉线**：空间以可勾选的小步任务为主，agent 的主动消息只落到「现在开哪一项、几分钟封顶」，不重复盘系统。
- **状态散落在聊天记录里**：专注时长、英语错误规律、GPA 与综测、期末任务勾选都存进结构化空间，agent 报进度前先读状态，未勾选不等于没做。

## 架构一览

```mermaid
flowchart TB
    U[用户] --> M[主 agent · 秘书总台<br/>提醒 / 追踪 / 归档 / 排期]
    M <-->|交接块| L[学习型 AI<br/>日常学习 · 英语批改]
    M <-->|交接块| E[成长型 AI<br/>个人成长议题]
    M --> S[Spaces 空间层<br/>专注 · 英语简报 · 学业 · 期末 · 工具书架 · 方向探索]
    C[定时任务 cron<br/>晨间拆解 · 晚间简报 · 周总结 · 官网周查] --> M
    S -->|getstate 读勾选状态| M
    M --> N[外部归档<br/>Notion 按类别积累]
```

## 十分钟复刻路线

1. 先定分工：哪个 AI 管学习、哪个管成长、主 agent 管协调归档（见 `system/agent-roles.md`）。
2. 建最简单的空间验证回路：专注时长（无外部依赖）。
3. 接上定时任务回路：AI 工具书架 + 晨间推送（备内容 → 写空间 → 聊天交付 → 去重）。
4. 再上复杂回路：晚间英语简报 + 跨 AI 批改归档 + 周总结。
5. 每个空间文档末尾都有可直接喂给 builder agent 的「复刻提示词」。

## 适合谁

- 同时在用多个 AI 工具、想让它们分工而不是互相重复的人
- 计划能力强、执行容易掉线，想用可勾选状态和定时提醒兜底的人
- 想把学校规则（GPA、综合测评、选拔门槛）编码成计算器而不是靠记性的人

---

## 设计哲学

1. **秘书总台分工**：主 agent（Muse）不抢其他 AI 的活，定位是秘书/协调者：记事、提醒、追踪、归档、排期、执行层。日常学习与英语批改归 学习型 AI（Gemini），个人成长归 成长型 AI（ChatGPT），作业批改归 Claude，系统复习归 NotebookLM。详见 [system/agent-roles.md](system/agent-roles.md)。
2. **空间 = 持久状态 + 可勾选执行层**：聊天是流动的，空间是落地的。每个长期事项（专注、英语、学业、期末计划、工具学习、方向探索）有一个空间，保存结构化状态；用户在空间里勾选/计时/录入，agent 通过 actions 读写同一份状态。
3. **agent 通过 actions 读写，不靠记忆猜**：报进度、发提醒前先 `getstate` 读空间勾选状态，与用户实际勾选同步；未勾选不等于没做，先问再催。
4. **定时任务驱动推送**：每日/每周节奏（晨间工具拆解、晚间英语简报、周总结、官网周查）由 cron 驱动，worker 备好内容写入空间，主 agent 在聊天里交付。详见 [system/scheduled-jobs.md](system/scheduled-jobs.md)。
5. **归档分工，防双重提交**：同一份作业只交一个地方。例如英语翻译只交 学习型 AI 批改，简报空间只存归档，不设提交框；结构一旦变更，同步改掉所有旧入口。
6. **按将来怎么查来设计结构**：归档按类别而非按日期（如 Notion 英语积累五类子页）；入口必须显眼，藏在底部标签里的入口等于没做。
7. **计划够用就停，催执行不催计划**：使用者自认「只计划、执行弱」，所以空间以可勾选的小步任务为主，agent 的主动消息落到「现在开哪一项、几分钟封顶」，而不是再盘一遍系统。
8. **规则写进空间，细则留可编辑**：学校公式（GPA、综测）完整编码进空间；学院细则未定处做成可编辑参数并标注「以学院细则为准」，不编造数字。

## 空间清单

| 空间 | slug | 一句话定位 | 文档 |
|---|---|---|---|
| 专注时长 | `zhuan-zhu-shi-chang` | 按科目计时专注，今日/本周总量，日界线 03:00 | [spaces/zhuan-zhu-shi-chang.md](spaces/zhuan-zhu-shi-chang.md) |
| 晚间英语简报 | `wan-jian-ying-yu-jian-bao` | 每晚一期：原文阅读 + 世界动态 + 词汇句式 + 翻译题，批改归档与错误规律 | [spaces/wan-jian-ying-yu-jian-bao.md](spaces/wan-jian-ying-yu-jian-bao.md) |
| 学业追踪 | `xue-ye-zhui-zong` | GPA 计算、综测计算器与加分账本、关键节点、交换、规则速查 | [spaces/xue-ye-zhui-zong.md](spaces/xue-ye-zhui-zong.md) |
| 期末复习计划 | `qi-mo-fu-xi-ji-hua` | 四阶段按天可勾选任务 + 月历视图 + DDL/考试节点 | [spaces/qi-mo-fu-xi-ji-hua.md](spaces/qi-mo-fu-xi-ji-hua.md) |
| AI 工具书架 | `ai-gong-ju-shu-jia` | 每日拆解一篇 AI 工具干货，学会了上架成「书」 | [spaces/ai-gong-ju-shu-jia.md](spaces/ai-gong-ju-shu-jia.md) |
| CS 探索空间 | `cs-tan-suo-kong-jian` | 三个方向 25 分钟小试、感受日志、六项评分、Day 7 复盘 | [spaces/cs-tan-suo-kong-jian.md](spaces/cs-tan-suo-kong-jian.md) |

## 系统文档

- [system/agent-roles.md](system/agent-roles.md)：多 AI 分工与交接块格式
- [system/scheduled-jobs.md](system/scheduled-jobs.md)：定时任务清单（名称/节奏/职责）
- [system/memory-and-archiving.md](system/memory-and-archiving.md)：记忆、归档与本仓库维护规范
- [templates/space-spec-template.md](templates/space-spec-template.md)：新空间文档模板
- [CHANGELOG.md](CHANGELOG.md)：变更记录

## 复刻路线图

依赖关系决定顺序：先有分工与节奏，再有空间承载。

1. **先定分工**：确认哪个 AI 管学习、哪个管成长、主 agent 管协调归档（agent-roles.md）。没有分工，空间会变成重复提交的入口。
2. **专注时长**（最简单，无外部依赖）：验证「空间存状态、agent 读状态」的基本回路。
3. **AI 工具书架 + 晨间 cron**：验证「定时任务备内容 → 写空间 → 聊天交付 → 去重」回路。
4. **晚间英语简报 + Notion 归档 + 周总结 cron**：最复杂的回路，含跨 AI 交接块、批改归档、错误统计。
5. **期末复习计划**：内容由学习 AI 定、执行层由主 agent 做成可勾选空间；依赖「读勾选状态再提醒」的纪律。
6. **学业追踪**：把学校手册规则编码成计算器；依赖真实规则文本，先拍照/录入规则再建。
7. **CS 探索空间**：方向未定时的小实验框架，可与上面并行。

每个空间文档末尾有一段「复刻提示词」，可直接喂给 builder agent 生成空间本体；运作流程（cron、分工、归档）按 system/ 文档另行搭建。

## 维护约定

每新建一个空间或空间有实质改动，当天同步本仓库：更新对应 `spaces/<slug>.md`、README 空间清单、CHANGELOG，commit 后 push。细节见 [system/memory-and-archiving.md](system/memory-and-archiving.md)。
