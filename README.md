# Embodied Research Lab

这是一个以真实具身智能研究为驱动、由人和 Agent 共同维护的研究仓库。

当前阶段是 **Phase 0 — Bootstrap the Research Lab**。目标不是搭建完整框架，而是建立最小协作约定，选定第一个真实研究问题，并形成可执行的最小验证计划。

## 当前入口

- [CONSTITUTION.md](CONSTITUTION.md)：研究系统的长期原则
- [AGENTS.md](AGENTS.md)：项目级 Agent 协作规则
- [ROADMAP.md](ROADMAP.md)：阶段目标和近期任务
- [CONTEXT.md](CONTEXT.md)：当前状态、决定和停留位置
- `research/`：跨项目的知识、证据和结论
- `projects/`：独立研究项目及其代码、配置、实验记录
- `shared/`：经过多次验证后提取的公共代码
- `skills/`：从真实工作中沉淀的 Agent 能力
- [research/meta/resource-inventory.md](research/meta/resource-inventory.md)：远程资源的最近盘点

## 新 Session 入口

先阅读 `README.md`、`AGENTS.md` 和 `CONTEXT.md`；再根据任务读取宪章、路线图和相关项目或研究材料。无需每次遍历整个仓库。开始修改代码或运行实验前，先确认当前状态和已有改动。

## 运行原则

先从一个真实研究问题开始。只有在多个项目中出现稳定重复的需求后，才抽象公共模块、统一接口或新增复杂基础设施。

研究结论需要能够追溯到论文、官方代码、实验记录或明确的推导。公司 GPU 上的数据、代码和产物遵守公司授权与安全规定，不默认同步到个人 GitHub。
