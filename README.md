<img src="./assets/header.svg" width="100%" alt="沐山雨薇 · 智能体开发、视觉推理与深度学习">

<p align="center">
  <a href="https://schnitzlermandy85-beep.github.io/">个人网站</a>　·　
  <a href="#近期项目">近期项目</a>　·　
  <a href="#实验笔记">实验笔记</a>　·　
  <a href="#工具与课程实践">工具与课程实践</a>　·　
  <a href="#学习记录">学习记录</a>
</p>

你好，我是**沐山雨薇**，在南京大学学习智能科学与技术。

我对世界模型和智能体感兴趣。做项目时，我常从一个具体问题开始，比如跑酷智能体能不能提前判断落点，或者一笔自动生成的会计分录能不能追溯到原始凭证。我会把实现、对照实验和失败案例一起记录下来。

## 近期项目

### [CentreEntry · 跑酷视觉智能体](https://github.com/schnitzlermandy85-beep/njurun-vision-agent)

[![点击观看 CentreEntry 连续 10 秒的离线实测，右侧同步显示模型指令和对局数据](https://raw.githubusercontent.com/schnitzlermandy85-beep/njurun-vision-agent/main/docs/assets/demo.jpg)](https://github.com/schnitzlermandy85-beep/njurun-vision-agent/blob/main/docs/assets/demo.mp4)

在 NJU Run 中，智能体根据游戏画面和自己的动作历史决定何时变道、跳跃或下滑。我用双帧视觉网络识别物体，用 GRU 预测短期运动，再根据障碍物的到达时间和道具位置调整路线。

[10 秒实测视频](https://github.com/schnitzlermandy85-beep/njurun-vision-agent/blob/main/docs/assets/demo.mp4) · [技术路线](https://github.com/schnitzlermandy85-beep/njurun-vision-agent/blob/main/docs/architecture.md) · [运动预测实验](https://github.com/schnitzlermandy85-beep/njurun-vision-agent/blob/main/docs/motion.md)

### [FinRecon · 多单据会计核验](https://github.com/schnitzlermandy85-beep/finrecon-agent)

把发票、银行流水和其他凭证逐笔对齐，生成可追溯的分录并重建资产负债表。遇到证据冲突时，系统可以把单据转交人工复核。

在 213 个 FinBalance 合成测试包上，同一款 Qwen3-14B BF16 模型的均分从直接作答的 **22.02** 提升到接入 FinRecon 后的 **84.17**（满分 100）。69 个冲突包中仍有 1 个被误放。

[对账示例](https://github.com/schnitzlermandy85-beep/finrecon-agent#对账示例) · [系统设计](https://github.com/schnitzlermandy85-beep/finrecon-agent/blob/main/docs/finrecon_agent_plan.md) · [评测与错误分析](https://github.com/schnitzlermandy85-beep/finrecon-agent#会计核验评测)

### [Course-Grounded Tutor · 课程导师](https://github.com/schnitzlermandy85-beep/course-grounded-tutor)

面向大学 STEM 和计算机课程的自学工具。导师先用问题定位知识缺口，再结合课程材料讲解，用小练习检查理解。学习状态卡可以带到下一次对话，接着上次卡住的地方继续学。

[教学示例](https://github.com/schnitzlermandy85-beep/course-grounded-tutor/tree/main/examples)

## 实验笔记

**动作预测更准，就能跑得更远吗？** 在 CentreEntry 的留出回放上，微调把非空动作 F1 从 59.1% 提高到 65.6%。让智能体自己跑完三组配对对局后，平均里程却从 41,040 米降到 30,960 米。样本还很少，这次结果提醒我把模仿精度和实际表现分开看。[查看逐局数据](https://github.com/schnitzlermandy85-beep/njurun-vision-agent/blob/main/docs/experiments.md)

**视觉推理要搜索多少步？** 在[神经引导的程序合成实验](https://github.com/schnitzlermandy85-beep/Neural-Guided-Compositional-Program-Synthesis-for-Abstract-Visual-Reasoning)中，CNN 为下一步操作打分，解释器执行候选程序并核对答案。以下是 5 个随机种子的平均结果，每组包含 250 道合成题。

| 搜索方法 | 解题率 | 每题平均扩展节点数 |
| --- | ---: | ---: |
| 贪心生成 | 26.96% | 2.36 |
| 神经引导束搜索 | 69.04% | 6.74 |
| 穷举搜索 | 100.00% | 52.34 |

束搜索比穷举少扩展约 87.1% 的节点，同时漏掉了部分解。结果限于当前合成任务和程序语言。[原始 CSV](https://github.com/schnitzlermandy85-beep/Neural-Guided-Compositional-Program-Synthesis-for-Abstract-Visual-Reasoning/blob/main/runs/v2_aggregate/method_comparison_aggregate.csv)

## 工具与课程实践

| 项目 | 做了什么 |
| --- | --- |
| [Finance Desk](https://github.com/schnitzlermandy85-beep/finance-desk) | 用 Electron 整合行情、财报、模拟账户和均线策略回测。[架构设计](https://github.com/schnitzlermandy85-beep/finance-desk/blob/main/docs/ARCHITECTURE.md) |
| [ChatArchiveTool](https://github.com/schnitzlermandy85-beep/ChatArchiveTool) | 在 Windows 上整理 QQ 和微信聊天归档，生成中文 HTML 报告。[数据与隐私](https://github.com/schnitzlermandy85-beep/ChatArchiveTool#数据与隐私) |
| [CIFAR Optimizer Lab](https://github.com/schnitzlermandy85-beep/CNN-of-Matrix-Optimization-Algorithm) | 在 CIFAR-10 和 CIFAR-100 上比较手写 SGD、AdamW 与 Muon-AdamW 的收敛曲线、耗时和显存占用。 |
| [Mario DQN](https://github.com/schnitzlermandy85-beep/Super-Mario-Reinforcement-Learning) | 从像素预处理到经验回放和价值网络训练，用检查点回放观察策略变化。 |

## 学习记录

[CS231n 中文笔记](https://github.com/schnitzlermandy85-beep/cs231n-notes)　/　[Attention 与 Transformer](https://github.com/schnitzlermandy85-beep/cs231n-notes/blob/main/Attention%20与%20Transformer.md)　/　[NumPy 代码实践](https://github.com/schnitzlermandy85-beep/cs231n-notes/blob/main/必会代码部分.md)

我也在[沐山雨薇的小院](https://schnitzlermandy85-beep.github.io/)写文章、发 Plog，记录学习之外的日常。欢迎在对应项目的 Issues 里交流复现实验和改进建议。
