# 参考项目与制作技术

## 项目来源

GPT Mini 基于 [jingh12312-rgb/bailong-desktop-pet v0.5.1](https://github.com/jingh12312-rgb/bailong-desktop-pet/releases/tag/v0.5.1)。原项目提供桌宠逻辑、角色动画素材和交互功能；此仓库记录 macOS Intel 适配、窗口常驻处理、应用图标及打包改动。

## macOS 窗口行为参考

[ayangweb/BongoCat](https://github.com/ayangweb/bongocat) 的 macOS 实现用于参考桌面宠物窗口在应用失焦和 Spaces 切换时的处理方式，尤其是原生窗口层级和 collection behavior 的配置思路。实现细节可见 [BongoCat macOS setup](https://github.com/ayangweb/BongoCat/blob/d92b5942d2871565c6ec9034bd25175bcf2e1b65/src-tauri/src/core/setup/macos.rs)。GPT Mini 的适配实现位于 `app/platform_support.py` 与 `app/pet.py`，通过 Qt 和 PyObjC/AppKit 配置；没有复制或链接 BongoCat 源码。BongoCat 使用 Tauri/Rust，GPT Mini 不使用该框架。

## 技术文档

- [Qt `WA_MacAlwaysShowToolWindow` 属性](https://doc.qt.io/qt-6/qt.html#WidgetAttribute-enum)
- [PyInstaller 手册](https://pyinstaller.org/en/stable/)
- [PyObjC 文档](https://pyobjc.readthedocs.io/en/latest/)

## 主要依赖

精确版本见 `requirements-macos.txt`：PySide6、Pillow、psutil、PyInstaller、pyobjc-framework-Cocoa、pyobjc-framework-Quartz、imageio-ffmpeg。各依赖保留其上游许可证与版权声明。

## 角色和动画

角色及动画素材由项目提供并随项目包一并分发。公开仓库和发布附件不授予角色、动画素材或原项目代码的额外商用、改编或再分发许可。仓库当前未增加新的开源许可证。
