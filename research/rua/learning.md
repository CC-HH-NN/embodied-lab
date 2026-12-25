# RUA 学习参考

以下内容来自早期调研，是可按需取用的学习参考，不是当前已经批准的执行计划。具体项目确定后，再根据实际需要选择其中的阅读、复现和实验内容。

学习目标是能读懂并复现一次 RUA 闭环，判断表现来自模型训练、控制接口还是 harness，并为自己的判断设计受控实验。用论文原始配置建立基线，再在小任务上做机制对照。阅读时对照[八项工作的训练矩阵](survey.md)。

| 精读顺序 | 看哪几篇 | 读完交付 |
| --- | --- | --- |
| 1. 一步控制如何闭环 | PEAR、Neso | 用同一个抓放任务画出从图像到动作再到观测的两条轨迹，标注位姿格式、工具调用、仿真奖励以及训练和测试时各自可见的反馈 |
| 2. SFT 学到什么 | ETA0、Lento | 读官方训练流程与 Lento 的监督数据消融，标注普通示范、闭环教师轨迹、验证和失败恢复分别提供了什么监督 |
| 3. 代码和 RL 各贡献什么 | Fast-RUA、PyRUA-Coder | 对照一条公开代码轨迹，找出几何查询、运动、执行回执和重试各发生在哪一层，再读 Fast-RUA 的直接 RL 与 SFT → RL 对照 |
| 4. 为什么能更快，环境扩在哪里 | FlashRobo、SPAR | 把思考 token、每步延迟和任务总时长放入同一张测量表。另记 SPAR 各训练阶段的数据、任务和机器人覆盖 |

## 阶段 0：建立共同语言和系统图

**重点**：读懂 `model / harness / embodiment` 三分法，区分规划、感知工具、动作工具、记忆、编排和验收器。

**基础概念参考**（遇到相应问题时回查）：

1. ReAct：理解观察-思考-行动循环。
2. SayCan：理解语言先验与 affordance 可行性的结合。
3. Inner Monologue：理解执行反馈如何进入下一次决策。
4. Code as Policies：理解程序作为策略和反馈控制器。
5. VoxPoser：理解语言如何落到 3D 几何和约束。
6. Code-as-Monitor、Safety Chip、RoboGuard：理解监控和安全不能只靠提示词。
7. MotorMind、Show-Harness、RoboICL、OpenRUA、K1、SpatialHarness、uni-robot-agent：理解当前 RUA 系统设计。
8. RoboMemory、RoboHarness、RACaP、DynaHarness、HARBOR、PEAR：理解记忆、harness 演化和训练。

**验收**：能画出一张 RUA 运行时图，并明确每个模块的输入、输出、频率、失败方式和是否需要训练。

## 阶段 1：跑通一个原生闭环

