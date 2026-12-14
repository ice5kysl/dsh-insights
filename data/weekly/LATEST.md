# DSH 插件生态周报 · 2026-W50（2026/12/07～2026/12/13）

> 数据快照 2026-12-14 · 由 DSH Insights（DeepSeek Harness 全景观察站 · dsh-insights.com）自动整理 · 开源：[dsh-insights](https://github.com/ice5kysl/dsh-insights)

## 编者按

- **爆款新作者入场**：alchaincyf 的 nuwa-skill 与 huashu-design 分别拿到 40387、32216 星但均未发 npm，说明高关注新作仍停在仓库层，生态需要把热度转成可安装供给。
- **purge 赛道成型**：kingcharleslzy-ai/dsh-purge 拿 17714 星且已发 npm，YuJunZhiXue/dsh-purge 从 4584 涨到 15339，mmparko/dsh-purge 从 0 到 7033，清理治理型插件已出现可复制需求。
- **安装转化缺口明显**：topByStars 前五里 alchaincyf/nuwa-skill、huashu-design 均 published=false，而 kingcharleslzy-ai/dsh-purge 已 published=true，意味着新星能否沉淀为使用，关键在发布与安装路径。
- **breaking 集中发布**：dsh-v0.3.0-rc.1 与 dsh-v0.3.0-alpha.1 在 12/11—12/12 连续标注 breaking，新增代码审阅页和 DeepSeek 账号会话导入，用户升级前应优先检查插件兼容性。
- **崩溃集中在缺依赖**：crashTop 三条均为 module-missing，涉及 dsh-workspace-kit、@wishp3/dsh-cite、dsh-token-usage，其中 dsh-workspace-kit count=1，说明依赖完整性比复杂逻辑更应先排查。
本周基调：新作者与 purge 赛道带来增量热度，但未发 npm 与 breaking 版本把可安装、可兼容推到台前。

## 本周洞察

- risers 显示聚合型插件正吸收注意力：Ebony-Vinyl/dsh-our-free-model 从 8876 涨到 98009、dsh-market/dsh-market 从 6169 到 14659，单体工具需要更清晰的差异化定位。
- gems 里 omdsh-dev/DSH-better-sidebar、NanmiCoder/dsh-agent-teams、Han-1413141/dsh-cost-meter、RevolutionLA/dsh-dream-skin、SenmuuuuW/dsh-whale-report 均为 score 95 且 stars 0，意味着高评分低曝光供给仍多，榜单之外存在被低估的可用插件。
- crashTop 的 module-missing 集中在 dsh-workspace-kit、@wishp3/dsh-cite、dsh-token-usage，说明当前崩溃更像依赖或模块缺失而非复杂逻辑崩溃，安装声明与依赖检查会直接影响插件成功率。
- newAuthors 中 alchaincyf、kingcharleslzy-ai、QingYunA、Minglink、oneclickvirt 进入增量名单，且 alchaincyf 两款头部仓库未发 npm、kingcharleslzy-ai/dsh-purge 已发 npm，意味着新作者竞争已从拿星转向拿星后能否安装。

## 行动建议

- **给插件用户**：升级 dsh-v0.3.0-rc.1 或 dsh-v0.3.0-alpha.1 前，先诊断现有插件组合，重点确认 dsh-workspace-kit、@wishp3/dsh-cite、dsh-token-usage 是否存在 module-missing 风险。
- **给插件用户**：关注 score 95 但 stars 0 的 gems：omdsh-dev/DSH-better-sidebar、Han-1413141/dsh-cost-meter 等，优先按侧栏和成本管理需求验证，而不是只看星数。
- **给插件作者**：未发 npm 的头部作者尽快补齐发布：alchaincyf/nuwa-skill 有 40387 星、alchaincyf/huashu-design 有 32216 星且均 published=false，应把关注转成安装与使用。
- **给插件作者**：发布前声明 engines.dsh 并校验 module 依赖：crashTop 三条均为 module-missing，涉及 dsh-workspace-kit、@wishp3/dsh-cite、dsh-token-usage，减少安装即崩。

> 深度分析见《DSH 生态洞察》长报告：https://dsh-insights.com/insights/?utm_source=weekly&utm_medium=site

## 本期速览

- 权威插件 **31887** 个（通过 dsh.bundle manifest 校验；另有 7742 个被拒/噪声分桶）
- 近 7 天活跃 10.2%（30 天 32.6%）· 可过收录门禁（仓库≥1天）98.2%
- npm 发布率 45.3%（已发布 14429 / 版本滞后 6725）
- 中英/双语文档率 47.7% · 平均质量分 73.1（S+A 4%）
- curated 收录覆盖 3.6%（1139 个已进 awesome/imsai）
- npm 周下载样本 Top 15 合计 8776810
- LLM 能力标注进度：1823/31887

## 官方动态（dsh × DeepSeek 平台）

- dsh 官方仓库 ★294,592 · 最近 push 2026-12-12
- npm dist-tags：latest=0.3.0-rc.1 · alpha=0.3.0-alpha.1 · next=0.3.0-rc.1
- 最新 release：dsh-v0.3.0-rc.1（pre-release · 2026-12-12 · 含 breaking 说明）
- 最近 8 个 release 中 5 个含 breaking/迁移关键词——升级前请核对 releases 说明
- rc 兼容信号：latest=0.2.2-rc.5；已探测 11089 个 npm 插件，仅 3479 个声明 engines.dsh（声明率过低，雷达走 v1 API 符号路线）
- DeepSeek 平台：DeepSeek-V3 ★105,026 · v1.0.0；DeepSeek-R1 ★92,086 · v1.0.0；awesome-deepseek-integration ★40,187；DeepInfer ★28,030；dsh-superagent-prototype ★25,471；DeepSeek-Coder ★24,428；DeepSeek-OCR ★24,250；Janus ★17,774
- 详见站点「动态」页：https://dsh-insights.com/dynamics/

## 增长与榜单

| 仓库 | ★ | npm | 中/双语 |
|---|---|---|---|
| Ebony-Vinyl/dsh-our-free-model | 98009 | ✓ | ✓ |
| alchaincyf/nuwa-skill | 40387 | — | ✓ |
| alchaincyf/huashu-design | 32216 | — | ✓ |
| kingcharleslzy-ai/dsh-purge | 17714 | ✓ | ✓ |
| YuJunZhiXue/dsh-purge | 15339 | ✓ | ✓ |
| dsh-market/dsh-market | 14659 | ✓ | ✓ |
| superdesigndev/treg | 10871 | — | — |
| zhu1090093659/dsh-web | 10804 | ✓ | ✓ |

### 周下载 Top 10（已发布样本）

- helloHub1212/dsh-windows-mcp：**692949**/周
- ranxianglei/billion-context：**685872**/周
- sunyuhuirong/deepseek-account：**616302**/周
- WNLUO/dsh-mobile-plugin：**340198**/周
- drscrewdriver/dsh-windows-parallel-mcp：**174673**/周
- dsh-market/dsh-market：**169319**/周
- cheso-ai-platform/dsh-cheso-design：**150720**/周
- drscrewdriver/dsh-llm-openai-completions：**144464**/周
- drscrewdriver/dsh-browser-cdp：**121196**/周
- bowenliang123/dsh-context：**106737**/周

### 仓库领先、尚未发布 Top 5（作者已改版本号，npm 上还没有）

- kingcharleslzy-ai/dsh-purge：仓库 1.6.69 → npm 0.0.0-stage
- YuJunZhiXue/dsh-purge：仓库 1.3.3 → npm 0.0.0-stage
- zhu1090093659/dsh-web：仓库 0.1.1 → npm 0.0.1
- GanyuanRan/Aegis：仓库 2.9.6 → npm 0.1.0
- theBigGavin/marketingdashboard：仓库 1.4.0 → npm 0.1.0

### npm 领先仓库 Top 5（发布版比默认分支 package.json 新）

- dsh-market/dsh-market：仓库 1.43.0 → npm 1.88.1
- elysia395/dsh-wallpaper-engine：仓库 0.7.0 → npm 1.5.4
- MeteorNOX/DeepSeek-Balance-Whale-Widget：仓库 0.2.10 → npm 0.4.2
- bowenliang123/dsh-context：仓库 0.42.0 → npm 0.95.0
- liustack/modlens：仓库 3.25.4 → npm 3.28.1

## 信号与观察（启发式）

- 质量两级分化仍在：A 级 1075 个 vs D 级 4007 个（C 级是主体 13075），生态"能跑但文档/发布不齐"的中段插件占比最高。
- 功能分类上「其它」最拥挤（10547 个），「文件浏览/预览」紧随其后——新插件建议差异化而非堆同质功能。
- 68 个插件没有 README、17458 个未发布 npm：这是最容易的"入门级改进"，也最影响被收录。
- curated 收录仍集中于少数头部（1139/31887），未收录中不少质量 A/B —— 详见站内「优质未收录」榜。
- 本周新增 16370 / 消失 0，见文末「本周快照 Diff」。

## 优质未收录 · 建议收录（Top 8，供作者与目录维护者）

- BillCx330/dsh-plugin-notify-sounds（A，★42，周下载 541）
- zhz8888/dsh-android-emulator-helper（A，★2，周下载 364）
- zhz8888/dsh-ios-simulator-helper（A，★3，周下载 298）
- REALOIYO/dsh-qwenwork-connector（A，★6，周下载 255）
- railgun20001/dsh-session-row-actions（A，★0，周下载 153）
- liuhange789/dsh-toolgate-plus（A，★0，周下载 149）
- REALOIYO/dsh-deepai-connector（A，★1，周下载 177）
- factyy163/dsh-theme-paper-warm（A，★0，周下载 162）

## 本期动作 & 社区行动

- 我们持续在做的：质量分级/打分明细/收录渠道矩阵/LLM 能力标注/每插件"致作者的信"；人工点评种子 5 条待校对。
- 给插件作者：站内可看自己与同类差距；想上榜就补 README/中文文档/npm 发布/进目录——每少一条扣分就离 A 近一步。
- 给 dsh 官方/社区：如果你希望某类能力得到生态补足或某插件进入官方视野，欢迎到仓库 issue 提需求；数据与管线完全开源可复核。

---

## 本周快照 Diff（基线 2026-10-15）

- 当前权威插件：**31887**（基线 15517 · 2026-10-15）
- 新增 16370 · 消失 0

### 新增（Top 15，按 ★）
- alchaincyf/nuwa-skill ★40387
- alchaincyf/huashu-design ★32216
- kingcharleslzy-ai/dsh-purge ★17714 (npm ✓)
- QingYunA/answer-me-with-html ★6955
- Minglink/dsh-jailbreak-workflow ★2768
- oneclickvirt/ecs ★2585 (npm ✓)
- Ebony-Vinyl/EAC-design-world ★2131 (npm ✓)
- woniuniuniu/dsh-media-desk ★1928
- CallMeGuLab/dsh-purge-safe ★1602
- c1overzz/dsh-bili-scroll ★1517 (npm ✓)
- op7418/dsh-guizang-design ★1257 (npm ✓)
- ZSeven-W/dsh-game-studio ★1225 (npm ✓)
- Alice-Marx/dsh-model-router ★1037 (npm ✓)
- kingcharleslzy-ai/DSH-Spicy ★1008
- keli-wen/agy-staff ★969

### star 涨幅榜（同基线）
- Ebony-Vinyl/dsh-our-free-model：8876 → 98009（+89133）
- YuJunZhiXue/dsh-purge：4584 → 15339（+10755）
- elysia395/dsh-wallpaper-engine：1020 → 9517（+8497）
- dsh-market/dsh-market：6169 → 14659（+8490）
- mmparko/dsh-purge：0 → 7033（+7033）
- T-Auto/dsh-ops：371 → 6264（+5893）
- superdesigndev/treg：4986 → 10871（+5885）
- liguobao/ds-harness-remote：308 → 4600（+4292）
- ranxianglei/billion-context：901 → 5170（+4269）
- bowenliang123/dsh-context：1995 → 5791（+3796）

---

> 数据来源：GitHub 公开元数据 + npm registry；评估为启发式（非安全审计）。完整数据集 data/plugins.jsonl / csv，站点 https://dsh-insights.com/
> 周报与"致作者的信"由 DSH Insights 自动生成，欢迎转载（保留出处即可）。
