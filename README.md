# Eta

> **本仓库是 [Mangi-11/Eta](https://github.com/Mangi-11/Eta) 的 fork**，在上游 `main` 基础上叠加了一个功能：
> **输入框 AI 优化**（在对话输入框工具栏加一个 ✦ 按钮，用当前模型把草稿改写成更有效的提示词，
> 结果先在输入框上方预览，确认后才写回）。设计与实现见 [docs/INPUT_OPTIMIZE.md](docs/INPUT_OPTIMIZE.md)。
>
> - 上游代码整体保留原样，功能改动集中在 1 个 commit。
> - 同步上游：手动 `git fetch upstream && git merge upstream/main`（remote 已配好，详见下方「与上游同步」）。
> - 许可证沿用上游的 **GPL-3.0**，本 fork 同样以 GPL-3.0 分发。

**简体中文** | [English](README_EN.md)

[![GitHub Stars](https://img.shields.io/github/stars/Mangi-11/Eta?logo=github&label=Stars&color=1677FF)](https://github.com/Mangi-11/Eta/stargazers)
[![GitHub Releases 累计下载量](https://img.shields.io/github/downloads/Mangi-11/Eta/total?logo=github&label=Downloads&color=1677FF)](https://github.com/Mangi-11/Eta/releases)
![minSdk 34](https://img.shields.io/badge/minSdk-34-3DDC84?logo=android&logoColor=white)
![ColorOS & HyperOS](https://img.shields.io/badge/ROM%20Integrations-ColorOS%20%26%20HyperOS-1677FF)
[![GPL-3.0 License](https://img.shields.io/github/license/Mangi-11/Eta?color=1677FF)](LICENSE)

<a href="https://trendshift.io/repositories/116433"><img src="https://trendshift.io/api/badge/trendshift/repositories/116433/daily?language=Kotlin" alt="Eta · Trendshift Kotlin 日榜" width="250" height="55"></a>

**大模型时代的 AI 助手，也是 Android 原生 Harness。**

手机预装助手握有系统入口与本机记忆库，但绑定自家模型、难以跟上前沿模型迭代，且在移动互联网的商业与生态边界下处处受限；第三方移动 Agent 或搬进 Linux 容器的桌面 Agent 虽能调日历等通用权限接口，却困在应用沙盒里，很难深入 Android 系统底层。**Eta** 用 Kotlin 构建了一套 **Android 原生 Harness**，独立实现 `Agent Runtime` 与 `Agent Loop`，直接调用 Android 系统服务、`AppFunctions` 与系统内置应用（闹钟、便签、日历等）原生接口，支持在任意界面长按电源键唤起、结合屏幕内容问答或发起任务，并通过 **GUI Agent** 在主屏或**后台虚拟屏**中跨应用自动执行。

除此之外，手机本身就是天然的**随身 Personal Agent**。日常的通知、短信、相册与日程都沉淀在本机，Eta 把这些个人上下文连同本机长期记忆一并开放给你选择的模型；在 **ColorOS / HyperOS** 设备上还做了专门的系统级适配，支持将长按电源键改绑为唤起 Eta 或 Gemini、解锁 Google 一圈即搜，并在 ColorOS 上接入**小布记忆**与**系统数据聚合服务（DMP）**，按需检索一键闪记收藏以及系统跨应用汇总的账单、机票行程与快递外卖记录。

自备 **API Key（BYOK）** 即可使用。兼容 **Android 14+** 各品牌设备，基础功能免 Root；Root 与 LSPosed 按需解锁深层个人上下文与系统级增强。

[下载 APK](https://github.com/Mangi-11/Eta/releases) · [界面预览](#界面预览) · [特性](#特性) · [权限分层](#权限与设备支持) · [快速开始](#快速开始) · [为什么做 Eta](docs/WHY_ETA.md)

## 界面预览

<table>
  <tr>
    <th width="33%"><sub>原生电源键唤醒</sub></th>
    <th width="33%"><sub>后台虚拟屏运行</sub></th>
    <th width="33%"><sub>虚拟屏实时预览与接管</sub></th>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="docs/Screenshots/assistant_wake.jpg" alt="原生电源键唤醒"></td>
    <td width="33%" align="center"><img src="docs/Screenshots/virtual_display_capsule.jpg" alt="后台虚拟屏运行"></td>
    <td width="33%" align="center"><img src="docs/Screenshots/virtual_display_preview.jpg" alt="虚拟屏实时预览与接管"></td>
  </tr>
  <tr>
    <th width="33%"><sub>本机数据与小布记忆</sub></th>
    <th width="33%"><sub>App&#8203;Functions 调用三方 API</sub></th>
    <th width="33%"><sub>手机端 Vibe Coding</sub></th>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="docs/Screenshots/personal_context.jpg" alt="本机数据与小布记忆"></td>
    <td width="33%" align="center"><img src="docs/Screenshots/appfunctions.jpg" alt="AppFunctions 调用三方 API"></td>
    <td width="33%" align="center"><img src="docs/Screenshots/vibe_coding.jpg" alt="手机端 Vibe Coding"></td>
  </tr>
  <tr>
    <th width="33%"><sub>触控 PTY 终端</sub></th>
    <th width="33%"><sub>角色扮演与角色卡</sub></th>
    <th width="33%"><sub>接管小布（历史演示）</sub></th>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="docs/Screenshots/terminal_tui.jpg" alt="触控 PTY 终端"></td>
    <td width="33%" align="center"><img src="docs/Screenshots/characters.jpg" alt="角色扮演与角色卡"></td>
    <td width="33%" align="center"><img src="docs/Screenshots/chat_breeno_analysis.jpg" alt="接管小布（历史演示）"></td>
  </tr>
</table>

## 特性

### 个人上下文与主动记忆

- 按需检索通知、日程、位置、短信验证码、通话、剪贴板、录音与健康数据，支持本机相册与聊天图片的 OCR 及画面搜图。
- ColorOS 上接入**小布记忆**与**系统数据聚合服务（DMP）**，可检索小红书、抖音、B 站的一键闪记与收藏摘要，以及底层汇总的账单收支、车票机票、快递外卖、便签与收藏地点。
- 本地维护 `FOCUS.md`、`MEMORY.md`、`RAPPORT.md` 三份透明可编辑的记忆文档，后台自动梳理近期通知、日程与系统记忆，有新进展时主动提醒。

### 系统入口、原生接口与 GUI Agent

- 设为系统默认数字助理后，任意界面长按电源键即可唤起，结合当前屏幕内容问答，或直接发起本机与跨应用任务（由早期 Xposed 接管小布与超级小爱演进而来）；适配 Android 16+ `Live Updates`（流体云 / 超级岛）与多引擎语音输入播报。
- 优先调用 Android 系统 API 与内置应用接口操作日历、闹钟、便签、系统开关与应用冻结，并可通过 Android 16+ `AppFunctions` 发现和调用第三方应用开放的接口。
- 结合无障碍与原图视觉的 **GUI Agent** 既可在主屏跨应用自动执行任务，也可在 Root 或 LSPosed 下默认转入**后台受信任虚拟屏**静默运行，通过侧边磁吸浮窗实时预览，到收银台或确认页一键移交主屏。
- 适配 ColorOS / HyperOS 的 LSPosed 模块支持将长按电源键切换为唤起 Eta 或 Gemini（防止默认助理被系统重置）、无障碍后台防杀保护与解锁 Google 一圈即搜。

### Agent Runtime 与移动终端

- 任务运行中可排队消息、`Steer` 实时插话或从任意节点拉出对话分支；输入框提供 `/` 斜杠命令与 `@` 引用补全（项目文件、历史会话、MCP、记忆文档）。
- 可并行派发隔离上下文的 `Subagent`（只读沙箱、复用父会话 `Prompt Cache` 的 `fork` 派生），或配置单次、周期与 Cron 定时任务。
- 提供 Alpine / Debian Linux 环境（免 Root `PRoot` / Root `su -mm` `chroot`，自动跟随项目目录，支持一键安装 `uv`、Node.js、OpenSSH 与 APK 逆向工具链）。
- 针对移动触控重写的原生 **PTY 终端**可在手机上运行 Claude Code、Codex 等 TUI，配合 Root Shell 现场抓 `logcat` 排错或编写刷入 Magisk 模块。

### 模型、双向 MCP 与扩展

- 兼容 OpenAI（`Responses` / `Chat Completions`）、Anthropic、Gemini（含 Vertex AI）协议，内置 15 家服务商，支持 `models.dev` 导入、本机 Magpie 网关与 Codex / Grok 订阅登录。
- 可从 GitHub / ZIP 安装 `Skills`；既能连接远程 `Streamable HTTP` MCP（含 OAuth 2.1），也能在本机或局域网开启 **`HTTP MCP Server`**（Token 鉴权与通知确认），把手机个人上下文与工具开放给电脑上的 Claude Code、Codex。
- 提供可接管的内置浏览器与 6 渠道文生图 / 改图；兼容酒馆（SillyTavern）角色卡与世界书，角色会话同样可读取个人上下文并调用手机工具。
- 客户端基于 Miuix 构建，支持原生 LaTeX 公式渲染与简、繁、英三语界面。

## 权限与设备支持

后两层仅列出相对上一层**新增**的能力：

| 环境 | 条件 | 可用 / 新增能力 |
| --- | --- | --- |
| **普通设备（免 Root）** | Android 14+（ARM64），按需授予常规权限与无障碍 | 模型对话与完整 Agent Loop、主动记忆、Skills 与双向 MCP、Subagent 与定时任务；酒馆角色、AI 生图、内置浏览器、普通终端与 PRoot Linux；日历 / 通知 / 位置 / 应用使用统计、主屏 GUI Agent、原生默认数字助理 |
| **Root 设备** | 授予 Root 权限（Magisk / KernelSU） | 后台受信任虚拟屏静默运行；`su -mm` chroot Linux 与 Root Shell；系统开关、应用冻结与系统内置应用接口（闹钟 / 计时器 / 便签）；短信验证码、通话、健康汇总，以及相册搜图、录音与聊天图片读取；ColorOS 系统数据聚合服务（DMP）检索与未加密小布记忆快照查询 |
| **LSPosed + 适配 ROM** | 在 LSPosed 激活模块并勾选对应作用域后重启 | 后台虚拟屏增强；无障碍服务后台防杀保护；ColorOS / HyperOS 长按电源键唤起 Eta 或 Gemini（防默认助理重置）；解锁 Google 一圈即搜（手势条长按 / 双指识屏）；ColorOS 小布记忆加密数据库进程内直连 |

## 快速开始

1. 从 [Releases](https://github.com/Mangi-11/Eta/releases) 下载安装 APK，在「模型提供商」中配置并添加模型。
2. 在「权限管理」或系统设置中按需授权，并开启自启动与后台锁定。
3. （可选）进入「Linux 工具环境」安装发行版与常用工具。
4. （可选，Root / LSPosed 设备）授予 Eta Root 权限，并在 LSPosed 管理器中激活 Eta 模块、勾选对应作用域后重启手机。

> **隐私提示**：任务所需的上下文、图片与工具结果会发送至你配置的模型服务；对话记录与工具上下文仅保存在本机应用私有数据库中，可随时导出对话或整库备份迁移。

## 更多文档

- [为什么做 Eta](docs/WHY_ETA.md)：项目初衷、手机 AI 生态观察与 Agentic OS 展望
- [终端原生组件](docs/TERMINAL_NATIVE.md)：PTY 与 PRoot 原生组件构建方式
- [第三方声明](docs/THIRD_PARTY_NOTICES.md)：第三方组件、字体、图标与开源许可证

## 赞赏支持

日常开发维护的 Token 成本较高，如果 Eta 对你有帮助，欢迎扫码赞赏。

<img src="docs/Screenshots/donate_wechat.png" alt="微信赞赏码" width="240">

## Star History

<p align="center">
  <a href="https://www.star-history.com/#Mangi-11/Eta&amp;Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Mangi-11/Eta&amp;type=Date&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Mangi-11/Eta&amp;type=Date" alt="Eta Star History" width="800">
    </picture>
  </a>
</p>

## 参考与致谢

- [Pi Coding Agent](https://github.com/earendil-works/pi)：Eta Agent Runtime 的核心参考，包括 Agent Loop、Tool Calling、steering 与 transcript 状态管理。
- [OmniBot](https://github.com/omnimind-ai/OmniBot)：项目早期 GUI Agent 的参考。
- [libxposed API](https://github.com/libxposed/api)：现代 Xposed API。
- [Miuix](https://github.com/compose-miuix-ui/miuix)：UI 组件库。

## 许可证

Copyright © 2026 [蛮吉 (Mangi-11)](https://github.com/Mangi-11)

本项目基于 GPL-3.0 开源，详情请参阅 [LICENSE](LICENSE)。

<sub>社区：<a href="https://linux.do">LINUX DO</a></sub>

## 与上游同步

### 手动（当前方式）

`upstream` remote 已配好，上游发新版后执行：

```bash
git fetch upstream
git merge upstream/main        # 或 git rebase upstream/main 保持线性历史
./gradlew :app:assembleDebug   # 合完必须重新编译验证
./gradlew :app:testDebugUnitTest --tests "*InputOptimizerTest"
```

合完如果只改了前端文案或无关模块，也可以只跑第一条编译确认。

### 可选：在 GitHub 上做自动同步

仓库里没有内置定时同步工作流——GitHub 要求 push 涉及 `.github/workflows/` 的文件时，token 必须具备
`workflow` scope，而本 fork 是用 OAuth App token 推的，没有该 scope。如果想让 GitHub 每天自动检查上游，
可以任选其一：

1. **网页端加**：在 GitHub 网页上直接新建 `.github/workflows/sync-upstream.yml`（网页操作不受 token scope 限制）。
2. **网页端建 PAT**：生成一个带 `workflow` + `repo` scope 的 Personal Access Token，
   `git push` 时用它认证即可。
3. **不改仓库**：直接在 Actions 里用 `workflow_dispatch` 触发器跑你习惯的脚本。

### 预期冲突范围

本 fork 只新增一个功能，不修改上游任何既有行为，因此上游更新可以几乎无冲突地合入。
改动集中在这些位置，若上游在同一处重构，冲突范围也只在这里：

| 类型 | 文件 |
| --- | --- |
| 新增（上游没有，不会冲突） | `agent/model/InputOptimizer.kt`、`data/model/InputOptimizeMode.kt`、`ui/model/InputOptimizeUiState.kt`、`ui/components/AgentInputOptimizePanel.kt`、`test/.../InputOptimizerTest.kt`、`docs/INPUT_OPTIMIZE.md` |
| 修改（可能冲突） | `AgentProvider.kt`（加 1 个枚举值）、`AgentChatUiState.kt`（加 1 个字段）、`AgentUiActions.kt`（加 6 个 action）、`AgentAppState.kt`（加 6 个方法 + 1 个 job 字段）、`AgentChatInputBar.kt`（加 6 个参数 + 1 个按钮 + 1 个面板）、`AgentChatBody.kt` / `AgentHomeScreen.kt` / `AgentAppRoot.kt`（参数与分发透传）、3 份 `strings.xml`（加 20 条文案） |

> 合上游时最常见的冲突形态：`AgentChatInputBar.kt` 的工具栏 `Row` 与参数列表、`AgentAppState.kt` 的动作分发。
> 处理原则：保留上游的新逻辑，把本 fork 的 6 个 `InputOptimize*` action 与 ✦ 按钮重新挂回去即可。