如果后续选择 Fast-RUA，可先读它的发布轨迹和 4B/9B SFT 权重。作者 README 的 LIBERO 单回合示例使用 27B-RL，选用小模型时需核对服务配置和感知依赖。用 PyRUA-Lean/RPent 作为本地 Robot API 对读材料。[Fast-RUA 代码与资产](https://github.com/roboterax/Fast-RUA)

**最小任务**：先用作者原生配置验收一个抓放回合，走通观测、决策、动作、执行反馈和成功判定。随后选一个同任务的可重复扰动，观察模型能否发现失败并纠正。保留原生基线，再设计 Direct Action、Tool Call、Code as Policy 三种输出形式的小对照。输出形式的消融应固定可用动作原语、坐标系、观测和反馈，记录模型对各接口是否受过对应训练。

**记录完整轨迹**：

- 原始观测和裁剪/深度/检测结果；
- 模型输入、输出和每次调用耗时；
- 工具名、参数、返回值和执行状态；
- 机器人实际状态、动作后观测和独立成功判定；
- 重试、停止、异常和失败归因。

**验收**：至少一个任务能从同一初始状态稳定复跑；失败时能指出是模型理解、空间测量、动作执行、反馈判断、调用调度还是安全层问题。

## 阶段 2：把 harness 当作变量做消融

固定模型、任务、初始状态、动作接口和预算，每次只改一个 harness 能力。优先比较几何证据和动作回执。接口消融单独做：

1. RGB-only：模型只看原始图像和状态；
2. perception tools：加入深度、分割、坐标测量和抓取候选；
3. memory：加入当前回合摘要和失败记录；
4. verification：加入独立成功检查和动作后重新测量；
5. recovery layer：加入确定性停止、局部重试和失败分支；
6. skill memory：加入成功程序、失败教训和 held-out 任务检索。

**验收指标**：成功率、长程完成率、平均模型调用次数、token、总时长、动作生效延迟、重试率、错误停止率和安全拦截率。

这一阶段估计的是同一模型使用同一动作接口时，几何证据或运行时机制分别带来的收益。

## 阶段 3：评测协议和公平对照

建立固定的 RUA evaluation card，明确模型版本和调用参数、观察内容、动作接口和单位、反馈频率与最大调用次数、仿真是否暂停、reset 与随机种子、独立成功验收器、token、墙钟时间、观测年龄、重试和人工干预。

对照至少包括：固定 VLA/WAM、RUA direct、RUA tools、RUA code。不要用不同任务或不同成功定义比较。

## 阶段 4：跨 embodiment 和跨任务泛化

将同一套高层工具语义接到两种仿真机器人或两套控制后端；工具参数、单位和反馈格式保持统一，底层适配器负责差异。优先使用仿真，不立即进入真机。

**验收**：同一模型和高层 prompt 在不同机器人上复用；报告哪些能力迁移，哪些接口依赖 embodiment；禁止使用仿真 privileged pose 或隐藏 success predicate。

## 阶段 5：从使用智能体到可训练智能体

只有前面闭环和日志稳定后，才进入训练：

1. 从成功回合做 tool-call / action-program SFT；
2. 从失败回合做错误归因、重试策略和记忆学习；
3. 用 teacher RUA 蒸馏到开放 VLM；
4. 最后再研究 agentic RL，先在仿真中控制调用成本、风险和长时程奖励。

训练数据按回合保存模型上下文、工具调用、返回证据、动作结果和成功标签，使决策能重新播放。设计训练对照时参考 PEAR/Neso 的 RL 冷启动、Lento 的闭环数据 SFT、Fast-RUA 的 SFT → RL 和 SPAR 的具身 CPT。尽量以同一基座和接口做训练对照，记录示范量、仿真交互量和时间。跨环境研究再按任务、场景和本体分别做留出。

## 阶段 6：真实机器人前的门槛

进入真机前必须满足：

- 所有运动有速度、工作空间、碰撞和夹爪限制；
- 模型只能调用白名单工具，代码执行有沙箱；
- 有独立 watchdog、急停和超时；
- 任务完成由独立验收器判断；
- 记录模型调用成本、延迟和每次动作的观测年龄；
- 先做低能量、可复位、低风险任务，再做接触和双臂任务。

## 早期候选问题

以下问题来自早期调研，只有在选择 Fast-RUA 作为实际项目后才需要重新评估：

> Fast-RUA 的模型、代码接口和抓放原语固定后，提供可用的空间测量是否让它在物体移位时减少空抓，并在相同动作和重试预算内更容易恢复？

先跑通一条原生闭环，再用同起点、同预算的多条配对轨迹估计差异。记录成功、空抓、恢复次数、模型推理与总耗时。解释接口本身的影响时，另做动作格式对照。

## 专题文献索引

**第一组：闭环与程序接口**：ReAct、SayCan、Inner Monologue、Code as Policies、ProgPrompt、VoxPoser、ReKep、CaP-X、OpenRUA。

**第二组：直接控制与空间工具**：MotorMind、Show-Harness、RoboICL、K1、VIA、SpatialHarness、WAA、RobotUse、uni-robot-agent。

**第三组：记忆与技能迁移**：RoboMemory、RoboHarness、RoboQuest、Teach and Grow、Skill2Real、ReTrace、Skill-RSI、RACaP。

**第四组：监控、安全与恢复**：DoReMi、Code-as-Monitor、Safety Chip、RoboSafe、RoboGuard、CORE、DynaHarness、AgentChord、SafeHarness。

**第五组：自我改进与训练**：HARBOR、PEAR、ASPIRE、COAP、Zetta、PhysEvo、RHO、SEES、RoboClaw、Robo-COP。

**第六组：实时原生控制与低延迟执行**：SPAR、AtomHarness、FlashRUA、Antaedon，以及可作为高频执行器的 VLA/WAM。

**第七组：最新 RUA 组合机制**：Fast-RUA、PRIORA、Emerge-Harness、Emerge-ICL、Bayesian-RUA、Uni-StereoX、VGMP、Auto-Insert、PCAT。重点比较工具、动作先验、上下文、几何状态、不确定性和训练数据闭环各自带来的收益。

每组阅读时都填同一张表：模型负责什么、工具负责什么、观测是否 privileged、何时再次调用模型、如何验收、失败如何恢复、改动是否跨任务、成本如何计算。对 Fast-RUA、PEAR、Phycoder、TurboRUA、SPAR 额外记录训练预算、上下文长度、交互轮数和推理延迟。

## 暂时不做的事

- 不先训练自己的 7B/30B 基座模型；
- 不把 RUA 与 VLA/WAM 用不同任务、不同初始状态和不同成功定义直接比较；
- 不一开始追求真机全自主；
- 不把模型文字中的“完成”当成任务成功；
- 不把共享目录中的代码、权重和日志直接改写。
