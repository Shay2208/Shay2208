# Shay2208

喜欢折腾自动化：把重复、琐碎的流程做成没人盯着也能跑的系统。兴趣方向在 LLM 应用的可靠性与评测、浏览器自动化（验证码、登录这类硬骨头也算）、多 Agent 协作的研发流程。

最近在做两件事：把工作中沉淀的几个项目脱敏整理成开源版本（已上架的在下面）；写一些多 Agent 团队做生产项目的实践笔记。

## 工程项目

### [ai-contract-reviewer](https://github.com/Shay2208/ai-contract-reviewer)

飞书审批流里的 AI 合同预审机器人：提交用印申请时自动读完整份合同，结论直接写回审批单评论。

- 双层审查：31 项固定检查清单 + 14 条确定性规则（金额口径、违约金方向、收款账户、期限届满）
- 每条模型结论必须带逐字原文（8–120 字），回查不到原文整条丢弃——宁可少报，不可错报
- 单份合同 31–78 秒；93 项单元测试；已在一家制造业企业真实生产使用

### [ai-native-tools](https://github.com/Shay2208/ai-native-tools)

用 AI 快速原型的业务效率小工具合集，模块独立可跑、测试全替身。

- **order-ad-report**：飞书表格订单 + 广告 → 每日台账 → 群日报卡片；带陈旧熔断（源表停更显式告警，不把缺数据当 0）
- **auto-publish**：邮箱投稿 → 多维表格队列 → 今日头条无人值守发布 → 结果回推飞书
- 两个模块都挂在每日计划任务上，连续运行 3 周+

## 科研项目

### [HFGAD-Gaze-Estimation](https://github.com/Shay2208/HFGAD-Gaze-Estimation) — 视线估计（Algorithms 2025）

外观估计（appearance-based）视线估计论文的官方代码：输入人脸图像，预测视线方向 pitch / yaw。

- 核心贡献：轻量级层级细粒度注意力解码器 HFGAD——可插拔地接在任意层次化编码器（ResNet-18 / PVTv2 / MobileNetV2）上，把浅层保留的瞳孔、虹膜细节逐级融进深层特征，解决下采样把细粒度线索冲掉的问题
- 内置多尺度通道空间注意力（MSCSA）等四个组件，带 CPU 实时摄像头演示
- 三个公开数据集：Gaze360 10.46° / ETH-XGaze 3.88° / MPIIFaceGaze 7.02°
- 论文开源仓库，PyTorch 实现，MIT 协议

### [bearing-vibration-agent](https://github.com/Shay2208/bearing-vibration-agent) — 工业设备故障诊断 Agent

以「正常 / 异常两段振动信号对比」为入口，把 信号算法 → MCP 工具 → RAG 判据检索 → LangGraph 编排 → 可追溯报告 整条链路打通的诊断工作台。

- 证据分层不越权：MCP 只算信号证据（一次诊断固定 4 次工具调用）、RAG 只给候选与来源、模型只把证据写成报告文字、报告由确定性代码生成
- 条款级判据核对：7 条知识条目、24 条具名判据条款，逐条给出 hit / miss / unknown 并重排候选；证据冲突时不下硬结论
- 全链路降级：无 Key → 模板报告，检索不可用 → BM25，模型失败 → template_fallback
- 138 项测试；CWRU 公开数据单工况完成全链路验证，结果不外推

## GitHub 统计

| ![GitHub 统计](https://github-readme-stats.vercel.app/api?username=Shay2208&show_icons=true&locale=cn&count_private=true) | ![常用语言](https://github-readme-stats.vercel.app/api/top-langs/?username=Shay2208&locale=cn&layout=compact) |
|---|---|

---

联系方式：GitHub Issues