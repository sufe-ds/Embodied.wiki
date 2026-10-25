# Embodied

> NAO 的具身智能研究、演示框架

## 操作方法

### 前置准备

对于 Windows 系统，推荐安装 Windows [Terminal](https://github.com/microsoft/terminal)，使用最新的 [PowerShell 7](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-windows?view=powershell-7.6) 或 Git Bash 以及 [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/)（这里都不是必须，但是是推荐的）。

对于类 Unix 系统，使用默认的 shell（Bash 或 zsh）就可以，推荐额外安装现代全彩色终端仿真器，如 [Ghostty](https://ghostty.org/)、[Alacritty](https://alacritty.org/) 等。

请安装 [git](https://git-scm.com/) 从 Github 上获取这个项目的源码。请安装 [uv](https://docs.astral.sh/uv/) 来配置 python 环境，这两者是**必须**且**强力推荐**的。

### 下载项目

```bash
git clone https://github.com/sufe-ds/Embodied.git
cd ./Embodied
uv sync
```

### 获取 IP

```bash
uv run embodied discover
```

### 启动 mcp 服务器

```bash
uv run embodied --robot-ip "IP Address from above"
```

### Agent 启动！

目前已经为 [OpenCode](https://opencode.ai/)、[Kimi Code](https://www.kimi.com/code/zh)、[Codex](https://openai.com/zh-Hans-CN/codex/) 配置了项目级别的 MCP，只需要

1. 在项目目录下
2. **已经启动了 MCP 服务器**

就可通过 Agent 使用自然语言与 NAO 机器人交互。

可以做的事情有

1. 让机器人说话（带有肢体动作）
2. 让机器人走路
3. 做一些动作：空气吉他、功夫、滑稽舞蹈……
4. 改变眼睛的颜色
5. （使用有视觉能力的 LLM）让机器人描述看到了什么
6. 使用自然语言编排自动