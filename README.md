# ThinUPS

ThinUPS 产品更新分发仓库。

- `firmware/`：T36 HW 1.0 正式 APP 固件，通过 USB IAP 升级。
- `updates/stable.json`：Ed25519 签名的更新清单，由 ThinUPS 客户端验证。

当前固件 1.0.25 使用正常自动温控，不包含风扇循环测试。
下载固件不会自动烧写。请确认设备型号、硬件版本，并在升级过程中保持供电和 USB 连接。

本仓库提供固件、Windows / macOS 客户端与签名更新元数据。

## Windows 原生 Monitor 2.0.9

**下载 Windows 10 / 11 x64 版**（ZIP，约 1.01 MiB） · [Gitee](https://gitee.com/thinova/thinups/raw/main/apps/windows/2.0.9/ThinUPS_Monitor-windows-x64.zip) · [GitHub](https://raw.githubusercontent.com/Thinova/thinups/main/apps/windows/2.0.9/ThinUPS_Monitor-windows-x64.zip)

首次使用时，将 ZIP 完整解压到独立、可写的文件夹，运行 `ThinUPS_Monitor.exe`。已有用户可在「更新与关于」中检查更新。

### 2.0.9 实时监控

- 环形电量表旁显示供电状态、预计续航、输出负载和主板温度。
- 四张卡片分别显示直流输入、电池、USB 5 V 和 DC 12 V 的功率、电压与电流。两路输出采用对应的插口图标。
- 功率曲线对比输入和总输出，可切换最近 1 分钟或 5 分钟。将鼠标悬停在曲线上可查看采样时间和功率。

### 更新与校验

客户端通过 Ed25519 签名清单验证更新。自 2.0.2 起，确认「下载并更新」后，客户端会在校验完成后自动安装并重启。2.0.0 和 2.0.1 还需确认安装。安装时保留旧版，启动失败时恢复。更新客户端不会自动烧录设备。

手动下载可核对 ZIP 的 SHA-256 校验值（两个镜像相同）：

```text
640bce8f91d47cd738e42d8a8cb76d8d0266c6253f32f4f96d1a88ea30a7c04f
```

Windows 程序尚未进行 Authenticode 签名。T36 实机遥测读取已验证。USB IAP 曾在写入命令时超时，固件升级和电池参数写入尚未通过实机验收。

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

## 当前 macOS 原生版 2.0.1

[下载 ThinUPS 原生版 2.0.1](https://gitee.com/thinova/thinups/raw/main/apps/macos/2.0.1/ThinUPS_Monitor-macOS-universal2.zip)

约 0.7 MB，macOS 13+，Intel / Apple Silicon 双架构。使用 SwiftUI / IOKit，支持实时监控、参数设置、固件升级及客户端自更新。
更新采用完整 ZIP 下载，无需分块；匿名下载及 SHA-256 已验证。客户端校验 Ed25519 签名清单与完整包哈希，安装时保留旧版，启动失败自动恢复。
启动时自动检查更新，左上角显示 Update；点击后下载并确认安装。请先将应用放到可写目录（例如 ~/Applications），不要从 ZIP 或磁盘镜像直接运行。
本次更新只升级客户端，不自动烧录设备。测试版为 ad-hoc 签名，未做 Developer ID 公证。

## 飞牛 FNOS 应用更新 1.0.36

[下载 ThinUPS 1.0.36 FPK](https://gitee.com/thinova/thinups/raw/main/apps/fnos/1.0.36/ThinUPS.fpk)。兼容 Intel / ARM 飞牛，整包约 42 KB。
首次通过应用中心安装；1.0.35 及以上支持启动检查、Update 提示、签名整包下载和管理员一键升级。请从飞牛管理员登录后的应用入口操作；直连 8787 不能执行系统安装。
本通道更新仅升级飞牛应用，不烧录 UPS 固件。

飞牛 1.0.33/1.0.34 的初版更新器存在 CLI 未实际升级的问题，建议通过应用中心手动安装 1.0.35 完成首次修复。1.0.35 改用本机应用中心原位升级接口并保留安装后版本核验。

已在 x86 飞牛 NAS 验证：旧更新模块修补后，由应用更新接口下载并原位升级到 1.0.35，重启后版本正确、UPS 监控恢复、数据标记保留。ARM 安装升级尚未实测。

1.0.36 参考 macOS 原生版重新设计界面：侧栏导航、大号电量、独立数据行、手机单列与系统深浅色。包已通过签名、匿名下载和 SHA-256 校验；本版本的 NAS 实机升级待测试。

从 1.0.35 测试：使用飞牛管理员打开 ThinUPS，点击“检查更新”，确认目标 1.0.36 后“下载并升级”。页面重连后检查应用版本和 UPS 数据。请勿先手动安装新包，否则无法测试旧版应用内升级。
