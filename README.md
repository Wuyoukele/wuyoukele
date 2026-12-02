# Wuyoukele — 去广告模块合集

10 个公开去广告模块的合并版，供个人 iPhone 使用（Surge / Loon / Stash / Egern / Apps Connect 等支持 `.sgmodule` 的代理 App）。

## 怎么用

把下面这个链接添加到代理 App 的模块订阅里，导入一次就行；以后模块更新了，重新拉取链接即可：

```
https://raw.githubusercontent.com/Wuyoukele/wuyoukele/main/Wuyoukele.sgmodule
```

## 覆盖哪些 App

- 通用：广告平台拦截器、AllInOne
- 专用：微博、哔哩哔哩、知乎、小红书、淘宝、京东、拼多多、123 云盘
- 抖音大陆版没有可用的专用模块，不在其中

## 注意

- 本文件未经真机实装验证；Surge 专属语法在 mihomo/Apps Connect 下的支持程度未核实，装后请按 App 逐个验证广告是否消失。
- 其中 4 个远程脚本（知乎 / 淘宝 / 小红书 / 京东的去广告脚本，kelee.one）拉取时返回 403，这 4 个 App 的脚本去广告可能不生效。
- 仅供个人使用。

## 来源与许可证

合并来源（原模块版权归各自作者所有）：

- 广告平台拦截器（可莉）
- AllInOne（blackmatrix7）
- 微博去广告（yisaings）
- 哔哩哔哩去广告（app2smile，经 LoonKissSurge 转换）
- 知乎 / 小红书 / 淘宝 / 京东去广告（RuCu6、blackmatrix7、fmz200、Maasea）
- 拼多多去广告（ZenmoFeiShi、可莉）
- 123 云盘去广告（可莉）

本合并文件包含 GPL-2.0 协议的 AllInOne 内容，整体遵循 GPL-2.0 开源协议，见 [LICENSE](LICENSE)。

## 免责声明

- 本仓库仅供个人学习与使用，请勿用于商业用途；不提供任何担保。
- 各原模块的版权归各自作者所有；如任何权利人认为本仓库内容有问题，请在仓库提 Issue，我会尽快处理。
