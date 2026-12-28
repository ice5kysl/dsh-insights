# 致 dsh-deeptutor 的作者：一期一会 · 观测分享

> TecFancy/dsh-deeptutor · 第 1 期（数据快照 2026-12-28）

你好！我们是 **DSH Insights · DeepSeek Harness 全景观察站（dsh-insights.com）**——一个对 dsh 插件生态做公开观测的小项目。这封信把我们采集到的关于 dsh-deeptutor 的公开数据和一些不成熟的想法分享给你，**仅供参考，不构成任何要求**；说得不对的地方欢迎直接指出（评分规则公开在 [About](https://dsh-insights.com/about/?utm_source=letter&utm_medium=markdown)，可复核可反驳）。

**我们的启发式模型给当前状态的读数：C（73/100）** · 在「搜索 / 命令面板」类 1703 个插件的分布里大致位于前列（同类中位 74）。模型只看公开信号（文档/发布/维护节奏等），读不出插件的真实质量——它更适合用来发现「可能被忽略的细节」，而不是下结论。

- ★17 · Learning assistant extension for DeepSeek Harness (dsh): brings DeepTutor tutoring to your agent — deep explanations, self-test questions, learning paths, perso
- npm：`dsh-deeptutor@0.1.9`（10 个版本）
- 周下载：**593**
- 最近 push 2026-11-22

以下几项检查未发现问题（仅作记录）：files 白名单、npm 已发布、npm 版本同步、README 齐备、dsh-plugin topic、已度过新仓观察期；按 README 解读，主要能力是「为dsh接入DeepTutor辅导：深度讲解、自测题、学习路径、个人知识库RAG检索与笔记归档。」。

**如果只看几点，这些可能值得留意**（按模型权重排序，均为建议，是否采纳完全由你）：

1. **未声明 client 导出** —— GUI 能力无法被 dsh web 加载（TUI/CLI 类插件可忽略）。参考做法：按官方 bundle 规范补 exports["./client"]。
2. **文档只有单语言** —— 中文用户占生态大头，双语能覆盖更多用户。参考做法：加 README.zh-CN.md 并与英文版互链。
3. **未声明 LICENSE** —— 没有许可证会让谨慎的用户和企业不敢用。参考做法：加 MIT LICENSE 文件并在 package.json 声明 license。

其余信号：超过 30 天没有提交（会被观望中的用户解读为维护停滞）；main 未对齐 lib/index.js（与官方 bundle 惯例不一致，部分装载路径可能认不出）。

**能力标签**：tutor、explain、quiz、paths、rag、notes；README 宣称：Brings DeepTutor tutoring to dsh agents；Supports deep explanations；Provides self-test questions；Creates learning paths

> 后续：我们每周做一次全生态观测，下期会附上与本期对比的变化。**如果这类信件对你构成打扰，回复一声即可，我们此后不再发送到贵仓库。**

这封信由开源管线自动生成——分数有误、建议不对路，直接回复本 issue 或到 [dsh-insights](https://github.com/ice5kysl/dsh-insights) 提 issue。我们也写了一个 dsh 内的自检小工具 [dsh-insights-kit](https://github.com/ice5kysl/dsh-insights-kit)（`npx dsh-insights-kit selfcheck <dir>`），觉得有用可以试试，没用也请忽略。

---

> 由 DSH Insights · DeepSeek Harness 全景观察站（dsh-insights.com） 自动生成 · 数据快照 2026-12-28
> 注：本报告为启发式数据初稿，非安全审计；打分 100 起扣四档（fail −20 / 较重 −10 / 中 −5 / 轻 −2），阈值 S≥95 · A≥90 · B≥75 · C≥60。

