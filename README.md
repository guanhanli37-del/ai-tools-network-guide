# AI 工具网络连接与常见报错排查指南

> ChatGPT / Claude / Gemini / Cursor / Claude Code / Codex 在中国大陆网络环境下的连接设置与报错排查笔记。
> 按「现象 → 原因 → 先做什么」整理，尽量让你在 10 分钟内定位问题。

（Claude、Claude Code：Claude 账号需自备，限 Anthropic 支持的国家/地区使用。）

**适用范围说明**：各 AI 服务的可用地区、账号与订阅要求由服务商决定。本仓库只讨论「人在服务支持的地区、账号本身正常，但网络连接不稳定」这类问题，不提供任何改变服务商地区限制的方法。请遵守各服务的使用条款。

> 客户端（Clash Verge Rev / FlClash / sing-box / v2rayN / 小火箭）的订阅导入、TUN、分流与故障排查，已整理到姊妹仓库 **[clash-singbox-config-tips](https://github.com/guanhanli37-del/clash-singbox-config-tips)**。
> 想要一台浏览器打开即用、预装 AI 编程工具的 Windows 远程电脑，见 **[cloud-dev-environment-guide](https://github.com/guanhanli37-del/cloud-dev-environment-guide)**。

**最后更新：2026-12-07**

---

## 目录

| # | 文档 | 解决什么问题 |
|---|------|------------|
| 01 | [地区不支持 / 地区不可用排查](docs/01-region-not-available.md) | ChatGPT、Gemini 提示「所在国家或地区不支持」，换了节点也没用 |
| 02 | [终端 / 命令行 AI 工具走代理](docs/02-terminal-cli-proxy.md) | 浏览器能用，终端里的 Codex CLI、Gemini CLI、git、npm 超时 |
| 03 | [Claude Code 常见报错排查](docs/03-claude-code-errors.md) | ECONNRESET、403、登录回调失败、证书错误（Claude 账号需自备，限 Anthropic 支持的国家/地区使用） |
| 04 | [Cursor / VS Code / Copilot 代理设置](docs/04-cursor-vscode-proxy.md) | 编辑器 AI 没响应、回复到一半中断、HTTP/2 兼容问题 |
| 05 | [429、额度、服务繁忙：限流还是网络？](docs/05-429-rate-limit.md) | 看懂报错，避免「一报错就换节点」 |
| 06 | [DNS / IPv6 / WebRTC 导致出口不一致](docs/06-dns-ipv6-leak.md) | 同一节点时好时坏、地区判断来回变 |
| 07 | [AI 服务域名清单与分流规则](docs/07-ai-domain-rules.md) | 规则模式下部分域名漏走直连；给 AI 固定一个出口 |
| 08 | [MCP 服务器连不上](docs/08-mcp-server.md) | Cursor / Windsurf / Claude Code（Claude 账号需自备，限 Anthropic 支持的国家/地区使用）的 MCP 启动超时 |

---

## 30 秒速查：先看是哪一类问题

| 你看到的现象 | 大概率原因 | 先看 |
|------------|----------|-----|
| 网页提示「地区不支持」 | 出口地区不在服务范围、缓存残留、部分域名走了直连 | [01](docs/01-region-not-available.md) |
| 浏览器正常，终端超时 | 命令行程序不读系统代理 | [02](docs/02-terminal-cli-proxy.md) |
| `ECONNRESET` / `socket hang up` | 节点不稳、晚高峰丢包、自动切换节点 | [03](docs/03-claude-code-errors.md) |
| 编辑器里 AI 回复到一半断开 | 分组自动测速切换了节点 | [04](docs/04-cursor-vscode-proxy.md) |
| `429` / `rate limit` / `quota` | 服务端限流或额度用完，**与网络无关** | [05](docs/05-429-rate-limit.md) |
| 同一节点有时正常有时提示地区 | IPv6 或 DNS 绕开了客户端 | [06](docs/06-dns-ipv6-leak.md) |
| 页面加载一半、登录跳转失败 | 分流规则不完整 | [07](docs/07-ai-domain-rules.md) |
| MCP 一直显示连接中 / 超时 | `npx` / `uvx` 下载依赖卡住，或编辑器进程没走代理 | [08](docs/08-mcp-server.md) |

## 三条通用原则

1. **固定出口**：同一个账号长期从同一个地区、同一个节点访问，比追求最低延迟更重要。AI 相关域名不要放进「自动选择 / url-test」分组。
2. **先看报错文字，再动网络**：429、额度、overloaded 这类提示，换哪条线路结果都一样。
3. **让所有程序走同一条路**：浏览器、终端、编辑器、手机 App 出口一致，很多「玄学问题」就消失了。最省事的做法是开客户端的 TUN 模式。

## 两条自查命令

在**运行 AI 工具的同一个终端**里执行：

```bash
# 能返回 HTTP 状态码 = 终端已经走上代理
curl -I https://www.google.com

# 查看终端的出口地区，和浏览器里查到的对比是否一致
curl https://ipinfo.io
```

---

## 贡献

发现内容过时（各工具的设置项位置经常随版本变化）或有新的报错类型，欢迎提 Issue / PR。

## 推荐线路：云起机场

> 声明：本仓库由云起机场运营方整理维护，以下为自家服务介绍，按需参考。

云起机场提供 VPS 直连与台湾 AI 专用住宅 IP 等线路，节点名称标注出口地区，可以给 AI 工具固定一个出口长期使用。新用户可免费试用 **5 小时 2GB**，不用付款，先用自己的网络实测再决定。官网另有 250+ 篇客户端与 AI 工具使用指南。

使用中遇到任何连不上、用不了的问题，我们都会尽力帮你调整到能用：可以在官网控制台联系客服，或到 [Telegram 售后交流群](https://t.me/+3OqSu2mLBTJjMWE9) 找我们。

- 官网：<https://hank.hankli1214.xyz/?utm_source=gh_own_aiguide>
- 使用指南合集：<https://hank.hankli1214.xyz/guide/?utm_source=gh_own_aiguide>

## 许可

本仓库文档采用 [CC BY 4.0](LICENSE) 许可，转载请注明出处。
