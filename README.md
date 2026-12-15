# 无比 · 心月狐

《战舰世界》英国 X 级战列舰 **无比（Incomparable）** 专用外观模组。朱漆和炭黑船体配金色饰线，舰桥使用蓝青琉璃和琥珀灯，舰尾甲板绘有心月狐全身像。

**[下载 v3.8.2 单舰安装包 · 安装器 r2（159.3 MiB）](https://github.com/sakurakoujirunax/WoWS-Incomparable-MoonFox/releases/download/v3.8.2-r2/WoWS-Incomparable-MoonFox-v3.8.2-r2.zip)** · [版本说明](https://github.com/sakurakoujirunax/WoWS-Incomparable-MoonFox/releases/tag/v3.8.2-r2)

请下载上方 ZIP。GitHub 自动生成的 Source code 压缩包只含说明。已装 v3.8.2 且显示正常的玩家可以等游戏下次更新时再用新版安装器，皮肤图案没有变化。

## 安装

1. 退出游戏，将 ZIP 完整解压到独立文件夹。保留该文件夹，校验与卸载时还会用到。
2. 双击 `Install.cmd`。安装器会查找 Steam 游戏库、注册表记录和本机各盘常见安装目录。找到多个客户端时按序号选择。未找到时可粘贴包含 `bin` 的游戏根目录，直接回车取消。
3. 安装器会显示目标目录。出现 `Install OK - incomparable` 后启动游戏，在港口选择无比，进入「外观 → 涂装」并选择标准外观。从舰尾上方向舰艏俯视，可以在后主炮与尾旗杆之间看到彩绘。

## 游戏更新后

再次退出游戏并运行 `Install.cmd`。安装器每次都会按数值比较 `bin` 下的纯数字文件夹，选取最大值并写入该目录的 `res_mods`。例如同时存在 `9999999`、`13699633`、`20000001` 和 `backup` 时，目标为 `bin\20000001\res_mods\`。其他版本目录保持原样。

皮肤已在 Steam 版 **15.11.0（13699633）** 校验。安装器可以选择新版本目录，游戏资源变化仍可能影响显示。部分特殊外观使用独立舰模，可能遮挡彩绘。回放若未加载单舰模型，部分共用部件可能显示原色。

## 校验与卸载

双击 `Verify.cmd` 检查已安装的文件。卸载时退出游戏，双击 `Uninstall.cmd`。两个命令默认也选择数值最大的版本目录。

若想手动指定游戏目录，在解压目录打开 PowerShell，把示例路径换成实际游戏根目录。

```powershell
.\Install.cmd -GameRoot "D:\Games\World of Warships"
```

若要卸载旧版本目录中的皮肤，加上对应的 `-Build` 参数。

```powershell
.\Uninstall.cmd -GameRoot "D:\Games\World of Warships" -Build 13699633
```

## 安装包校验

`WoWS-Incomparable-MoonFox-v3.8.2-r2.zip` 的 SHA-256 校验值为

```text
be951a44a8b0443be5241d34f25ee2f505077eb8a3aa89526a6b20c13773a606
```

本项目为非官方玩家外观模组，仅发布无比单舰安装包。
