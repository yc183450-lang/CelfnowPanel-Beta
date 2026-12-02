<!-- 语言切换 / Language switch -->
<p align="center">
  <a href="#简体中文"><b>简体中文</b></a> · <a href="#english">English</a>
</p>

<p align="center">
  <img src="docs/images/icon.png" width="112" alt="Celfnow Panel 图标">
</p>

<h1 align="center">Celfnow Panel | 橙风面板</h1>

<p align="center">
  Minecraft 服务器管理面板<br>
  即开即用 · 不依赖浏览器 · 专为开服设计
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-F28C28" alt="Windows / Linux">
  <img src="https://img.shields.io/badge/Minecraft-Bedrock-2E7D32" alt="Bedrock">
  <img src="https://img.shields.io/badge/Java-Coming%20Soon-F89820" alt="Java coming soon">
  <img src="https://img.shields.io/github/v/release/yc183450-lang/CelfnowPanel-Beta?label=Release&amp;color=F28C28" alt="Latest release">
  <img src="https://img.shields.io/badge/License-CC%20BY--ND%204.0-lightgrey" alt="CC BY-ND 4.0">
</p>

<p align="center">
  <a href="https://github.com/yc183450-lang/CelfnowPanel-Beta/releases">
    <img src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD%E6%9C%80%E6%96%B0%E7%89%88-F28C28?style=for-the-badge" alt="下载最新版">
  </a>
</p>

<p align="center">
  官方 QQ 交流群 / Official QQ Group：<b>1129932511</b>
</p>

<p align="center">
  <img src="docs/images/home.png" width="90%" alt="面板主页">
</p>

## 简体中文

橙风面板（Celfnow Panel）是一款面向 Minecraft 基岩版服务器的桌面管理面板。开服、管理、备份、装插件，都可以在同一个窗口里完成——不依赖浏览器，安装即用。

**这有可能是目前最好用的开服面板。**

> [!IMPORTANT]
> 目前仅支持 Minecraft 基岩版（Windows / Linux），Java 版即将支持。

### 功能亮点

<table>
  <tr>
    <td width="50%"><b>快捷开服</b><br>跟着引导走几步，快速搭起一台服务器</td>
    <td width="50%"><b>多服务器管理</b><br>主页卡片直接显示运行状态、在线人数和运行时长</td>
  </tr>
  <tr>
    <td><b>存储库</b><br>插件、资源包、行为包、附加包集中管理，拖入即导入，再一键装到服务器</td>
    <td><b>备份</b><br>存档与服务端备份，支持完整备份和增量备份</td>
  </tr>
  <tr>
    <td><b>在线排行</b><br>玩家在线时长排行，谁在线最久一目了然</td>
    <td><b>流量统计</b><br>随时掌握服务器的网络流量情况</td>
  </tr>
  <tr>
    <td><b>文件管理</b><br>不用离开面板，直接管理服务器文件</td>
    <td><b>日志合并</b><br>把多份日志合成一份，排查问题更省事</td>
  </tr>
</table>

### 截图

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/images/storage-library.png" width="100%" alt="存储库：插件与资源"><br>存储库 · 插件与资源</td>
    <td align="center" width="50%"><img src="docs/images/console.jpg" width="100%" alt="控制台"><br>控制台 · 实时日志与快捷命令</td>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="docs/images/quick-start.jpg" width="50%" alt="快捷开服"><br>快捷开服 · 引导式开服流程</td>
  </tr>
</table>

### 支持范围

| 版本 | 状态 |
| --- | --- |
| Minecraft 基岩版 | ✅ 已支持（Windows / Linux） |
| Minecraft Java 版 | 🚧 即将支持 |

### 下载与使用

