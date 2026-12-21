# macOS Intel 适配说明

GPT Mini 是基于 GPT 白龙娘动态桌宠 v0.5.1 制作的 Intel Mac（x86_64）版本。它不是 Windows 版的 Wine 包，也不是 Apple Silicon 通用包。

## macOS 窗口

桌宠窗口通过 Qt 工具窗口属性保持不激活状态，再由 PyObjC 调用 AppKit 设置窗口级别、激活行为和 Spaces 显示属性。实现参考了 BongoCat 的 macOS 桌面常驻方式；本项目没有复制 BongoCat 源码。相关代码在 `app/pet.py` 与 `app/platform_support.py`。

## 构建

在 Intel Mac 安装 Python 3.13 和 Xcode Command Line Tools 后，运行：

```sh
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-macos.txt
python work/build_macos.py
```

构建脚本使用 PyInstaller 并指定 `x86_64`。桌宠所需动画位于 `outputs/白龙桌宠素材`，脚本会把素材、声音和 FFmpeg 放入 `.app`。

## 分发状态

此发布版已完成 Intel Mac 构建，DMG 与源码包可在 GitHub Releases 获取。当前 `.app` 使用 ad-hoc 签名，未使用 Apple Developer ID 签名或公证；macOS 可能对下载的应用显示安全提示。此构建没有在多种 Mac 型号和 macOS 版本上完成兼容性验收。
