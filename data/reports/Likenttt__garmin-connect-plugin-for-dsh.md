# 致 garmin-connect-plugin-for-dsh 的作者：一期一会 · 观测分享

> Likenttt/garmin-connect-plugin-for-dsh · 第 1 期（数据快照 2026-12-07）

你好！我们是 **DSH Insights · DeepSeek Harness 全景观察站（dsh-insights.com）**——一个对 dsh 插件生态做公开观测的小项目。这封信把我们采集到的关于 garmin-connect-plugin-for-dsh 的公开数据和一些不成熟的想法分享给你，**仅供参考，不构成任何要求**；说得不对的地方欢迎直接指出（评分规则公开在 [About](https://dsh-insights.com/about/?utm_source=letter&utm_medium=markdown)，可复核可反驳）。

**我们的启发式模型给当前状态的读数：A（90/100）** · 在「文件浏览 / 预览」类 2546 个插件的分布里大致位于前列（同类中位 75）。模型只看公开信号（文档/发布/维护节奏等），读不出插件的真实质量——它更适合用来发现「可能被忽略的细节」，而不是下结论。

- ★60 · A TypeScript-based Garmin Connect plugin and MCP server with secure browser-based MFA, built for DeepSeek Harness and designed to work with other AI agents.
- npm：`dsh-plugin-garmin-connect@0.1.22`（23 个版本）
- 周下载：**563**
- 最近 push 2026-11-06

以下几项检查未发现问题（仅作记录）：client 导出齐备、产物布局规范、files 白名单、npm 已发布、README 齐备、中文/双语文档、LICENSE、dsh-plugin topic、已度过新仓观察期；按 README 解读，主要能力是「TypeScript实现的Garmin Connect插件及MCP服务器，支持浏览器MFA，兼容DeepSeek Harness及多种AI代理。」。

**如果只看几点，这些可能值得留意**（按模型权重排序，均为建议，是否采纳完全由你）：

1. **npm 版本落后于仓库** —— 商店会展示旧版（也可能是包名被抢注，值得核查）。参考做法：把仓库当前版本发到 npm。
2. **超过 30 天没有提交** —— 会被观望中的用户解读为维护停滞。参考做法：如果仍在维护，一次实质提交即可解除该信号。

**观察员的额外视角**（LLM 生成 · 仅供思路，不进分数）：

1. **声明 engines.dsh** —— 在 package.json 声明 engines.dsh（如 "^0.1.1"）后，你的兼容区间会进入 compat.json，用户升级 dsh 前即可看到兼容信号；生态刚立的约定，早声明早受益。
2. **把 MFA 门槛和 MCP 形态讲透** —— 浏览器 MFA 是这类插件最大的安装流失点——一段带截图的「3 步完成授权」指引能直接提升转化。另外你同时是 MCP server，README 里给一个其他 agent（如 Claude Desktop）的配置片段，受众就不止 dsh 用户了。

**能力标签**：typescript、mcp-server、mfa、fitness、ai-agent；README 宣称：TypeScript-based；MCP server；secure browser-based MFA；built for DeepSeek Harness

> 后续：我们每周做一次全生态观测，下期会附上与本期对比的变化。**如果这类信件对你构成打扰，回复一声即可，我们此后不再发送到贵仓库。**

这封信由开源管线自动生成——分数有误、建议不对路，直接回复本 issue 或到 [dsh-insights](https://github.com/ice5kysl/dsh-insights) 提 issue。我们也写了一个 dsh 内的自检小工具 [dsh-insights-kit](https://github.com/ice5kysl/dsh-insights-kit)（`npx dsh-insights-kit selfcheck <dir>`），觉得有用可以试试，没用也请忽略。

---

> 由 DSH Insights · DeepSeek Harness 全景观察站（dsh-insights.com） 自动生成 · 数据快照 2026-12-07
> 注：本报告为启发式数据初稿，非安全审计；打分 100 起扣四档（fail −20 / 较重 −10 / 中 −5 / 轻 −2），阈值 S≥95 · A≥90 · B≥75 · C≥60。

