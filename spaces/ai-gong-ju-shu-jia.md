# AI 工具书架（ai-gong-ju-shu-jia）

## 目的与用户故事

用户手里有多个 AI 工具但用不熟。每天早上拆解一篇干货公众号的工具技巧文章进空间，练完上架成一本「书」。书架的隐喻让「学会了」有仪式感，也让存量一目了然。

## 页面构成

- **书架 tab**：木质书架，书脊竖排短英文名；点书脊看详情：核心技巧、为什么选、实施步骤、适用场景、25 分钟练习、注意事项、来源链接；状态 学过/练习中/已掌握；标签筛选。
- **今日推送 tab**：待学推送列表，点「学会了」上架成书；误点可移回推送。

## 数据模型

- `push/book` 同构实体：中文原题 `title`、书脊名 `spineTitle`、来源账号 `sourceAccount`、来源链接 `sourceUrl`、文章日期 `articleDate`、推送日期 `pushDate`、类别 `category`（tool/knowledge）、`coreSkill`、`whySelected`、`steps[]`、`scenario`、`exercise`、`cautions`、状态（待学/已上架/掌握程度）。

## Actions

| action | 作用 | 关键参数 |
|---|---|---|
| `getstate` | 读已上架书（旧→新）与全部推送（新→旧），供每日任务查重 | 无 |
| `addpush` | 加今日推送 | 见下 schema；同文返回 `duplicate=true` 不重复插入 |
| `addbook` | 把对话里已学会的技能直接上架 | 同 addpush 字段 |
| `marklearned` | 推送→上架成书 | id |
| `movebacktopush` | 书→移回待学（误点撤销） | id |
| `seedinitial` | 一次性种子，幂等 | 无 |

`addpush` 必填：`title, spineTitle, sourceAccount, category(tool|knowledge), coreSkill, whySelected, steps[1..12], scenario, exercise, cautions, pushDate(YYYY-MM-DD)`；可选 `sourceUrl, articleDate`。

## 业务规则

- **书脊名一律简短英文**（2–4 词、≤28 字符、正则 `^[A-Za-z0-9][A-Za-z0-9 '&+.:/-]*$`，不含中文），空间层强制校验；中文原题保留在详情。原因：中英混排书脊排版会溢出（用户亲自定的规则）。
- **去重**：按 `sourceUrl` 或标题判重，已推/已上架的文章不再推。
- 选文原则：工具使用技巧优先，其次 LLM/Agent 深入知识；纯评测/热点感想降权；当天无新文就从历史里选未推过的。
- 拆解不整段复制原文，用自己的话；作者宣称的数字打折标注。

## 与其他系统联动

- **晨间 cron**（约 08:37）：查订阅的干货公众号最新文章（只读、低频、每天只查一次），选文→拆解→`addpush`→聊天简短推送→写推送日志查重。遇人机验证/风控立即停，改用公开转载/作者开源仓库等备用源，并在推送里如实说明，不反复重试硬闯。
- 内容源经验：微信读书公众号接口可能被风控（如 -2041）；网页版登录 + 一次真人验证可解锁，登录过期则当天走备用源。复刻时把「主源失败→备用源」写进 cron 指令，不要让 worker 卡死在主源。

## 复刻提示词

> 建一个「AI 工具书架」空间：书架 tab 用木质书架呈现已学会技能，书脊竖排短英文名（2–4 词、禁中文、空间层校验），点开看核心技巧/为什么选/步骤/场景/25 分钟练习/注意事项/来源；今日推送 tab 列待学文章，可标记学会上架、可移回。addpush 按来源 URL 或标题去重并返回 duplicate 标记。发布 actions：getstate、addpush、addbook、marklearned、movebacktopush、seedinitial（幂等种子）。

## 已知坑

- 书脊名不做校验，中文长标题会撑爆排版；校验放空间层比靠 prompt 自觉可靠。
- 每日任务不查重会重复推同一篇；`getstate` + 推送日志双查重。
- 内容源风控是常态，备用源路径必须预先写好。
