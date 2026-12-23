# Robot-Use Agent（RUA）方向调研

更新时间：2026-12-16（北京时间）

## Astra 之后，大家都在怎么训练 RUA？

Astra 的原生控制实验展示了通用视觉语言模型如何从相机和机器人状态直接决定下一步末端动作。后续研究既用 Astra 做控制基线，也用它生成交互轨迹。PEAR 到 SPAR 的八项工作都有 Qwen3.8-27B 谱系的版本，这为比较提供了一个共同参照。FlashRobo 继承了已经做过机器人 RL 的 PEAR 权重，SPAR 的 92 ms 来自 9B。比较时要记录实际使用的 checkpoint。[Astranomy](https://research.nvidia.com/labs/srl/projects/astranomy/) · [PEAR](https://arxiv.org/html/2611.18562v2) · [FlashRobo](https://github.com/xiyuanyang45/FlashRobo) · [PyRUA-Coder](https://arxiv.org/html/2612.17172v1) · [SPAR](https://arxiv.org/html/2612.22941v1)

| 模型怎样学 ↓ / 怎样操控 → | Direct Action | Tool Call | Code as Policy |
| --- | --- | --- | --- |
| 从通用基座做机器人 RL | PEAR | Neso-27B | |
| 监督后训练 | | ETA0-27B | Lento 1.0 |
| SFT → 在线 RL | | | Fast-RUA、PyRUA-Coder 1.0 |
| 在已会操控的 checkpoint 上继续 RL | FlashRobo（从 PEAR 出发） | | |
| 具身 CPT → 联合 SFT → 多轮 RL | SPAR | | |

矩阵按各项工作的主版本标注。Neso-4B 另有蒸馏后再做 RL 的流程。空白表示八项样本未覆盖该组合。

### 模型如何操控机器人？

| 接口 | 模型每轮交付什么 | 应该另外记录什么 |
| --- | --- | --- |
| Direct Action | 固定格式的末端目标位姿或增量，以及夹爪目标。底层控制器负责跟踪 | 坐标系、绝对或相对位姿、一个输出执行多久、何时重新观测 |
| Tool Call | 工具名和参数，例如测量、移动或夹爪命令 | 工具返回图像、几何量还是已封装的抓取结果，以及感知与控制由谁负责 |
| Code as Policy | 可执行的 Python 代码，能组合调用、做计算、读取结果并条件分支 | 环境能否在一段代码内重新观测，能否中断，代码调用的是位姿原语、感知模块还是完整技能 |

这里按**模型输出与执行器之间的接口**分类。Neso 用 MCP 调用 `move_by`、`move_to` 和 `set_gripper`，因此归 Tool Call，同时标注「直接末端控制」。Fast-RUA 用 Python 调动同类动作原语和空间感知工具，归 Code as Policy。固定格式的位姿 JSON 本身也可以经工具包装，图中用附注表达这种重叠。[Neso 附录 B](https://arxiv.org/html/2612.02557v1) · [Fast-RUA §3.1](https://arxiv.org/html/2612.06021v3) · [SPAR §2.1](https://arxiv.org/html/2612.22941v1)

### 模型如何学会操控机器人？

| 工作与公开时间（arXiv 投稿日为 UTC） | 控制接口 | 27B 版本如何获得能力 | 最值得对照的证据 |
| --- | --- | --- | --- |
| [PEAR](https://arxiv.org/html/2611.18562v2)，11 月 13 日投稿 | Direct Action。每轮给一个末端目标，由 IK 和控制器执行 | **Pure RL**。通用基座 → 仿真 robot-use RL，先 LIBERO，再扩到 RoboDojo 的两项任务 | LIBERO 从 1.6% 到 74.4%。在 RoboDojo 两项训练任务的真机版本中，未训练基座成功 0/30，仅用 LIBERO 训练成功 7/30，续训 RoboDojo 后成功 18/30 |
| [ETA0-27B](https://openmoss.ai/OpenETA/)，12 月公开 | Tool Call。结构化调用笛卡尔操作原语，并读回状态 | **纯监督后训练**。多源数据混合 SFT → 闭环工具调用微调，在线 RL 列为下一阶段 | OpenETA 项目页的统一配置下，LIBERO 为基座 18.25%、ETA0 83.25%。该配置测得 PEAR 为 65.25%，PEAR 在原论文配置下为 74.4% |
| [Neso](https://arxiv.org/html/2612.02557v1)，12 月 1 日投稿 | Tool Call（MCP）。动作参数直接指定末端位姿或夹爪 | **Pure RL**。27B 用 LIBERO-Spatial 的树形课程、可验证进度和分阶段上下文管理。4B 另走成功轨迹蒸馏 → RL | 27B 论文报告 LIBERO-Spatial 70.6%。这里是 Spatial 子套件。适合和 PEAR 对照探索、奖励和上下文 |
| [Fast-RUA](https://arxiv.org/html/2612.06021v3)，12 月 3 日投稿 | Code as Policy。Python 可组合分割、深度定位、几何和运动，并读回新观测 | **SFT + RL**。仿真专家的短代码轨迹 → LIBERO 在线 GRPO | 同一工具 harness 上，论文报告直接 RL 在留出的 RoboLab 上为 45.0%，SFT 后再做 RL 为 50.8%。两条路线的推理长度也不同 |
| [FlashRobo](https://github.com/xiyuanyang45/FlashRobo)，12 月 3 日发布模型、4 日发布报告 | Direct Action。继承 PEAR 的动作协议 | **在 PEAR 上继续 RL**。成功时偏好较短推理，另用自己的决策轨迹训练 DFlash2 草稿模型，并优化量化与解码 | 作者报告 LIBERO 每次决策的思考时间从未加速 PEAR 的 18.2 秒降至 1.3 秒，和已加速 PEAR 比是 4.3 → 1.3 秒。两张 B300 的部署成绩与训练增益应分别记录 |
| [PyRUA-Coder 1.0](https://arxiv.org/html/2612.17172v1)，12 月 10 日投稿 | Code as Policy。统一 Robot API，短 Python 与行级注释共同表达动作和上下文 | **SFT + RL**。在 LIBERO、RoboDojo 蒸馏 Astra 的成功轨迹，再用在线 GRPO 和稀疏任务成功奖励 | 相比只输出代码，加入行级任务注释的版本更少陷入重复循环，在两个未见基准上分别提升 6.6 和 12.1 个百分点 |
| [Lento 1.0](https://arxiv.org/html/2612.18627v1)，12 月 11 日投稿 | Code as Policy。少量通用原语、语义定位、执行回执和短 Python cell | **Pure SFT**。从四个仿真来源筛选 6,584 条闭环轨迹，其中 6,253 条用于 LoRA 训练，保留条件验证和恢复 | LIBERO 来源的消融中，离线示范编译成代码的四套件平均为 14.08%，仿真闭环轨迹监督为 51.00%。两组轨迹的回合数、长度和动作原语分布也有差异 |
| [SPAR](https://arxiv.org/html/2612.22941v1)，12 月 14 日投稿 | Direct Action。以原生文本 token 输出相对末端目标，由低层控制器跟踪 | **CPT → Co-SFT → 多轮 RL**。用真实与仿真轨迹持续预训练，再做机器人和通用多模态联合 SFT，最后以前沿进度奖励后训练 | ~50 万条真机轨迹、7 个硬件平台、7 套仿真。单张 RTX 5090D 上，9B 的 LIBERO 单步 P50 为 92 ms，长回合在线评测的 P50 为 156.3 ms |

11–12 月的八项工作是主样本，下面几项补足训练信号的对照。Phycoder 用二元结果奖励、固定长度物理状态和不同的长轨迹信用分配做 Pure RL。TurboRUA 用 SFT、进度和效率奖励及推理时上下文管理训练小型原生策略。Robo-MOPD 的学生先按自身策略访问状态，再接受对应领域专家的 token 监督。后者应单列为在策略蒸馏，和只看离线教师轨迹的 SFT 对照。[Phycoder](https://arxiv.org/abs/2612.15470) · [TurboRUA](https://arxiv.org/abs/2612.21840) · [Robo-MOPD v3](https://arxiv.org/abs/2611.30997v3)

### 五个问题怎样落到证据上？

| 问题 | 有区分力的比较 |
| --- | --- |
| Direct Action 和 Code as Policy 哪个更有潜力？ | 用 PEAR/FlashRobo/SPAR 拆解直接控制的速度来源，用 Fast-RUA/PyRUA-Coder/Lento 追踪代码的收益。做接口消融时统一可用原语、视觉证据、失败反馈与预算，分别测短任务精度、长任务恢复和新任务泛化。公开 checkpoint 之间的差距只能描述整套系统表现 |
| SFT 是否必要？ | PEAR 和 Neso 说明有些设置能靠 RL 冷启动。Fast-RUA 在同一工具 harness 里有带与不带 SFT 的对照。Lento 进一步提示要比较监督样本是否包含失败后的有效决策。我们的提问应落到 SFT 节省了多少环境交互，以及对最后的成功率、推理成本和迁移有何影响 |
| Harness 应提供多少能力？ | Lento 用相同来源的监督数据比较开放代码和少量标准原语。27B 学生在后者上四套件均值从 24.45% 到 51.00%，Astra 两种接口的差距较小。落实到项目时，可先固定动作原语，再检验几何工具或回执在干净场景和传感扰动下的作用 |
| Environment Scaling 扩什么？ | 拆成任务、场景、机器人、传感器、仿真器与真机数据覆盖。Neso 可观察单套件训练后的迁移，Lento 可观察多仿真来源 SFT，SPAR 可观察真实轨迹加仿真和早期训练的组合。要测环境多样性本身，固定采样量、推理预算和接口，训练留一类环境，分别汇报同分布与留出结果 |
| 怎么公平评测？ | 既保留作者原生系统作整套对照，也提供资源和观测匹配的受控对照。发布 checkpoint、任务/seed、控制语义、可见信息、超时与重试、仿真暂停规则和独立验收。成功率、决策延迟、真正执行耗时、token 与失败恢复分别报告 |

依据可从 [Fast-RUA §4.3](https://arxiv.org/html/2612.06021v3)、[Lento §4.3、附录 9](https://arxiv.org/html/2612.18627v1)、[Bayesian-RUA](https://arxiv.org/abs/2612.22791)、[AtomHarness](https://arxiv.org/abs/2612.22959)、[FlashRUA](https://arxiv.org/abs/2612.13580v4) 的原文继续核对。FlashRUA 的排队与抢占和 FlashRobo 的推理提速属于两项独立工作。

### 12 月 16 日更新

本轮核对作者论文、项目页和模型卡，并查看 [arXiv Robotics 12 月 16 日公告](https://arxiv.org/list/cs.RO/new)。[Robo-MOPD v3](https://arxiv.org/abs/2611.30997v3) 在 12 月 15 日修订，补足多教师在策略蒸馏。[RoboRSIBench](https://arxiv.org/abs/2612.25122) 和 [ReSET](https://arxiv.org/abs/2612.24820) 均于 12 月 15 日 UTC 投稿，列在 12 月 16 日公告。前者把练习与单次考试分离以测技能迁移，后者测何时由 RUA 接管冻结 VLA。它们分别补充评测和运行时机制。[Uni-MapX v2](https://arxiv.org/abs/2612.22483v2) 于 12 月 15 日更新了标题，摘要仍使用 Uni-StereoX 名称。

作者交流可以围绕能复用的资产展开，优先讨论统一回合日志、任务与扰动版本、失败片段和报告字段。用同一份记录回答「当时看到了什么、发了什么动作、实际发生了什么、为何重试」，环境接口、部署差异和失败经验才能在不同项目间核对。

## 背景与专题索引

### 1. RUA 的共用闭环

RUA 目前不是一个像 VLA 那样边界已经统一的模型类别，更像一种**具身系统范式**：通用视觉语言模型或代码智能体作为决策核心，通过一个机器人 harness 读取观测、调用感知/动作工具或编写控制程序，再根据执行反馈继续决策。

一个实用的系统分解是：

```text
任务指令 + 相机/状态观测
        |
        v
通用 VLM/LLM（决定下一步做什么）
        |
        +--> 感知工具：检测、分割、深度、测量、抓取候选
        +--> 动作工具：移动、夹爪、技能、策略、ROS/终端接口
        +--> 记忆：当前回合、历史失败、可复用代码/技能
        +--> 编排：调度、验证、停止、重试、安全和日志
        |
        v
机器人执行 -> 新观测/结果 -> 再决策
```

这里的关键对象不是单独的“大模型”，而是三者的组合：

- `F`：负责解释任务、选择工具、写程序、判断是否继续。
- `H`：负责工具、编排、记忆、反馈格式、权限和安全边界。
- `B`：机器人本体、传感器、执行器、驱动和低层控制器。

因此，RUA 的研究问题可以写成：在不为每个任务重新训练动作策略的情况下，如何让一个通用模型通过合适的接口可靠地使用不同机器人完成长时程任务？

### 2. 它与另外三条路线的关系

你提出的 VLA、WAM、VLM+harness、RUA 四分法适合做学习地图，但它们不是完全互斥的四个模型家族。更准确的理解如下：

| 路线 | 决策核心 | 主要学习对象 | 时间尺度 | 典型优点 | 典型短板 |
| --- | --- | --- | --- | --- | --- |
| VLA | 机器人专用视觉语言动作模型 | 观测到动作策略 | 高频、连续 | 快、稳定、部署成本低 | 数据和训练成本高，长程重规划弱 |
| WAM | 联合预测未来观测与动作 | 世界-动作表示/生成器 | 中频到长程 | 可预测后果、支持想象和规划 | 训练与推理重，控制接口仍需设计 |
| VLM + harness | VLM 加固定工具和流程 | 主要学习/设计 harness | 低频决策加工具执行 | 易接入已有 VLA、感知和技能 | 流程可能写死，模型自主发现能力受限 |
| RUA | 通用模型持续使用机器人 | 模型能力、工具接口和运行时共同决定 | 低频但多轮闭环 | 零样本、可编程、能测量/改代码/重试 | 延迟、成本、精细接触控制和安全问题突出 |

所以 RUA 与 VLM+harness 的真正区别不是“有没有 harness”，而是**控制权和接口开放程度**：固定 harness 把模型限制在预设技能调用内；RUA 允许模型自行决定观测方式、调用工具、组合动作，甚至直接写控制代码。另一方面，RUA 可以调用 VLA/WAM 作为低层工具，因此它更像上层系统范式，而不是 VLA/WAM 的替代品。

### 3. 论文与系统专题

#### 3.1 基础：语言模型进入机器人闭环

- **SayCan**：用语言模型提供任务语义先验，再用机器人 affordance 判断技能是否可执行，建立“语言规划 × 可行性”的基本分工。
- **Inner Monologue**：把成功检测、场景描述和人类反馈持续写回上下文，让模型在执行后重规划，而不是一次性生成计划。
- **Code as Policies**：让模型直接生成可执行机器人程序，程序可以读取感知结果、调用控制 API 并包含反馈循环；这一步把模型从“技能选择器”推进到“策略程序生成器”。
- **VoxPoser**：让语言模型生成代码来组合 3D affordance/constraint value maps，再由运动规划器生成闭环轨迹，说明语言推理必须落到几何证据和可执行约束上。

这几篇要学会的不是具体 API，而是四个不变问题：模型看到什么、能调用什么、动作结果如何反馈、失败后谁负责恢复。

#### 3.2 近期 RUA 的三种代表设计

**A. 原生接口 / 极薄 harness：OpenRUA**

OpenRUA 给代码智能体一个工作区、ROS 2 文档和终端访问，感知被表示为文件 I/O，操控被表示为编写和执行程序，不预置专门的机器人原语。论文报告其在 CaP-Bench 和 LIBERO-PRO 上取得较高的 zero-shot 结果；分析中还观察到智能体会自行写图像/深度处理程序、建立运动客户端并在一部分回合中形成闭环控制。具体分数和设置应以 OpenRUA 论文原文为准，不能直接外推到本项目。

它最重要的启发是：原生软件接口本身可能已经是足够强的 action space；但它也暴露了 RUA 的风险，结果依赖闭源模型、代码执行权限、长延迟和可靠的安全沙箱。

**B. 感知增强 harness：Robo-Harness K1**

K1 不改变 VLM 架构，而是把校准深度、持久视觉锚点、空间测量和抓取假设作为感知工具，模型决定什么时候测量、如何使用证据以及动作后是否再测量。它报告了明显的感知增强收益，说明“给模型更好的空间证据”值得作为独立变量研究；具体模型和分数应以 K1 论文原文为准。

**C. 开放模型和统一训练 harness：uni-robot-agent**

该工作把不同仿真器和真机的操作统一成共享工具、环境适配器、服务层和编排层，强调无 privileged input、反馈可验证、动作执行与模型推理可以流水线重叠，并把交互记录组织成可训练数据。论文的目标不是只做一次 zero-shot demo，而是为开放模型的后训练建立统一底座。

这三种设计对应三条研究轴：

1. harness 越薄，模型自主发现能力越强，但安全和可控性越难；
2. perception 工具越强，几何落地越稳，但接口可能重新变成固定流程；
3. 统一 harness 越规范，越适合跨 embodiment 数据收集和训练，但必须避免把 simulator privileged information 偷渡给模型。

#### 3.3 我们已有的本地切入口

工作区此前已经核对过 A100 上的 **PyRUA-Lean、RPent 和 LIBERO-PRO**：PyRUA-Lean 让模型通过 `robo` Python 对象编排定位、移动、抓取、检查和重试；RPent 提供递归物理智能体的感知、记忆和执行能力。PyRUA-Lean 文档给出了 `pyrualean api` 和 LIBERO-PRO 单回合入口，适合用来理解“模型看到的 API 是什么”和“程序如何闭环执行”。

因此，本项目不必从空白开始搭建机器人控制底座，先复用公开代码做接口审计和最小闭环更合理。外部代码和资产应固定来源与版本，复制到获准的项目环境后再修改；它们不属于当前仓库的迁移内容。

#### 3.4 按系统职责查找论文

把 2025–2026 年的工作按“模型在闭环中的职责”重新分类，比按论文标题分类更适合学习。

| 分支 | 模型负责什么 | 代表工作 | 主要问题 |
| --- | --- | --- | --- |
| System 2 调度 | 选择下一个技能、子目标或冻结策略 | SayCan、Inner Monologue、Being-0、Harness VLA、Pigey、NovaPlan、NavGPT-3 | 子目标何时结束，如何监控和恢复 |
| Code as Policy | 编写程序、行为树、约束或目标 | Code as Policies、ProgPrompt、RoboScript、VoxPoser、ReKep、CaP-X、AgentChord | 代码能否表达正确目标，程序错误如何验证 |
| LLM as Policy | 直接输出位姿、位移、关节或动作块 | MotorMind、RoboDawn、GPT-Policy、RoboICL、Show-Harness、OpenRUA | 延迟、空间精度、动作尺度和上下文长度 |
| Perception / Geometry Tools | 调用深度、分割、测量、抓取和虚拟视角工具 | K1、VIA、SpatialHarness、WAA、RobotUse、uni-robot-agent | 工具收益是否来自真实证据，是否引入 privileged state |
| Skill Reuse | 保存成功程序、修复、示范和失败教训 | RoboMemory、RoboHarness、Teach and Grow、Skill2Real、ReTrace、Skill-RSI | 记忆是真正迁移还是只是增加重试次数 |
| Harness Evolution | 修改工具、记忆、编排和验收器 | RACaP、ASPIRE、COAP、Zetta、PhysEvo、RHO、AdaHVLA、DynaHarness | 如何评估改动、如何防止过拟合和回归 |
| Agentic Training | 让模型选择练习目标、标签、轨迹或训练过程 | PEAR、HARBOR、SEES、RoboClaw、Robo-COP、VAGEN | 长轨迹成本、奖励黑客、训练稳定性 |

这张表说明，RUA 研究并不等于“让 LLM 输出机器人动作”。真正的前沿集中在三件事：**动作接口设计、执行时验证与恢复、以及从交互经验中改进 harness 或策略**。

#### 3.5 2025–2026 值得重点追踪的论文群

##### A. 直接控制与原生代码接口

- **MotorMind**（Li et al., arXiv:2609.38078）：用 scaffold 把通用 VLM 变成 zero-shot 操作控制器；本地综述记录其在 LIBERO-PRO 基础套件达到 66.7%，扰动集 53.8%，更强模型达到 83.3%。
- **Show-Harness**（Chen et al., arXiv:2609.10522）：研究只给 VLM 视觉和动作接口时，动作尺度、反馈和示例如何影响精细操作。
- **RoboICL**（Liu et al., arXiv:2609.34261）：把演示和有限交互记忆分开，研究 in-context learning 如何帮助多任务机器人控制。
- **OpenRUA**（Chu et al., arXiv:2610.02459）：把机器人暴露为 ROS 2 和文件系统，交给通用 coding agent 直接操作，是“最薄 harness”的代表。
- **Agent as Policy**（Jia et al., arXiv:2609.12541）：研究通用模型直接作为机器人策略的系统边界，适合和 VLA/WAM 做同接口比较。

##### B. 感知增强与空间工具

- **Robo-Harness K1**（Li et al., arXiv:2609.29389）：校准深度、空间测量、视觉锚点和抓取建议由模型按需调用。
- **SpatialHarness**（Wang et al., arXiv:2610.12457）：把虚拟视角和对象姿态作为 test-time spatial scaffolding，重点看空间证据对真实插入任务的影响。
- **VIA、WAA、RobotUse、RoboHarness**：把几何、运动规划和控制放到后端，模型负责编辑动作候选或选择工具。
- **uni-robot-agent**（Yuan et al., arXiv:2611.01560）：用共享工具、适配器、服务层和编排层支持开放模型，并强调不使用 privileged input。

##### C. 记忆、技能和跨任务迁移

- **RoboMemory**（Lei et al., CoRL 2026）：多记忆架构，把情景、语义和交互经验分开，研究物理环境中的长期学习。
- **RoboHarness**（Li et al., arXiv:2603.24060）：用执行轨迹构建记忆增强的 policy harness，研究跨任务 in-context adaptation。
- **RoboQuest**（Liu et al., arXiv:2610.10388）：把搜索、检查和测试纳入 generalist physical agent，关注 agent 是否会主动探索而不是过早停止。
- **Teach and Grow、Skill2Real、ReTrace、Skill-RSI**：分别研究示范形成可复用 skill block、仿真技能迁移到真机、失败修复作为技能、以及通过考试冻结可复用技能。
- **RACaP**（Li et al., arXiv:2609.29394）：在部署前进化 policy interface、harness 和 memory，运行时变成函数调用。

##### D. 动态 harness、监控和安全

- **Harness VLA、Pigey、NovaPlan、NavGPT-3**：把停止、切换、局部恢复和线程调度从单一模型调用中分离出来。
- **DynaHarness**（Deng et al., arXiv:2609.40306）：把停止、切换和恢复放进确定性层，消融显示低层接触能力是关键收益来源。
- **Safety Chip、RoboSafe、RoboGuard、CORE、FORTRESS**：用时间逻辑、几何区域或控制屏障过滤器约束 LLM 生成的动作。
- **AgentChord、Code-as-Monitor、SafeHarness、Thea**：把预计失败编译成监控和恢复分支，减少执行中再次调用大模型的需求。

##### E. 自我改进与 agentic training

- **HARBOR**（Li et al., CoRL 2026）：面向 agentic robot RL 的 harness 框架，把 rollout、评价、训练和部署组织成可扩展闭环。
- **PEAR**：后训练开放推理模型，让模型通过 agentic RL 学会机器人交互。
- **ASPIRE、COAP、Zetta、PhysEvo、RHO、EmbodiedRSI**：从执行轨迹中修改工具、程序、编排或评估器，并通过开发集/验证集门控改动。
- **SEES、RoboClaw、Robo-COP**：把失败轨迹、局部修复和成功片段转成策略训练数据。

当前最重要的空白是：多数工作能改进单个任务的程序、工具或策略，但很少能在固定预算下同时证明跨任务泛化、无回归和真实机器人收益。

#### 3.6 评测基准

| 基准类型 | 代表基准 | 主要测什么 |
| --- | --- | --- |
| 传统策略基准 | LIBERO、LIBERO-PRO、RoboDojo、RoboTwin 2.0、RoboCasa365、RoboLab | 动作策略或 agent 在具体任务上的成功 |
| agent 决策基准 | EmbodiedBench、CaP-X、EmbodiedSWE、LADDER、KinDER | 规划、写代码、调度冻结策略和物理推理 |
| 跨 embodiment 基准 | RobotWorld、RoboColiseum、RoboQuest、RoboMemArena | 多机器人、多任务、记忆和交互预算 |

比较 RUA 时至少固定：可见观测、动作抽象层级、是否有深度/姿态、反馈频率、最大调用次数、是否暂停仿真、reset 方式和成功判定。

本地综述中的重要警告：agent 在推理 benchmark 上可能领先 VLA/WAM，但在精细接触、动态控制和双臂协调上仍弱；仿真暂停会隐藏延迟；读取物体真值、固定目标坐标或任务专属提示会破坏公平比较；更长的重试预算可能比学习本身带来更大收益。

#### 3.7 已报告的能力和限制

在这批工作覆盖的设置里，RUA 已展示高层语义、工具选择、空间测量、程序组合与失败恢复能力。SPAR 的单臂实时示例也表明速度取决于模型和执行方式。涉及接触、双臂协调与跨硬件泛化时，各论文的现场证据和成功标准差异很大。[PEAR](https://arxiv.org/html/2611.18562v2) · [SPAR](https://arxiv.org/html/2612.22941v1) · [Lento](https://arxiv.org/html/2612.18627v1)

更现实的系统形态是：RUA 负责任务分解、测量、选择工具、检查、恢复和记忆；VLA/WAM/技能负责快速动作、未来预测和局部闭环；独立安全层负责约束、watchdog、急停和验收。

#### 3.8 PEAR、Fast-RUA、SPAR 的对照

这三个名字已经完成身份核验，但不在同一层级：

- PEAR 是无 harness、无外部工具的 native RUA agentic RL；
- Fast-RUA 是工具增强、简洁推理、开放模型后训练和本地实时部署；
- SPAR 是从 embodied pre-training 到 System 1 实时控制的完整 native foundation-model pipeline。

因此要同时比较它们，必须分开记录：模型是否更新、是否有外部工具、是否依赖 VLA/技能先验、调用频率、训练数据规模、推理延迟和真实机器人验证。具体数字与出处见 [重点名称核验](NAMED_WORKS_2026-12-15.md)。

#### 3.9 2026 年 12 月 14 日投稿的运行时与训练工作

12 月 14 日的集中投稿把 RUA 的系统问题进一步拆开了，不能再只用“tool-free vs. tool-augmented”二分：

| 新问题 | 代表工作 | 学到的机制 |
| --- | --- | --- |
| 是否每一步都需要 LLM | AtomHarness、FlashRUA、Antaedon | 原子动作、动作队列、局部监控、短步闭环 |
| 低层动作是否应由技能/VLA 提议 | PRIORA、Emerge-Harness、Emerge-ICL | learned action prior、skill-specific harness、统一交互上下文 |
| 工具输出是否应是一个点估计 | Bayesian-RUA、Uni-StereoX、VGMP | 后验不确定性、带新鲜度的 metric state、几何约束 primitive |
| 代码策略为什么调不出来 | Auto-Insert | 固定阶段拓扑、离线标定、禁止未校准 assertions |
| RUA 如何反哺策略训练 | PCAT | 根据 student rollout 生成经过重放验证的示范 |
| memory 是否真正带来迁移 | Controlled Memory Evaluation | 固定 agent 后只变 memory，区分检索收益和推理收益 |

这批工作给本项目带来一个更具体的系统图：任务级 RUA 负责规划、上下文和恢复；几何状态、动作先验、原子动作与局部 watchdog 分别承担测量、执行和低延迟控制；失败修复可以留在 runtime，也可以转成训练数据。

## 4. 当前最值得关注的研究问题

### 4.1 模型能力还是 harness 能力？

同一个模型更换工具和反馈格式，成绩可能大幅变化。需要把模型、harness、机器人和任务拆开做消融，而不是只报最终成功率。

### 4.2 低频推理如何控制高频接触？

RUA 的通用模型调用通常以秒计，而抓取、插入、碰撞和滑落在毫秒级发生。实用系统必须把高频控制交给动作工具、VLA、控制器或局部闭环，RUA 负责目标、测量、重规划和异常恢复。长延迟、成本和精细接触失败是当前主要瓶颈。

### 4.3 如何让“成功”可验证？

模型说“完成了”不等于任务完成。验收器必须来自真实观测、几何关系、力/触觉或独立状态估计；不能把 simulator 的 success predicate 作为测试时的隐形输入。

### 4.4 如何从零样本走到可训练？

合理路径是：zero-shot 工具调用 → 保存完整交互轨迹 → 失败归因与记忆 → agentic SFT/蒸馏 → 再考虑 RL。K1 已展示用少量 teacher tool traces 训练紧凑学生模型的路线；uni-robot-agent 则把跨环境交互统一成可训练记录。

### 4.5 如何评估成本、延迟和安全？

RUA 的每次动作都可能触发一次模型调用，失败重试会放大 token、时间和真机监督成本；因此成功率之外必须记录调用次数、token、墙钟时间、动作生效延迟、重试次数和安全停机次数。

## 5. 对本项目的判断

RUA 值得自学，但学习目的应限定为以下四点：

1. **掌握 agentic embodied system 的完整闭环**：从图像和语言，到测量/工具，到动作，再到执行反馈和恢复。
2. **理解 harness 是研究变量**：能独立设计工具、上下文、记忆、调度和安全边界，并用消融说明它们各自的作用。
3. **建立跨 VLA/WAM/RUA 的比较能力**：知道何时把 VLA/WAM 当作低层动作工具，何时让 RUA 直接写程序，不能把不同时间尺度的系统只用一个成功率硬比较。
4. **为后续研究留下可训练的数据和接口**：每个回合保存观测、模型请求、工具参数、执行反馈、失败原因和最终结果，使以后能做 SFT、蒸馏、记忆学习或 RL。

第一阶段不以训练一个大模型为目标，也不以追求论文最高分为目标。完成一个可复现、可解释、可比较、可安全停机的最小 RUA 闭环，才是本项目的首个成功标准。

## 参考入口

- [OpenRUA](https://arxiv.org/abs/2610.02459) · [代码](https://github.com/terminalworld/OpenRUA)
- [Democratizing Robot-Use Agents / uni-robot-agent](https://arxiv.org/abs/2611.01560) · [项目页](https://openrua.ai/uni-robot-agent)
- [Robo-Harness K1](https://arxiv.org/abs/2609.29389) · [项目页](https://robo-harness.github.io/k1/) · [代码](https://github.com/Robo-Harness/k1)
- [PyRUA-Lean 文档](https://dagroup-pku.github.io/PyRUA-Lean/docs/)
- [Code as Policies](https://arxiv.org/abs/2209.07753)
- [Inner Monologue](https://innermonologue.github.io/)
- [VoxPoser](https://voxposer.github.io/)
- [CaP-X](https://arxiv.org/abs/2603.22435)
