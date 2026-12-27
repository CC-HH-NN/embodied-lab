# RUA 重点工作核验（截至 2026-12-15）

2026-12-16 更新的八项工作对照见[训练与控制接口综述](survey.md)。

本页回答 PEAR、Fast-RUA、SPAR，并补入 2026 年 12 月 8–14 日已经公开、对学习路线有直接影响的最新工作。论文身份和指标以 arXiv 摘要/版本及官方仓库为准；摘要中没有给出的实现细节不在此页推断。

## 结论先行

- **Fast-RUA 已确认。** 论文为 *Fast-RUA: Post-Training a Real-Time Robot-Use Agent*，arXiv:2612.06021，当前核验版本 v3，2026 年 12 月 3 日首发、12 月 9 日更新。它是“3D 工具 + concise SFT + 仿真 RL + 本地实时部署”的完整开放模型 RUA。早期调研将它列为候选代码级复现对象，当前已作为 AmphionLive × Fast-RUA 项目的系统复现入口。
- **PEAR 已确认。** arXiv:2611.18562，论文为 *Training Reasoning Models in Simulation to Natively Use Real Robots*。它是“无 harness、无外部工具、原生输出末端位姿”的 tool-free RUA agentic RL 基线。
- **SPAR 已确认。** arXiv:2612.22941，2026 年 12 月 14 日投稿。它把 embodied continual pre-training、多任务多模态 SFT、多轮 agentic RL 和实时部署串成完整 pipeline，属于 native RUA / System 1 路线。
- **截至 2026 年 12 月 15 日，不能只比较 PEAR、Fast-RUA、SPAR。** 12 月 14 日新增的 AtomHarness、FlashRUA、PRIORA、Bayesian-RUA、Uni-StereoX、Emerge-ICL、Emerge-Harness 等工作，分别改变了调用频率、动作先验、空间状态、不确定性、上下文和技能专家的设计。

## PEAR

- **论文**：*Training Reasoning Models in Simulation to Natively Use Real Robots*，arXiv:2611.18562v2。
- **功能**：构建 Post-training Engine for Agentic Robotics，用仿真中的 robot-use RL 训练开放权重 27B reasoning model，使其直接看相机/机器人状态并输出末端位姿。
- **关键边界**：无外部 harness、无感知工具、无技能库、无 demonstrations；模型本身承担观察、推理、动作和恢复。
- **报告结果**：LIBERO 1.6% → 74.4%；LIBERO-Pro 新任务 57.4%，而 π₀.₅ 为 0.75%；双臂真机 60%，基础模型 0%；训练成本约 50,000 H100-equivalent GPU-hours。
- **研究位置**：tool-free native RUA + agentic RL。它回答“能否把 computer-use 式 RL 迁移到机器人”，不回答“怎样用最小成本部署”。
- **学习价值**：作为原生 RUA 的概念基线和后续训练对照；不适合作为低成本的早期复现候选，原因是训练预算很大且缺少完整低成本入口。

## Fast-RUA

- **论文**：*Fast-RUA: Post-Training a Real-Time Robot-Use Agent*，arXiv:2612.06021v3；官方仓库：roboterax/Fast-RUA。
- **功能**：用 Qwen3.8-27B 等开放模型做实时 RUA。模型可调用分割、深度、几何测量和目标定位等 3D perception tools；用 concise expert traces 做 SFT，再用仿真 online GRPO RL 后训练。
- **速度设计**：SAM3 提供感知组件；DFlash2/speculative decoding 做本地加速；论文目标是工具调用低于 1 秒，并缩短完整任务 rollout。
- **报告结果**：LIBERO 在约 10 小时、30 次 RL updates 后达到 88.76%；RoboLab base 20.0%，SFT 42.1%，加入 LIBERO RL 后 50.8%；支持长时程真实任务的 zero-shot real-time 使用。
- **公开资产**：27B-RL、27B-Real、27B-SFT、9B-SFT、4B-SFT、Qwen4-35B-A3B-SFT、Action SFT/Action-Reasoning/VQA 数据，以及 SFT、RL、serving、harness 代码；覆盖 LIBERO、LIBERO-PRO、RoboLab、RoboCasa、RoboTwin 2.0、RoboDojo 等。
- **研究位置**：tool-augmented RUA + concise post-training + deployment optimization。
- **早期调研建议**：如果后续选择 Fast-RUA，可先做 4B/9B inference、harness 审计、工具调用日志和 LIBERO 小任务，再决定是否做小规模 SFT/RL。

## SPAR

