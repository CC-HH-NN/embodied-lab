# 仿真实验台

`benchmarks/` 管理多个研究项目共享的 Benchmark 环境、版本、部署验收和运行协议。当前状态只看 [RUNBOOK.md](RUNBOOK.md)；`reports/` 保存可追溯的预检、安装和失败证据。

## 边界

- 这里记录上游来源、固定版本、环境路径、验证命令、结果和证据位置。
- 项目特有的配置、正式实验、训练和评测结果放在对应的 `projects/` 或 `research/` 目录。
- 资产、数据集、checkpoint 和原始日志不提交到 Git，只记录来源、版本和服务器路径。
- 不同 Benchmark 保留官方版本和评测协议；只有经过实际验证的共同依赖才可以提取到 `shared/`。

## 目录约定

```text
benchmarks/
  README.md       # 职责和边界
  RUNBOOK.md      # 当前状态、运行入口和验收标准
  reports/        # 每个 Benchmark 一个主报告；历史重试追加在同一文件
  scripts/        # 可复跑的安装或验证脚本
```

## 部署验收

环境安装、导入检查、最小 smoke test、资产下载和正式评测是五个不同阶段。只有完成对应阶段的证据后，RUNBOOK 才能推进状态；源码 clone 成功或 tmux 进程存在都不算部署完成。
