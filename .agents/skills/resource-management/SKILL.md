---
name: resource-management
description: Use when a research task involves remote machines, GPU or storage selection, external directories, data or model assets, environment reuse, permissions, or resource validation.
---

# Resource Management

帮助研究任务安全、有效地使用已有资源，并把经过验证的资源信息留给下一次研究。这个 Skill 不授予额外权限，也不负责完整的实验调度、训练或评测。

## 1. 读取规则

- 先读 `resources/README.md`，再读与任务相关的 `resources/inventory.local.md`。
- 只使用用户明确授权的机器、目录、数据、权重和环境。
- 区分读取、修改、执行和传输权限；权限不明确时询问，不通过扩大扫描范围寻找答案。

## 2. 选择资源

- 明确任务需要的 GPU、存储、数据和软件环境。
- 优先复用已经存在且获准使用的代码、数据、权重和环境。
- 根据兼容性、权限、实时资源状态和成本选择合适资源，不默认使用最强机器。

## 3. 使用前检查

按任务需要检查连接、GPU、磁盘、工作目录、输入数据、输出路径和依赖。已有记录只能作为线索，不能替代实时检查。必要时先做与任务相关的最小 smoke test。

把资源状态分为：

- **Declared**：文档或用户声明；
- **Verified**：实际检查并确认可用；
- **Reproducible**：新 Agent 按记录可以重复使用。

## 4. 执行边界

- 只在授权工作目录中创建和修改文件。
- 不修改共享环境或共享数据，不终止其他用户的进程。
- 不重复下载已有资产，不把公司资源或大文件复制到未授权位置。
- 长时间任务、大规模下载、跨机器传输和修改环境前获得确认。

## 5. 维护记录

任务完成后，只记录有长期复用价值的事实：已验证环境、运行命令、适用条件、故障原因和解决方式。不要把每次临时的 GPU 或磁盘状态都写入长期记录。不要记录凭证，也不能自行修改用户制定的权限和限制。
