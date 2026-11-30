# DSH 插件生态周报 · 2026-W48（2026/11/23～2026/11/29）

> 数据快照 2026-11-30 · 由 DSH Insights（DeepSeek Harness 全景观察站 · dsh-insights.com）自动整理 · 开源：[dsh-insights](https://github.com/ice5kysl/dsh-insights)

## 编者按

- **头部转化能力拉开差距**：Ebony-Vinyl/dsh-our-free-model 从 8876 涨至 90667 且已发布，说明高星项目能把曝光转成可安装资产，并与未发布高星项目形成分水岭。
- **高星未发布是明显缺口**：alchaincyf 的 nuwa-skill（39325 星）与 huashu-design（31237 星）均 npm:false，作者又进入 newAuthors，意味着新作者先靠话题获星，但安装链路尚未闭合。
- **同名清理论插件开始拥挤**：YuJunZhiXue/dsh-purge 升至 15339、mmparko/dsh-purge 从 0 到 6251，kingcharleslzy-ai/dsh-purge 新增 13761，用户选择成本和维护分化会同步上升。
- **breaking 集中在前沿能力**：dsh-v0.2.3-alpha.3 加入语音输入云端识别、alpha.1 支持 Git 仓库作为插件来源，功能放开越明显，兼容诊断和安全审查越应前置。
- **高分零曝光值得提前卡位**：SenmuuuuW/dsh-whale-report 得分100、omdsh-dev/DSH-better-sidebar 等95但 stars 0，说明评分可先于流量暴露低曝光工具，编辑和作者都应关注其后续转化。
本周基调：新增供给与头部虹吸并行，未发布高星项目和 breaking 前沿能力共同放大“先诊断、再安装”的需求。

## 本周洞察

- Ebony-Vinyl/dsh-our-free-model 从 8876 升至 90667，Ebony-Vinyl 同时进入 newAuthors，说明头部爆款能把新作者直接推入生态中心，但也会加剧流量向单一项目集中。
- alchaincyf 以 nuwa-skill（39325 星）和 huashu-design（31237 星）进入新增榜且均 npm:false，表明“高星未发布”是新作者冷启动的典型路径，后续能否发布 npm 将决定其生态留存。
- dsh-v0.2.3-alpha.3 和 alpha.1 均标记 breaking，分别引入语音输入云端识别与 Git 仓库插件来源，意味着前沿能力开放会同步抬高插件兼容、权限与安全审查门槛。
- gems 中 SenmuuuuW/dsh-whale-report 得分100、stars 0，说明评分能发现零曝光优质工具；crashTop 里 dsh-workspace-kit 出现 module-missing（count 1），则提示低曝光工具也要先补齐依赖完整性。

## 行动建议

- **给插件用户**：升级 dsh-v0.2.3-alpha.3 前先用 dsh-why 诊断当前插件组合，重点排查 module-missing（如 dsh-workspace-kit），再决定是否启用语音输入云端识别。
- **给插件用户**：优先试用 gems 中高分的 dsh-whale-report（100）、dsh-cost-meter（95）等零曝光工具，但先确认依赖完整；侧栏需求可对比 DSH-better-sidebar。
- **给插件作者**：高星未发布作者如 alchaincyf 应尽快把 nuwa-skill、huashu-design 发布到 npm，并声明 engines.dsh，避免流量停在收藏层。
- **给插件作者**：同名 dsh-purge 竞争已拥挤，kingcharleslzy-ai、YuJunZhiXue、mmparko 需用差异化定位和兼容声明区分；可参考 gems 的侧栏、成本、状态方向补齐依赖完整性。

> 深度分析见《DSH 生态洞察》长报告：https://dsh-insights.com/insights/?utm_source=weekly&utm_medium=site

## 本期速览

- 权威插件 **29057** 个（通过 dsh.bundle manifest 校验；另有 7418 个被拒/噪声分桶）
- 近 7 天活跃 9.6%（30 天 43.6%）· 可过收录门禁（仓库≥1天）98%
- npm 发布率 44.8%（已发布 13029 / 版本滞后 6329）
- 中英/双语文档率 47.9% · 平均质量分 73.7（S+A 4.7%）
- curated 收录覆盖 3.9%（1136 个已进 awesome/imsai）
- npm 周下载样本 Top 15 合计 7384200
- LLM 能力标注进度：1823/29057

## 官方动态（dsh × DeepSeek 平台）

- dsh 官方仓库 ★288,839 · 最近 push 2026-11-28
- npm dist-tags：next=0.2.2-rc.5 · latest=0.2.2-rc.5 · alpha=0.2.3-alpha.3
- 最新 release：dsh-v0.2.3-alpha.3（pre-release · 2026-11-28 · 含 breaking 说明）
- 最近 8 个 release 中 4 个含 breaking/迁移关键词——升级前请核对 releases 说明
- rc 兼容信号：latest=0.2.2-rc.5；已探测 9883 个 npm 插件，仅 2759 个声明 engines.dsh（声明率过低，雷达走 v1 API 符号路线）
- DeepSeek 平台：DeepSeek-V3 ★104,945 · v1.0.0；DeepSeek-R1 ★92,058 · v1.0.0；awesome-deepseek-integration ★40,080；DeepInfer ★26,447；dsh-superagent-prototype ★24,831；DeepSeek-Coder ★24,413；DeepSeek-OCR ★24,203；Janus ★17,776
- 详见站点「动态」页：https://dsh-insights.com/dynamics/

## 增长与榜单

| 仓库 | ★ | npm | 中/双语 |
|---|---|---|---|
| Ebony-Vinyl/dsh-our-free-model | 90667 | ✓ | ✓ |
| alchaincyf/nuwa-skill | 39325 | — | ✓ |
| alchaincyf/huashu-design | 31237 | — | ✓ |
| YuJunZhiXue/dsh-purge | 15339 | ✓ | ✓ |
| dsh-market/dsh-market | 13802 | ✓ | ✓ |
| kingcharleslzy-ai/dsh-purge | 13761 | — | ✓ |
| zhu1090093659/dsh-web | 10687 | ✓ | ✓ |
| superdesigndev/treg | 9919 | — | — |

### 周下载 Top 10（已发布样本）

- sunyuhuirong/deepseek-account：**588930**/周
- ranxianglei/billion-context：**547867**/周
- WNLUO/dsh-mobile-plugin：**314648**/周
- dsh-market/dsh-market：**245880**/周
- flymysql/dsh-remote：**148499**/周
- lijiaqi-AI-Product-Manager/dsh-agent-compare：**115282**/周
- bowenliang123/dsh-context：**106193**/周
- JHboy203/dsh-plugin-catalog：**81409**/周
- drscrewdriver/dsh-prime-memory：**71869**/周
- omdsh-dev/DSH-better-sidebar：**70165**/周

### 仓库领先、尚未发布 Top 5（作者已改版本号，npm 上还没有）

- YuJunZhiXue/dsh-purge：仓库 1.3.3 → npm 0.0.0-stage
- zhu1090093659/dsh-web：仓库 0.1.1 → npm 0.0.1
- GanyuanRan/Aegis：仓库 2.9.6 → npm 0.1.0
- adoresever/graph-memory：仓库 1.6.0-beta.13 → npm 1.5.8
- sandbaseai/sandbase-harness：仓库 0.3.8 → npm 0.0.1

### npm 领先仓库 Top 5（发布版比默认分支 package.json 新）

- dsh-market/dsh-market：仓库 1.43.0 → npm 1.85.1
- elysia395/dsh-wallpaper-engine：仓库 0.7.0 → npm 1.4.3
- MeteorNOX/DeepSeek-Balance-Whale-Widget：仓库 0.2.10 → npm 0.4.2
- bowenliang123/dsh-context：仓库 0.42.0 → npm 0.88.0
- ranxianglei/billion-context：仓库 0.1.131 → npm 0.1.184

## 信号与观察（启发式）

- 质量两级分化仍在：A 级 1113 个 vs D 级 3430 个（C 级是主体 11411），生态"能跑但文档/发布不齐"的中段插件占比最高。
- 功能分类上「其它」最拥挤（9627 个），「文件浏览/预览」紧随其后——新插件建议差异化而非堆同质功能。
- 66 个插件没有 README、16028 个未发布 npm：这是最容易的"入门级改进"，也最影响被收录。
- curated 收录仍集中于少数头部（1136/29057），未收录中不少质量 A/B —— 详见站内「优质未收录」榜。
- 本周新增 13540 / 消失 0，见文末「本周快照 Diff」。

## 优质未收录 · 建议收录（Top 8，供作者与目录维护者）

- BillCx330/dsh-plugin-notify-sounds（A，★41，周下载 1187）
- zhz8888/dsh-android-emulator-helper（A，★2，周下载 528）
- zhz8888/dsh-ios-simulator-helper（A，★3，周下载 390）
- zhuweiyou/dsh-holdem（A，★1，周下载 128）
- REALOIYO/dsh-qwenwork-connector（A，★5，周下载 338）
- railgun20001/dsh-session-row-actions（A，★0，周下载 207）
- xymy666/dsh-cache-probe（A，★0，周下载 239）
- xiaoxin3309/dsh-backup-rescue（A，★0，周下载 126）

## 本期动作 & 社区行动

- 我们持续在做的：质量分级/打分明细/收录渠道矩阵/LLM 能力标注/每插件"致作者的信"；人工点评种子 5 条待校对。
- 给插件作者：站内可看自己与同类差距；想上榜就补 README/中文文档/npm 发布/进目录——每少一条扣分就离 A 近一步。
- 给 dsh 官方/社区：如果你希望某类能力得到生态补足或某插件进入官方视野，欢迎到仓库 issue 提需求；数据与管线完全开源可复核。

---

## 本周快照 Diff（基线 2026-10-15）

- 当前权威插件：**29057**（基线 15517 · 2026-10-15）
- 新增 13540 · 消失 0

### 新增（Top 15，按 ★）
- alchaincyf/nuwa-skill ★39325
- alchaincyf/huashu-design ★31237
- kingcharleslzy-ai/dsh-purge ★13761
- QingYunA/answer-me-with-html ★6716
- oneclickvirt/ecs ★2522 (npm ✓)
- Ebony-Vinyl/EAC-design-world ★1965 (npm ✓)
- woniuniuniu/dsh-media-desk ★1776
- c1overzz/dsh-bili-scroll ★1484 (npm ✓)
- Minglink/dsh-jailbreak-workflow ★1311
- CallMeGuLab/dsh-purge-safe ★1189
- op7418/dsh-guizang-design ★1112 (npm ✓)
- Alice-Marx/dsh-model-router ★1025 (npm ✓)
- ZSeven-W/dsh-game-studio ★1009 (npm ✓)
- keli-wen/agy-staff ★943
- 6shenhonghong9/dsh-startup-screen ★888

### star 涨幅榜（同基线）
- Ebony-Vinyl/dsh-our-free-model：8876 → 90667（+81791）
- YuJunZhiXue/dsh-purge：4584 → 15339（+10755）
- dsh-market/dsh-market：6169 → 13802（+7633）
- elysia395/dsh-wallpaper-engine：1020 → 8437（+7417）
- mmparko/dsh-purge：0 → 6251（+6251）
- T-Auto/dsh-ops：371 → 6073（+5702）
- superdesigndev/treg：4986 → 9919（+4933）
- ranxianglei/billion-context：901 → 5170（+4269）
- liguobao/ds-harness-remote：308 → 3996（+3688）
- bowenliang123/dsh-context：1995 → 5604（+3609）

---

> 数据来源：GitHub 公开元数据 + npm registry；评估为启发式（非安全审计）。完整数据集 data/plugins.jsonl / csv，站点 https://dsh-insights.com/
> 周报与"致作者的信"由 DSH Insights 自动生成，欢迎转载（保留出处即可）。
