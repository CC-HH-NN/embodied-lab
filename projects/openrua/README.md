# OpenRUA 最小核查

2026-12-25：已固定源码并完成静态与本机环境检查。当前阻塞是本机没有上游支持的 Linux 容器环境，现有 Python 也缺少运行依赖。下一步是在已授权的 Linux 环境检查 CLI 和容器镜像，再做一次只看相机、不移动机器人的仿真会话。

## 来源与工作区

- 上游：[terminalworld/OpenRUA](https://github.com/terminalworld/OpenRUA)，`main` 核查时指向 [`be7eb6b01cd16ac0b9d55b747fb69008b7e4e601`](https://github.com/terminalworld/OpenRUA/tree/be7eb6b01cd16ac0b9d55b747fb69008b7e4e601)。包元数据为 `0.33.3`，该提交比 `v0.33.3` 标签晚 5 个提交；使用发布包验证时要记录这个区别。
- 源码在 `projects/openrua/upstream/`，是独立 Git Clone，已检出固定提交，未修改；保留非浅克隆历史及原始 `LICENSE`（Apache-2.0）。使用 `--filter=blob:none`，当前提交已检出，较旧版本的文件内容按需获取。外层 Git 用项目级 `.gitignore` 排除该 Clone，只跟踪项目记录。
- 首次运行时，在获准的 Linux 工作区再建立独立的 `workspace/` 作为机器人项目。OpenRUA 会把它挂载到 agent 的 `/workspace`；不要从实验室仓库根目录或 `upstream/` 启动。该目录用于任务代码和输出，值得长期保留的配置、结果摘要和证据路径再写入实验室的项目记录。当前未创建空的运行目录。

## 安装与入口

| 核查项 | 结论 |
|---|---|
| 宿主与依赖 | 上游要求 Linux、Python 3.10+ 和可用 Docker；也记录了通过 `docker` 命令使用 rootless Podman 的方式。CI 的 Python 矩阵是 Ubuntu 3.10/3.12。宿主 Python 依赖含 NumPy、PyYAML、Pydantic 2、APScheduler、Node 22 wheel、Pillow 和 imageio-ffmpeg；`rclpy`、MoveIt、仿真器和容器内 agent CLI 由镜像提供。 |
| 安装方式 | 上游 Quick Start 为 `pip install -U openrua`；本次只请求了 PyPI 元数据，确认有 `0.33.3` wheel，未下载或安装。用 Git 源码构建发行物或仿真镜像时，先按上游 `CONTRIBUTING.md` 用 npm 和 `scripts/terminal_assets.py` 准备 TUI 资源。 |
| 模型与认证 | 运行 agent 时需要所选服务的可用登录（例如 Claude Code 或 Codex 的订阅）或明确配置 API key。上游主流程不需要本地 VLA 权重或额外训练。现有 Windows `codex` 命令可找到，但权限和 Linux 容器内的登录没有验证。 |
| 最小在线入口 | `openrua --robot panda --sim robosuite --agent codex` 选择 Panda / robosuite 原生 `Lift` 场景（ROS 2 Humble、MuJoCo），不选 benchmark。上游记录了相机、关节状态、空操作轨迹和 agent CLI 验证；该记录不覆盖模型调用或任务成功率。 |
| 示例与视频 | 正式的单次运行示例是 `openrua exec panda --bench libero_pro`，使用另一个 ROS 2 Jazzy 镜像，首次需准备仿真依赖和资产。`openrua demo <trial>` 渲染已有录制，需要 `demo` extra；可先从上游 `docs/demos.md` 查看成品与对应命令。 |

依据：固定提交里的 [README](https://github.com/terminalworld/OpenRUA/blob/be7eb6b01cd16ac0b9d55b747fb69008b7e4e601/README.md)、`pyproject.toml`、`docs/install.md`、`docs/simulation.md`、`docs/setup-validation.md`、`openrua/configs/startup/panda-robosuite.json`、`examples/first-task.md` 和 `docs/demos.md`。

## 已执行的验证

| 命令或检查 | 结果 |
|---|---|
| `git ls-remote --symref https://github.com/terminalworld/OpenRUA HEAD` | `main` 与固定提交一致。 |
| `git -C projects/openrua/upstream rev-parse HEAD --is-shallow-repository`；`git -C projects/openrua/upstream status --short --branch` | 固定提交正确，非浅克隆，工作树干净；`git count-objects -vH` 显示 Git pack 共 4.23 MiB。 |
| `py -3.12 -B -`（从源码目录用标准库检查） | 336 个 Git 跟踪的 `.py` 文件均可解析；`tomllib` 验证包版本、许可证、Python 门槛与入口 `openrua.cli:main`；四个启动证据 JSON 可解析。 |
| `py -3.12 -B -m openrua --help`（从源码目录） | 退出码 1：`ModuleNotFoundError: No module named 'yaml'`，由现有解释器未安装 PyYAML 导致。 |
| `Get-Command docker,podman,ros2 -ErrorAction SilentlyContinue`；`wsl.exe --list --verbose` | Windows PowerShell 5.1 / Python 3.12.10；三条宿主命令均未找到。WSL 查询退出码 1、返回帮助；当前用户未发现已注册发行版。未连接远程机器。 |

从 `upstream/` 用 PowerShell 复查静态结果：

```powershell
@'
import ast, json, subprocess, tomllib
from pathlib import Path

files = subprocess.check_output(['git', 'ls-files', '-z', '--', '*.py']).split(b'\0')
paths = [Path(item.decode('utf-8')) for item in files if item]
for path in paths:
    ast.parse(path.read_bytes(), filename=str(path))
package = tomllib.loads(Path('pyproject.toml').read_text(encoding='utf-8'))['project']
evidence = [json.loads(path.read_text(encoding='utf-8'))
            for path in Path('openrua/configs/startup').glob('*.json')]
print(len(paths), package['version'], package['requires-python'],
      package['license']['text'], package['scripts']['openrua'], len(evidence))
'@ | py -3.12 -B -
```

## 最小下一步

先在获准的 Linux 工作区执行下面的宿主预检。若 OpenRUA 未安装，经确认后在项目虚拟环境执行 `python -m pip install 'openrua==0.33.3'`，然后用该环境执行 CLI 检查。`doctor` 只检查，不构建镜像。

```bash
uname -s
python3 --version
docker info --format '{{.ServerVersion}}'
openrua --version
openrua doctor panda --sim robosuite --agent codex
```

镜像和登录检查通过后，在独立 `workspace/` 中启动 `openrua --robot panda --sim robosuite --agent codex`，让 agent 查看相机并描述场景，不移动机器人；以收到相机帧和模型回复为首次通过标准。若缺少镜像，先记录 `doctor` 输出和所需磁盘/网络预算，再确认是否执行构建；首次构建会下载 ROS、仿真依赖和资产，上游文档记录 LIBERO 系列为数 GB。此轮未启动镜像构建、仿真、模型请求或训练。
