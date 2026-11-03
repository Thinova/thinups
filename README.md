# ThinUPS

ThinUPS 产品更新分发仓库。

- `firmware/`：T36 HW 1.0 正式 APP 固件，通过 USB IAP 升级。
- `updates/stable.json`：Ed25519 签名的更新清单，由 ThinUPS 客户端验证。

当前固件 1.0.25 使用正常自动温控，不包含风扇循环测试。
下载固件不会自动烧写。请确认设备型号、硬件版本，并在升级过程中保持供电和 USB 连接。

本仓库提供固件、Windows / macOS 客户端与签名更新元数据。

## Windows 原生 Monitor 2.0.3

[下载 ThinUPS Monitor 2.0.3（Windows x64）](https://gitee.com/thinova/thinups/raw/main/apps/windows/2.0.3/ThinUPS_Monitor-windows-x64.zip)

Windows 10 / 11 x64，Win32 原生界面，完整 ZIP 约 520 KiB。解压到独立、用户可写目录，运行 `ThinUPS_Monitor.exe`。支持实时监控、日志及完整包客户端更新，界面参照 macOS 原生版。

Windows 更新清单现提供 2.0.3，使用原有 Ed25519 发布密钥签名。2.0.3 修复发现新版后左上角 Update 标记未即时刷新及文字空间不足的问题，并改善该按钮的无障碍名称。2.0.2 起点击“下载并更新”并确认，完整包下载及校验完成后自动安装并重启，不再二次确认。旧版 2.0.0 / 2.0.1 升级时仍需使用旧版的安装确认，之后的升级采用自动安装流程。

安装目录须独立且可写，安装时保留旧版，启动失败时恢复。本次仅升级客户端，不自动烧录设备。隔离 HTTPS 通道已验证下载完成自动安装、实际目录替换、新窗口启动确认和旧版保留。

当前为开发验收包，未做 Authenticode 签名。T36 实机遥测读取已验证；USB IAP 在写入命令超时，电池参数写入也尚未通过实机验收。设备固件升级功能请等待后续验证。

SHA-256 见同目录 `SHA256SUMS.txt`；校验值用于检查下载完整性，正式自动更新仍依赖 Ed25519 签名清单。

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
