# Shay2208

个人开发者，AI 全栈方向。平时用 Python 和 Node 做 LLM 应用与自动化系统，服务端、接口、浏览器端都自己写；关注 LLM 应用的可靠性与评测，以及验证码识别、登录自动化这类浏览器自动化难题。

最近在把工作中做过的项目脱敏整理成开源版本，陆续上线；同时整理多 Agent 协作开发的实际项目笔记。

## 工程项目

**[tax-invoice-bot](https://github.com/Shay2208/tax-invoice-bot)** — 电子税务局自动开票机器人：群里的开票申请 → 按主体自动登录 → 填票 → 财务复核 → 开票 → 票面文件发回群并同步台账。主要难点在强风控站点的点选验证码与登录限速，35 张离线评测等效通过率 94.4%，真机放行 10/10 零误点。

**[ai-contract-reviewer](https://github.com/Shay2208/ai-contract-reviewer)** — 飞书审批流里的合同预审机器人。审阅用印申请时自动读完整份合同，把带原文引用的风险结论写回审批评论；规则与模型双层审查，查不到原文依据的结论直接丢弃。目前在一家制造企业的日常审批里使用。

**[ai-native-tools](https://github.com/Shay2208/ai-native-tools)** — 业务效率小工具合集。order-ad-report 把飞书表格里的订单和广告汇总成每日日报卡片；auto-publish 把邮箱投稿自动发布到头条号。两个都挂在计划任务上日常运行。

**[bearing-vibration-agent](https://github.com/Shay2208/bearing-vibration-agent)** — 轴承故障诊断的 Agent 工作台原型：MCP 工具做信号分析，RAG 检索判据条款，LangGraph 编排流程，最终生成可追溯的诊断报告。

**[dsh-windows-notify](https://github.com/Shay2208/dsh-windows-notify)** — DeepSeek Harness 的 Windows 右下角提醒插件：任务结束、阻塞或需要确认时弹一张卡片；DSH 在前台不打扰，全屏 / 演示 / 锁屏时暂缓，只提醒用户自己发起的回合。MIT，29 个回归场景。

## 科研项目

**[HFGAD-Gaze-Estimation](https://github.com/Shay2208/HFGAD-Gaze-Estimation)** — 视线估计论文的官方代码（Algorithms 2025）。提出轻量级层级细粒度注意力解码器，把浅层保留的瞳孔、虹膜细节融进深层特征；在 Gaze360 / ETH-XGaze / MPIIFaceGaze 上误差分别为 10.46° / 3.88° / 7.02°。

## GitHub 统计

| ![GitHub 统计](https://github-readme-stats.vercel.app/api?username=Shay2208&show_icons=true&locale=cn&count_private=true) | ![常用语言](https://github-readme-stats.vercel.app/api/top-langs/?username=Shay2208&locale=cn&layout=compact) |
|---|---|

---

联系方式：GitHub Issues