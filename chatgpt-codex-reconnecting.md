# Codex 桌面端新会话 5 次 Reconnecting 怎么办？改一个配置就解决

> **摘要**：Codex Desktop 新建会话时频繁出现 **5 次 Reconnecting**？本文提供一套实测可用的 **HTTP/SSE 降级方案**：通过修改 `config.toml` 关闭 WebSocket，2 分钟即可解决代理环境下首次提问反复重连的问题，不需要 API Key。

---

## 📚 本文目录（点击跳转）

- [一、结论先行：快速修复](#结论先行)
- [二、问题现象：Codex 新会话 5 次 Reconnecting](#问题现象)
- [三、适用场景排查](#适用场景)
- [四、核心原因分析](#核心原因)
- [五、详细修复步骤](#详细修复步骤)
- [六、完整 config.toml 配置示例](#配置示例)
- [七、核心配置项原理解析](#原理解析)
- [八、配置验证与测试方法](#验证方法)
- [九、常见问题解答（FAQ）](#faq)

---

<h2 id="结论先行">一、结论先行（最快修复）</h2>

**Codex 桌面端新会话 5 次 Reconnecting** 是很多使用代理的用户遇到的常见问题。**核心解决办法**：在 `config.toml` 中新增一个强制走 **HTTP/SSE** 协议的 OpenAI Provider，并设为默认。

**直接复制以下配置即可解决**：

```toml
model_provider = "openai_http"

[model_providers.openai_http]
name = "OpenAI HTTP only"
wire_api = "responses"
supports_websockets = false
requires_openai_auth = true
```

**注意**：切换后历史对话列表可能只显示新 Provider 下的记录，属于正常现象。

如果你还没装好 Codex 桌面端，先看 [Codex App 使用教程](https://upgpts.com/tutorials/chatgpt/how-to-use-codex)。

---

<h2 id="问题现象">二、问题现象：你遇到的是这个情况吗？</h2>

![Codex 新建会话首次发送消息反复弹出 Reconnecting](https://tncache1-f1.v3mh.com/image/2026/06/07/b1e510bbc4a6474deafc578462256954.png)

在使用 **Codex Desktop** 时，经常出现以下情况：

- 新建会话（New Chat）首次发送消息，连续弹出 **5 次 Reconnecting**
- 软件刚启动时第一次提问必定重连
- 后续对话完全正常，只有**新会话**容易触发
- 挂载本地代理（如 127.0.0.1:10808）时特别明显，直连则较少出现

如果你符合以上特征，那么本文的 **HTTP/SSE 修复方案** 能解决你的问题。

---

<h2 id="适用场景">三、适用与不适用场景排查</h2>

**✅ 适用本方案**：
- Codex 可正常登录
- 最终能得到回答，只是**新会话首次请求**反复 Reconnecting
- 使用了科学上网/本地代理工具

**❌ 不适用本方案**：
- 完全无法登录或白屏
- 所有请求永久失败
- 代理节点本身无法访问 OpenAI 服务

> 想了解各套餐的 Codex 使用额度，看 [Codex 额度对比](https://upgpts.com/tutorials/chatgpt/chatgpt-codex-limits)。

---

<h2 id="核心原因">四、核心原因：为什么 Codex 新会话会一直 Reconnecting？</h2>

Codex 默认优先使用 **WebSocket** 进行流式传输。虽然效率高，但对**本地代理**非常敏感。WebSocket 握手（Upgrade）、TLS 隧道、长连接保持等环节只要出现一点抖动，就会触发自动重连机制，通常重试约 5 次。

网上很多同类文章的解法是「换个节点」「重试几次」，这些都是在治标。本文的思路不一样：**不换节点、不改重试次数，而是彻底放弃 WebSocket**，强制使用代理兼容性更好的 **HTTP/SSE（Server-Sent Events）** 流式响应。

---

<h2 id="详细修复步骤">五、详细修复步骤</h2>

### 步骤 1：完全关闭 Codex Desktop

### 步骤 2：备份配置文件

配置文件路径：

- **Windows**：`C:\Users\你的用户名\.codex\config.toml`
- **macOS / Linux**：`~/.codex/config.toml`

如果找不到这个文件，先随便运行一次 `codex --version`，让 Codex 生成默认配置后再继续。

PowerShell 备份命令：

```powershell
Copy-Item "$env:USERPROFILE\.codex\config.toml" "$env:USERPROFILE\.codex\config.toml.bak"
```

![config.toml 所在目录](https://tncache1-f1.v3mh.com/image/2026/06/07/8ce7374b26946ef9701b4fa9e696434f.png)

![PowerShell 执行 Copy-Item 命令备份 config.toml 为 .bak 文件的截图](https://tncache1-f1.v3mh.com/image/2026/06/07/3734699a923d75af75b6518d37a69bd1.png)

### 步骤 3：编辑 config.toml

1. 将顶部 `model_provider` 修改为：

   ```toml
   model_provider = "openai_http"
   ```

   ![修改 model_provider 为 openai_http](https://tncache1-f1.v3mh.com/image/2026/06/07/c4ab6569e4931426464fcfb64ef8652b.png)

2. 在文件最底部追加以下内容：

   ```toml
   [model_providers.openai_http]
   name = "OpenAI HTTP only"
   wire_api = "responses"
   supports_websockets = false
   requires_openai_auth = true
   ```

   ![在 config.toml 底部追加 openai_http Provider](https://tncache1-f1.v3mh.com/image/2026/06/07/f4d32801f2f512804062afc08ed5d0cf.png)

### 步骤 4：保存并重启 Codex Desktop

---

<h2 id="配置示例">六、完整 config.toml 配置示例</h2>

```toml
model_provider = "openai_http"
model = "gpt-5.5"
model_reasoning_effort = "high"

[windows]
sandbox = "elevated"

# HTTP/SSE 专用 Provider（解决新会话 Reconnecting）
[model_providers.openai_http]
name = "OpenAI HTTP only"
wire_api = "responses"
supports_websockets = false
requires_openai_auth = true
```

---

<h2 id="原理解析">七、核心配置项原理解析</h2>

| 配置参数                  | 作用解析 |
|-------------------------|--------|
| `model_provider = "openai_http"` | 设置默认使用 HTTP 协议 Provider |
| `supports_websockets = false` | **最关键**：禁用 WebSocket，强制走 HTTP/SSE |
| `requires_openai_auth = true` | 继续使用网页登录态，无需 API Key |
| `wire_api = "responses"` | 保持使用先进的 Responses API |

---

<h2 id="验证方法">八、配置验证与测试方法</h2>

1. 命令行验证：

   ```bash
   codex debug models
   ```

   ![codex debug models 命令输出](https://tncache1-f1.v3mh.com/image/2026/06/07/fa30e8b6acf6b3af042905475b1537d0.png)

2. 打开 Codex → 新建会话 → 输入 “你好呀”

   ![新建会话输入你好呀进行验证](https://tncache1-f1.v3mh.com/image/2026/06/07/dc68a6ddee594bb34bfaa280b6975cf2.png)

3. 观察是否不再出现反复 **Reconnecting**

---

## 优缺点

**这套 HTTP/SSE 方案的优点**

- 治本：不换节点、不改重试次数，直接绕过 WebSocket 握手失败
- 零成本：只改一个配置，不需要 API Key，继续用网页登录态
- 不影响质量：仅改变传输协议，模型能力和上下文保持不变

**限制与注意**

- 只适用于「能正常登录、仅新会话首问重连」的情况；完全无法登录不适用
- 切换后历史对话列表可能只显示新 Provider 下的记录
- 改完仍偶发重连，说明是代理节点本身不稳，需要再优化节点

## 适合人群

- 使用代理访问 OpenAI、Codex 新会话首次提问反复 Reconnecting 的用户
- 不想反复换节点、想一劳永逸改配置解决的人
- Codex 可正常登录、只是代理环境下握手不稳的开发者

<h2 id="faq">九、常见问题解答（FAQ）</h2>

**Q1：Codex 桌面端新会话 5 次 Reconnecting 最常见原因是什么？**
A：本地代理对 WebSocket 协议升级支持不佳导致的握手失败。

**Q2：改用 HTTP/SSE 会影响模型回答质量吗？**
A：完全不会，仅改变传输协议，模型能力和上下文保持不变。

**Q3：需要申请 OpenAI API Key 吗？**
A：不需要，`requires_openai_auth = true` 会继续使用你的网页登录授权。

**Q4：改完后闪退怎么办？**
A：大概率 TOML 格式错误，用备份文件恢复即可。

**Q5：还是偶尔重连怎么办？**
A：继续优化代理客户端内核（如切换 Sing-box），或更换低延迟节点。

---
