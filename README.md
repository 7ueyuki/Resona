<img src="assets/Resona.png" width="88" alt="Resona 应用图标">

# Resona

**v0.4.10 Prototype**　/　Windows x64　/　WinUI 3

Resona 是一款本地音乐播放器。你可以把专辑整理进自己的文件库，在播放页查看从原文件到输出设备的音频格式，再为不同耳机单独保存校正参数。

[快速上手](USER-GUIDE.md) · [版本说明](RELEASE-NOTES.md) · [已知限制](KNOWN-ISSUES.md) · [故障排查](SUPPORT.md)

![Resona 深色播放页，显示专辑信息、音源格式和设备状态](assets/Player.png)

*画面来自本版的隔离测试，使用静音文件和示例标签，设备名已隐藏。安装包不含示例曲目。*

## 下载与安装

在本仓库的 **Releases** 中找到 **v0.4.10**，展开 **Assets**，下载 `Resona-0.4.10-Setup-x64.exe` 和 `SHA256SUMS.txt`。请使用安装程序。仓库归档仅提供本页及配套资料。

支持 x64 Windows 10 版本 2004（内部版本 19041）及以上，建议使用仍受支持的 Windows 11。部分格式依赖系统编解码器。安装器面向当前 Windows 用户，包含 .NET 和 Windows App SDK。缺少 Visual C++ 运行库时会询问是否从 Microsoft 下载。

这是闭源预览版，**本次安装包尚未进行代码签名**。请核对发布来源和文件校验值。校验不符时请勿运行。旧版用户请先从托盘完全退出，备份整个 `%LOCALAPPDATA%\Resona`。曾使用内部版 0.5.0 的用户也请阅读[覆盖安装说明](SUPPORT.md)。

## 播放体验

- **音频路径**　WASAPI 共享与独占输出。查看音源、解码、处理、重采样和设备格式。符合条件的整数 PCM WAV 可以开启原始输出。
- **耳机与扬声器**　按设备保存参数均衡。支持 ReplayGain、峰值保护、双耳互馈、HRTF 与早期反射。
- **文件库**　按专辑、艺术家和来源目录浏览。支持歌单、收藏、重复文件识别、封面及曲目信息编辑。导入时会复制音频，请预留磁盘空间。
- **界面与控制**　深浅色、动态专辑光效、十种播放视效、沉浸播放与迷你播放器。支持系统媒体控制、托盘和全局快捷键。

> 开启原始输出前，请先调低耳放或音箱的硬件音量。原始输出会绕过播放器的软件音量和峰值保护。

<details>
<summary>查看关于页面</summary>

![Resona 关于页面，显示版本、作者和第三方许可入口](assets/About.png)

</details>

## 项目与反馈

本仓库用于发布安装包、维护文档和收集问题。Resona 自有源码暂不公开。欢迎按[反馈指南](CONTRIBUTING.md)提交使用体验。安全问题请[私下报告](SECURITY.md)。

[使用许可](LICENSE.txt) · [隐私与数据](PRIVACY.md) · [第三方声明](THIRD-PARTY-NOTICES.md) · [更新记录](CHANGELOG.md)

**7ueyuki** · [7ueyuki@gmail.com](mailto:7ueyuki@gmail.com)
