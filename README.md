# solid-wallpaper

在网吧 Windows 10 电脑上将桌面壁纸设为纯黑色。

## 概述

网吧电脑通常有花哨的壁纸。本项目一键将桌面设为纯黑单色，简洁省眼。

## 实现语言

| 语言 | 路径 | 说明 |
|---|---|---|
| C++ | `src/cpp/` | 编译后 < 1 MB，无需额外运行库，双击即用 |
| C# | `src/csharp/` | .NET 实现，自动生成 1×1 纯黑 BMP |
| Python | `src/python/` | Python 实现，依赖 `PIL` 和 `ctypes` |

## 原理

通过 `SystemParametersInfo(SPI_SETDESKWALLPAPER, ...)` 将壁纸设为纯黑位图（C++ 使用预置的 `C:\black_pixel.bmp`，C# 运行时动态生成）。

## 许可证

The Unlicense — 见 [LICENSE](./LICENSE) 文件。