1. 前往 [Releases](https://github.com/yc183450-lang/CelfnowPanel-Beta/releases) 下载对应平台（Windows / Linux）的最新版，安装后启动。
2. 首次启动，点「添加服务器」，选择服务端所在的文件夹（Windows 为 `bedrock_server.exe`，Linux 为 `bedrock_server`）。
3. 想使用「在线排行」「入服欢迎」，请**通过面板启动服务器**——这些功能需要读取控制台日志。

> [!NOTE]
> Windows 版安装包暂未做代码签名，可能触发「已保护你的电脑」提示。确认文件来自本仓库后，点「更多信息 → 仍要运行」即可。

### 常见问题

<details>
<summary>支持 Java 版服务器吗？</summary>

目前只支持基岩版。Java 版已在计划中，很快就会支持，敬请期待。

</details>

<details>
<summary>支持哪些操作系统？</summary>

Windows 和 Linux。

</details>

<details>
<summary>为什么要从面板里启动服务器？</summary>

「在线排行」「入服欢迎」需要读取控制台日志，只有通过面板启动的服务器，面板才读得到。

</details>

### 关于我们

橙风面板由淮南小橘（橙黄菌 Chemu）带领的 Dreamland Studio 开发。

我们想构建一个更有生命力的 Minecraft 社区，让玩家和私人服务器经营者都能拥有更好的环境、更顺手的工具。橙风面板是我们的早期项目之一：它既有快捷开服、存档与服务端备份、文件管理、日志合并这类实用功能，也有玩家在线排行、流量统计这类面向社区的小工具。我们希望，私人服务器也能用上专业面板的体验。

### 已知问题与反馈

- 目前仅支持基岩版，Java 版即将支持。

> [!TIP]
> **遇到 bug，或者有新功能建议？**
>
> 欢迎到 [Issues](https://github.com/yc183450-lang/CelfnowPanel-Beta/issues) 提交。
>
> 报 bug 时请尽量附上：
>
> - 面板版本（可在「关于」页查看）与服务端版本
> - 复现步骤
> - 截图或控制台报错
>
> 提建议时请尽量说明：
>
> - 想解决的问题和期望的效果
> - 【可选】草图或相关链接

### 开源与许可

由于工作室的相关决议，本软件为闭源软件，使用 [CC BY-ND 4.0 协议](https://creativecommons.org/licenses/by-nd/4.0/) 发布。未经授权，请勿修改本程序或分发修改后的版本。

### 联系我们

| 渠道 | 信息 |
| --- | --- |
| Bilibili | [UID 3546394214271773](https://space.bilibili.com/3546394214271773) |
| 官方 QQ 交流群 | 1129932511（目前唯一的官方群，技术支持请进群） |

---

## English

Celfnow Panel is a desktop control panel for Minecraft Bedrock servers. Start, manage, back up, and extend your server from a single window — no browser required.

**Quite possibly the best Minecraft server panel out there.**

> [!IMPORTANT]
> Bedrock Edition only for now. Java Edition support is coming soon.

### Highlights

<table>
  <tr>
    <td width="50%"><b>Quick Setup</b><br>A guided flow that gets a server running in a few steps</td>
    <td width="50%"><b>Multi-Server Dashboard</b><br>See status, player count, and uptime for every server right on the home screen</td>
  </tr>
  <tr>
    <td><b>Library</b><br>Keep plugins, resource packs, behavior packs, and add-ons in one place. Drag files in to import, then install them to a server in one click</td>
    <td><b>Backups</b><br>World and server backups, full or incremental</td>
  </tr>
  <tr>
    <td><b>Player Ranking</b><br>Online-time leaderboards, so you can see who has played the longest at a glance</td>
    <td><b>Traffic Stats</b><br>Keep an eye on your server's network usage</td>
  </tr>
  <tr>
    <td><b>File Manager</b><br>Manage server files without leaving the panel</td>
    <td><b>Log Merger</b><br>Merge multiple logs into one for easier troubleshooting</td>
  </tr>
</table>

### Screenshots

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/images/storage-library.png" width="100%" alt="Library: plugins and resources"><br>Library · Plugins &amp; resources</td>
    <td align="center" width="50%"><img src="docs/images/console.jpg" width="100%" alt="Console"><br>Console · Live logs &amp; quick commands</td>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="docs/images/quick-start.jpg" width="50%" alt="Quick Setup"><br>Quick Setup · Guided server creation</td>
  </tr>
</table>

### Supported Editions

| Edition | Status |
| --- | --- |
| Minecraft Bedrock | ✅ Supported (Windows / Linux) |
| Minecraft Java | 🚧 Coming soon |

### Download & Usage

1. Download the latest release for Windows or Linux from [Releases](https://github.com/yc183450-lang/CelfnowPanel-Beta/releases), install it, and launch the panel.
2. On first launch, click **Add Server** and choose the folder that contains your server executable (`bedrock_server.exe` on Windows, `bedrock_server` on Linux).
3. To use Player Ranking and Welcome Messages, **start the server from the panel** — these features read the console log.

> [!NOTE]
> Windows builds are not code-signed yet, so Windows may show the "Windows protected your PC" prompt. If you downloaded the file from this repository, click **More info → Run anyway**.

### FAQ

<details>
<summary>Does it support Java Edition servers?</summary>

Not yet — Bedrock Edition only for now. Java support is already planned and will land soon.

</details>

<details>
<summary>Which operating systems are supported?</summary>

Windows and Linux.

</details>

<details>
<summary>Why should I start the server from the panel?</summary>

Player Ranking and Welcome Messages need the console log. The panel can only read that log when it started the server itself.

</details>

### About

Celfnow Panel is developed by Dreamland Studio, led by Chemu (淮南小橘).

We want to build a more vibrant Minecraft community, with better environments and handier tools for players and private server owners alike. Celfnow Panel is one of our early projects. It combines practical tools — quick setup, world and server backups, file management, log merging — with community features such as player leaderboards and traffic stats. Our goal is to bring a professional panel experience to private servers.

### Known Issues & Feedback

- Bedrock Edition only for now; Java support is coming soon.

> [!TIP]
> **Found a bug or have a feature request?**
>
> Please open an [issue](https://github.com/yc183450-lang/CelfnowPanel-Beta/issues).
>
> For bugs, include:
>
> - Panel version (shown on the About page) and server version
> - Steps to reproduce
> - Screenshots or console errors
>
> For feature requests, include:
>
> - The problem you want to solve and the result you expect
> - Optional: sketches or relevant links

### License

Celfnow Panel is closed source by studio policy and released under the [CC BY-ND 4.0 license](https://creativecommons.org/licenses/by-nd/4.0/). You may not modify the program or distribute modified versions without permission.

### Contact

| Channel | Details |
| --- | --- |
| Bilibili | [UID 3546394214271773](https://space.bilibili.com/3546394214271773) |
| Official QQ Group | 1129932511 (the only official group; please ask for technical support here) |

<p align="center">
  <sub>Dreamland Studio · Celfnow Panel / 橙风面板</sub>
</p>