- **论文**：*Scaling Native Robot Control in Foundation Models from Pre-Training to Real-Time Deployment*，arXiv:2612.22941v1；官方代码：manyuan97/spar。
- **全称**：Scaling Pre-training for native Agentic Robot-use。
- **功能**：把 Continual Pre-Training、Multi-Task Multimodal Co-SFT、Multi-Turn Agentic RL、Sub-100 ms Edge Deployment 串成原生 RUA 训练和部署流程。
- **数据/训练**：约 500K 条真实机器人轨迹、7 个硬件平台、约 16B unique robot tokens、7 个仿真套件；Qwen3.5-9B 起点，约 45B embodied CPT joint tokens、278K context Co-SFT、KL-regularized multi-turn RL、FDPO。
- **报告结果**：SPAR-9B 在 LIBERO zero-CoT Fast 99.55%、Think 99.15%，LIBERO-Plus 89.71%，OOD LIBERO-Pro 80.25%；full dual-arm RoboDojo 12.27%，24/54 tasks 非零；SPAR-27B RoboDojo 16.20%，26/54 tasks 非零；RTX 5090D 上 92 ms/step、超过 10 Hz。
- **研究位置**：native RUA / System 1。它不是以外部工具为中心的 runtime harness，而是把空间控制能力内化进模型。
- **学习价值**：用于理解“RUA 能力如何从 System 2 蒸馏到高速控制”；不适合作为当前阶段的低成本复现候选。

## Phycoder 与 TurboRUA：PEAR 的两个重要反向对照

### Phycoder

- **论文**：*Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use*，arXiv:2612.15470。
- **功能**：提出 SPARK RL，把实时 RGB 和 verified physical receipts 组织成固定 Markov state；模型编译场景理解为可执行 6-DoF motion chunks。
- **设计原则**：无 demonstrations、无 3D tools、无人工 curriculum；用 state-aligned credit assignment、balanced thought-action gradients、frontier self-replay 避免无限增长 transcript。
- **结果**：Qwen3.8-27B 在 LIBERO 75.0%，超过 PEAR 74.4%；约 3.1k H100 GPU-hours，超过 10× 更低训练计算量，6.8× 更少交互轮次；LIBERO-Plus 72.5%。
- **价值**：重点不是再提高一个百分点，而是解决长上下文、credit assignment 和 rollout 成本。

### TurboRUA

- **论文**：*Think Faster, Act Better: Scaling Down Tool-Free Robot-Use Agents*，arXiv:2612.21840。
- **功能**：teacher/expert/student trajectories + SFT + 带任务进度和效率奖励的 online RL + test-time context management，把 tool-free RUA 压缩到 4B。
- **结果**：344 A100 GPU-hours；LIBERO 74.7%，略高于 PEAR-27B 74.4%；单消费级 GPU 约 3.6× 更快。
- **关键结论**：tool-free reasoning 可能有利于自我纠错和失败恢复；外部工具上游测量错误时会放大错误。
- **价值**：是 Fast-RUA 工具路线的直接反向对照，提醒我们不要默认“工具越多越好”。

## 2026-12-14 最新 RUA 工作群

### 调用频率和原子动作

- **AtomHarness**，arXiv:2612.22959：把任务分解为具有一个可检查效果的 atomic actions；LLM 只做任务级规划和失败恢复，原子动作交给 analytic primitive 或冻结 VLA。摘要报告 LIBERO-PRO 提升 48.0 个百分点、RoboTwin 2.0 提升 15.8 个百分点，并将 LLM 调用降到 Harness VLA 的 1/7、输入 token 约降 80 倍。它直接挑战“每个动作步都让 LLM 重规划”。
- **FlashRUA**，arXiv:2612.13580v4：slow-early/fast-late、action queues、quick preemption、queue-level RL；将终止检测拆成 proprioceptive NEXT/ABORT 和轻量视觉 Spotter。报告在 LIBERO-PRO 560 回合审计中，RGB-D 57.5%、共享 SAM3 65.0%，最多三次仿真暂停尝试 80.0%；Tower of Hanoi 把 wakeups 从 82 压到 5。它是 Fast-RUA 的直接延迟/队列对照。
- **Antaedon**，arXiv:2612.21894：每次只执行少量命令后重新观察，结合视觉、语言、近期运动、指尖力和任务进度；LIBERO-PRO Swap 2,000 trials 成功率 50.0%，高于 MolmoAct2 的 28.5%。它是“逐步闭环控制”而非 LLM harness 的架构对照。

### 动作先验和技能化 harness

- **PRIORA**，arXiv:2612.22936：MLLM harness 与 learned action prior 共享动作接口；动作基础模型先提 motion proposal，MLLM 再保留、修正或替换。RoboDojo 五个 capability dimensions 平均 85.28%，42 个任务中 34 个超过 80%。
- **Emerge-Harness / Skill4Harness**，arXiv:2612.22178：把任务级 demonstration 切成带边界和语义标签的 skill segment，每个 skill 由专门 VLA expert 支持；主 agent 选择调用，rollout skill segments 继续更新对应专家。它把“RUA 调度”与“技能专家训练”连接起来。
- **Emerge-ICL / RUA-ICL**，arXiv:2612.22199：统一 interaction context 记录观察、提议动作、实际执行和结果；冻结 agent/VLA，仅通过参考示例和在线历史进行上下文适配。摘要报告 RoboDojo progress 69.90、LIBERO 2,000 回合成功 98.3%。

