# 当前状态

最后记录：2026-12-27。以下内容是交接摘要，不代表实时验证。

AmphionLive × Fast-RUA 是当前首个复现项目。项目源码版本、软件栈和前端合约已完成基础核对；仿真 Harness、控制链路和若干语音服务检查已完成阶段性验收。详细实验记录和机器专属事实保留在本机资源与项目记录中。

当前已从 ModelScope 下载并验证 Fast-RUA-27B-RL（11/11）、DFlash2（6/6）和 SAM3（13/13）文件。独立 serving 与 SAM3 环境仍在 tmux 安装；serving 环境受 FlashInfer wheel 的 GitHub Release 超时影响，按 5 分钟间隔重试。GPU 模型服务尚未启动。任务事件消费者和模型驱动 LIBERO-PRO 成功回合仍未完成。证据见 AmphionLive 报告 `model-serving-assets-2026-12-27.md`。

下一步先补齐上述阻塞项的最小验证，再决定是否扩展 Benchmark 或开展正式评测。资源、资产、GPU 运行和环境变更仍按授权范围单独确认。

详细状态入口：[AmphionLive 项目说明](projects/amphionlive/README.md)、[项目计划](projects/amphionlive/PLAN.md)和 [Benchmark 目录约定](benchmarks/README.md)。
