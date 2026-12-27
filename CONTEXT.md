# 当前状态

更新时间：2026-12-26

Embodied Lab 已建立 `projects/`、`research/`、`benchmarks/`、`shared/` 和 `resources/` 的基础结构。`projects/openrua/` 已完成最小静态核查；首个全双工具身项目 `projects/amphionlive/` 已登记，AmphionLive 上游源码已固定到提交 `81cb554eac734f47f0b5236f49af46a12a375551`，项目软件栈和前端合约检查已通过。主机、目录、权限和动态环境事实留在本地资源记录中，不在公开状态文件重复；当前只缺三组模型权重，以及后续 Node/pnpm/Rust、Fast-RUA/SAM3/LIBERO-PRO 资产。

仿真实验台的当前状态、环境路径和详细证据保留在本地 Benchmark 记录中；这些记录包含机器专属信息，不纳入公开发布。本仓库只公开 [Benchmark 目录约定](benchmarks/README.md) 和可复用的研究说明。

当前已知进度：RoboTwin 2.0 环境安装和 `pip check` 已通过；LIBERO 三套环境依赖和 `pip check` 已通过，LIBERO 导入预检已通过，PRO/Plus 修复后导入仍需补记；ManiSkill 3 和 RoboDojo 处于最后已知的后台安装阶段。

下一步只处理 Benchmark 的阻塞或未完成验收，不重复启动同一 Benchmark 的安装。资产、数据集、checkpoint、GPU smoke test、系统级修改和容器权限调整必须单独确认。
