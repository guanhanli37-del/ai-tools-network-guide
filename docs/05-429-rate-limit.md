# 05 429、额度用完、服务繁忙：限流还是网络问题？

用 AI 工具时最常见的一类报错是「请求太多」「额度已用完」「服务繁忙」。很多人第一反应是换节点，但这类报错**大多来自 AI 服务本身**，换节点解决不了，频繁切换出口反而可能触发更多验证。

## 先看报错属于哪一类

| 报错 | 含义 | 和网络有关吗 |
|-----|-----|-----------|
| `429` / Too Many Requests / rate limit | 短时间请求太多，被限流 | 基本无关 |
| quota / usage limit / 额度用完 | 套餐或 API 额度到上限 | 无关 |
| `503`、`529` / overloaded / 服务繁忙 | 服务端负载高 | 无关，稍后再试 |
| `401` / 未授权 | 登录失效、密钥错误 | 无关，重新登录 / 检查密钥 |
| `403` / 地区不可用 | 出口地区不在支持范围 | 与出口有关 |
| 超时、`ECONNRESET`、连接被重置 | 请求没到达或中途断开 | 多数与网络有关 |

## 429 与额度类：调整用法

- **编辑器里的 AI**（Cursor、Copilot、Windsurf 等）：减少同时开着的对话和 Agent 任务，避免多个任务同时用同一个账号发请求；
- **API 调用**：加指数退避重试并控制并发，示例：

```python
import time, random

def call_with_retry(fn, max_retries=5):
    for i in range(max_retries):
        try:
            return fn()
        except RateLimitError:          # 按你使用的 SDK 替换异常类型
            wait = (2 ** i) + random.random()
            time.sleep(wait)
    raise RuntimeError("重试次数用完")
```

  多数官方 SDK 自带重试参数（如 `max_retries`），优先用 SDK 自带的；
- **Claude**（Claude 账号需自备，限 Anthropic 支持的国家/地区使用）：网页版和命令行工具各有使用上限，到达上限会提示恢复时间，等待重置或调整套餐即可；
- 额度请到对应服务的账号页查看，线路不会影响你的 AI 额度。

## 超时、断开类：才需要查网络

1. 同时打开其他海外网站，确认线路本身是否正常；
2. 换一个节点再试**一次**，不要来回切；
3. 编辑器、终端里的工具确认真的走了代理（见 [02](02-terminal-cli-proxy.md)）；
4. 只有晚高峰才出现 → 换 TCP 更稳的节点，或避开高峰。

## 两个常见误区

- **「换个 IP 就能绕开限流」**：限流通常按账号或 API 密钥计算，与 IP 关系不大；频繁换出口反而可能让账号看起来异常；
- **「报错了就是线路不好」**：服务过载、额度用完时，换哪条线路结果都一样。

---

延伸阅读：[AI 工具 429 与限流（原文）](https://m.mingfeng-mall.xyz/guide/ai-gongju-429-xianliu.html?utm_source=gh_own_aiguide)

[← 返回目录](../README.md)
