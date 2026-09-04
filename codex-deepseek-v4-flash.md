# Codex 接入 DeepSeek-V4-Flash 教程（2026）｜CLI 一键脚本 + CC Switch 两种方式图文

DeepSeek-V4-Flash 发布后，响应速度更快、Agent 能力也明显比上一代更强。好消息是，DeepSeek 官方直接提供了一键接入 Codex 的配置脚本——不用改代码、不用手写配置文件，跑一条命令、粘贴 API Key 就能完成。

而且只要配置一次：**Codex CLI、桌面 App、IDE 扩展**这些客户端形态都会生效。

**目录：**
1. [什么是 DeepSeek-V4-Flash？](#什么是-deepseek-v4-flash)
2. [接入前准备](#接入前准备)
3. [方式一：Codex CLI 官方一键脚本](#方式一-codex-cli-官方一键脚本)
4. [方式二：CC Switch 图形化接入](#方式二-cc-switch-图形化接入)
5. [验证配置是否生效](#验证配置是否生效)
6. [常见问题](#常见问题)

---

## 什么是 DeepSeek-V4-Flash？

DeepSeek-V4-Flash 是 DeepSeek 的快速版模型，主打一个快。相比 V4-Pro Preview，Agent 能力大幅增强，适合跑 Codex 这类自主编程代理——读代码、改文件、跑测试的任务，用它更划算。

接入后，Codex 的底层模型就换成了 DeepSeek-V4-Flash：你还是用熟悉的 Codex 界面，背后干活的是 DeepSeek。

## 接入前准备

- ☐ **Codex CLI 0.144.0 及以上**：版本太老，DeepSeek 官方模型目录不识别
- ☐ **DeepSeek 账号和 API Key**：在 DeepSeek 开放平台创建
- ☐ **能联网的终端**：macOS / Linux 用 Terminal，Windows 用 PowerShell

### 先检查 Codex CLI 版本

先确认版本，终端里执行：

```bash
codex --version
```

![终端里运行 codex --version 查看 Codex CLI 版本](https://tncache1-f1.v3mh.com/image/2026/08/03/560fb5ccc5129fefda55861399f8c9ab.png)

DeepSeek 官方模型目录要求 Codex CLI 至少 **0.144.0**。版本低了，先更新：

```bash
codex update
```

## 方式一：Codex CLI 官方一键脚本

官方一键脚本是推荐的方式，就三步：**运行脚本 → 选 1 → 粘贴 API Key**。

### macOS / Linux

终端里执行：

```bash
bash <(curl -fsSL https://cdn.deepseek.com/api-docs/codex-deepseek-setup.sh)
```

### Windows

PowerShell 里执行：

```powershell
irm https://cdn.deepseek.com/api-docs/codex-deepseek-setup-en.ps1 | iex
```

下面以 Windows 为例演示。运行后，DeepSeek 会提示你想执行什么操作：

![DeepSeek 一键接入脚本运行后的操作菜单](https://tncache1-f1.v3mh.com/image/2026/08/06/3493b3bfd3f7d4798a2d63f40b6e8245.png)

要接入最新的 DeepSeek-V4-Flash，这里选 **1**：

![脚本菜单里输入 1，选择接入 DeepSeek-V4-Flash](https://tncache1-f1.v3mh.com/image/2026/08/06/a393f86f301d8bfb814d80818f12e2b6.png)

接着脚本会提示你提供 API Key——把在 DeepSeek 开放平台创建的那个粘贴进去，回车：

![粘贴在 DeepSeek 开放平台创建的 API Key](https://tncache1-f1.v3mh.com/image/2026/08/06/f99883b1d5dffb0c7745d55560aa1539.png)

到这里接入就完成了：

![DeepSeek 接入完成的提示](https://tncache1-f1.v3mh.com/image/2026/08/06/357bb1e3ca5bdb5f8e68f48b242e7ea0.png)

## 方式二：CC Switch 图形化接入

不想碰命令行的话，可以用 **CC Switch** 这个图形化工具，直接在 Codex 桌面版（ChatGPT 桌面应用）里切换模型供应商。

1. 打开 CC Switch，选择 **Codex** 标签页

![CC Switch 桌面工具主界面，标签页包含 Codex 等 AI 编程工具](https://tncache1-f1.v3mh.com/image/2026/08/06/5e1cd60c9f3bb4554eecf3e4b0470163.png)

![在 CC Switch 里选择 Codex 标签页](https://tncache1-f1.v3mh.com/image/2026/08/06/199be5e4c7608d446431cb42d68ac7ee.png)

2. 点 **+** 添加供应商，选 **DeepSeek 预设**，填 API Key，模型选 **DeepSeek-V4-Flash**

![在 CC Switch 里添加供应商](https://tncache1-f1.v3mh.com/image/2026/08/06/25f5aecd35a4d02e4ea83dff151ea773.png)

![选择 DeepSeek 预设、填入 API Key、选择 DeepSeek-V4-Flash](https://tncache1-f1.v3mh.com/image/2026/08/06/133d94d173ed12dc9989fc977d8d9d49.png)

3. 高级选项里的**上游格式**：默认开启路由，够用；不想开路由就选**原生（Native）**。注意：**CC Switch 版本要高于 v3.19.1** 才有这个高级选项。

![CC Switch 高级选项里的上游格式设置](https://tncache1-f1.v3mh.com/image/2026/08/06/449f19ef0f07acd1e3a7b14382b3ee13.png)

4. 保存设置，**彻底退出并重启 Codex（ChatGPT 桌面版）**。重启后左下角能看到 **DeepSeek**，说明配置成功。

## 验证配置是否生效

![Codex 接入 DeepSeek-V4-Flash 完成后的提示截图，用于验证配置生效](https://tncache1-f1.v3mh.com/image/2026/08/06/357bb1e3ca5bdb5f8e68f48b242e7ea0.png)

在 Codex CLI 里输入：

```
/model
```

弹出的模型列表里能看到 **DeepSeek V4 Flash**，就是生效了。

## 优缺点

**两种接入方式的优点**

- 官方一键脚本：一条命令 + 粘贴 API Key，全程约 3 分钟、零代码，适合命令行用户
- CC Switch：图形化界面，点几下就能在桌面版里切换模型，适合不想碰终端的人
- 一次配置多端生效：Codex CLI、桌面 App、IDE 扩展共享同一份配置

**不足 / 注意事项**

- Codex CLI 需 0.144.0 及以上，版本太老识别不了官方模型目录
- API Key 要在 DeepSeek 开放平台先创建并确保有余额，否则调不通
- 依赖稳定的网络环境，国内访问 DeepSeek / Codex 服务时注意代理配置

## 适合人群

- 想让 Codex 底层模型换成 DeepSeek-V4-Flash、追求速度与成本的开发者
- 命令行熟练、想用官方一键脚本快速接入的用户
- 更习惯图形界面、希望随时切换模型供应商的桌面版用户

## 常见问题

**Q：Codex 接入 DeepSeek-V4-Flash 需要什么版本？**
A：Codex CLI 至少 **0.144.0**。版本低了先运行 `codex update` 更新，否则 DeepSeek 官方模型目录不识别。

**Q：DeepSeek 官方一键接入脚本的命令是什么？**
A：macOS / Linux 执行 `bash <(curl -fsSL https://cdn.deepseek.com/api-docs/codex-deepseek-setup.sh)`；
Windows 在 PowerShell 里执行 `irm https://cdn.deepseek.com/api-docs/codex-deepseek-setup-en.ps1 | iex`。

**Q：接入一次，Codex 的哪些客户端能用？**
A：Codex CLI、桌面 App、IDE 扩展都能用。配置一次，所有客户端形态共享同一份配置。

**Q：怎么确认 DeepSeek-V4-Flash 接入成功？**
A：在 Codex CLI 里输入 `/model`，模型列表出现 DeepSeek V4 Flash 即为成功；CC Switch 方式则是彻底重启 Codex 后左下角出现 DeepSeek 字样。

**Q：CC Switch 的上游格式选路由还是原生？**
A：默认开启路由即可；不想开路由可以选原生（Native），但需要 CC Switch 版本高于 v3.19.1 才有该高级选项。
