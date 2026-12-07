# 06 DNS / IPv6 / WebRTC：为什么同一节点时好时坏

症状：节点没换，AI 网站有时正常、有时提示地区不支持；或者网页正常、某些请求总是超时。常见原因是**一部分流量没有经过客户端**。

## 三个常见漏点

| 漏点 | 发生了什么 | 表现 |
|-----|----------|-----|
| IPv6 | 系统 / 路由器有 IPv6，客户端只接管了 IPv4，部分请求从本地 IPv6 直接出去 | 地区判断来回变 |
| DNS | 浏览器开了「安全 DNS（DoH）」或系统 DNS 绕开客户端，解析结果和代理出口不匹配 | 部分域名打不开、加载慢 |
| WebRTC | 浏览器的实时通信接口可能暴露本地网络地址 | 网站检测到的地址和出口不一致 |

## 怎么检查

1. 用 IP 查询网站（如 ipinfo.io、ip.sb）看当前出口的 IPv4 和 IPv6 是否**都**是代理出口；
2. 用 DNS 泄露检测网站（如 browserleaks.com 的 DNS 页面）看解析服务器在哪；
3. 用 WebRTC 检测页面看是否出现本地网络地址。

## 怎么处理

**方法一：开 TUN 模式（推荐）**

TUN 同时接管 IPv4、IPv6 和 DNS 请求，大多数漏点一次解决。Clash 系客户端（mihomo 内核）配合 `fake-ip` DNS 模式效果最好。

**方法二：关闭不需要的 IPv6**

- Windows：网络适配器属性里取消勾选「Internet 协议版本 6」；
- 路由器：关闭 IPv6 下发；
- 或在客户端里开启 IPv6 支持，让它一并接管（前提是客户端和节点都支持）。

**方法三：关掉浏览器的安全 DNS**

Chrome / Edge：`设置 → 隐私和安全 → 安全 → 使用安全 DNS` 关闭，让 DNS 交给客户端处理。

**方法四：WebRTC**

用浏览器扩展限制 WebRTC 暴露本地地址，或在使用 AI 网站时开 TUN。

## fake-ip 和 redir-host 怎么选（Clash / mihomo）

| 模式 | 特点 | 适合 |
|-----|-----|-----|
| `fake-ip` | 客户端先返回一个假地址，真实解析在代理端完成，不易泄露、速度快 | 绝大多数用户 |
| `redir-host` | 本地先真实解析，再决定走向 | 个别需要真实解析结果的局域网 / 游戏场景 |

`fake-ip` 模式下如果某些局域网服务或游戏异常，把它们的域名加入 `fake-ip-filter` 即可。

---

延伸阅读：[DNS / IPv6 / WebRTC 泄露检查（原文）](https://m.mingfeng-mall.xyz/guide/dns-ipv6-xielou.html?utm_source=gh_own_aiguide) · [fake-ip 与 redir-host](https://m.mingfeng-mall.xyz/guide/dns-fakeip-vs-redirhost.html?utm_source=gh_own_aiguide)

[← 返回目录](../README.md)
