## 会封号吗

如果有 cygames 游戏仅模拟用户操作的脚本封号的案例请汇报至 [#100](https://github.com/NateScarlet/auto-derby/discussions/100)

## 脚本停住了

检查终端是否在等待用户操作，以下情况会请求人工处理：

- OCR 遇到新字符，需要人工标注
- 第一次遇到的事件需要人工选择
- 预测名次低于设定值，暂停等待学技能

## 如何自定义训练

训练可以通过指定目标训练级别（Target training level）来在训练级别未达到期望值时额外加分。

也可通过 [插件] 实现任意的自定义逻辑。

## 如何自定义赛程

赛程通过使用 [插件] 实现，参考 example_custom_race_score 插件。

## ModuleNotFoundError: No module named 'xxx'

[安装依赖](https://github.com/NateScarlet/auto-derby#%E5%AE%89%E8%A3%85%E4%BE%9D%E8%B5%96)

## ValueError: ('find_by_race_details_image: no race match spec: xxx )

[#102](https://github.com/NateScarlet/auto-derby/issues/102)

## 其他问题

在 issue 中搜索看是否为已知问题（尝试以错误信息作为关键词）

否则开启 debug 后附上相关信息发新 issue。

参见 [问题反馈](https://github.com/NateScarlet/auto-derby#%E9%97%AE%E9%A2%98%E5%8F%8D%E9%A6%88)


[插件]: https://github.com/NateScarlet/auto-derby/wiki/Plugins