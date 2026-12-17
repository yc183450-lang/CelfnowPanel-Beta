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
  <img src="https://img.shields.io/badge/License-Proprietary-lightgrey" alt="Proprietary License">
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
  <tr>
    <td><b>地图</b><br>把存档备份画成服务器俯视图：树冠 / 地表两种视图，支持新方块与颜色覆盖</td>
    <td><b>内网穿透</b><br>内置 OpenFrp / 樱花 / 自建 frps，令牌加密保存、不写进配置文件</td>
  </tr>
  <tr>
    <td><b>控制台快捷命令</b><br>常用命令收成一行胶囊，可展开 / 收起，最小窗口也不挤</td>
    <td><b>自适应布局</b><br>侧边栏小窗口紧凑、大窗口与全屏自动放大，不出现滚动条</td>
  </tr>
</table>

### 地图：把存档备份画成服务器俯视图（v1.6.0 新增）

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/images/map.png" width="100%" alt="地图 · 树冠版"><br>地图 · 树冠版（树叶与植被）</td>
    <td align="center" width="50%"><img src="docs/images/map-surface.png" width="100%" alt="地图 · 地表版"><br>地图 · 地表版（露出地面与水域）</td>
  </tr>
</table>

- **只读备份**：直接读最近一次完整存档备份（Bedrock LevelDB + 子区块 v9），**不动正在运行的服务器**；不需要 Java、插件、浏览器。
- **两种视图**：树冠版（含树叶/植被）与地表版（过滤树叶、树干、花草，露出地面与水域）；鼠标移到图上，右上角坐标牌实时显示 `X … Z …`，支持滚轮缩放、按住拖动平移。
- **备份切换 / 导出**：下拉切换历史完整备份（已缓存秒开），支持「重新生成」与导出 PNG；备份完成后自动预生成，缓存份数跟备份保留份数一致。
- **面向未来**：新方块三层配色（内置精确表 → 族规则 → 稳定近似色）+ 未识别方块提示；颜色不理想可在 `~/.celfnow_panel_map_colors.json` 覆盖（支持 `*` 通配，改完自动重建缓存）；新群系不影响出图。
- 详细说明：[地图适配说明](docs/地图新方块与群系适配说明-20261217.md) · [更新说明](docs/更新说明-v1.6.0.md) · [安全审查](docs/安全审查-20261217更新.md) · [更新报告](docs/更新报告-v1.6.0.md)

### 截图

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/images/home.png" width="100%" alt="主页"><br>主页 · 服务器总览</td>
    <td align="center" width="50%"><img src="docs/images/overview.png" width="100%" alt="服务器概览"><br>服务器概览</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/images/console.jpg" width="100%" alt="控制台"><br>控制台 · 实时日志与快捷命令</td>
    <td align="center" width="50%"><img src="docs/images/quick-start.jpg" width="100%" alt="快捷开服"><br>快捷开服 · 引导式开服流程</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/images/monitor.png" width="100%" alt="监控"><br>监控 · 所有服务器在线情况</td>
    <td align="center" width="50%"><img src="docs/images/downloads.png" width="100%" alt="下载"><br>下载 · 服务端安装包管理</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/images/storage-library.png" width="100%" alt="存储库"><br>存储库 · 插件与资源</td>
    <td align="center" width="50%"><img src="docs/images/players.png" width="100%" alt="玩家"><br>玩家 · 在线排行</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/images/backup.png" width="100%" alt="备份"><br>备份 · 存档与服务端备份</td>
    <td align="center" width="50%"><img src="docs/images/files.png" width="100%" alt="文件管理"><br>文件管理</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/images/settings.png" width="100%" alt="设置"><br>面板设置</td>
    <td align="center" width="50%"><img src="docs/images/server.png" width="100%" alt="服务端"><br>服务端 · 版本与升级</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/images/map.png" width="100%" alt="地图"><br>地图 · 存档备份俯视图</td>
    <td align="center" width="50%"><img src="docs/images/tunnel.png" width="100%" alt="内网穿透"><br>内网穿透 · OpenFrp / 樱花 / 自建 frps</td>
  </tr>
