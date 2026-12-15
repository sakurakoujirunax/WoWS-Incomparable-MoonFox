# 无比 · 心月狐

《战舰世界》英国 X 级战列舰 **无比（Incomparable）** 专用外观模组。朱漆和炭黑船体配金色饰线，舰桥使用蓝青琉璃和琥珀灯，舰尾甲板绘有心月狐全身像。

**[下载 v3.8.2 单舰安装包（ZIP，159.3 MiB）](https://github.com/sakurakoujirunax/WoWS-Incomparable-MoonFox/releases/download/v3.8.2/WoWS-Incomparable-MoonFox-13699633-v3.8.2.zip)** · [版本说明](https://github.com/sakurakoujirunax/WoWS-Incomparable-MoonFox/releases/tag/v3.8.2)

适配 Steam 客户端 **15.11.0**，构建号 **13699633**。其他客户端版本的兼容性尚未验证。请下载上方安装包，GitHub 自动生成的 Source code 压缩包只含项目说明。

## 安装与查看

1. 退出游戏，将下载的 ZIP 完整解压到独立文件夹。保留该文件夹，卸载时还会用到。
2. 默认游戏目录为 `E:\SteamLibrary\steamapps\common\World of Warships`。使用此目录时，双击 `Install.cmd`，等待出现 `Install OK - incomparable`。
3. 启动游戏，在港口选择无比，进入「外观 → 涂装」并选择标准外观。从舰尾上方向舰艏俯视，可以在后主炮与尾旗杆之间看到彩绘。

游戏装在其他位置时，在解压目录打开 PowerShell，把示例路径换成实际的游戏根目录，再执行安装命令。

```powershell
.\Install.cmd -GameRoot "D:\Games\World of Warships"
```

模组文件安装在游戏目录的 `bin\13699633\res_mods\` 下。部分特殊外观使用独立舰模，可能遮挡彩绘。回放若未加载单舰模型，部分共用部件可能显示原色。

## 卸载

退出游戏，双击解压目录里的 `Uninstall.cmd`。使用自定义路径安装时，请沿用同一游戏目录。

```powershell
.\Uninstall.cmd -GameRoot "D:\Games\World of Warships"
```

## 文件校验

`WoWS-Incomparable-MoonFox-13699633-v3.8.2.zip` 的 SHA-256 校验值为

```text
e1bb83ab8789a3b56ee7e360e7b6d1ffb9221412556cb9ed78d093028770fb78
```

本项目为非官方玩家外观模组，仅发布无比单舰安装包。
