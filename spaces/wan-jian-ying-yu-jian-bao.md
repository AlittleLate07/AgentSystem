# 晚间英语简报（wan-jian-ying-yu-jian-bao）

## 目的与用户故事

用户在删社交媒体、减少信息过载，每晚 20:00 的简报是他与世界保持联系的精选窗口，同时承载英语练习（目标：托福 90+、六级；长期目标是像母语者一样用英语）。空间只做归档：存原文、动态、词汇、翻译题与批改结果、错误规律。

## 页面构成

- 首页：最新一期 + **显眼的「往期记录」入口**（共 N 期），漏读的期从这里补读，不制造欠账感。
- 期详情：中文导读、原文可折叠区块（点开读原文）、世界动态条目、词汇、翻译题；状态 待交批改 / 待归档 / 已归档。
- 往期 tab：全部期次列表。
- 词汇本：历期词汇汇总，可标记掌握。
- 错误统计：类别可点击，展开逐处错误明细（原译片段→改法→说明）。
- 考试倒计时与模考成绩图表（托福日期、听说读写各 0–30）。

## 数据模型

- `issue`：date（唯一键）、articleTitle/Source/Url/Intro、articleBody（原文全文，拆分时只存当晚部分）、articleIsExcerpt、articleWordCount、briefing[]（titleEn/bodyZh/category/url）、vocabulary[]（word/phonetic/meaning/example，自动同步进词汇本）、translationPrompts[]、referenceTranslation（隐藏，批改归档后才可见）、status、gradingComment、errorTags[]、errorDetails[]（sentenceNumber/tag/original/correction/note）。
- `vocab`：word、phonetic、meaning、example、issueDate、mastered。
- `mockScore`：日期、reading/listening/speaking/writing。
- `settings`：考试日期；派生：streak、errorStats（类别计数）。

## Actions

| action | 作用 | 关键参数 |
|---|---|---|
| `getstate` | 读全部期次（新→旧，参考译文批改前隐藏）、词汇、模考、streak、errorStats | 无 |
| `addissue` | 按 date 新增/更新一期 | date、articleTitle 必填；articleBody 原文、briefing≤8、vocabulary≤30、translationPrompts≤10、referenceTranslation |
| `addgrading` | 归档批改 | date、comment、errorDetails[]（逐处：句号/类别/原片段/改法/说明） |
| `replaceprompt` | 换掉一期某一道翻译题并同步换参考译文对应行 | date、题号、新题、新参考行 |
| `toggleword` | 词汇掌握标记翻转 | word id、可选 mastered |
| `setexamdate` | 设/清考试日期 | 日期或 null |
| `addmockscore` / `deletemockscore` | 模考成绩增删 | 四项分数 / id |

错误类别固定枚举：冠词、主谓一致、时态、介词、名词单复数、句式、词汇搭配、中式表达。

## 业务规则

- **原文不梗概**：空间存文章原文全文可折叠呈现，聊天只发导读/动态/词汇/翻译；梗概必须标注，不能冒充原文。
- **篇幅**：整期阅读 ≤15 分钟；英文约 1500 词≈10 分钟精读，超约 1800 词拆两天（上/下篇，自然段落处断，注明全文与当晚词数），次晚优先续下篇；中文一天读完。
- **选文**：用户关注的 Substack 账号池，中英文都在池；优先近 3 天、信息量大；生词密度过高/过于学术的跳过；`getstate` 查重不重复推。
- **世界动态**：2–4 条，朋友口吻中文讲述 + 英文原标题；AI/前沿科技固定参考 The Neuron 当日 digest 取 2–3 条附链接，没更新就如实说明并用新闻搜索补；社会议题持续追踪后续；文学带入门向。
- **词汇积累**：每晚 5–8 个，**六级以上难度**、短语表达优先；太简单的词不凑数。给音标+释义+文中例句。
- **句式积累**：每晚 0–2 个，只挑用户自己大概率写不出的结构（名词化压缩、分词状语逻辑、让步转折重组、抽象主语+精准动词）；基础骨架（so...that、not only...but also 等）不摘；挑不出够格的就明说没有，不硬凑。
- **翻译题**：2–3 句，六级风格结合托福写作表达；按 errorStats 高频错误针对性出题；**出题前与最近三期对照查重**（曾出现与前一晚同骨架同考点，被用户抓到后加此规则，`replaceprompt` 即为此设）。
- **参考译文隐藏**：批改归档前空间和聊天都不展示。
- 周日简短版；漏读进往期记录，不欠账。

## 与其他系统联动（核心回路）

1. **每晚 20:00 cron**：`getstate` 查重与看 errorStats → 邮箱读 Substack 选文 → 新闻搜索 + The Neuron 备动态 → 备词汇/句式/翻译题 → `addissue` 写空间 → 聊天推送，末尾附**给批改型 AI 的交接块**（格式见 system/agent-roles.md）。
2. **分工**：阅读、词句提问、讨论归 学习型 AI（Gemini，免费档陪读答疑）；翻译批改固定交 成长型 AI（ChatGPT，付费档）；主 agent 管推送、归档、错误规律。**翻译只交一位固定批改者，空间无提交框**，防双重提交。批改者可随订阅档位调整，调整时同步改 cron 交接块、空间界面文案与本文档。
3. **批改回流**：用户把批改型 AI 的「归档块 + Notion 摘录块」转发回来 → `addgrading` 存逐处错误明细 → 五类摘录追加到 Notion English 五个子页（积累/地道词汇与表达/高级句式/辨析/外国文化，按类不按日期、无日期标题）→ 更新错误规律判断。
4. **周一上午 cron**：周总结从 **Notion 归档块**摘（不是复述推送）：本周文章、10 个词汇自测、句式回顾、辨析 1–2 条、错误规律变化与下周小目标。
5. 好句子单独收集：用户发来喜欢的句子，整理进 Notion「好句子」页带出处。

## 复刻提示词

> 建一个「晚间英语简报」归档空间：按日期存每期（导读、原文全文可折叠、世界动态、词汇、翻译题、隐藏参考译文），状态 待交/待归档/已归档；首页显眼的往期记录入口；词汇本可标记掌握；错误类别可点击展开逐处明细；考试倒计时与模考图表。**不设翻译提交框**（翻译交外部 AI 批改，空间只归档）。参考译文在批改归档前隐藏。发布 actions：getstate、addissue、addgrading、replaceprompt、toggleword、setexamdate、addmockscore、deletemockscore。

## 已知坑

- 往期入口藏在底部 tab 里用户找不到，等于没做；入口要放首页显眼处。
- 词汇/句式难度低估用户会被退回；标准写进 cron 指令并随用户纠正当天更新所有后续设置。
- 翻译题与前一晚重复骨架；出题查重 + replaceprompt 兜底。
- 两个 AI 同时定时推送会双推；切换推送归属时关掉旧的那边。