</table>

### 支持范围

| 版本 | 状态 |
| --- | --- |
| Minecraft 基岩版 | ✅ 已支持（Windows / Linux） |
| Minecraft Java 版 | 🚧 即将支持 |

### 下载与使用

1. 前往 [Releases](https://github.com/yc183450-lang/CelfnowPanel-Beta/releases) 下载对应平台的最新版。Windows 版双击即可启动；Linux 版见下方「Linux 版安装」。
2. 首次启动，点「添加服务器」，选择服务端所在的文件夹（Windows 为 `bedrock_server.exe`，Linux 为 `bedrock_server`）。
3. 想使用「在线排行」「入服欢迎」，请**通过面板启动服务器**——这些功能需要读取控制台日志。

> 本版更新内容见 [更新报告 v1.6.0](docs/更新报告-v1.6.0.md)（新增地图页、侧边栏自适应、切页残影修复、全面测试报告修复、地图配色面向未来、安全加固）；详细文档：[更新说明](docs/更新说明-v1.6.0.md) · [安全审查](docs/安全审查-20261217更新.md) · [地图适配说明](docs/地图新方块与群系适配说明-20261217.md) · [颜色覆盖示例](docs/地图颜色覆盖示例.json)。

> [!NOTE]
> Windows 版安装包暂未做代码签名，可能触发「已保护你的电脑」提示。确认文件来自本仓库后，点「更多信息 → 仍要运行」即可。

> [!IMPORTANT]
> **本仓库与 Release 只发布可执行文件和文档，不提供、也不会上传源代码或源码包。** 源码仅保存在开发者本地。

#### Linux 版安装

Linux 版是**单文件可执行程序**：不用安装、不需要 root，也不依赖系统里的 Python / Qt / Node —— Qt6 运行时已经打包在文件内部。

1. 从 [Releases](https://github.com/yc183450-lang/CelfnowPanel-Beta/releases) 下载 `CelfnowPanel<版本>Linux.celfnowpanel`。
2. 给文件加上执行权限：

   ```bash
   chmod +x CelfnowPanel1.6.0Linux.celfnowpanel
   ```

3. 在终端里运行：

   ```bash
   ./CelfnowPanel1.6.0Linux.celfnowpanel
   ```

4. 首次启动会让你选「默认存储区」（默认 `~/CelfnowPanel`），确认后自动生成 `servers`、`downloads`、`library`、`backups`、`logs` 五个目录。

| 项目 | 要求 |
| --- | --- |
| 架构 | x86-64（amd64） |
| 系统 | 带图形桌面的 Linux（GNOME / KDE / XFCE 等） |
| glibc | ≥ 2.14（2011 年之后发布的发行版基本都满足） |
| 权限 | 普通用户即可，**不要用 `sudo` 运行** |

> [!NOTE]
> 面板是桌面程序，纯命令行的服务器（没有图形环境）启动不了。
> 文件管理器里双击可能没反应，因为 `.celfnowpanel` 不是系统认识的可执行扩展名——用终端启动，或右键「属性 → 允许作为程序执行」。

想把它放进应用菜单，可以新建 `~/.local/share/applications/celfnow-panel.desktop`（`Exec` 改成你实际放程序的路径）：

```ini
[Desktop Entry]
Type=Application
Name=Celfnow Panel
Comment=橙风面板 · Minecraft 服务器管理面板
Exec=/home/你的用户名/CelfnowPanel1.6.0Linux.celfnowpanel
Terminal=false
Categories=Game;Utility;
```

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

本软件为**闭源专有软件**，不是开源软件。完整条款见 [LICENSE](LICENSE)（最终用户许可协议）。

简单说：

- **可以**：安装在自己的设备上，管理自己的 Minecraft 服务器
- **不可以**：再分发、转售、反向工程、修改后分发
- **例外**：软件内的 Qt / PySide6 组件仍按 LGPL v3 授权，其相关权利不受本协议限制
- 需要商业授权或二次分发许可，请通过下方方式联系我们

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
  <tr>
    <td><b>Map</b><br>Render a world backup as a top-down server map — canopy / surface views, with future-block &amp; color-override support</td>
    <td><b>Tunneling</b><br>Built-in OpenFrp / Sakura / self-hosted frps; tokens encrypted and never written into the config file</td>
  </tr>
  <tr>
    <td><b>Quick Commands</b><br>One compact pill row for common commands, expandable / collapsible even in the smallest window</td>
    <td><b>Adaptive Layout</b><br>Sidebar goes compact on small windows and scales up on large / fullscreen windows — no scrollbars</td>
  </tr>
</table>

### Map: turn a world backup into a top-down server map (new in v1.6.0)

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/images/map.png" width="100%" alt="Map · Canopy view"><br>Map · Canopy view (leaves &amp; vegetation)</td>
    <td align="center" width="50%"><img src="docs/images/map-surface.png" width="100%" alt="Map · Surface view"><br>Map · Surface view (terrain &amp; water)</td>
  </tr>
</table>

- **Read-only backup**: reads the latest full world backup (Bedrock LevelDB + subchunk v9) — the running server is never touched; no Java, plugins, or browser needed.
- **Two views**: Canopy (leaves & vegetation) and Surface (terrain & water); the on-map coordinate badge shows `X … Z …` live, with scroll-wheel zoom and drag-to-pan.
- **Backup switching / export**: pick older full backups from the dropdown (cached ones open instantly), regenerate, or export PNG; new backups are pre-rendered automatically, and map caches follow the backup retention count.
- **Future-proof**: three-layer block colours (built-in exact table → family rules → stable fallback) with unknown-block notices; override colours in `~/.celfnow_panel_map_colors.json` (wildcards supported, cache rebuilds automatically); new biomes don't break the map.
- Details: [Map Guide](docs/地图新方块与群系适配说明-20261217.md) · [Changelog](docs/更新说明-v1.6.0.md) · [Security Review](docs/安全审查-20261217更新.md) · [Release Notes](docs/更新报告-v1.6.0.md)

### Screenshots

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/images/home.png" width="100%" alt="Home"><br>Home · Server overview</td>
    <td align="center" width="50%"><img src="docs/images/overview.png" width="100%" alt="Server overview"><br>Server overview</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/images/console.jpg" width="100%" alt="Console"><br>Console · Live logs &amp; quick commands</td>
    <td align="center" width="50%"><img src="docs/images/quick-start.jpg" width="100%" alt="Quick Setup"><br>Quick Setup · Guided server creation</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/images/monitor.png" width="100%" alt="Monitor"><br>Monitor · All servers online status</td>
    <td align="center" width="50%"><img src="docs/images/downloads.png" width="100%" alt="Downloads"><br>Downloads · Server package management</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/images/storage-library.png" width="100%" alt="Library"><br>Library · Plugins &amp; resources</td>
    <td align="center" width="50%"><img src="docs/images/players.png" width="100%" alt="Players"><br>Players · Online-time ranking</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/images/backup.png" width="100%" alt="Backups"><br>Backups · World &amp; server</td>
    <td align="center" width="50%"><img src="docs/images/files.png" width="100%" alt="File Manager"><br>File Manager</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/images/settings.png" width="100%" alt="Settings"><br>Panel settings</td>
    <td align="center" width="50%"><img src="docs/images/server.png" width="100%" alt="Server"><br>Server · Version &amp; upgrade</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/images/map.png" width="100%" alt="Map"><br>Map · Top-down world backup view</td>
    <td align="center" width="50%"><img src="docs/images/tunnel.png" width="100%" alt="Tunneling"><br>Tunneling · OpenFrp / Sakura / self-hosted frps</td>
  </tr>
</table>

### Supported Editions

| Edition | Status |
| --- | --- |
| Minecraft Bedrock | ✅ Supported (Windows / Linux) |
| Minecraft Java | 🚧 Coming soon |

### Download & Usage

1. Download the latest release for your platform from [Releases](https://github.com/yc183450-lang/CelfnowPanel-Beta/releases). On Windows, just run the `.exe`; on Linux, see "Linux Installation" below.
2. On first launch, click **Add Server** and choose the folder that contains your server executable (`bedrock_server.exe` on Windows, `bedrock_server` on Linux).
3. To use Player Ranking and Welcome Messages, **start the server from the panel** — these features read the console log.

> What's new in this release: [Release Notes v1.6.0](docs/更新报告-v1.6.0.md) (map page, adaptive sidebar, page-switch ghosting fix, test-report fixes, future-block map palettes, security hardening; Chinese). Docs: [Changelog](docs/更新说明-v1.6.0.md) · [Security Review](docs/安全审查-20261217更新.md) · [Map Guide](docs/地图新方块与群系适配说明-20261217.md) · [Color Overrides Example](docs/地图颜色覆盖示例.json).

> [!NOTE]
> Windows builds are not code-signed yet, so Windows may show the "Windows protected your PC" prompt. If you downloaded the file from this repository, click **More info → Run anyway**.

> [!IMPORTANT]
> **This repository and its Releases ship executables and documentation only — source code and source archives are not published or uploaded.** The source code stays on the developer's machine.

#### Linux Installation

The Linux build is a **single self-contained executable**: no installer, no root, and no system Python / Qt / Node required — the Qt6 runtime is bundled inside the file.

1. Download `CelfnowPanel<version>Linux.celfnowpanel` from [Releases](https://github.com/yc183450-lang/CelfnowPanel-Beta/releases).
2. Make it executable:

   ```bash
   chmod +x CelfnowPanel1.6.0Linux.celfnowpanel
   ```

3. Launch it from a terminal:

   ```bash
   ./CelfnowPanel1.6.0Linux.celfnowpanel
   ```

4. On first launch you will be asked to choose a **default storage folder** (defaults to `~/CelfnowPanel`). The panel then creates `servers`, `downloads`, `library`, `backups` and `logs` inside it.

| Requirement | Details |
| --- | --- |
| Architecture | x86-64 (amd64) |
| Desktop | A Linux desktop session (GNOME / KDE / XFCE, …) |
| glibc | ≥ 2.14 (any distro released after 2011) |
| Privileges | A normal user account — **do not run it with `sudo`** |

> [!NOTE]
> The panel is a desktop application, so it will not start on a headless server.
> Double-clicking the file may do nothing, because `.celfnowpanel` is not a known executable extension — launch it from a terminal, or use "Properties → Allow executing file as program".

To add it to your application menu, create `~/.local/share/applications/celfnow-panel.desktop` (point `Exec` at wherever you keep the binary):

```ini
[Desktop Entry]
Type=Application
Name=Celfnow Panel
Comment=Minecraft server management panel
Exec=/home/your-user/CelfnowPanel1.6.0Linux.celfnowpanel
Terminal=false
Categories=Game;Utility;
```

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

Celfnow Panel is **proprietary, closed-source software** — not open source. See [LICENSE](LICENSE) for the full End User License Agreement.

In short:

- **Permitted**: install on your own devices and manage your own Minecraft servers
- **Not permitted**: redistribution, resale, reverse engineering, or distributing modified versions
- **Exception**: the bundled Qt / PySide6 components remain under LGPL v3, and those rights are not restricted by this Agreement
- For commercial licensing or redistribution permission, contact us below

### Contact

| Channel | Details |
| --- | --- |
| Bilibili | [UID 3546394214271773](https://space.bilibili.com/3546394214271773) |
| Official QQ Group | 1129932511 (the only official group; please ask for technical support here) |

<p align="center">
  <sub>Dreamland Studio · Celfnow Panel / 橙风面板</sub>
</p>

