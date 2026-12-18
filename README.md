# 建筑之杖 · 简体中文

适用于 Building Wands 3.3.4，Minecraft 1.21.1，NeoForge。包含 413 个语言条目和 20 篇游戏内手册。

## 安装

1. 安装 [Building Wands](https://www.curseforge.com/minecraft/mc-mods/building-wands) 及其依赖。
2. [下载简体中文资源包](https://github.com/KomariF/BuildingWands-zh_CN-ResourcePack/raw/main/BuildingWands_3.3.4_NeoForge_1.21.1_zh_CN.zip)，无需解压，放入游戏实例的 resourcepacks 文件夹。
3. 在资源包菜单中启用，语言选择简体中文。若有其他汉化包覆盖本模组，请将本包移到上方。

GitHub 的 Download ZIP 包含整个仓库，请使用上面的资源包链接。已检查文件结构和语言占位符，尚未在游戏内实测。

## 参与翻译

语言文件在 resourcepack/assets/wands/lang/zh_cn.json，手册在 resourcepack/assets/wands/handbook/zh_cn/。请保留格式占位符、链接、按键和配置变量。欢迎提交纠错和改进。

在仓库根目录运行以下 PowerShell 命令即可重新打包。

~~~powershell
Compress-Archive -Path resourcepack/assets,resourcepack/pack.mcmeta -DestinationPath BuildingWands_3.3.4_NeoForge_1.21.1_zh_CN.zip -Force
~~~

## 来源与许可

本项目按 [Apache License 2.0](LICENSE) 发布。语言文件及手册均由 [Nicguzzo 的 Building Wands 英文资源](https://github.com/nicguzzo/wands/tree/fedbaed1c4f61e906ee6c412027f47cea6313795/src/main/resources/assets/wands) 翻译修改而成。手册部分段落经过精简，配置章节省略了与界面提示不一致的经验换算示例。

本仓库仅提供汉化资源，不包含模组程序、纹理和演示动画。
