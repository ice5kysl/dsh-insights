# DSH 插件生态周报 · 2026-W52（2026/12/21～2026/12/27）

> 数据快照 2026-12-28 · 由 DSH Insights（DeepSeek Harness 全景观察站 · dsh-insights.com）自动整理 · 开源：[dsh-insights](https://github.com/ice5kysl/dsh-insights)

## 编者按

- **高星与可用性脱节**：alchaincyf 的 nuwa-skill（41415 星）和 huashu-design（32912 星）都还没有发布到 npm，导致星标榜前五里有两个装不上；编辑视角看，星标已经不能代替“是否已发布”这一门槛。
- **清理插件成集体热点**：kingcharleslzy-ai/dsh-purge 一发布就达到 22418 星，YuJunZhiXue/dsh-purge 从 4584 涨到 15339，mmparko/dsh-purge 从 0 涨到 7585——三个同名仓库在同一周同时上升，说明用户的痛点高度集中，而且还没有公认的优胜者。
- **0.4.0 押注会话资产**：12/23 的 alpha.1 引入辅助模型配置，12/26 又连续发布 rc.1、alpha.3、alpha.2，加入会话全文搜索和长会话时的流畅度改进，并且全部标记为 breaking 变更；想接入模型搜索工具的插件，得先按升级指南适配。
- **评分榜比星标榜可信**：5 个 score 95 的 gems（DSH-better-sidebar、dsh-agent-teams、dsh-cost-meter、dsh-dream-skin、dsh-whale-report）全是 0 星，而下载量头部由 deepseek-account（622686）和 dsh-mobile-plugin（522137）占据；真正质量高的插件需要编辑侧主动推荐，才有曝光机会。
- **故障收敛到缺依赖**：crashTop 的三个签名全都是 module-missing，其中只有 dsh-workspace-kit 有实际计数（count 1），@wishp3/dsh-cite 与 dsh-token-usage 仍为 0；当下该治理的是发布时漏掉依赖，而不是运行时逻辑。
本周基调：热度集中在尚未发布到 npm 的新作者作品和同一类 purge 竞品上，真正可安装的高分供给还只能从评分中发现。

## 本周洞察

- risers 里 Ebony-Vinyl/dsh-our-free-model 从 8876 涨到 102419 并登顶星标榜，同周 kingcharleslzy-ai/dsh-purge（22418 星）、YuJunZhiXue/dsh-purge（4584→15339）、mmparko/dsh-purge（0→7585）三条同名仓库同时上升。含义：同一个场景下多个竞品在同一周同时起量，说明需求是真实的，但还没有标准答案，后进入者仍有差异化空间。
- 5 位新作者 alchaincyf、kingcharleslzy-ai、QingYunA、Minglink、uumit-ai 直接占据 addedTop 前列，其中 alchaincyf 凭 nuwa-skill（41415 星）与 huashu-design（32912 星）拿下两个头部位置。含义：本周的增量供给由新面孔而不是存量作者推动，谁先切入新场景，谁就能集中获得关注。
- 0.4.0 系列在 12/23 的 alpha.1 与 12/26 连续发布的 rc.1、alpha.3、alpha.2 全部标记为 breaking 变更，内容分别是按任务选择模型的辅助模型配置（标题、翻译、时间线、自动审查）和接入模型搜索工具的会话全文搜索。含义：引擎把会话内容变成可检索的资产，依赖标题、时间线流程或想接入搜索工具的插件必须按升级指南迁移。
- gems 中 5 个 score 95 的插件（DSH-better-sidebar、dsh-agent-teams、dsh-cost-meter、dsh-dream-skin、dsh-whale-report）星标全为 0，覆盖侧栏、代理协作、会话管理、状态监控；而 downloadsTop 头部是 deepseek-account（622686）与 dsh-mobile-plugin（522137）。含义：安装量与评分衡量的是两个不同维度，高频入口被工具类插件占据，完成度高的供给藏在细分场景里。

## 行动建议

- **给插件用户**：升级前先用 dsh-why 诊断当前插件组合：dsh-v0.4.0-rc.1、alpha.3、alpha.2 在 12/26 全部标记为 breaking 变更，尤其用到 dsh-workspace-kit 的用户（crashTop 中唯一有实际 module-missing 计数的插件）应先确认依赖完整再升级。
- **给插件用户**：选插件时把“已发布 npm”当作必须满足的条件，nuwa-skill（41415 星）与 huashu-design（32912 星）目前 npm:false 装不上；需要细分能力时，优先查看 5 个 score 95、但星标为 0 的 gems（DSH-better-sidebar、dsh-agent-teams、dsh-cost-meter、dsh-dream-skin、dsh-whale-report）。
- **给插件作者**：发布前核对依赖完整性并声明 engines.dsh：crashTop 三条签名全部是 module-missing，其中 dsh-workspace-kit 已产生实际崩溃；星标高但 npm:false 的仓库（如 alchaincyf 的 nuwa-skill、huashu-design）应尽快发布到 npm，别让星标只停留在仓库页。
- **给插件作者**：参考 gems 找差异化方向：拿 95 分的 0 星插件集中在侧栏与工作区（DSH-better-sidebar）、模型与代理（dsh-agent-teams）、会话管理（dsh-cost-meter）、状态监控（dsh-dream-skin、dsh-whale-report），这些细分领域竞争低；purge 已有三个同名仓库集中出现，不要再跟进。

> 深度分析见《DSH 生态洞察》长报告：https://dsh-insights.com/insights/?utm_source=weekly&utm_medium=site

## 本期速览

- 权威插件 **36136** 个（通过 dsh.bundle manifest 校验；另有 8267 个被拒/噪声分桶）
- 近 7 天活跃 12.3%（30 天 32.3%）· 可过收录门禁（仓库≥1天）98.4%
- npm 发布率 45.5%（已发布 16438 / 版本滞后 7446）
- 中英/双语文档率 47.1% · 平均质量分 73.1（S+A 4.1%）
- curated 收录覆盖 3.2%（1166 个已进 awesome/imsai）
- npm 周下载样本 Top 15 合计 11315689
- LLM 能力标注进度：1823/36136

## 官方动态（dsh × DeepSeek 平台）

- dsh 官方仓库 ★301,235 · 最近 push 2026-12-26
- npm dist-tags：latest=0.4.0-rc.1 · alpha=0.4.0-alpha.3 · next=0.4.0-rc.1 · stage=0.0.0-stage.1
- 最新 release：dsh-v0.4.0-rc.1（pre-release · 2026-12-26 · 含 breaking 说明）
- 最近 8 个 release 中 5 个含 breaking/迁移关键词——升级前请核对 releases 说明
- rc 兼容信号：latest=0.3.0-rc.4；已探测 12542 个 npm 插件，仅 4706 个声明 engines.dsh（声明率过低，雷达走 v1 API 符号路线）
- DeepSeek 平台：DeepSeek-V3 ★105,071 · v1.0.0；DeepSeek-R1 ★92,113 · v1.0.0；awesome-deepseek-integration ★40,276；DeepInfer ★28,268；dsh-superagent-prototype ★25,818；DeepSeek-Coder ★24,440；DeepSeek-OCR ★24,284；Janus ★17,768
- 详见站点「动态」页：https://dsh-insights.com/dynamics/

## 增长与榜单

| 仓库 | ★ | npm | 中/双语 |
|---|---|---|---|
| Ebony-Vinyl/dsh-our-free-model | 102419 | ✓ | ✓ |
| alchaincyf/nuwa-skill | 41415 | — | ✓ |
| alchaincyf/huashu-design | 32912 | — | ✓ |
| kingcharleslzy-ai/dsh-purge | 22418 | ✓ | ✓ |
| dsh-market/dsh-market | 15600 | ✓ | ✓ |
| YuJunZhiXue/dsh-purge | 15339 | ✓ | ✓ |
| superdesigndev/treg | 11338 | — | — |
| elysia395/dsh-wallpaper-engine | 11105 | ✓ | — |

### 周下载 Top 10（已发布样本）

- sunyuhuirong/deepseek-account：**622686**/周
- WNLUO/dsh-mobile-plugin：**522137**/周
- dsh-market/dsh-market：**339570**/周
- ranxianglei/billion-context：**325668**/周
- cheso-ai-platform/dsh-cheso-ppt：**202048**/周
- cheso-ai-platform/dsh-cheso-poster：**201975**/周
- cheso-ai-platform/dsh-cheso-image：**201951**/周
- cheso-ai-platform/dsh-cheso-video：**201894**/周
- flymysql/dsh-remote：**184363**/周
- cheso-ai-platform/dsh-cheso-translate：**172942**/周

### 仓库领先、尚未发布 Top 5（作者已改版本号，npm 上还没有）

- kingcharleslzy-ai/dsh-purge：仓库 1.6.69 → npm 0.0.0-stage
- YuJunZhiXue/dsh-purge：仓库 1.3.3 → npm 0.0.0-stage
- zhu1090093659/dsh-web：仓库 0.1.1 → npm 0.0.1
- GanyuanRan/Aegis：仓库 2.9.6 → npm 0.1.0
- aureth-labs/dsh-aurabot：仓库 2.0.0-beta.38 → npm 1.3.1

### npm 领先仓库 Top 5（发布版比默认分支 package.json 新）

- dsh-market/dsh-market：仓库 1.43.0 → npm 1.89.1
- elysia395/dsh-wallpaper-engine：仓库 0.7.0 → npm 1.5.6
- MeteorNOX/DeepSeek-Balance-Whale-Widget：仓库 0.2.10 → npm 0.4.3
- bowenliang123/dsh-context：仓库 0.42.0 → npm 0.101.1
- liguobao/ds-harness-remote：仓库 0.4.9 → npm 0.6.13

## 信号与观察（启发式）

- 质量两级分化仍在：A 级 1259 个 vs D 级 4442 个（C 级是主体 15136），生态"能跑但文档/发布不齐"的中段插件占比最高。
- 功能分类上「其它」最拥挤（11830 个），「文件浏览/预览」紧随其后——新插件建议差异化而非堆同质功能。
- 77 个插件没有 README、19698 个未发布 npm：这是最容易的"入门级改进"，也最影响被收录。
- curated 收录仍集中于少数头部（1166/36136），未收录中不少质量 A/B —— 详见站内「优质未收录」榜。
- 本周新增 20619 / 消失 0，见文末「本周快照 Diff」。

## 优质未收录 · 建议收录（Top 8，供作者与目录维护者）

- BillCx330/dsh-plugin-notify-sounds（A，★44，周下载 769）
- zhz8888/dsh-android-emulator-helper（A，★2，周下载 390）
- REALOIYO/dsh-qwenwork-connector（A，★7，周下载 227）
- railgun20001/dsh-session-row-actions（A，★0，周下载 157）
- REALOIYO/dsh-deepai-connector（A，★1，周下载 99）
- factyy163/dsh-theme-paper-warm（A，★0，周下载 178）
- Witty-Ming/dsh-pin-workspaces（A，★0，周下载 147）
- TanHonN/dsh-easy-prompt（A，★0，周下载 157）

## 本期动作 & 社区行动

- 我们持续在做的：质量分级/打分明细/收录渠道矩阵/LLM 能力标注/每插件"致作者的信"；人工点评种子 5 条待校对。
- 给插件作者：站内可看自己与同类差距；想上榜就补 README/中文文档/npm 发布/进目录——每少一条扣分就离 A 近一步。
- 给 dsh 官方/社区：如果你希望某类能力得到生态补足或某插件进入官方视野，欢迎到仓库 issue 提需求；数据与管线完全开源可复核。

---

## 本周快照 Diff（基线 2026-10-15）

- 当前权威插件：**36136**（基线 15517 · 2026-10-15）
- 新增 20619 · 消失 0

### 新增（Top 15，按 ★）
- alchaincyf/nuwa-skill ★41415
- alchaincyf/huashu-design ★32912
- kingcharleslzy-ai/dsh-purge ★22418 (npm ✓)
- QingYunA/answer-me-with-html ★7141
- Minglink/dsh-jailbreak-workflow ★3387
- uumit-ai/dsh-uumit-remote ★3115 (npm ✓)
- oneclickvirt/ecs ★2614 (npm ✓)
- Ebony-Vinyl/EAC-design-world ★2225 (npm ✓)
- woniuniuniu/dsh-media-desk ★2015
- CallMeGuLab/dsh-purge-safe ★1852
- c1overzz/dsh-bili-scroll ★1536 (npm ✓)
- modelgo/dsh-modelgo-provider ★1380 (npm ✓)
- ZSeven-W/dsh-game-studio ★1344 (npm ✓)
- op7418/dsh-guizang-design ★1313 (npm ✓)
- kingcharleslzy-ai/DSH-Spicy ★1214

### star 涨幅榜（同基线）
- Ebony-Vinyl/dsh-our-free-model：8876 → 102419（+93543）
- YuJunZhiXue/dsh-purge：4584 → 15339（+10755）
- elysia395/dsh-wallpaper-engine：1020 → 11105（+10085）
- dsh-market/dsh-market：6169 → 15600（+9431）
- mmparko/dsh-purge：0 → 7585（+7585）
- superdesigndev/treg：4986 → 11338（+6352）
- T-Auto/dsh-ops：371 → 6594（+6223）
- liguobao/ds-harness-remote：308 → 5269（+4961）
- helloHub1212/dsh-windows-mcp：1 → 4334（+4333）
- ranxianglei/billion-context：901 → 5170（+4269）

---

> 数据来源：GitHub 公开元数据 + npm registry；评估为启发式（非安全审计）。完整数据集 data/plugins.jsonl / csv，站点 https://dsh-insights.com/
> 周报与"致作者的信"由 DSH Insights 自动生成，欢迎转载（保留出处即可）。
