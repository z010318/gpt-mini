# GPT Mini（macOS Intel and Linux）

GPT Mini 是基于 [GPT 白龙娘动态桌宠 v0.5.1](https://github.com/jingh12312-rgb/bailong-desktop-pet/releases/tag/v0.5.1) 制作的 macOS Intel and Linux 适配版，沿用原项目的桌宠功能，并使用项目提供的头像制作应用图标。

## 下载

- [Linux 安装包] (https://github.com/z010318/gpt-mini/releases/tag/v0.5.1-linux-x86_64)
- [Intel Mac 安装包（DMG）](https://github.com/z010318/gpt-mini/releases/download/v0.5.1-intel-mac/GPT-Mini-Intel-Mac.dmg)
- [完整源码包（ZIP）](https://github.com/z010318/gpt-mini/releases/download/v0.5.1-intel-mac/GPT-Mini-Intel-Mac-source.zip)
- [SHA-256 校验文件](https://github.com/z010318/gpt-mini/releases/download/v0.5.1-intel-mac/GPT-Mini-SHA256SUMS.txt)
Mac:
打开 DMG 后，将 GPT Mini.app 拖到“应用程序”文件夹即可。此版本面向 Intel Mac（x86_64），不是 Apple Silicon 通用包。

当前应用使用本地 ad-hoc 签名，尚未使用 Apple Developer ID 签名或公证。macOS 可能因此显示系统安全提示；本项目不会要求关闭系统安全功能。正式面向公众分发仍需 Developer ID 签名和 Apple 公证。

## 从源码构建

需要 Intel Mac、Python 3.13 和 Xcode Command Line Tools：

```sh
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-macos.txt
python work/build_macos.py
```

构建结果位于 dist-gpt-mini-intel/GPT Mini.app。源码包包含桌宠所需动画素材和清单；PyInstaller 应在 macOS 上运行，本构建脚本指定 x86_64 架构。


Linux:
GPT Mini 的 Linux x86_64 改装版，基于 GPT 白龙娘动态桌宠 v0.5.1。保留原有桌宠内容和角色素材，增加 Linux 用户数据目录、自启动、Codex/ChatGPT 进程识别和 PyInstaller 资源。

本发布包括完整的源码和构建脚本。Linux运行包由GitHub Actions在Ubuntu 22.04 x86_64上构建，构建成功后会自动附加tar.gz程序包和SHA-256加密文件。
运行:
下载Linux x86_64运行包，解压后运行./run.sh；也可以运行./install.sh安装到用户应用菜单。完整构建步骤见源码包中的LINUX适配说明.md。

原项目没有声明开源许可证；此发布未新增许可证，也未授予角色或动画素材额外使用、商用或再分发许可


## 使用的技术与参考

- **基础项目：** [GPT 白龙娘动态桌宠 v0.5.1](https://github.com/jingh12312-rgb/bailong-desktop-pet/releases/tag/v0.5.1)。保留原项目桌宠逻辑，并针对 macOS 打包、窗口显示和应用标识做适配。
- **桌面窗口行为参考：** [BongoCat](https://github.com/ayangweb/bongocat) 的 macOS 桌面常驻实现思路。GPT Mini 使用 PySide6/Qt 窗口属性及 PyObjC 调用 AppKit 配置窗口级别和 Spaces 行为；没有复制或嵌入 BongoCat 源码，也没有使用其 Tauri/Rust 技术栈。
- **界面与窗口：** Python、PySide6、Qt Widgets、PyObjC（AppKit / Quartz）。
- **应用打包：** PyInstaller。
- **动画媒体处理：** Pillow、imageio-ffmpeg 提供的 FFmpeg。
- **应用图标：** 项目提供的角色头像，经 Pillow 处理为 macOS .icns 图标。

更多说明见 [ATTRIBUTION.md](ATTRIBUTION.md) 和 [MAC适配说明.md](MAC适配说明.md)。

## 素材、许可证与声明

角色与动画素材依据项目提供内容随源码包发布；ASSETS.md 记录素材说明。原项目当前没有声明开源许可证，本适配版也没有新增许可证。公开展示源码和提供下载，不代表授予源代码、角色或动画素材的额外使用、商用或再分发许可。第三方依赖保留各自许可证。

GPT Mini 是独立社区项目，并非 OpenAI 官方产品。 哈基米 ））^_^
