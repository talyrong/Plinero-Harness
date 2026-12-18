# GitHub 发布描述文案

以下内容可直接用于创建 GitHub 仓库和发布 Release。

## 1. GitHub 仓库 About 简介

粘贴到仓库首页右侧 **About → Description**（约 120 字，未超过 GitHub 350 字符限制）：

```text
Plinero Harness（匹乐 Harness）官方 Windows 桌面发行版。内置 thua.plinero.com 中转站，登录一次即可调用主流大模型 API，自动建 Key、同步模型、查看余额与充值，开箱即用的 AI Agent 工作台。QQ 交流群：992016270｜TG 交流群：plineroai
```

**Website（仓库 About 的网址栏）**：`https://thua.plinero.com`

**Topics（仓库标签，逐个添加）**：

`ai-agent` `desktop-app` `windows` `llm` `api-gateway` `openai-compatible` `plinero-harness` `ai-assistant`

## 2. Release 标题

```text
Plinero Harness 0.3.0-rc.2 · Windows x64 桌面版发布
```

## 3. Release 正文（宣传版，直接复制）

> 建议同时勾选 **Set as the latest release**，并上传 `dist` 目录下的安装包作为附件。

---

# 🚀 Plinero Harness 0.3.0-rc.2 · Windows x64

**匹乐 Harness —— 内置 Plinero 中转站的 AI Agent 桌面工作台**

> ### 🌐 想更省心地调用大模型？先上 **[Plinero API 中转站 · thua.plinero.com](https://thua.plinero.com)**
>
> 一个账号接入主流大模型 API。Plinero Harness 已原生对接，登录一次即可自动开通密钥、同步模型目录、查看余额与充值，**不用手动建 Key，也不用自己填 baseUrl 和模型名称**。

---

## ✨ 本次发布亮点

Plinero Harness 基于 DeepSeek Harness 的插件化架构深度定制，把对话、工具、工作区、插件、自动化、电脑控制与红队工作台装进同一个 Windows 桌面窗口，并完成了一整套 Plinero 专属体验升级：

- 🔌 **原生内置 Plinero 中转站**：支持邮箱登录、自动注册、自动创建 `dsh` 密钥、凭据自动保存、模型目录自动同步、余额徽章、在线充值、兑换码与一键运行诊断。也支持在设置中改为你自己的 sub2api 网关。
- 🎨 **全新 Plinero 品牌视觉**：青紫粉橙流光渐变、专属「匹」字图标，启动加载页换用手写艺术字 **Harness**，自动适配浅色/深色主题。
- 🛡️ **红队工作台开箱即用**：内置 ARTEX 0.3.41 AI 自主渗透测试工作台；本版内置 PostgreSQL 17 运行时，首次打开自动初始化本地数据库，修复了此前「未找到数据库配置」导致无法启动的问题。
- 🎭 **小匹乐破甲预设**：小匹乐人格、直答合同与 28 类场景矩阵完整内置，系统提示与自足段已同步更新。
- 🧹 **更清爽的设置页**：移除更新渠道选择，只保留当前版本展示，界面更简洁。
- 🧩 **丰富插件生态**：内置插件市场、侧边栏增强、会话回溯、长期记忆、浏览器控制、Office 文档处理等能力。
- 🖥️ **电脑控制与远程连接**：支持按需开启电脑控制；支持手机或其他设备扫码/令牌接入远程会话。

## 📦 下载文件

| 项目 | 内容 |
|---|---|
| 版本 | `0.3.0-rc.2` |
| 平台 | Windows 10 / 11 x64 |
| 文件名 | `Plinero-Harness-0.3.0-rc.2-win-x64-unsigned.exe` |
| 文件大小 | 388,591,227 字节（约 371 MB） |
| SHA-256 | `A3380B83A86E3EBB9B2D565E627B0D342B1B1CAF6F2088BAE18B2733B19854FC` |

> ⚠️ 当前为未签名安装包，Windows SmartScreen 可能提示「未知发布者」或「已保护你的电脑」。请确认文件来自本仓库 Releases 且 SHA-256 一致后，选择「更多信息 → 仍要运行」。
>
> 校验命令（PowerShell）：`Get-FileHash .\Plinero-Harness-0.3.0-rc.2-win-x64-unsigned.exe -Algorithm SHA256`

## 🚀 三步接入 Plinero 中转站

1. **注册充值**：打开 **[thua.plinero.com](https://thua.plinero.com)** 注册账号，按需充值或使用兑换码。可用模型、价格与活动以中转站页面为准。
2. **软件内登录**：安装并打开 Plinero Harness，点击「去登录」或打开「个人中心」，填写中转站邮箱和密码。插件会自动创建密钥、写入本地凭据并同步模型目录；余额到账后完整模型目录自动出现。
3. **选模型开聊**：回到新会话，在模型选择器的 `sub2api` 分组选择模型，直接发送消息。新账号余额为 0 时也可先用内置 `deepseek-flash`，充值或兑换后目录自动刷新。

> 💡 全程无需手动创建 API Key、无需填写 Base URL、无需维护模型列表。遇到连接问题可在面板点击「运行诊断」。

## 💬 加入社区，获取第一手支持

- 🌐 **Plinero 中转站**：**[thua.plinero.com](https://thua.plinero.com)**
- 🐧 **QQ 交流群**：**992016270**（软件下载、使用答疑、版本内测、活动通知）
- ✈️ **Telegram 交流群**：**[plineroai](https://t.me/plineroai)**（`@plineroai`）

遇到 Bug、想反馈建议、需要中转站充值/兑换帮助，欢迎加入 QQ 群 **992016270** 或 Telegram 群 **plineroai**。反馈问题时请附上：软件版本、Windows 版本、复现步骤、截图或完整报错。

## ⚠️ 使用须知

- 本软件仅通过 GitHub Releases 分发编译后的安装包，本仓库不包含源代码。
- 请仅在您拥有或已获得明确授权的设备、账号和网络中使用 AI Agent、电脑控制、红队工作台等功能；禁止用于未授权攻击或其他违法用途。
- AI 生成内容可能存在错误，请自行核实；因使用本软件产生的风险由使用者自行承担。
- 安装包内含第三方开源组件，其版权与许可证见仓库 [LICENSE](LICENSE) 第九节。

---

**Plinero Harness · 匹乐 Harness**
*让 AI Agent 开箱即用，让模型接入一步到位。*
🌐 [thua.plinero.com](https://thua.plinero.com) · 🐧 QQ 群 992016270 · ✈️ [TG 群 plineroai](https://t.me/plineroai)
