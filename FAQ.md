## 会封号吗

如果有 cygames 游戏仅模拟用户操作的脚本封号的案例请汇报至 [#100](https://github.com/NateScarlet/auto-derby/discussions/100)

## 脚本启动没效果

检查终端 debug 日志是否在无限循环 not match，这代表当前显示的界面和所选工作不匹配。

所有工作都要求用户人工切换至对应界面，脚本不负责进对应模式和育成/PVP比赛选卡。

检查是否关闭所有可能影响渲染效果的显卡设置，开启显卡锐化会导致无法识别 [#339](https://github.com/NateScarlet/auto-derby/issues/339) [#342](https://github.com/NateScarlet/auto-derby/issues/342)

## 脚本停住了

检查终端是否在等待用户操作，以下情况会请求人工处理：

- OCR 遇到新字符，需要人工标注
- 第一次遇到的事件需要人工选择(選項順序由上而下123... 在cmd中輸入數字即可)
- 预测名次低于设定值，暂停等待学技能
- 物品识别匹配度较低，需要人工确认（会自动打开一个网页）

未取胜过的比赛需要人工处理 [#65](https://github.com/NateScarlet/auto-derby/issues/65)

## 中文版识别出错

因为是基于图片识别的，当前只支持 DMM 原版（如果想支持其他版本需要替换 auto_derby/templates 下的文件并更新所有涉及文字识别的功能）。

不兼容 umamusume-localify （也许不替换字体能用）

[#16](https://github.com/NateScarlet/auto-derby/issues/16) [#313](https://github.com/NateScarlet/auto-derby/issues/313)

## Win7 启动器无法启动

启动器需要 Powershell 版本 3 或以上。

Win7 自带 Powershell 版本是 2 <sup>[1](#1)</sup>, 需要[手动更新](https://aka.ms/wmf5download)。

另外 1.5.0 前的版本 Win7 需要使用 use_legacy_screenshot 插件，否则截图会是黑屏。

见 [#145](https://github.com/NateScarlet/auto-derby/issues/145) [#154](https://github.com/NateScarlet/auto-derby/issues/154)

## 笔记本屏幕分辨率不够

见 [#123](https://github.com/NateScarlet/auto-derby/discussions/123) [#342](https://github.com/NateScarlet/auto-derby/issues/145) [#154](https://github.com/NateScarlet/auto-derby/issues/342)

## 如何自定义训练

训练可以通过指定目标训练级别（Target training level）来在训练级别未达到期望值时额外加分。

也可通过 [插件] 实现任意的自定义逻辑。

## 如何自定义赛程

赛程通过使用 [插件] 实现，参考 example_custom_race_score 插件。

[赛程插件生成器](https://natescarlet.github.io/auto-derby-plugin-generator/#/plugins/race)

## 如何更新版本

[更新版本](https://github.com/NateScarlet/auto-derby#%E6%9B%B4%E6%96%B0%E7%89%88%E6%9C%AC)

## ModuleNotFoundError: No module named 'xxx'

[安装依赖](https://github.com/NateScarlet/auto-derby#%E5%AE%89%E8%A3%85%E4%BE%9D%E8%B5%96)

## Could not build wheels for cryptography which use PEP 517 and cannot be installed directly

cryptography 安装失败

更新 pip

`py -3.8 -m pip install --upgrade pip`

见 [#203](https://github.com/NateScarlet/auto-derby/issues/203) [#211](https://github.com/NateScarlet/auto-derby/issues/211) [#194](https://github.com/NateScarlet/auto-derby/discussions/194)

## 识别物品时报错 UnicodeDecodeError 

更新 python 版本 见 [#280](https://github.com/NateScarlet/auto-derby/discussions/280)

## ValueError: ('find_by_race_details_image: no race match spec: xxx )

见 [#102](https://github.com/NateScarlet/auto-derby/issues/102)

## PermissionError: DMMClient: require admin permission

命令行配合 DMM 客户端使用需要命令行是管理员权限运行的。推荐使用启动器 (launcher.cmd)，会自动请求管理员权限。

DMM 会用管理员权限运行游戏，而 Windows 不允许低权限的程序操作高权限的程序。

见 [#119](https://github.com/NateScarlet/auto-derby/issues/119) [#173](https://github.com/NateScarlet/auto-derby/issues/173)

## 其他问题

在 issue 中搜索看是否为已知问题（尝试以错误信息作为关键词）

否则开启 debug 后附上相关信息发新 issue。

参见 [问题反馈](https://github.com/NateScarlet/auto-derby#%E9%97%AE%E9%A2%98%E5%8F%8D%E9%A6%88)

<a name="1">1</a>: https://docs.microsoft.com/en-us/powershell/scripting/windows-powershell/install/windows-powershell-system-requirements?view=powershell-7.1

[插件]: https://github.com/NateScarlet/auto-derby/wiki/Plugins