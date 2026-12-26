[English](THIRD-PARTY-NOTICES.en.md) · 简体中文

# 第三方软件与数据

Resona v0.4.13 使用以下组件。安装后可从“设置 → 关于 → 查看许可”打开 Notices 目录。第三方软件和数据按各自许可提供，相关权利不受 Resona 自有部分使用条款的限制。

| 组件 | 用途 | 随附文件 |
| --- | --- | --- |
| [NAudio.Core 与 NAudio.Wasapi 2.4.0](https://github.com/naudio/NAudio) | 设备与音频流 | NAudio.txt |
| [TagLibSharp 2.3.0](https://www.nuget.org/packages/TagLibSharp/2.3.0) | 文件标签与图片 | TagLibSharp-LGPL.txt、TagLibSharp-Source.zip |
| [.NET Runtime 10.0.16](https://github.com/dotnet/runtime) | 应用运行环境 | dotnet-LICENSE.TXT、dotnet-THIRD-PARTY-NOTICES.TXT |
| [Windows App SDK 2.7.2 / WinUI 3](https://github.com/microsoft/WindowsAppSDK) | 桌面界面与 Windows 集成 | WinUI-License.txt、WinUI-Notice.txt、WindowsAppSDK-NOTICE.txt |
| [Win2D 1.4.0](https://github.com/microsoft/Win2D) | 图形效果 | Win2D.txt |
| [WebView2 SDK 1.0.3719.77](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.3719.77) | 框架依赖 | WebView2-LICENSE.txt、WebView2-NOTICE.txt |
| [libFLAC 1.5.0](https://xiph.org/flac/) | FLAC 整数解码 | Xiph.Org Foundation · BSD · libFLAC.txt |
| [Inno Setup](https://jrsoftware.org/isinfo.php) | 安装程序 | Inno-Setup-LICENSE.txt。繁体中文消息由简体中文转换。简体中文翻译维护者为 [Zhenghan Yang (Kira)](https://github.com/kira-96/Inno-Setup-Chinese-Simplified-Translation) |

[MIT Media Laboratory 的 KEMAR 测量数据](https://sound.media.mit.edu/resources/KEMAR.html)由 Bill Gardner 与 Keith Martin 于 1994 年完成。Resona 的 HRTF 功能采用其中 40 对扩散场均衡脉冲响应。数据来源、处理范围与署名见 KEMAR.txt。

本版动态链接未经修改的 TagLibSharp.dll。该库按 [GNU LGPL 2.1](https://spdx.org/licenses/LGPL-2.1-only.html) 提供。可以用接口兼容的修改版替换此库。允许为你自己的使用而修改本软件，并为调试这些修改进行逆向工程。安装目录随附的是[对应的第三方库源码](https://github.com/mono/taglib-sharp/tree/TaglibSharp-2.3.0.0)。Resona 自有源码未发布。

Microsoft Visual C++ x64 运行库是独立的系统前置组件。需要时安装器会先征得同意，再从 Microsoft 下载。有关说明见[安装指南](SUPPORT.md)。
