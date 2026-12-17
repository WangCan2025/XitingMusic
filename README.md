# 汐听音乐 · XitingMusic

一款面向 macOS 和 Windows 的非官方桌面播放器。可以在酷狗与 QQ 音乐之间切换，也可以把本地音乐文件夹拖进曲库。点播放栏封面展开同步歌词，点任意一句跳到对应时间。

[下载桌面预发布版并查看校验值](https://github.com/WangCan2025/XitingMusic/releases/tag/desktop-2026-12-17-qq-login-fix)

![酷狗音乐访客推荐页，左侧为曲库导航，底部为播放与音质控制](https://github.com/WangCan2025/XitingMusic/releases/download/desktop-2026-12-17-qq-login-fix/discover.png)

本页三张截图均为在 macOS 上通过 Electron 运行汐听音乐 Windows 版 1.1.1 时截取的访客界面。截图中的专辑封面、歌曲和榜单信息来自对应平台。

## 下载与打开

在预发布页的 **Assets** 中选择对应 ZIP。升级前先退出旧版，保留旧文件夹直到新版正常启动。

| 平台 | 文件 | 使用方式 |
| --- | --- | --- |
| macOS 13 及以上，Apple 芯片或 Intel | `music-1.6.1-macOS.zip` | 解压，将 `music.app` 拖到“应用程序”。如果已有同名应用，请先保留原件。 |
| Windows 10 / 11，Intel 或 AMD x64 | `XiTing-Music-1.1.1-Windows-x64.zip` | 从系统托盘退出旧版，右键“全部解压缩”到新文件夹，打开 `XiTing.exe`。请保留同目录的 DLL、`resources` 和 `locales`。 |

请先核对文件来源与 SHA-256。

- **macOS** 版仅有临时签名（ad hoc），未使用 Developer ID 签名，也未经 Apple 公证。测试机上的 Gatekeeper 拒绝直接运行该应用，详见 [Apple 的安全打开说明](https://support.apple.com/zh-cn/102445)。
- **Windows** 主程序 `XiTing.exe` 和随附的 FFmpeg 解码器均未签名。

## 开始听歌

- **找歌和看榜单**　按 ⌘ F 或 Ctrl+F 搜索歌名、歌手、专辑。酷狗提供 Billboard 与 Oricon，QQ 音乐提供热歌、新歌和飙升榜。切换平台后会分别记住上次选的榜单。
- **登录和收藏**　从左下角进入登录。酷狗概念版支持已绑定的大陆手机号短信登录或扫码。登录 QQ 音乐请用**手机 QQ** 扫码并确认，无需在电脑上打开 QQ 音乐。以播放器显示已登录的账号为准。访客和本地歌曲的爱心保存在本机，登录后可同步当前平台的在线收藏。
- **听本地音乐**　拖入文件或文件夹，或按 ⌘ O / Ctrl+O 导入。可将同名 LRC、KRC 放在音频旁。清空列表会保留原文件和本机收藏。
- **歌词、评论和音质**　按 ⌘ E 或 Ctrl+E 展开播放器，Esc 收起。可显示双语歌词，查看在线歌曲的公开评论。默认优先选择最高可用音质，实际音质与整曲播放取决于曲目、地区和账号权限。
- **后台播放**　Mac 点击菜单栏歌词可打开迷你播放器。Windows 使用系统托盘和置顶迷你播放器，关闭主窗口后可在托盘菜单中退出。

| 酷狗 · Billboard 榜单 | QQ 音乐 · 访客搜索 |
| --- | --- |
| ![酷狗 Billboard 榜单](https://github.com/WangCan2025/XitingMusic/releases/download/desktop-2026-12-17-qq-login-fix/kugou.png) | ![QQ 音乐搜索坂本龙一](https://github.com/WangCan2025/XitingMusic/releases/download/desktop-2026-12-17-qq-login-fix/qq.png) |

## 本次更新与已知限制

Windows 1.1.1 修复了手机 QQ 确认后，播放器可能把正常授权跳转误报为网络错误的问题。两版都会忽略与有效授权信息同时返回的过期同名项。Windows 还修复了启动时立即退出误报解压失败，以及可见歌曲列表封面未加载的问题。

- **登录验证**　在本机模拟了 QQ 授权跳转。两版的在线测试均只验证到成功获取二维码并进入等待扫码状态。尚未用真实账号完成登录，也未实测短信收取、会员播放或云端收藏变更。
- **运行环境**　在 macOS 上通过 Electron 加载了 Windows 压缩包解压后的应用，验证了启动与本地音频播放。尚未在 Windows 或 Intel Mac 实机上验证。
- **QQ 音乐访客搜索**　搜索“许嵩”时两次返回 HTTP 500，另有请求超时。上图展示的是搜索“坂本龙一”成功返回的结果。本次更新未修复搜索问题。

## 数据与组件

分享包不附带个人曲库。Mac 使用本机钥匙串，Windows 使用系统安全存储加密保存登录信息。Windows 手动在线翻译需先确认，届时歌词文本会发给微软必应。部分酷狗音频节点使用 HTTP。反馈问题请提供系统版本、应用版本及错误文字，勿附二维码或账号凭据。

酷狗适配参考 [KuGouMusicApi](https://github.com/MakcRe/KuGouMusicApi)，包内附 MIT 许可。QQ 音乐协议字段参考 [QQMusicApi](https://github.com/L-1124/QQMusicApi)。Windows 使用 Electron、music-metadata 等组件，随附许可。用于本地格式解码的 [FFmpeg](https://ffmpeg.org/) 采用 LGPL 2.1 或更新版本，对应源码和重建说明在 Windows 压缩包的 `resources/app/assets/decoder/` 目录。
