<p align="center">
  <img src="assets/plinero-harness-banner.png" alt="Plinero Harness · 匹乐 Harness" width="820">
</p>

<p align="center">
  <strong>匹乐 Harness · 为每一位 AI Agent 用户打造的桌面工作台</strong><br>
  内置 <a href="https://thua.plinero.com"><strong>Plinero API 中转站</strong></a>，让模型接入一步到位。
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/下载-GitHub%20Releases-FF4D9D?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Releases"></a>
  <a href="https://thua.plinero.com"><img src="https://img.shields.io/badge/中转站-thua.plinero.com-6B5CFF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Plinero API 中转站"></a>
  <a href="https://t.me/plineroai"><img src="https://img.shields.io/badge/Telegram-plineroai-1CE5FF?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram 群组"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/版本-0.3.0--rc.2-6B5CFF?style=flat-square" alt="版本 0.3.0-rc.2">
  <img src="https://img.shields.io/badge/平台-Windows%20x64-1CE5FF?style=flat-square" alt="Windows x64">
  <img src="https://img.shields.io/badge/分发方式-GitHub%20Releases-FFB86B?style=flat-square" alt="GitHub Releases">
</p>

---

> [!TIP]
> **想更方便地调用大模型？现在就试试 [Plinero API 中转站 · thua.plinero.com](https://thua.plinero.com)。**
>
> Plinero Harness 已原生内置中转站接入：在软件里登录账号，API Key、模型目录、余额和充值入口自动配好，**不用去后台手动创建 Key，也不用自己填 baseUrl 和模型名**。注册、充值或使用兑换码后回到对话，选好模型就能开始。

**官方社区**

| 渠道 | 信息 |
|---|---|
| 🌐 官方中转站 | **[thua.plinero.com](https://thua.plinero.com)** |
| 🐧 QQ 交流群 | **992016270** |
| ✈️ Telegram 交流群 | **[plineroai](https://t.me/plineroai)**（`@plineroai`） |
| 📦 安装包下载 | **[GitHub Releases](../../releases/latest)** |

---

## ✨ 认识 Plinero Harness

**Plinero Harness（匹乐 Harness）** 是一个 Windows 桌面版 AI Agent 工作台。它把对话、工具调用、工作区文件、终端命令、插件扩展、自动化任务和红队工作台放进同一个窗口，让你不只是“和模型聊天”，而是真正把模型用起来。

它基于 DeepSeek Harness 的「一切皆插件」架构深度定制，并围绕国内用户的实际使用体验做了完整增强：

- 🎨 **全新 Plinero 视觉**：专属品牌标识、手写艺术字加载页与中文界面体验。
- 🔌 **内置 Plinero 中转站**：Plinero Harness × thua.plinero.com，账号、密钥、模型、余额、充值一条龙打通。
- 🧩 **插件化工作台**：内置插件市场、侧边栏增强、会话回溯、记忆增强、浏览器控制等实用能力。
- 🛡️ **内置红队工作台（ARTEX）**：开箱即用的 AI 自主渗透测试工作台，本地 PostgreSQL 自动初始化，无需手工装数据库。
- 🖥️ **电脑控制**：按需开启电脑控制模式，让 Agent 能在你的电脑上完成更多真实操作。
- 📄 **办公与文档能力**：内置 DOCX / XLSX / PPTX 的查看、编辑与 PDF 转换等能力，办公文档也能交给 Agent 处理。
- 🎭 **小匹乐破甲预设**：内置小匹乐人格、直答合同与场景矩阵，带来更有辨识度的对话体验。

> 版本管理与自动更新机制保持原样，设置页只展示当前版本，不提供更新渠道切换入口。

## 🚀 内置 Plinero 中转站：为什么值得一试？

### 把麻烦留给中转站，把简单留给用户

自己找中转站、注册账号、后台创建密钥、复制 API Key、查 baseUrl、填模型名、核对余额……任何一步出错都可能卡住半天。Plinero Harness 把这些步骤全部内置到了桌面客户端里：

| 传统手动接入 | Plinero Harness × thua.plinero.com |
|---|---|
| 浏览器注册、验证、找入口 | 在软件内填邮箱和密码，已有账号直接登录，没有账号可自动注册 |
| 去中转站后台创建 API Key | 插件自动创建专用密钥并写入本地凭据 |
| 复制粘贴 Base URL 与 API Key | 自动完成，无需手动填写 |
| 手动找模型名、猜上下文长度 | 自动同步模型目录，余额到账后完整目录自动出现 |
| 去后台查余额、找充值入口 | 客户端内直接查看余额、充值、兑换码 |
| 出问题只能自己猜 | 内置「运行诊断」，直接告诉你哪一项需要处理 |

### 三步开始使用

1. **注册并准备额度**：打开 [https://thua.plinero.com](https://thua.plinero.com)，注册账号，按需充值或使用兑换码。具体模型目录、价格与活动以中转站页面为准。
2. **在软件内登录**：打开 Plinero Harness，点击「去登录」或「个人中心」，填写中转站的邮箱和密码。插件会自动完成登录/注册、创建 `dsh` 密钥、保存凭据并同步模型目录。
3. **选模型开始对话**：回到新会话，在模型选择器的 `sub2api` 分组里选择模型，直接发送消息即可。

> 💡 新账号余额为 0 时，模型列表可能返回余额不足。此时仍可先用内置的 `deepseek-flash` 选项；充值或兑换码到账后，完整模型目录会自动同步。

### 更多可能

- 支持在设置里把「中转站地址」改为你自己部署的 sub2api，登录注册、自动建 Key、模型同步、余额、充值与兑换码流程完全一致。
- 自建网关没有配置支付站时，将充值地址留空即可隐藏充值入口，其余功能照常。
- 所有中转站相关能力均为可卸载、可配置的插件，不影响你接入其他模型服务。

**🌐 立即体验 Plinero API 中转站：[https://thua.plinero.com](https://thua.plinero.com)**

## 📥 下载与安装

本项目**只通过 GitHub Releases 分发编译后的安装包**，请前往 [Releases](../../releases/latest) 页面下载最新版本。

### 当前发行版本

| 项目 | 内容 |
|---|---|
| 版本 | `0.3.0-rc.2` |
| 平台 | Windows 10 / 11 x64 |
| 安装包 | `Plinero-Harness-0.3.0-rc.2-win-x64-unsigned.exe` |
| 大小 | 388,591,227 字节（约 371 MB） |
| SHA-256 | `A3380B83A86E3EBB9B2D565E627B0D342B1B1CAF6F2088BAE18B2733B19854FC` |

> 校验方式（Windows PowerShell）：
>
> ```powershell
> Get-FileHash .\Plinero-Harness-0.3.0-rc.2-win-x64-unsigned.exe -Algorithm SHA256
> ```

### 安装步骤

1. 在 [Releases](../../releases/latest) 页面下载 `Plinero-Harness-0.3.0-rc.2-win-x64-unsigned.exe`；
2. 双击运行安装程序，按向导选择安装目录并完成安装；
3. 启动 **Plinero Harness**，首次启动时加载插件会稍等几秒；
4. 打开「设置 → 通用设置」，在「版本与更新」中可看到当前版本；
5. 点击界面中的中转站登录入口，登录你的 `thua.plinero.com` 账号即可开始使用。

> [!NOTE]
> 当前安装包为**未签名发行版**。Windows SmartScreen 或杀毒软件可能提示「未知发布者」或「已保护你的电脑」。这不是病毒，而是因为安装包未购买代码签名证书。如确认文件来自本仓库 Releases 且 SHA-256 与上方一致，可选择「更多信息 → 仍要运行」。如不放心，建议先用在线多引擎扫描或自行在隔离环境验证。

### 首次使用小贴士

- **模型选择**：登录中转站后，在输入框右下角的模型选择器选择 `sub2api` 分组中的模型。
- **红队工作台**：点击左下角「红队模式 → 进入红队工作台」。首次打开会自动释放并初始化内置 PostgreSQL 数据库，稍等片刻即可进入 ARTEX 工作台，无需单独安装数据库或配置环境变量。
- **电脑控制**：左下角可在「自动 / 开启 / 关闭」之间切换；需要 Agent 操作电脑时再开启。
- **数据位置**：个人配置、会话与插件数据默认保存在 `%USERPROFILE%\.dsh-plinero`；卸载软件不会自动删除这些个人数据，如需彻底清理可手动备份后删除该目录。

## 🧭 功能一览

| 模块 | 能做什么 |
|---|---|
| **AI 对话与 Agent** | 多轮对话、工具调用、文件读写、代码编辑、终端命令、任务规划、子 Agent 协作 |
| **工作区** | 多工作区、多会话管理，按项目组织上下文，支持把会话固定在侧边栏 |
| **Plinero 中转站** | 邮箱登录/自动注册、自动创建 API Key、自动保存凭据、模型目录同步、余额徽章、充值、兑换码、运行诊断 |
| **插件中心** | 浏览/安装社区插件，内置插件市场、侧边栏增强、会话回退、长期记忆、浏览器控制等 |
| **Agent 预设** | 按任务切换不同 Agent 预设与模型组合 |
| **自动化任务** | 定时或周期性自动执行任务，适合日报、巡检、信息收集等场景 |
| **远程连接** | 通过扫码/令牌在手机或另一台设备上继续访问与协作 |
| **红队工作台 ARTEX** | 同一窗口内嵌 AI 自主渗透测试工作台，内置技能库、流量记录、报告与 Agent 管理 |
| **电脑控制** | 在授权范围内让 Agent 控制本机桌面应用完成操作 |
| **办公文档** | Word / Excel / PowerPoint 文档处理与 PDF 转换、图片渲染等 |
| **小匹乐破甲** | 小匹乐人格、直答合同、场景矩阵，输入框内置状态徽标 |
| **安全与凭据** | 本地保存登录凭据，支持在线状态检测、错误诊断与自建网关 |

> 功能列表随版本迭代可能调整，以实际安装版本为准。

## 🖼️ 界面与品牌

<p align="center">
  <img src="assets/plinero-harness-banner.png" alt="Plinero Harness 品牌视觉" width="720">
</p>

Plinero Harness 使用独立的「匹乐 / Plinero」品牌视觉：青、紫、粉、橙四色流光渐变，搭配「匹」字圆角图标与手写艺术字。启动加载页已换用新的手写体 **Harness** 字标，并跟随浅色/深色主题自动切换颜色。

## ❓ 常见问题

<details>
<summary><strong>这个仓库包含源代码吗？</strong></summary>

<br>

不包含。本仓库仅用于发布编译后的 Windows 安装包、使用文档、品牌素材与版本说明，**不提供源代码下载，也不是源码仓库**。安装包请从 [Releases](../../releases/latest) 获取。

</details>

<details>
<summary><strong>为什么软件显示「未知发布者」？</strong></summary>

<br>

因为当前 Windows 安装包未使用商业代码签名证书签名。只要文件来自本仓库 Releases 且 SHA-256 校验一致，可放心安装；如仍有顾虑，建议自行扫描或在虚拟机中测试。

</details>

<details>
<summary><strong>中转站需要自己创建 API Key 吗？</strong></summary>

<br>

不需要。在 Plinero Harness 内登录中转站账号后，插件会自动创建名为 `dsh` 的密钥并写入本地凭据库，同时同步模型目录与余额。如果你在别处手动修改了密钥或密码，重新登录或运行诊断即可恢复。

</details>

<details>
<summary><strong>中转站收费吗？有哪些模型？</strong></summary>

<br>

Plinero Harness 软件本身按本仓库许可证提供；中转站属于在线服务，具体可用模型、上下文长度、计费单价、充值档位与优惠活动以 [thua.plinero.com](https://thua.plinero.com) 页面显示为准。软件内置模型目录会自动同步最新列表。

</details>

<details>
<summary><strong>可以接入自己的中转站或自建 sub2api 吗？</strong></summary>

<br>

可以。在「设置 → dsh-sub2api」中把「中转站地址」改为你的网关地址即可；自建网关没有支付站时把「充值地址」留空。登录注册、自动建 Key、模型同步、余额和兑换码流程保持一致。

</details>

<details>
<summary><strong>红队工作台打不开或提示数据库错误？</strong></summary>

<br>

请确保使用较新的发行包。新版已内置 PostgreSQL 17 运行时，首次打开红队工作台会自动初始化数据库，不需要你也无需手动安装 PostgreSQL。若仍失败，可将错误提示发到 QQ 群 **992016270** 或 Telegram 群 **[plineroai](https://t.me/plineroai)**，并附上软件版本与错误截图。

</details>

<details>
<summary><strong>如何反馈问题或提建议？</strong></summary>

<br>

欢迎加入 QQ 交流群 **992016270** 或 Telegram 交流群 **[plineroai](https://t.me/plineroai)** 反馈。提问题时请说明：软件版本、Windows 版本、复现步骤、完整报错或截图。涉及中转站账号或余额的问题，请带上中转站注册邮箱并联系群内管理员。

</details>

## 🤝 社区与支持

<p align="center">
  <a href="https://thua.plinero.com"><img src="https://img.shields.io/badge/🌐_Plinero_中转站-thua.plinero.com-6B5CFF?style=for-the-badge" alt="Plinero 中转站"></a>
</p>

<p align="center">
  <a href="https://t.me/plineroai"><img src="https://img.shields.io/badge/Telegram_交流群-plineroai-1CE5FF?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram 群 plineroai"></a>
  <img src="https://img.shields.io/badge/QQ_交流群-992016270-FFB86B?style=for-the-badge" alt="QQ 群 992016270">
</p>

- 使用教程、版本更新与活动通知会在交流群内第一时间发布；
- 中转站注册、充值、兑换码、模型列表等问题请优先查看 [thua.plinero.com](https://thua.plinero.com) 页面说明或咨询群管理员；
- 发现软件 Bug、界面问题或有功能建议，欢迎在群内反馈或提交 GitHub Issue。

## ⚠️ 使用须知与免责声明

- 请仅在您拥有或已获得明确授权的设备、账号、网络和数据上使用本软件及其内置功能。
- 内置的 AI Agent、电脑控制、红队工作台等功能具有执行能力或安全敏感性，请先了解其作用并在测试环境中验证。
- AI 生成内容可能存在错误或偏见，不构成专业法律、医疗、金融或投资建议；请自行判断并承担使用风险。
- 不得利用本软件从事未授权的攻击、侵入、破坏、绕过安全措施、侵犯隐私、传播违法信息或其他违反所在地法律法规的活动。
- 本软件按「现状」提供，不附带任何明示或默示担保；因使用或无法使用本软件造成的损失，项目维护者不承担责任。
- 第三方开源组件的版权与许可证见 [LICENSE](LICENSE) 第九节。

## 📄 许可证

Plinero 原创的品牌、界面、文档与打包内容的许可条款见 [LICENSE](LICENSE)（《Plinero Harness 二进制发行许可协议》）。

官方安装包中包含的第三方开源组件（包括但不限于基于 MIT 的 DeepSeek Harness、AGPL-3.0-only 的 ARTEX、GPL-3.0-only 的 dsh-sub2api、PostgreSQL License 的 PostgreSQL、MIT 的 Electron 及其他依赖）仍适用其各自许可证，详见 [LICENSE](LICENSE) 第九节及安装目录内的许可证文件。

---

<p align="center">
  <strong>Plinero Harness · 匹乐 Harness</strong><br>
  <sub>让 Agent 触手可及，让模型接入一步到位。</sub><br><br>
  <a href="https://thua.plinero.com"><strong>🌐 thua.plinero.com</strong></a> ·
  QQ 群 <strong>992016270</strong> ·
  Telegram <a href="https://t.me/plineroai"><strong>@plineroai</strong></a>
</p>
