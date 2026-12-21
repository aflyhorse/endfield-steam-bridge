# Endfield Steam Bridge

让《明日方舟：终末地》官服或 Bilibili 服通过 Steam 游戏库启动，无需下载国际服。

下载程序：进入本仓库的 **Releases**。Windows 下载使用请安装 `EndfieldSteamBridge-0.4.0-win-x64.zip`，解压后运行 `EndfieldSteamBridge.exe`。

> **重要：Steam 必须以“管理员身份运行”**
>
> 终末地国服使用内核级反作弊。若 Steam 的权限低于游戏进程，Shift+Tab 叠加层与 Steam 游玩时长将无法注入/统计。请右键 Steam 快捷方式选择“以管理员身份运行”；本工具同样需要管理员权限。

## 使用提示

请右键 EndfieldSteamBridge.exe，选择“以管理员身份运行”。
Steam 也必须以管理员身份运行：终末地国服使用内核级反作弊，Steam 权限低于游戏时，叠加层（Shift+Tab）和 Steam 游玩时长都无法注入或统计。

使用前请登录 Steam，将终末地加入游戏库，并安装对应的官服或 Bilibili 服客户端。
完全退出游戏和鹰角启动器（包括托盘），选择服务器，确认路径后点击“一键载入国服”。
之后从 Steam 游戏库点击“开始游戏”即可。

恢复原状态或切换服务器时，请先点击“撤回载入国服”。有更新时直接打开软件重新载入即可。

## 主要功能

检测当前 Steam 账号是否拥有终末地，以及本机官服 / Bilibili 服客户端。

选择服务器后，一键载入，自动打开对应启动器并开始游戏。

支持 Steam 游玩时长、Shift+Tab 叠加层和 F12 截图。

一键撤回载入；原本没下载国际服，恢复 Steam 的“安装”状态。

## 简单使用

先登录 Steam 并将终末地加入库，安装并登录要玩的国服。退出游戏和鹰角启动器后，以管理员身份运行本工具，选择“官服”或“Bilibili 服”，确认路径并点击“一键载入国服”，之后从 Steam 开始游戏即可。检测到启动器 `Launcher.exe` 后，工具会自动尝试补全客户端路径（兼容 `games\Arknights Endfield\Endfield.exe` 与 `games\Endfield Game\Endfield.exe`），若文件结构有效会自动填入。

需要恢复时，退出游戏和启动器，点击“撤回载入国服”。切换服务器也请先撤回，再选择另一服务器载入。

适用于 Windows 10/11 x64，需要 .NET Framework 4.8。Steam 也需以管理员身份运行。

代码采用 MIT 开源协议。
