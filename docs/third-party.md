[Resona](../README.md) / Third-party notices

# Third-party components

Resona 0.5.4 includes the following software. The installation directory's `Notices` folder contains the applicable licenses, acknowledgments and dependency list. The [end user license agreement](../LICENSE.txt) includes the Microsoft Windows App SDK terms.

| Component | Version | Role | Files in `Notices` |
| --- | --- | --- | --- |
| [NAudio.Core and NAudio.Wasapi](https://github.com/naudio/NAudio) | 2.4.0 | Audio I/O and WASAPI | `NAudio.txt` (MIT, Mark Heath) |
| [libFLAC](https://xiph.org/flac/) | 1.5.0 x64 | Integer FLAC decoding | `libFLAC.txt` (BSD, Xiph.Org Foundation) |
| [TagLibSharp](https://github.com/mono/taglib-sharp/tree/TaglibSharp-2.3.0.0) | 2.3.0 | Audio metadata | `TagLibSharp-LGPL.txt`, `TagLibSharp-Source.zip` |
| Microsoft Windows App SDK | 2.7.2 | WinUI and desktop integration | `WinUI-License.txt`, `WinUI-Notice.txt`, `WindowsAppSDK-NOTICE.txt` |
| [Microsoft.Graphics.Win2D](https://github.com/microsoft/Win2D) | 1.4.0 | Graphics | `Win2D.txt` |
| Microsoft WebView2 SDK | 1.0.3719.77 | SDK dependency | `WebView2-LICENSE.txt`, `WebView2-NOTICE.txt` |
| Microsoft .NET Runtime | 10.0.16 | Application runtime | `dotnet-LICENSE.TXT`, `dotnet-THIRD-PARTY-NOTICES.TXT` |
| [Inno Setup](https://jrsoftware.org/isinfo.php) | 6 | Windows installer | `Inno-Setup-LICENSE.txt` |
| [Zig](https://ziglang.org/) | 0.14.1 | Compiler for the C++17 renderer | `Zig.txt` |

## TagLibSharp

Resona dynamically links the unmodified library under GNU LGPL 2.1. You may modify the application for your own use and reverse engineer it to debug those changes. You may replace `TagLibSharp.dll` with an interface-compatible modified library. The installed source archive contains the corresponding library source. Third-party licenses and applicable law preserve their respective rights.

## Platform and installer

The renderer uses the system's Direct3D 11 and DXGI components. The Microsoft Visual C++ x64 Redistributable is a separate prerequisite. If needed, the installer asks before downloading it from Microsoft.

[Inno Setup Simplified Chinese messages](https://github.com/kira-96/Inno-Setup-Chinese-Simplified-Translation) are maintained by Zhenghan Yang (Kira).
