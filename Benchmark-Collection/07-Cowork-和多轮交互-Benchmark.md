# 7. Cowork Benchmark 和多轮交互 Benchmark

- **数量要求**：2 – 5 篇
- **截止时间**：12月3日
- **提交方式**：通过提交 PR 的方式合到本仓库来进行提交
- **Benchmark 的质量和论文要求**（满足其一即可）：
  - 高引用、高影响力
  - 知名团队、大厂发布的 benchmark
  - LLM tech report 里常用的评测 benchmark
- **提交内容**（以下至少有一项）：
  1. 论文链接
  2. Tech blog 的链接
  3. X 上介绍工作的链接
  4. Hugging Face 链接
  5. benchmark 的 GitHub 仓库链接

## 提交列表

| 序号 | Benchmark 名称 | 论文链接 | Tech blog 的链接 | X 上介绍工作的链接 | Hugging Face 链接 | benchmark 的 GitHub 仓库链接 | 认领人 | 备注 |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| 1 | CoworkEnv | [论文](https://arxiv.org/abs/2610.24960) | [作者训练笔记](https://github.com/zhongweixie/CoworkEnv-Lessons) | | [PocketWorker 模型与训练数据](https://huggingface.co/collections/zhongweixie/pocketworker) | [环境构建与训练代码](https://github.com/HKUST-KnowComp/CoworkEnv) | 周雷竣 | 香港科技大学等提出的协作智能体训练环境合成框架。它为多轮任务生成请求、跨服务的初始记录和可执行评分器。用这些环境中的示范轨迹做监督微调后，8B 模型在 Claw-Eval 多轮任务上的得分提高了 31.9 分。 |
| 2 | EvoCowork | [论文](https://arxiv.org/abs/2610.14828) | | | | [任务包与评测代码](https://github.com/DeepThinkingZhouLiu/cowork-evolution-benchmark) | 周雷竣 | 北京大学、中山大学等发布的办公智能体评测。演示文稿、文档、电子表格和跨文件工作流各 60 项。固定模型权重，让智能体根据单一文件类型任务的反馈改进执行流程，再用 60 项留出的跨文件任务检验迁移效果。评分检查文件能否原生编辑、公式是否正确、跨文件内容是否一致。 |
| 3 | OmegaUse-OfficeVal | [论文](https://arxiv.org/abs/2607.27155) | [项目页与榜单](https://omegause-officeval.github.io/) | | [数据集](https://huggingface.co/datasets/baidu-frontier-research/OmegaUse-OfficeVal) | [评测代码](https://github.com/baidu-frontier-research/OmegaUse-OfficeVal) | ckd777 | 百度发布的长流程办公评测，包含 100 项经脱敏的真实办公需求，人工完成每项任务平均耗时 2.32 小时。评分程序按细则检查最终交付文件，同时报告按人工工时和任务估价加权的质量得分。 |
| 4 | | | | | | | | |
| 5 | | | | | | | | |
