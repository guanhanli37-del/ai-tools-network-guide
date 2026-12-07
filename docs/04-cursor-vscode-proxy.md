# 04 Cursor / VS Code / Copilot 代理设置与连接错误

Cursor 基于 VS Code 改造，但它的 AI 功能（聊天、补全、Agent）发往 Cursor 自己的服务器，网络行为和普通 VS Code 扩展不完全一样。

## AI 编辑器的三类网络请求

- **登录**：在浏览器完成，再回调到编辑器；
- **AI 请求**：聊天、补全、Agent，多为**流式传输**，一条回复期间连接要一直保持，中途断开就会「生成中断」；
- **扩展市场与更新**：下载扩展和版本更新。

## 系统代理 vs TUN

| 对比 | 系统代理 | TUN 模式 |
|-----|---------|---------|
| 设置难度 | 客户端开关即可 | 需管理员权限 |
| 编辑器 AI 请求 | 多数版本能读取，但不完全一致 | 全部接管 |
| 内置终端、Git、Node | 大多不读取 | 全部接管 |
| 排查难度 | 难判断哪些没走代理 | 在客户端「连接」页一目了然 |

**结论：优先 TUN。** 不能开 TUN 时，在设置（JSON）里手动指定代理。

## 手动指定代理（VS Code / Cursor 通用）

打开 `settings.json`：

```json
{
  "http.proxy": "http://127.0.0.1:7897",
  "http.proxySupport": "override"
}
```

- `http.proxySupport` 设为 `override` 时，扩展的请求也会使用这里的代理；
- 端口以客户端的混合端口为准；
- JetBrains 系 IDE（Copilot 插件）：`Settings → Appearance & Behavior → System Settings → HTTP Proxy`，选 Manual，填 `127.0.0.1` 和端口。

## HTTP/2 兼容问题（Cursor）

Cursor 的 AI 请求默认使用 HTTP/2 流式传输。部分公司代理、旧版代理软件或网络设备对 HTTP/2 长连接支持不好，表现为请求卡住、没有任何回复。部分版本在设置的 Network 一栏提供「HTTP 兼容模式 / 关闭 HTTP/2」选项和网络诊断按钮。

- 先运行诊断，看哪一项失败；
- **只有确认是 HTTP/2 兼容问题时才改**，正常情况保持默认；
- 选项名称和位置随版本变化，以当前版本的设置页为准。

## 按现象排查

| 现象 | 处理 |
|-----|-----|
| 浏览器里登录成功，编辑器仍显示未登录 | 浏览器和编辑器出口不同或回调失败 → 开 TUN 后重新登录 |
| 模型一直没响应 | 先跑诊断确认能否连上服务器；连得上但没回复，再考虑 HTTP 兼容模式 |
| 回复到一半中断 | 分组自动测速切换了节点 → 改为手动固定节点 |
| 部分请求超时 | 检查系统 IPv6，见 [06](06-dns-ipv6-leak.md) |
| 内置终端里 npm / git 超时 | 只开了系统代理 → 开 TUN 或设环境变量，见 [02](02-terminal-cli-proxy.md) |

## 分流建议

编辑器的 AI 请求主要是文本，流量很小；真正耗流量的是下载依赖和更新。如果希望编程工具和网页版 AI 从同一个固定出口发出，把相关域名加入同一个 AI 分组即可（见 [07](07-ai-domain-rules.md)）。请遵守 Cursor 及其调用的模型服务的使用条款。

---

延伸阅读：[Cursor 代理设置（原文）](https://m.mingfeng-mall.xyz/guide/cursor-daili-shezhi.html?utm_source=gh_own_aiguide) · [AI IDE 代理设置](https://m.mingfeng-mall.xyz/guide/ai-ide-daili-shezhi.html?utm_source=gh_own_aiguide)

[← 返回目录](../README.md)
