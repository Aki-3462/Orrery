<div align="center">
  <img src="docs/icon.png" width="112" height="112" alt="Orrery 图标" />
</div>

<h1 align="center">Orrery</h1>

<p align="center">
  <b>Minecraft 结构投影与世界存档管理器</b><br />
  把散落在各个版本、各个磁盘里的投影文件与存档集中到一处，在同一张表里完成检索、预览、整理和打包。
</p>

<p align="center">
  <a href="https://github.com/Aki-3462/Orrery/releases/latest"><img src="https://img.shields.io/github/v/release/Aki-3462/Orrery?style=for-the-badge&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&labelColor=2C261F&color=B8663D" alt="最新版本" /></a>
  <a href="https://github.com/Aki-3462/Orrery/releases"><img src="https://img.shields.io/github/downloads/Aki-3462/Orrery/total?style=for-the-badge&label=%E4%B8%8B%E8%BD%BD&labelColor=2C261F&color=70866D" alt="下载量" /></a>
  <img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%2010%20%7C%2011-2C261F?style=for-the-badge&logo=windows11&logoColor=white" alt="支持平台" />
  <img src="https://img.shields.io/badge/Minecraft-26.4%20%E9%80%82%E9%85%8D-2C261F?style=for-the-badge" alt="Minecraft 26.4 适配" />
  <a href="https://github.com/Aki-3462/Orrery/stargazers"><img src="https://img.shields.io/github/stars/Aki-3462/Orrery?style=for-the-badge&labelColor=2C261F&color=B8663D" alt="Stars" /></a>
</p>

![Orrery 主界面 — 结构投影三维预览](docs/screenshot-main.png)

## About

**Orrery** is a Windows desktop app for managing Minecraft schematics and world saves. It indexes every `.minecraft` directory on your PC and brings all `.litematic`, `.schem` and `.schematic` files and world saves into a single list — with 3D previews, block composition stats, player profile cards, a detailed world overview, duplicate detection, one-click packaging, trash-safe backups and built-in auto-update.

- **Schematics** — 3D preview rendered with real block colours, block composition stats and thumbnails; opens in a straight-on default view
- **World saves** — player cards with 3D skins and capes, world overview (seed, spawn, dimensions, entities, biomes, progress, health), custom save icons, launch straight into a save
- **Maintenance** — duplicate detection, one-click ZIP packaging, rename / copy / move, protection against accidental deletion

