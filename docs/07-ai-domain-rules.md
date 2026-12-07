# 07 AI 服务域名清单与分流规则

规则模式下，只要 AI 服务的某个域名没命中代理规则、走了直连，就可能出现页面加载一半、登录跳转失败、地区提示等问题。下面是常用 AI 服务的域名后缀和 Clash（mihomo）规则写法。

> 各服务的域名会变化，以下清单仅供参考。**最可靠的做法是先更新订阅**，机场提供的规则通常已包含这些域名；只有自己改过规则、或用自建配置时才需要手动维护。

## 常用域名后缀

| 服务 | 域名后缀（DOMAIN-SUFFIX） |
|-----|------------------------|
| ChatGPT / OpenAI | `openai.com` `chatgpt.com` `oaistatic.com` `oaiusercontent.com` |
| Claude（Claude 账号需自备，限 Anthropic 支持的国家/地区使用） | `anthropic.com` `claude.ai` `claude.com` |
| Gemini / Google AI Studio | `gemini.google.com` `aistudio.google.com` `generativelanguage.googleapis.com` |
| Cursor | `cursor.com` `cursor.sh` |
| GitHub Copilot | `githubcopilot.com` `copilot-proxy.githubusercontent.com` |
| Perplexity | `perplexity.ai` |

登录、验证码等环节还会用到一些公共服务（如 Google 登录、Cloudflare 验证），这些通常已在通用代理规则里。

## Clash / mihomo 规则示例

把 AI 域名分到一个单独的策略组，组里**手动选择**固定节点：

```yaml
proxy-groups:
  - name: AI
    type: select          # 手动选择，不要用 url-test
    proxies:
      - 日本-01           # 换成你订阅里的节点名
      - 台湾-01

rules:
  - DOMAIN-SUFFIX,openai.com,AI
  - DOMAIN-SUFFIX,chatgpt.com,AI
  - DOMAIN-SUFFIX,oaistatic.com,AI
  - DOMAIN-SUFFIX,oaiusercontent.com,AI
  - DOMAIN-SUFFIX,anthropic.com,AI
  - DOMAIN-SUFFIX,claude.ai,AI
  - DOMAIN-SUFFIX,claude.com,AI
  - DOMAIN-SUFFIX,cursor.com,AI
  - DOMAIN-SUFFIX,cursor.sh,AI
  - DOMAIN,gemini.google.com,AI
  - DOMAIN,aistudio.google.com,AI
  - DOMAIN,generativelanguage.googleapis.com,AI
  # ... 其余规则
  - MATCH,PROXY
```

### 订阅会覆盖手改的规则？

直接改订阅生成的配置，下次更新就会被覆盖。Clash Verge Rev 用「扩展脚本 / 覆写（Merge）」，FlClash 用「覆写」功能，把上面的组和规则放进去，更新订阅后依然保留。具体写法见姊妹仓库 [clash-singbox-config-tips](https://github.com/guanhanli37-del/clash-singbox-config-tips)。

## 为什么要「手动选择」而不是自动测速

`url-test` / `fallback` 组会根据延迟自动换节点。对普通网页无所谓，但对 AI：

- 长对话、流式回复中途换节点 → 连接中断；
- 出口地区来回变化 → 更容易被要求重新验证。

所以 AI 分组建议用 `select`，自己选一个稳定节点长期使用。

## 怎么验证规则生效

打开 AI 网站后，到客户端的「连接 / Connections」页面，看对应域名命中的是哪条规则、走了哪个节点。出现 `DIRECT` 的 AI 域名，就是需要补规则的。

---

延伸阅读：[AI 服务域名清单与分流规则（原文）](https://m.mingfeng-mall.xyz/guide/ai-yuming-qingdan.html?utm_source=gh_own_aiguide)

[← 返回目录](../README.md)
