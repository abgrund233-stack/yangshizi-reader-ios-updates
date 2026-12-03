# 洋柿子小说

独立的番茄官网阅读容器，非番茄官方 App。本仓库提供公开安装包与 AltStore Classic 软件源。

[安装页面](https://abgrund233-stack.github.io/yangshizi-reader-ios-updates/) · [软件源](https://abgrund233-stack.github.io/yangshizi-reader-ios-updates/source.json) · [最新安装包](https://github.com/abgrund233-stack/yangshizi-reader-ios-updates/releases/latest/download/YangshiziReader.ipa)

## 安装与更新

在 AltStore Classic 的 Sources 中添加 `https://abgrund233-stack.github.io/yangshizi-reader-ios-updates/source.json`，然后安装或更新洋柿子小说。安装包未签名，仍由你自己的账号签名，软件源不改变签名有效期。保持原账号与 App 标识进行覆盖更新，不要先卸载，以保留本地下载和设置。

## 1.3.2（43）

在 Aa → 字体与主题 → 单手翻页按钮中，分别调节按钮底色和箭头的 0–100% 不透明度，实时预览并自动保存。两颗按钮可分别拖动调整位置，拖动时不触发翻页；左右手、内外屏、横竖屏及半折状态分别记忆，提供重置按钮位置。

iOS Release 构建通过。32 组位置上下文、拖动位置保存及边界检查通过；未操作手机。

## 1.3.1（42）

单手翻页按钮整体不透明度降至 25%，底色、边框和箭头一起淡化，减少遮挡正文。左右手模式均生效，圆形外观和 56 × 56 点点击面积保留。

iOS Release 构建通过。此版本仅调整按钮透明度，未操作手机。

## 1.3（41）

• 新增点击模式，支持左手和右手：全屏对应侧显示圆形玻璃箭头，分别翻上一页、下一页；开启后屏蔽正文点击和滑动翻页，中央仍可呼出菜单。
• 菜单点击区域改为中央矩形，矩形上、下方按左右各一半划分上一页、下一页。
• 网页前进、后退移至“⋯”菜单。
• 连续点按可累加翻页，页脚显示时间与电量，仅翻页时刷新。
• 翻页改用系统合成动画，翻页期间优先请求 120Hz，结束后释放资源；实际帧率由设备和系统决定。

## 验证范围

iOS Release 构建通过；后台 WebKit 测试覆盖宽窄视口、热区边界、左右手模式、连续点按、进度保存、章节追加及资源释放。隐藏测试宿主使用虚拟时钟推进真实 WebKit 动画，不代表真机 120Hz 帧率实测。