### 3D 状态和不确定性

- **Uni-StereoX**，arXiv:2612.22483：不用深度传感器，而从 RGB wrist camera 运动在线构建带精度/新鲜度的 metric point cloud，感知、规划和控制共用一个状态；RoboDojo Agent tasks graded 91.02/100，precision tasks 92.13。
- **Bayesian-RUA**，arXiv:2612.22791：对深度漂移、传感器噪声和 mask dropout 进行后验建模；用深度校准、离散失败跟踪、主动 wrist verification、GP-UCB grasp search 做 model-agnostic epistemic control。跨 1,992 个仿真回合，Fast-RUA 27B-RL hard-drift 45.8% → 79.2%，并迁移到 PyRUA-Lean。
- **VGMP**，arXiv:2612.21781：把多视角 RGB-D 重建为 object-centric metric primitives，语言模型在几何约束检查后执行。MetricComp-Bench 218 conditions 严格成功 83.9%，同一模型只看标注图像 61.9%，四个 π₀.₅ baseline 最强 50.9%。

### Code-as-Policy 和训练数据闭环

- **Auto-Insert**，arXiv:2612.22108：分析 contact-rich Code-as-Policy 的两类失败——未校准几何链导致 hallucination，以及阴影/遮挡和耦合 rollout 导致 ambiguity；用固定 stage topology、预训练视觉模型、离线标定和禁止未校准 assertions。模拟 brick assembly 6/10 → 10/10，主动时间减少 58%；柔性连接器 0/10 → 4/10，rollouts 减少 75%。
- **PCAT / Policy-Conditioned Agentic Teaching**，arXiv:2612.21809：LLM teacher 根据 student policy 的 rollout 和能力变化调整示范，清洁重执行并 replay verification 后转成训练数据；三项 RoboTwin 双臂任务两轮后 π₀.₅ 平均 12.7% → 29.7%。它是“RUA 修复 → 学生策略数据”的桥梁。
- **A Controlled Evaluation of Memory Architectures**，arXiv:2612.21549：在固定 agent/model/prompts/tasks 下只变 memory，发现 knowledge graph 和 wiki memory 都将成功率从 11.4% 提到约 50%，procedural memory 增益更小；说明记忆收益可能主要来自“告诉 agent 去哪里看”，必须公平控制。

## 三者和最新工作的关系

| 方向 | 代表工作 | 核心问题 |
|---|---|---|
| Tool-free native RUA + RL | PEAR、Phycoder、TurboRUA | 模型如何直接观察、推理和输出动作；如何降低 RL 成本 |
| Tool-augmented RUA | Fast-RUA、VGMP、Bayesian-RUA、Uni-StereoX | 3D 证据是否提高可靠性，如何处理测量不确定性 |
| Runtime efficiency | AtomHarness、FlashRUA、Antaedon | LLM 是否需要每一步调用，怎样用原子动作、队列和局部监控降延迟 |
| Action prior / skill harness | PRIORA、Emerge-Harness、Emerge-ICL | VLA/技能先验如何与 agent 推理和上下文协作 |
| Code-as-Policy reliability | Auto-Insert、OpenRUA、CaP-X | 代码策略如何避免几何幻觉、未校准断言和调试死循环 |
| Harness/data self-improvement | Robota-RSI、RACaP、PCAT | 改 harness、改技能专家还是把修复转成学生数据 |
| Native real-time control | SPAR | 如何把高层 RUA 能力内化为高速 System 1 |
| Evaluation/safety | RoboDojo、LIBERO-Pro、memory controlled eval | 如何控制观测、预算、延迟、失败重试和隐藏 privileged input |

## 早期候选学习顺序

以下排序来自早期调研，只用于比较不同工作的学习价值，不代表已确定的项目顺序。

1. **Fast-RUA**：可作为代码级入口，做 4B/9B inference、harness/tool audit 和小任务评测。
2. **AtomHarness + FlashRUA**：在同一任务上做调用频率、action queue、局部监控和 token 成本消融。
3. **Bayesian-RUA + Uni-StereoX/VGMP**：研究空间状态、校准误差和不确定性，避免只在干净仿真中测工具。
4. **Emerge-ICL/PRIORA**：研究 VLA 动作先验、上下文和修复。
5. **PEAR/Phycoder/TurboRUA**：研究 native tool-free RL、上下文压缩和小模型训练。
6. **SPAR**：最后理解大规模 embodied pretraining 和 System 1 实时控制。
7. **Robota-RSI/PCAT/Auto-Insert**：研究 harness/数据/代码策略如何自我改进。

