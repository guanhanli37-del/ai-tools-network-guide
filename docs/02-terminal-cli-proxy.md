# 02 终端 / 命令行 AI 工具走代理

浏览器能打开 ChatGPT，终端里的 Codex CLI、Gemini CLI、Claude Code（Claude 账号需自备，限 Anthropic 支持的国家/地区使用）却一直超时——这是因为**多数客户端默认只设置「系统代理」，而命令行程序通常不读系统代理**。

## 三种做法（按推荐顺序）

### 1. 开启客户端 TUN 模式（最省事）

Clash Verge Rev、FlClash、sing-box、v2rayN 等都支持 TUN。TUN 在系统层面接管全部流量，不依赖工具是否读取环境变量，终端、编辑器、WSL 外的所有程序都会走代理。需要管理员权限。

### 2. 设置环境变量

端口以客户端里的「混合端口 / mixed-port」为准（Clash Verge Rev 默认 7897，很多 Clash 系客户端是 7890）。

**macOS / Linux（bash / zsh）**

```bash
export HTTPS_PROXY=http://127.0.0.1:7897
export HTTP_PROXY=http://127.0.0.1:7897
export NO_PROXY=localhost,127.0.0.1
```

想长期生效就写进 `~/.zshrc` 或 `~/.bashrc`。

**Windows PowerShell**

```powershell
$env:HTTPS_PROXY="http://127.0.0.1:7897"
$env:HTTP_PROXY="http://127.0.0.1:7897"
```

**Windows CMD**

```cmd
set HTTPS_PROXY=http://127.0.0.1:7897
set HTTP_PROXY=http://127.0.0.1:7897
```

注意：环境变量只对**当前窗口**以及之后在这个窗口里启动的程序有效。新开窗口要重新设置。

### 3. 工具自带的代理参数

部分工具有 `--proxy` 之类的选项，运行 `工具名 --help` 查看。

## 常用开发工具单独设置

| 工具 | 设置方法 |
|-----|---------|
| git（HTTPS 仓库） | `git config --global http.proxy http://127.0.0.1:7897` |
| git（SSH 仓库） | 在 `~/.ssh/config` 里给 `github.com` 配 `ProxyCommand`，或改用 `ssh.github.com` 的 443 端口 |
| npm | `npm config set proxy http://127.0.0.1:7897` 和 `npm config set https-proxy http://127.0.0.1:7897` |
| pip | `pip install 包名 --proxy http://127.0.0.1:7897` |
| curl | 读取 `HTTPS_PROXY`，或 `curl -x http://127.0.0.1:7897 ...` |

取消 git 代理：`git config --global --unset http.proxy`。

> 依赖下载慢，也可以考虑国内镜像（npm / PyPI 镜像）。镜像和代理不要同时乱配，一个包源对应一种方式。

## WSL2

WSL2 是独立的虚拟网络，`127.0.0.1` 指向 WSL 自己，不是 Windows。常见做法：

- 客户端里开启「允许局域网连接（Allow LAN）」，WSL 里把代理地址指向 Windows 主机；
- 新版 WSL 可在 `.wslconfig` 里设置 `networkingMode=mirrored`，之后 WSL 可以直接用 `127.0.0.1`；
- 或者直接在 Windows 上开 TUN（mirrored 模式下效果最好）。

## 登录卡住

命令行 AI 工具第一次运行通常会打开浏览器登录，再回调到本地终端。卡住的常见原因：

- **浏览器和终端走了不同出口**，服务端认为是两次不同的访问 → 让两边用同一个节点；
- **回调用的本机端口被安全软件拦截** → 暂时允许后再试；
- **在远程服务器上运行，本地浏览器访问不到回调地址** → 按工具说明改用设备码或 API 密钥方式登录。

## 长任务中途断开

| 原因 | 处理 |
|-----|-----|
| 客户端自动切换节点 | AI 域名固定到一个节点，不放进自动选择组 |
| 晚高峰丢包 | 换 TCP 更稳的节点 |
| 电脑休眠 / 终端关闭 | 用 `tmux` / `screen` 运行；或者放到不关机的远程机器上 |

## 自查

在**同一个终端**里执行：

```bash
curl https://ipinfo.io
```

能返回 JSON 说明终端已经走代理，并能看到出口地区；超时说明代理没生效。

---

延伸阅读：[终端 AI 工具的网络设置（原文）](https://m.mingfeng-mall.xyz/guide/cli-ai-gongju-daili.html?utm_source=gh_own_aiguide) · [WSL2 走代理](https://m.mingfeng-mall.xyz/guide/wsl-daili-shezhi.html?utm_source=gh_own_aiguide) · [Git 走代理](https://m.mingfeng-mall.xyz/guide/github-git-daili-shezhi.html?utm_source=gh_own_aiguide)

[← 返回目录](../README.md)
