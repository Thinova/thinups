# ThinUPS

ThinUPS 产品更新分发仓库。

- `firmware/`：T36 HW 1.0 正式 APP 固件，通过 USB IAP 升级。
- `updates/stable.json`：Ed25519 签名的更新清单，由 ThinUPS 客户端验证。

当前固件 1.0.25 使用正常自动温控，不包含风扇循环测试。
下载固件不会自动烧写。请确认设备型号、硬件版本，并在升级过程中保持供电和 USB 连接。

桌面应用与 NAS 安装包后续通过发行版提供。此仓库目前仅分发固件与更新元数据。

## macOS 客户端

[下载 ThinUPS 1.0.33（Intel / Apple Silicon，Gitee 大文件需登录）](https://gitee.com/thinova/thinups/raw/main/apps/macos/1.0.33/ThinUPS_Monitor-macOS-universal2.zip)

首次解压并将应用放到可写的应用目录（例如 ~/Applications），之后在“固件升级 → 检查在线更新”选择客户端更新，确认安装并重启。
客户端会验证签名清单、文件 SHA-256 和应用标识；安装时保留旧版。当前包为 ad-hoc 签名，未做 Developer ID 公证。

## 客户端升级测试 1.0.35

macOS 更新通道现提供 1.0.35，功能与 1.0.34 一致，用于测试升级流程。
使用 1.0.34 时，启动后约 5 秒检查到新版，左上角图标显示 Update；也可点击图标手动检查。
点击 Update 下载，确认安装并重启后检查标题版本为 1.0.35，Update 标记应消失。
使用 1.0.33 时，请通过“固件升级 → 检查在线更新”选择 monitor darwin 1.0.35。
本次只更新客户端，不烧录 UPS 固件。
