# 08 MCP 服务器连不上

MCP 服务器让 AI 编辑器调用外部工具（读数据库、搜网页、操作浏览器等）。配置好后一直连不上，大部分问题出在网络：本地型 MCP 第一次启动要下载依赖，远程型 MCP 要直接访问海外地址。

## 先分清两种 MCP

| 类型 | 配置里写的是 | 怎么运行 | 常见网络问题 |
|-----|-----------|---------|-----------|
| 本地启动型 | `command` | 编辑器用 `npx` / `uvx` / `node` / `python` 在本机启动一个程序 | 第一次运行要下载包，卡住就启动超时 |
| 远程型 | `url` | 编辑器直接连一个 HTTP 地址 | 地址在海外，编辑器进程没走代理就超时 |

## 本地型：npx / uvx 下载卡住

1. 先在终端里**手动运行一次**配置里的命令，例如 `npx -y 包名`，看是否卡在下载；
2. 卡住就给 npm、pip / uv 设置代理或镜像（见 [02](02-terminal-cli-proxy.md)）；
3. 手动运行成功、依赖已缓存后，回到编辑器重启 MCP，通常就能连上。

**注意**：编辑器从桌面图标启动时，不会继承你在终端里设置的环境变量。可以在 MCP 配置的 `env` 字段里写代理，或直接开 TUN：

```json
{
  "mcpServers": {
    "example": {
      "command": "npx",
      "args": ["-y", "some-mcp-package"],
      "env": {
        "HTTPS_PROXY": "http://127.0.0.1:7897"
      }
    }
  }
}
```

## 远程型：地址超时

- 先用浏览器打开该地址：能打开说明线路没问题，是编辑器进程没走代理；
- 最省事是开 TUN；只用系统代理时，按 [04](04-cursor-vscode-proxy.md) 给编辑器配置代理；
- 需要登录授权的远程 MCP，授权在浏览器里完成后要回到编辑器，回调失败时在同一网络环境下重试。

## 各编辑器的配置位置

- **Cursor**：设置里的 MCP 页面，或项目里的 `.cursor/mcp.json`；
- **Windsurf**：设置里的 MCP 管理页面；
- **Claude Code**（Claude 账号需自备，限 Anthropic 支持的国家/地区使用）：用 `claude mcp add` 添加，`claude mcp list` 查看状态。

配置文件路径会随版本调整，以各工具官方文档为准。

## 不是网络问题的情况

- 电脑没装 Node.js 或 Python，命令根本找不到；
- MCP 需要的 API 密钥没填或已失效；
- 同时开了太多 MCP，工具列表过长，部分编辑器只加载一部分。

这些情况换线路没有帮助，先看编辑器里 MCP 的输出日志。

---

延伸阅读：[MCP 服务器连不上（原文）](https://m.mingfeng-mall.xyz/guide/mcp-fuwuqi-lianbushang.html?utm_source=gh_own_aiguide)

[← 返回目录](../README.md)
