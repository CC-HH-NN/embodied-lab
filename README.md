# Embodied Lab

具身智能研究实验室，用于学习、复现和开展可重复的仿真与模型实验。

## 目录

| 路径 | 用途 |
| --- | --- |
| `projects/` | 项目源码、配置、复现和正式实验 |
| `research/` | 论文笔记、技术理解和跨项目研究结论 |
| [`benchmarks/`](benchmarks/README.md) | 共享 Benchmark 的部署、验收和运行记录 |
| `shared/` | 经过验证且确有跨项目复用价值的代码 |
| `resources/` | 计算资源、环境、网络和权限事实 |
| `.agents/skills/` | 经过实践验证的 Agent 工作方法 |

Benchmark 的详细状态和运行记录保留在本地；公开目录约定见 [`benchmarks/README.md`](benchmarks/README.md)，不要从历史报告标题推断实时状态。

## GitHub 同步

- 远程仓库：`https://github.com/CC-HH-NN/embodied-lab`
- 默认分支：`main`；仓库按公开发布维护。
- 本地修改先检查 `git status`、差异和必要验证；只有用户明确要求时才执行 `git push`。
- 推送前确认没有凭证、原始日志、大型数据、模型权重、checkpoint 或机器专用临时文件。
- `resources/access.local.md` 和 `resources/inventory.local.md` 只记录非敏感事实，不能包含任何凭证内容。

## 研究与协作

- [研究原则](CONSTITUTION.md)
- [Agent 协作规范](AGENTS.md)
- [当前状态](CONTEXT.md)
- [研究路线](ROADMAP.md)
