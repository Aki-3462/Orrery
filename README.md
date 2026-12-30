<div align="center">
  <img src="docs/icon.png" width="112" height="112" alt="Orrery 图标" />
</div>

<h1 align="center">Orrery</h1>

<p align="center">
  <b>Minecraft 结构投影与世界存档管理器</b><br />
  把电脑上不同版本、不同盘里的投影和存档扫到一起，看预览、查方块、整理、打包，都在同一个窗口里完成。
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

Orrery is a Windows desktop app for Minecraft schematics and world saves. Point it at your `.minecraft` folders — more than one is fine — and it lists every `.litematic`, `.schem`, `.schematic` and save it can find, so you don't have to dig through each version folder by hand.

Schematics get a 3D preview coloured with the game's own block textures, plus block stats and a thumbnail. Saves get a world overview (seed, spawn, dimensions, entities, biomes, progress, health), a world map, player cards with 3D skins and capes, custom icons and a launch-into-save button. Also included: duplicate detection, ZIP packaging, rename / copy / move, a backup taken before anything is deleted, and auto-update.

Download from the [Releases](https://github.com/Aki-3462/Orrery/releases/latest) page. Windows 10 / 11 (64-bit).

## 简介

Orrery 是一个 Windows 上的 Minecraft 投影和存档管理工具。填好 `.minecraft` 文件夹（可以填多个），它会把里面各版本的投影和存档扫出来，放在同一张表里，省得自己一个版本一个版本地翻文件夹。

投影支持 `.litematic`、`.schem`、`.schematic` 三种格式，能看 3D 预览和方块构成；存档能看世界概况、世界地图和玩家列表，也能直接启动并载入。

- 结构投影：3D 预览（标准 / 精细、可剖视）、方块构成、缩略图、自定义图标
- 世界存档：九项世界概况、世界地图（可加标点）、玩家列表、存档图标、启动并载入
- 整理维护：搜索、排序、分类、收藏、重命名 / 复制 / 移动、重复项检测、一键打包、防误删保护
- 界面与更新：浅色 / 深色、15 套主题色（其中 6 套隐藏）、自定义背景、在线更新

## 功能特性

### 结构投影

- 扫描每个 Minecraft 根目录下的 `schematics/`，也可以另外填「附加投影目录」
- 支持 `.litematic`（Litematica）、`.schem`（Sponge）、`.schematic`（WorldEdit / MCEdit）
- 3D 预览：默认正对建筑、略微俯视，自动撑满预览框；拖动旋转、滚轮缩放、双击复位；方块面数多时自动简化
- 「精细」预览：读客户端 jar 里的模型贴图，用 WebGL 画真实材质；还能开「剖视」切掉靠近镜头的一侧，看建筑内部
- 预览颜色取自本机游戏文件里的方块贴图，26.4 新增的方块也能上色
- 方块构成：按中文名统计每种方块的数量和占比
- 缩略图：列表里直接显示每个投影的预览图
- 更换图标：把预览转到想要的角度当图标，也可以上传图片
- 元数据：分类、标签、收藏、备注，存在 `mcvault_data.json`

### 世界存档

- 玩家列表：存档里的玩家做成卡牌，可以拖动切换；3D 皮肤自动区分经典 / 纤细模型，能显示披风；卡牌下方是游玩时间和经验等级；模型会呼吸、披风会飘，点一下角色随机做个小动作（挥手 / 欢呼 / 点头 / 转圈），背后光晕取自皮肤主色
- 世界概况：世界概况、世界设置（种子 / 模式 / 难度 / 出生点）、世界规模（各维度区块数 / 世界边界）、玩家信息、资源统计、实体统计、生物群系、游戏进度、存档健康
- 世界地图：读存档 region 里的 `.mca` 文件画地表，按 主世界 / 下界 / 末地 分开看，支持全屏，能加标点
- 更换图标：内置 13 枚图标，也可以选本地图片，自动裁成 64×64 写回存档
- 启动并载入：填好 PCL 的 `LatestLaunch.bat` 后，可以把选中的存档直接带进游戏

### 整理与维护

- 搜索（名称 / 适用版本）、排序（名称、大小、最近修改、类型、分类）、分类筛选、收藏夹
- 重命名、复制至、移动至，目标直接列出各版本的 `schematics/` 与 `saves/`；移到回收站前会先备份到 `backup\`
- 重复项检测：按内容哈希分组，勾选后批量删除副本
- 一键打包：挑选要导出的条目，压成 ZIP 存到程序目录的 `打包\`
- 防误删保护（默认开启）：增量备份到 `保护\`；如果存档或投影所在的游戏版本被删除、丢失，可以在「工具 → 保护与恢复」里还原

### 界面与更新

- 浅色是暖白纸张风，深色是一套暖调深色；下次启动记得上次的选择
- 顶栏四个入口：主页 / 工具 / 设置 / 更多；帮助、反馈和 Wiki 收在「更多」里，顶栏搜索框可在「设置 → 外观」里关掉
- 主题色 9 套，深浅色各一套；另有 6 套隐藏配色（黑金 / 下界 / 末地 / 幽匿 / 钻石 / 樱花），在「设置 → 外观」里逐题解锁
- 主画布背景：纯色 / 纸张纹理 / 自定义图片（可调不透明度和模糊），都在「设置 → 外观」里
- 列表和详情之间的分栏可以拖动（双击复位），窗口缩放时按比例跟着变
- `/` 聚焦搜索框；快捷键列表在「更多 → 帮助」和「更多 → Wiki」里
- 在线更新：启动时静默检查，也可以在「设置 → 更新」里手动检查；更新后第一次启动会弹出一次更新公告
- 反馈：在「更多 → 反馈」里写好内容，点「去 GitHub 提交」会在浏览器里打开填好的 Issue 页面（可附带版本和系统信息）；页面下面也会列出最近的反馈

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

- 遇到问题或有新想法，欢迎在 [Issues](https://github.com/Aki-3462/Orrery/issues) 反馈；软件里「更多 → 反馈」也能直接写，并且能看到最近的反馈列表；
- 每个版本的更新内容见 [Releases](https://github.com/Aki-3462/Orrery/releases)。

## 关于

- 作者：**Aki**
- 当前版本：见顶部徽章与 [Releases](https://github.com/Aki-3462/Orrery/releases/latest)
- 本仓库用于发布 Orrery 的安装包、便携版与在线更新清单

---

<p align="center"><sub>如果 Orrery 帮到了你，欢迎点一个 ⭐ Star</sub></p>