Downloads are on the [Releases](https://github.com/Aki-3462/Orrery/releases/latest) page. Requires Windows 10 / 11 (64-bit).

## 简介

Orrery 是一款面向 Windows 的 Minecraft 结构投影与世界存档管理器。它会把多个 `.minecraft` 目录下的存档和各版本的投影文件汇总到同一份索引里，不用再在资源管理器里逐个版本翻找。

- **结构投影**：3D 预览、方块构成统计、缩略图，支持 `.litematic`、`.schem`、`.schematic`
- **世界存档**：玩家档案卡、九项世界概况、存档图标、一键启动并载入
- **整理维护**：重复项检测、一键打包、重命名 / 复制 / 移动、防误删保护

## 功能特性

### 结构投影

- 统一索引多个 Minecraft 根目录下的 `schematics/`，以及任意「附加投影目录」
- 支持 `.litematic`（Litematica）、`.schem`（Sponge）、`.schematic`（WorldEdit / MCEdit）三种常见格式
- **3D 预览**：默认正对建筑（略微俯视）并自动铺满预览框；拖动旋转、滚轮缩放、双击复位；方块面数过多时自动简化，保证拖动流畅
- **真实配色**：预览颜色取自本机游戏本体的方块纹理，26.4 新增的方块也能正确着色
- **方块构成**：按中文名称统计每种方块的数量与占比
- **缩略图**：列表里直接显示每个投影的预览图

### 世界存档

- **玩家列表**：以档案卡片的方式轮播存档里的玩家，可拖动切换；3D 皮肤自动区分经典 / 纤细模型，支持披风显示，卡片底部显示游玩时间与经验等级；模型会呼吸、披风会飘，点一下角色会随机做一个动作（挥手 / 欢呼 / 点头 / 转圈），背后光晕取自皮肤主色
- **世界概况**：世界概况、世界设置（种子 / 模式 / 难度 / 出生点）、世界规模（各维度区块数 / 世界边界）、玩家信息、资源统计、实体统计、生物群系、游戏进度、存档健康，共九项
- **更换图标**：内置 13 枚图标，也可以选择本地图片，自动处理为 64×64 写回存档
- **启动并载入**：配置 PCL 的 `LatestLaunch.bat` 后，可直接把选中的存档带进游戏

### 整理与维护

- 搜索（名称 / 适用版本）、排序（名称、大小、最近修改、类型、分类）、分类与收藏夹
- 重命名、复制至、移动至，目标列表直接列出各版本的 `schematics/` 与 `saves/`
- 移至回收站前自动备份到 `backup\`
- **重复项检测**：按内容哈希分组，勾选后批量删除副本
- **一键打包**：勾选需要导出的条目，打包成 ZIP 存到程序目录的 `打包\`
- **防误删保护**（默认开启）：增量备份到 `保护\`；如果存档或投影所在的游戏版本被删除、丢失，可在「工具 → 保护与恢复」里一键恢复

### 界面与更新

- 暖白纸感浅色主题与暖调深色主题，启动时记住上次选择
- 顶栏为 主页 / 工具 / 设置 / 更多 四个入口；搜索框可在「设置 → 外观」里单独开关
- **主题色**：9 套常规主题色，深浅色各一套；另有 6 套隐藏配色（黑金 / 下界 / 末地 / 幽匿 / 钻石 / 樱花）在「设置 → 外观」里逐题解锁
- **主画布背景**：纯色 / 纸张纹理 / 自定义图片（可调不透明度与模糊），都在「设置 → 外观」里
- 列表与详情之间的分栏可以拖动（双击复位），窗口缩放时按比例自动调节
- 键盘友好：`/` 聚焦搜索框，完整列表见「更多 → 帮助」与「更多 → Wiki」
- **在线更新**：启动时静默检查，也可以在「设置 → 更新」手动更新；更新后第一次启动会弹出一次更新公告

## 界面预览

| 世界存档 · 玩家列表 | 世界存档 · 概览 |
| :---: | :---: |
| ![玩家列表](docs/screenshot-player.png) | ![世界概览](docs/screenshot-world.png) |

<p align="center">
  <img src="docs/screenshot-dark.png" width="72%" alt="深色模式" />
</p>

## 下载与安装

前往 [Releases](https://github.com/Aki-3462/Orrery/releases/latest) 页面下载最新版本：

| 文件 | 说明 |
| --- | --- |
| `Orrery-<版本>-Setup.exe` | **安装版**：装到 `%LOCALAPPDATA%\Programs\Orrery`，自动创建桌面与开始菜单快捷方式，可在 Windows「设置 → 应用」里卸载 |
| `Orrery-<版本>-portable.zip` | **便携版**：解压到任意目录，双击里面的 `Orrery.exe` 即可使用 |
| `Orrery.exe` | 主程序本体，也是在线更新时被替换的文件，覆盖即可升级 |
| `update.json` | 在线更新清单，供程序自动更新使用，无需手动下载 |

### 系统要求

- Windows 10 / 11（64 位）
- Microsoft Edge WebView2 运行时（Windows 11 已内置；缺失时 Orrery 会自动改用默认浏览器打开界面，功能不受影响）
- 安装版与便携版功能完全一致，设置与数据都保存在程序所在目录

## 快速上手

1. 启动 Orrery，打开「设置 → 路径」。
2. 确认「Minecraft 根目录」指向你的 `.minecraft`；本机有多个 `.minecraft`（多启动器、多磁盘）时，点「自动检索本机」或手动填入「更多 Minecraft 根目录」。
3. 有另外存放投影的文件夹，填进「附加投影目录」（多个用分号隔开）；需要「启动并载入」时，再把 PCL 的 `LatestLaunch.bat` 填进「PCL 启动模板」。
4. 保存后会重新扫描。用左侧的「全部条目 / 仅结构投影 / 仅世界存档 / 收藏夹」切换范围，顶部搜索框按名称或适用版本过滤。
5. 选中一条后在右侧查看：结构投影可以拖拽旋转 3D 预览、查看「方块构成」；世界存档可在「玩家列表」「概览」「元数据」之间切换。
6. 详情底部的按钮用于重命名、复制、移动、更换图标、移至回收站和启动并载入；顶栏「工具」里还有一键打包、重复项检测、保护与恢复。

## 数据目录

Orrery 的所有数据都写在 `Orrery.exe` 所在目录（安装版为 `%LOCALAPPDATA%\Programs\Orrery`）：

| 文件 / 目录 | 说明 |
| --- | --- |
| `config.json` | 根目录路径、附加投影目录、PCL 启动模板、更新清单地址等设置 |
| `mcvault_data.json` | 分类、标签、收藏、备注等元数据 |
| `cache\` | 缩略图、方块配色、玩家皮肤缓存，可以安全删除 |
| `backup\` | 删除 / 重命名前的自动备份 |
| `打包\` | 一键打包生成的 ZIP 文件 |
| `保护\` | 防误删保护的副本与清单，会占用与原文件相近的磁盘空间，不需要时可在「设置 → 路径」里关闭 |
| `bg\` | 自定义主画布背景图（只在使用「自定义图片」背景时出现） |

## 在线更新

更新源是本仓库 Releases 中的 [`update.json`](https://github.com/Aki-3462/Orrery/releases/latest/download/update.json)，程序里已内置该地址。

- 每次启动会静默检查，有新版本时在界面上提示；
- 也可以随时点「设置 → 更新 → 立即检查更新」手动检查；
- 直连 GitHub 超时或失败时会自动改用加速镜像（`gh-proxy.com`、`gh-proxy.org`、`ghproxy.net`）重试，下载新版本同样会换源，不需要挂代理；
- 无论走哪个来源，下载完成后都会做 SHA-256 校验，校验不通过不会替换现有程序；
- 校验通过后自动替换 `Orrery.exe` 并重启；
- 更新完成后第一次启动会弹出「更新公告」，列出这段时间的更新内容，每个版本只弹一次。

## 常见问题

**扫描不到我的存档或投影？**
先确认「设置 → 路径」里的 Minecraft 根目录是否正确；多个目录 / 多块磁盘请使用「更多 Minecraft 根目录」；不在 `schematics/` 下的投影请加入「附加投影目录」。

**支持哪些 Minecraft 版本？**
Orrery 按目录结构扫描，不绑定游戏版本，新旧版本的存档都能被索引；方块配色会读取本机已安装版本的游戏文件，因此 26.4 新增的方块也能正确着色。

**玩家名字和皮肤是从哪里来的？**
玩家名字优先取自启动器的 `usercache.json`，皮肤与披风通过 Mojang 会话服务器获取并缓存到 `cache\skins`，所以需要联网；断网时沿用已有缓存。

**删掉的存档还能找回来吗？**
「移至回收站」前会自动备份到 `backup\`；开启防误删保护后，如果整个游戏版本被删除，可以用「工具 → 保护与恢复」把副本恢复到原位置。

**为什么 3D 预览的颜色和游戏里略有差别？**
预览使用的是方块纹理的平均色，方便快速辨认结构，不包含光影和材质包效果。

**首次运行被 Windows 拦了怎么办？**
Orrery 没有购买数字签名证书，第一次运行可能弹出「Windows 已保护你的电脑」。点「更多信息 → 仍要运行」即可，安装包和主程序都来自本仓库的 Releases。

## 反馈与建议

- 遇到问题或有新想法，欢迎在 [Issues](https://github.com/Aki-3462/Orrery/issues) 反馈；
- 每个版本的更新内容见 [Releases](https://github.com/Aki-3462/Orrery/releases)。

## 关于

- 作者：**Aki**
- 当前版本：见顶部徽章与 [Releases](https://github.com/Aki-3462/Orrery/releases/latest)
- 本仓库用于发布 Orrery 的安装包、便携版与在线更新清单

---

<p align="center"><sub>如果 Orrery 帮到了你，欢迎点一个 ⭐ Star</sub></p>
