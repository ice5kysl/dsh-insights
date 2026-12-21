# DSH 插件生态周报 · 2026-W51（2026/12/14～2026/12/20）

> 数据快照 2026-12-21 · 由 DSH Insights（DeepSeek Harness 全景观察站 · dsh-insights.com）自动整理 · 开源：[dsh-insights](https://github.com/ice5kysl/dsh-insights)

## 编者按

- **高星未发是明显断层**：alchaincyf 的 nuwa-skill（40888 stars）与 huashu-design（32603 stars）均 npm:false，热度已跑在分发前；newAuthors 同时出现 alchaincyf、QingYunA、Minglink，说明本周新增注意力集中在尚未完成 npm 落地的项目上。
- **同名 dsh-purge 正在分流**：kingcharleslzy-ai/dsh-purge（20588 stars，已发布）与 YuJunZhiXue/dsh-purge（15339，riser）、mmparko/dsh-purge（7330，from 0）同时出现，生态需要对同名插件做来源辨识。
- **质量信号与星标脱钩**：gems 中 DSH-better-sidebar、dsh-agent-teams、dsh-cost-meter、dsh-dream-skin、dsh-whale-report 均为 score 95、stars 0，说明高分早期插件尚未被星标信号覆盖，需要主动曝光。
- **0.3.0 迭代需先诊断兼容**：dsh-v0.3.0-rc.2（12/14）标记 breaking，随后 rc.3（12/16）与 rc.4（12/17）连续发布且未标 breaking；升级窗口内应先核验插件兼容性。
本周基调：注意力高速涌入新作者与同名项目，质量与发布落地需同步补齐。

## 本周洞察

- breaking 信号集中在 dsh-v0.3.0-rc.2（12/14，breaking:true），而 rc.3 与 rc.4 在 12/16、12/17 连续发布且未标 breaking；这意味着 0.3.0 的升级风险更像阶段性窗口，插件作者应优先针对 rc 系列做兼容回归。
- gems 五个条目 DSH-better-sidebar、dsh-agent-teams、dsh-cost-meter、dsh-dream-skin、dsh-whale-report 全部为 score 95、stars 0；说明本周高质量供给与用户发现之间存在明显错位，榜单不应只看星标。
- risers 中 Ebony-Vinyl/dsh-our-free-model 从 8876 到 100263，dsh-purge 的 YuJunZhiXue 从 4584 到 15339、mmparko 从 0 到 7330；同时 newAuthors 里的 alchaincyf 两个项目 nuwa-skill（40888 stars）与 huashu-design（32603 stars）均 npm:false，说明新作者带来高关注但发布链路未同步。
- crashTop 全部落在 module-missing，dsh-workspace-kit 计数 1，@wishp3/dsh-cite 与 dsh-token-usage 计数 0；当前可定位崩溃线索集中在模块缺失，但样本很低，发布前自检依赖完整性比追逐榜单更实际。

## 行动建议

- **给插件用户**：升级 dsh-v0.3.0-rc 系列前，先用 dsh-why 诊断当前插件组合，重点排查 dsh-workspace-kit 的 module-missing 记录，再决定是否从 rc.2 跟到 rc.3/rc.4。
- **给插件用户**：选插件时把 gems 的 score 95 作为发现入口：DSH-better-sidebar、dsh-agent-teams、dsh-cost-meter、dsh-dream-skin、dsh-whale-report 均 stars 0，可优先试用并按需反馈。
- **给插件作者**：仍未发 npm 的作者优先补齐分发：alchaincyf 的 nuwa-skill（40888 stars）与 huashu-design（32603 stars）均 npm:false，应先完成 npm 发布并声明 engines.dsh。
- **给插件作者**：参考 gems 的品类分布做差异化，避免与 score 95 的 DSH-better-sidebar、dsh-agent-teams、dsh-cost-meter、dsh-dream-skin、dsh-whale-report 正面重复；发布前同时排查 module-missing 依赖问题。

> 深度分析见《DSH 生态洞察》长报告：https://dsh-insights.com/insights/?utm_source=weekly&utm_medium=site

## 本期速览

- 权威插件 **34084** 个（通过 dsh.bundle manifest 校验；另有 7979 个被拒/噪声分桶）
- 近 7 天活跃 13.1%（30 天 32.4%）· 可过收录门禁（仓库≥1天）98.3%
- npm 发布率 45.5%（已发布 15497 / 版本滞后 7169）
- 中英/双语文档率 47.4% · 平均质量分 73.1（S+A 4.1%）
- curated 收录覆盖 3.4%（1161 个已进 awesome/imsai）
- npm 周下载样本 Top 15 合计 12708103
- LLM 能力标注进度：1823/34084

## 官方动态（dsh × DeepSeek 平台）

- dsh 官方仓库 ★298,020 · 最近 push 2026-12-17
- npm dist-tags：alpha=0.3.0-alpha.1 · latest=0.3.0-rc.4 · next=0.3.0-rc.4
- 最新 release：dsh-v0.3.0-rc.4（pre-release · 2026-12-17）
- 最近 8 个 release 中 5 个含 breaking/迁移关键词——升级前请核对 releases 说明
- rc 兼容信号：latest=0.3.0-rc.1；已探测 11680 个 npm 插件，仅 3980 个声明 engines.dsh（声明率过低，雷达走 v1 API 符号路线）
- DeepSeek 平台：DeepSeek-V3 ★105,051 · v1.0.0；DeepSeek-R1 ★92,101 · v1.0.0；awesome-deepseek-integration ★40,225；DeepInfer ★28,174；dsh-superagent-prototype ★25,634；DeepSeek-Coder ★24,438；DeepSeek-OCR ★24,265；Janus ★17,769
- 详见站点「动态」页：https://dsh-insights.com/dynamics/

## 增长与榜单

| 仓库 | ★ | npm | 中/双语 |
|---|---|---|---|
| Ebony-Vinyl/dsh-our-free-model | 100263 | ✓ | ✓ |
| alchaincyf/nuwa-skill | 40888 | — | ✓ |
| alchaincyf/huashu-design | 32603 | — | ✓ |
| kingcharleslzy-ai/dsh-purge | 20588 | ✓ | ✓ |
| YuJunZhiXue/dsh-purge | 15339 | ✓ | ✓ |
| dsh-market/dsh-market | 15158 | ✓ | ✓ |
| superdesigndev/treg | 11167 | — | — |
| zhu1090093659/dsh-web | 10865 | ✓ | ✓ |

### 周下载 Top 10（已发布样本）

- sunyuhuirong/deepseek-account：**725144**/周
- WNLUO/dsh-mobile-plugin：**557698**/周
- dsh-market/dsh-market：**480178**/周
- ranxianglei/billion-context：**386689**/周
- drscrewdriver/dsh-llm-openai-completions：**207429**/周
- bowenliang123/dsh-context：**197499**/周
- flymysql/dsh-remote：**194367**/周
- drscrewdriver/dsh-perm-gate：**169347**/周
- drscrewdriver/dsh-windows-parallel-mcp：**167164**/周
- drscrewdriver/dsh-tidy-display：**165735**/周

### 仓库领先、尚未发布 Top 5（作者已改版本号，npm 上还没有）

- kingcharleslzy-ai/dsh-purge：仓库 1.6.69 → npm 0.0.0-stage
- YuJunZhiXue/dsh-purge：仓库 1.3.3 → npm 0.0.0-stage
- zhu1090093659/dsh-web：仓库 0.1.1 → npm 0.0.1
- GanyuanRan/Aegis：仓库 2.9.6 → npm 0.1.0
- aureth-labs/dsh-aurabot：仓库 2.0.0-beta.38 → npm 1.3.1

### npm 领先仓库 Top 5（发布版比默认分支 package.json 新）

- dsh-market/dsh-market：仓库 1.43.0 → npm 1.88.7
- elysia395/dsh-wallpaper-engine：仓库 0.7.0 → npm 1.5.4
- MeteorNOX/DeepSeek-Balance-Whale-Widget：仓库 0.2.10 → npm 0.4.3
- bowenliang123/dsh-context：仓库 0.42.0 → npm 0.97.0
- liustack/modlens：仓库 3.25.4 → npm 3.28.1

## 信号与观察（启发式）

- 质量两级分化仍在：A 级 1163 个 vs D 级 4220 个（C 级是主体 14104），生态"能跑但文档/发布不齐"的中段插件占比最高。
- 功能分类上「其它」最拥挤（11266 个），「文件浏览/预览」紧随其后——新插件建议差异化而非堆同质功能。
- 71 个插件没有 README、18587 个未发布 npm：这是最容易的"入门级改进"，也最影响被收录。
- curated 收录仍集中于少数头部（1161/34084），未收录中不少质量 A/B —— 详见站内「优质未收录」榜。
- 本周新增 18567 / 消失 0，见文末「本周快照 Diff」。

## 优质未收录 · 建议收录（Top 8，供作者与目录维护者）

- BillCx330/dsh-plugin-notify-sounds（A，★42，周下载 1415）
- zhz8888/dsh-android-emulator-helper（A，★2，周下载 575）
- zhz8888/dsh-ios-simulator-helper（A，★3，周下载 368）
- REALOIYO/dsh-qwenwork-connector（A，★6，周下载 283）
- railgun20001/dsh-session-row-actions（A，★0，周下载 332）
- liuhange789/dsh-toolgate-plus（A，★0，周下载 234）
- REALOIYO/dsh-deepai-connector（A，★1，周下载 167）
- factyy163/dsh-theme-paper-warm（A，★0，周下载 406）

## 本期动作 & 社区行动

- 我们持续在做的：质量分级/打分明细/收录渠道矩阵/LLM 能力标注/每插件"致作者的信"；人工点评种子 5 条待校对。
- 给插件作者：站内可看自己与同类差距；想上榜就补 README/中文文档/npm 发布/进目录——每少一条扣分就离 A 近一步。
- 给 dsh 官方/社区：如果你希望某类能力得到生态补足或某插件进入官方视野，欢迎到仓库 issue 提需求；数据与管线完全开源可复核。

---

## 本周快照 Diff（基线 2026-10-15）

- 当前权威插件：**34084**（基线 15517 · 2026-10-15）
- 新增 18567 · 消失 0

### 新增（Top 15，按 ★）
- alchaincyf/nuwa-skill ★40888
- alchaincyf/huashu-design ★32603
- kingcharleslzy-ai/dsh-purge ★20588 (npm ✓)
- QingYunA/answer-me-with-html ★7055
- Minglink/dsh-jailbreak-workflow ★3018
- oneclickvirt/ecs ★2605 (npm ✓)
- Ebony-Vinyl/EAC-design-world ★2196 (npm ✓)
- woniuniuniu/dsh-media-desk ★1972
- CallMeGuLab/dsh-purge-safe ★1765
- c1overzz/dsh-bili-scroll ★1531 (npm ✓)
- op7418/dsh-guizang-design ★1287 (npm ✓)
- ZSeven-W/dsh-game-studio ★1281 (npm ✓)
- kingcharleslzy-ai/DSH-Spicy ★1184
- ZXEB/dsh-purge ★1062
- Alice-Marx/dsh-model-router ★1038 (npm ✓)

### star 涨幅榜（同基线）
- Ebony-Vinyl/dsh-our-free-model：8876 → 100263（+91387）
- YuJunZhiXue/dsh-purge：4584 → 15339（+10755）
- elysia395/dsh-wallpaper-engine：1020 → 10322（+9302）
- dsh-market/dsh-market：6169 → 15158（+8989）
- mmparko/dsh-purge：0 → 7330（+7330）
- superdesigndev/treg：4986 → 11167（+6181）
- T-Auto/dsh-ops：371 → 6477（+6106）
- liguobao/ds-harness-remote：308 → 4917（+4609）
- ranxianglei/billion-context：901 → 5170（+4269）
- helloHub1212/dsh-windows-mcp：1 → 4001（+4000）

---

> 数据来源：GitHub 公开元数据 + npm registry；评估为启发式（非安全审计）。完整数据集 data/plugins.jsonl / csv，站点 https://dsh-insights.com/
> 周报与"致作者的信"由 DSH Insights 自动生成，欢迎转载（保留出处即可）。
