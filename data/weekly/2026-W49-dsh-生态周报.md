# DSH 插件生态周报 · 2026-W49（2026/11/30～2026/12/06）

> 数据快照 2026-12-07 · 由 DSH Insights（DeepSeek Harness 全景观察站 · dsh-insights.com）自动整理 · 开源：[dsh-insights](https://github.com/ice5kysl/dsh-insights)

## 编者按

- **头部虹吸正在加速**：Ebony-Vinyl/dsh-our-free-model 从 8876 涨到 95299，dsh-market/dsh-market 从 6169 到 14271，流量与安装入口同步向头部集中，长尾插件需要更清晰的差异化场景。
- **新作者用未发布资产抢位**：alchaincyf 的 nuwa-skill（39885）和 huashu-design（31753）均为 npm:false，热度先于分发，安装转化存在断层。
- **同名清理插件进入分层竞争**：kingcharleslzy-ai/dsh-purge 15923 已发布，YuJunZhiXue/dsh-purge 从 4584 到 15339，mmparko/dsh-purge 从 0 到 6644，用户选择将更依赖来源与版本辨识。
- **连续 breaking 抬高兼容成本**：dsh-v0.2.3-alpha.4（2026-12-05）引入实验性 Environment 插件，alpha.3（2026-11-28）加入语音输入，升级窗口需要更谨慎的插件组合检查。
本周基调：热度向头部与市场入口集中，但发布状态和兼容性正在成为真正的分水岭。

## 本周洞察

- risers 显示 Ebony-Vinyl/dsh-our-free-model 从 8876 涨到 95299，dsh-market/dsh-market 从 6169 到 14271，头部项目与市场入口同时放大，意味着用户发现路径更依赖榜单和市场曝光。
- newAuthors 中 alchaincyf 的 nuwa-skill（39885）与 huashu-design（31753）均未发布 npm，而 kingcharleslzy-ai/dsh-purge（15923）已发布，说明新作者能靠内容快速出圈，但未发 npm 会卡住实际安装转化。
- gems 中 omdsh-dev/DSH-better-sidebar、NanmiCoder/dsh-agent-teams、Han-1413141/dsh-cost-meter 等 5 个项目均为 0 星/95 分，说明高评分早期项目尚未被星标发现，生态存在评分与知名度错配。
- crashTop 的 module-missing 仅 dsh-workspace-kit 出现 1 次，@wishp3/dsh-cite 与 dsh-token-usage 计数为 0，意味着模块缺失仍是可定位的兼容问题，但当前样本极低，不宜过度归因。

## 行动建议

- **给插件用户**：升级 dsh-v0.2.3-alpha.4 前先隔离依赖 SSH 或远端工具执行的插件并备份配置，再小范围启用实验性 Environment，避免生产环境直接切换。
- **给插件用户**：安装 dsh-purge 时核对作者与发布状态：kingcharleslzy-ai/dsh-purge（15923）与 YuJunZhiXue/dsh-purge（15339）同名不同源，先确认版本来源再装。
- **给插件作者**：未发 npm 的高星作者应尽快补齐发布链路：alchaincyf 的 nuwa-skill（39885）和 huashu-design（31753）仍为 npm:false，先让用户可安装，否则热度难转化。
- **给插件作者**：新作者可参考 gems 的差异化方向：omdsh-dev/DSH-better-sidebar、NanmiCoder/dsh-agent-teams、Han-1413141/dsh-cost-meter 等 95 分但 0 星，优先补齐示例与兼容声明，争取被市场发现。

> 深度分析见《DSH 生态洞察》长报告：https://dsh-insights.com/insights/?utm_source=weekly&utm_medium=site

## 本期速览

- 权威插件 **30467** 个（通过 dsh.bundle manifest 校验；另有 7594 个被拒/噪声分桶）
- 近 7 天活跃 8.1%（30 天 37.7%）· 可过收录门禁（仓库≥1天）98%
- npm 发布率 45%（已发布 13718 / 版本滞后 6514）
- 中英/双语文档率 47.8% · 平均质量分 73.4（S+A 4.3%）
- curated 收录覆盖 3.8%（1144 个已进 awesome/imsai）
- npm 周下载样本 Top 15 合计 18116301
- LLM 能力标注进度：1823/30467

## 官方动态（dsh × DeepSeek 平台）

- dsh 官方仓库 ★291,658 · 最近 push 2026-12-05
- npm dist-tags：next=0.2.2-rc.5 · latest=0.2.2-rc.5 · alpha=0.2.3-alpha.4
- 最新 release：dsh-v0.2.3-alpha.4（pre-release · 2026-12-05 · 含 breaking 说明）
- 最近 8 个 release 中 4 个含 breaking/迁移关键词——升级前请核对 releases 说明
- rc 兼容信号：latest=0.2.2-rc.5；已探测 10529 个 npm 插件，仅 3136 个声明 engines.dsh（声明率过低，雷达走 v1 API 符号路线）
- DeepSeek 平台：DeepSeek-V3 ★104,977 · v1.0.0；DeepSeek-R1 ★92,066 · v1.0.0；awesome-deepseek-integration ★40,139；DeepInfer ★27,845；dsh-superagent-prototype ★25,239；DeepSeek-Coder ★24,418；DeepSeek-OCR ★24,220；Janus ★17,772
- 详见站点「动态」页：https://dsh-insights.com/dynamics/

## 增长与榜单

| 仓库 | ★ | npm | 中/双语 |
|---|---|---|---|
| Ebony-Vinyl/dsh-our-free-model | 95299 | ✓ | ✓ |
| alchaincyf/nuwa-skill | 39885 | — | ✓ |
| alchaincyf/huashu-design | 31753 | — | ✓ |
| kingcharleslzy-ai/dsh-purge | 15923 | ✓ | ✓ |
| YuJunZhiXue/dsh-purge | 15339 | ✓ | ✓ |
| dsh-market/dsh-market | 14271 | ✓ | ✓ |
| zhu1090093659/dsh-web | 10752 | ✓ | ✓ |
| superdesigndev/treg | 10450 | — | — |

### 周下载 Top 10（已发布样本）

- WNLUO/dsh-mobile-plugin：**10560412**/周
- ranxianglei/billion-context：**1107899**/周
- sunyuhuirong/deepseek-account：**521402**/周
- dsh-market/dsh-market：**201430**/周
- flymysql/dsh-remote：**177364**/周
- drscrewdriver/dsh-browser-cdp：**129243**/周
- lijiaqi-AI-Product-Manager/dsh-agent-compare：**112982**/周
- bowenliang123/dsh-context：**101243**/周
- JHboy203/dsh-plugin-catalog：**79431**/周
- drscrewdriver/dsh-windows-parallel-mcp：**78015**/周

### 仓库领先、尚未发布 Top 5（作者已改版本号，npm 上还没有）

- kingcharleslzy-ai/dsh-purge：仓库 1.6.69 → npm 0.0.0-stage
- YuJunZhiXue/dsh-purge：仓库 1.3.3 → npm 0.0.0-stage
- zhu1090093659/dsh-web：仓库 0.1.1 → npm 0.0.1
- GanyuanRan/Aegis：仓库 2.9.6 → npm 0.1.0
- adoresever/graph-memory：仓库 1.6.0-beta.13 → npm 1.5.8

### npm 领先仓库 Top 5（发布版比默认分支 package.json 新）

- dsh-market/dsh-market：仓库 1.43.0 → npm 1.86.1
- elysia395/dsh-wallpaper-engine：仓库 0.7.0 → npm 1.5.2
- MeteorNOX/DeepSeek-Balance-Whale-Widget：仓库 0.2.10 → npm 0.4.2
- bowenliang123/dsh-context：仓库 0.42.0 → npm 0.91.0
- ranxianglei/billion-context：仓库 0.1.131 → npm 0.1.184

## 信号与观察（启发式）

- 质量两级分化仍在：A 级 1095 个 vs D 级 3703 个（C 级是主体 12237），生态"能跑但文档/发布不齐"的中段插件占比最高。
- 功能分类上「其它」最拥挤（10069 个），「文件浏览/预览」紧随其后——新插件建议差异化而非堆同质功能。
- 67 个插件没有 README、16749 个未发布 npm：这是最容易的"入门级改进"，也最影响被收录。
- curated 收录仍集中于少数头部（1144/30467），未收录中不少质量 A/B —— 详见站内「优质未收录」榜。
- 本周新增 14950 / 消失 0，见文末「本周快照 Diff」。

## 优质未收录 · 建议收录（Top 8，供作者与目录维护者）

- BillCx330/dsh-plugin-notify-sounds（A，★41，周下载 654）
- zhz8888/dsh-android-emulator-helper（A，★2，周下载 528）
- zhz8888/dsh-ios-simulator-helper（A，★3，周下载 390）
- REALOIYO/dsh-qwenwork-connector（A，★6，周下载 239）
- railgun20001/dsh-session-row-actions（A，★0，周下载 151）
- liuhange789/dsh-toolgate-plus（A，★0，周下载 159）
- REALOIYO/dsh-deepai-connector（A，★1，周下载 169）
- tianweichao/dsh-learnharness（A，★0，周下载 156）

## 本期动作 & 社区行动

- 我们持续在做的：质量分级/打分明细/收录渠道矩阵/LLM 能力标注/每插件"致作者的信"；人工点评种子 5 条待校对。
- 给插件作者：站内可看自己与同类差距；想上榜就补 README/中文文档/npm 发布/进目录——每少一条扣分就离 A 近一步。
- 给 dsh 官方/社区：如果你希望某类能力得到生态补足或某插件进入官方视野，欢迎到仓库 issue 提需求；数据与管线完全开源可复核。

---

## 本周快照 Diff（基线 2026-10-15）

- 当前权威插件：**30467**（基线 15517 · 2026-10-15）
- 新增 14950 · 消失 0

### 新增（Top 15，按 ★）
- alchaincyf/nuwa-skill ★39885
- alchaincyf/huashu-design ★31753
- kingcharleslzy-ai/dsh-purge ★15923 (npm ✓)
- QingYunA/answer-me-with-html ★6867
- oneclickvirt/ecs ★2560 (npm ✓)
- Ebony-Vinyl/EAC-design-world ★2048 (npm ✓)
- woniuniuniu/dsh-media-desk ★1874
- Minglink/dsh-jailbreak-workflow ★1844
- c1overzz/dsh-bili-scroll ★1506 (npm ✓)
- CallMeGuLab/dsh-purge-safe ★1447
- op7418/dsh-guizang-design ★1214 (npm ✓)
- ZSeven-W/dsh-game-studio ★1165 (npm ✓)
- Alice-Marx/dsh-model-router ★1037 (npm ✓)
- keli-wen/agy-staff ★959
- 6shenhonghong9/dsh-startup-screen ★908

### star 涨幅榜（同基线）
- Ebony-Vinyl/dsh-our-free-model：8876 → 95299（+86423）
- YuJunZhiXue/dsh-purge：4584 → 15339（+10755）
- dsh-market/dsh-market：6169 → 14271（+8102）
- elysia395/dsh-wallpaper-engine：1020 → 9006（+7986）
- mmparko/dsh-purge：0 → 6644（+6644）
- T-Auto/dsh-ops：371 → 6155（+5784）
- superdesigndev/treg：4986 → 10450（+5464）
- ranxianglei/billion-context：901 → 5170（+4269）
- liguobao/ds-harness-remote：308 → 4284（+3976）
- bowenliang123/dsh-context：1995 → 5676（+3681）

---

> 数据来源：GitHub 公开元数据 + npm registry；评估为启发式（非安全审计）。完整数据集 data/plugins.jsonl / csv，站点 https://dsh-insights.com/
> 周报与"致作者的信"由 DSH Insights 自动生成，欢迎转载（保留出处即可）。
