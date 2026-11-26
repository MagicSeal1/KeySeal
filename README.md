# KeySeal 键盘海豹

KeySeal 是一只会跟着你敲键盘、按鼠标的 Windows 桌面海豹。按住额头来回移动时，它会眯眼并冒出小爱心。抓住身体可以把它拖到桌面的其他位置。

## 下载与安装

1. 打开 [v0.1.8 发行版](https://github.com/MagicSeal1/KeySeal/releases/tag/v0.1.8)，在 **Assets（附件）** 中下载 **KeySeal_0.1.8_x64-setup.exe**。此版本适用于 Windows 10/11 x64。
2. 双击安装包，按提示完成安装，再从「开始」菜单启动 KeySeal。电脑缺少 WebView2 时，安装程序会尝试联网下载。 [WebView2 安装说明](https://v2.tauri.app/distribute/windows-installer/#webview2-installation-options)
3. 左键点击右下角系统托盘里的 KeySeal 图标打开设置。可以调整大小、朝向、毛色、饰品和按键音效，也可以开启全屏时自动隐藏。右键点击托盘图标，选择「退出 KeySeal」即可关闭。

这个公开测试版的安装包尚无 Windows 发布者签名，下载后可能显示 SmartScreen 提示。发行版附件中的 SHA256SUMS.txt 可用于核对文件。 [微软 SmartScreen 说明](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation)

## 日常使用

- 「今日小结」可先预览图片。「拍 3 秒动图」由你点开始录制。两种预览都可以取消，点保存后可自选目录和文件名。
- 听音乐时可以让海豹临时戴上耳机。此功能可在托盘设置中关闭。
- 卸载前先从托盘退出 KeySeal，再到 Windows「设置 → 应用」中选择 KeySeal 卸载。

## 输入与统计

键盘和鼠标事件在本机用于播放动作。今日小结统计按键总数、摸头次数和睡眠时长，统计保存在本机。KeySeal 不保存逐键输入记录。

第三方组件说明见发行版附件和安装目录中的 THIRD-PARTY-NOTICES.txt。遇到问题可以到 [Issues](https://github.com/MagicSeal1/KeySeal/issues) 反馈，请附上 Windows 版本和复现步骤。
