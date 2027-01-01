# ThinUPS

本仓库提供 T36 固件、macOS、Windows 和树莓派 Monitor 客户端、群晖 DSM 套件、飞牛应用和 iStoreOS 插件。Gitee 与 GitHub 使用相同的 [稳定通道清单](updates/stable.json)。客户端会验证清单的 Ed25519 签名以及下载文件的大小和 SHA-256。

公开下载目录只保留各平台最新稳定版。更新前请重新检查版本，避免使用缓存的旧下载链接。

## T36 固件 1.0.32

**下载 APP HEX** · [Gitee](https://gitee.com/thinova/thinups/raw/main/firmware/ThinUPS_T36_APP_1.0.32.hex) · [GitHub](https://raw.githubusercontent.com/Thinova/thinups/main/firmware/ThinUPS_T36_APP_1.0.32.hex)

适用于 T36 硬件 1.0。此文件只更新 APP，保留设备上的 Bootloader。

- 电池默认值调整为单节电池容量 2600 mAh、两节串联内阻 48 mΩ、单节标称电压 3.65 V（两节共 7.30 V）。
- 未设置电池参数或配置校验失败时，固件使用新默认值。升级会保留已保存的有效参数。如果旧配置缺少标称电压，固件保留容量和内阻，单节标称电压采用 3.65 V。
- 如需调整现有设备的参数，请在 Monitor 中读取当前值，按电芯规格修改后再写入。
- 使用 1.0.31 的设备可直接升级。建议先更新 Monitor，再打开「固件升级」检查更新并确认。升级期间请保持外部供电和 USB 连接，所接设备应独立供电。双主机使用时，请只从一端发起升级。

HEX 文件 SHA-256 为 `d1b55e49e7b597df8f8c577458973d5fb96e1a56a33ca3afab93a3c9aa248d6f`。

## macOS 原生 Monitor 2.0.19

**下载 macOS 13 及以上通用版**（Intel / Apple Silicon，ZIP，约 1.17 MiB） · [Gitee](https://gitee.com/thinova/thinups/raw/main/apps/macos/2.0.19/ThinUPS_Monitor-macOS-universal2.zip) · [GitHub](https://raw.githubusercontent.com/Thinova/thinups/main/apps/macos/2.0.19/ThinUPS_Monitor-macOS-universal2.zip)

- 实时监控页按窗口宽度调整字号。USB 5 V 与 DC 12 V 使用对应的接口图标。功率趋势可查看最近 1 分钟或 5 分钟的输入功率与两路总输出。
- 电池参数单独成页，支持输入校验和撤销。两节电池串联时，容量按单节填写，内阻相加。每节 2600 mAh、25 mΩ 时，填写 2600 mAh 和 50 mΩ。
- 按 ⌘1 至 ⌘4 切换页面，按 ⌘L 展开或收起日志。支持双 HID 设备、在线升级和本地 HEX 升级。

首次安装请解压 ZIP，将应用移到可写目录（如 `~/Applications`）后运行。已有用户可在「更新与关于」中检查更新，下载后确认安装并重启。更新 Monitor 不会自动烧录设备。应用为 ad-hoc 签名，未经 Apple Developer ID 签名和公证。

ZIP 文件 SHA-256 为 `64dcc338aa97c421df80de19e791b4c87bc6ecfd4f04d232f7647f15134b0b68`。

## Windows 原生 Monitor 2.0.11

**下载 Windows 10 / 11 x64 版**（ZIP，约 574 KiB） · [Gitee](https://gitee.com/thinova/thinups/raw/main/apps/windows/2.0.11/ThinUPS_Monitor-windows-x64.zip) · [GitHub](https://raw.githubusercontent.com/Thinova/thinups/main/apps/windows/2.0.11/ThinUPS_Monitor-windows-x64.zip)

首次使用时，将 ZIP 完整解压到独立、可写的文件夹，运行 `ThinUPS_Monitor.exe`。已有用户可在「更新与关于」中检查更新。

### 2.0.11 固件升级

- 从 APP 切换到 Bootloader 后，先核对设备身份并等待版本报告稳定至少 5 秒，再以 32 字节分包写入。
- 如果应答超时，程序会停止发送并记录出错包和地址。请保持外部供电和 USB 连接，勿直接返回 APP。确认设备后选择「从头重试烧录」或「在线恢复 APP」。
- T36 硬件 1.0、Bootloader 1.2.8 已完成一轮本地恢复 1.0.29 和在线升级 1.0.30，均通过读回校验、重启及遥测检查。

### 从旧版迁移

**已启用旧版断电保护的用户，请先在旧版「断电保护」页面点击「卸载服务」，再更新客户端。** 替换客户端不会卸载已安装的 `ThinUPSMonitor` 服务。未启用过该服务可直接更新。

- 低电量动作由 Windows 电源设置决定。Monitor 保留电量监控和告警，不再安装独立关机服务，也不会修改系统电源设置。
- 电池参数页与 macOS 版统一，支持分段选择标称电压、实时校验、撤销修改和写入前核对。两节串联时，容量按单节填写，内阻填写两节之和。

### 实时监控

- 环形电量表旁显示供电状态、预计续航、输出负载和主板温度。
- 四张卡片分别显示直流输入、电池、USB 5 V 和 DC 12 V 的功率、电压与电流。两路输出采用对应的插口图标。
- 功率曲线对比输入和总输出，可切换最近 1 分钟或 5 分钟。将鼠标悬停在曲线上可查看采样时间和功率。

### 更新与校验

客户端通过 Ed25519 签名清单验证更新。自 2.0.2 起，确认「下载并更新」后，客户端会在校验完成后自动安装并重启。2.0.0 和 2.0.1 还需确认安装。安装时保留旧版，启动失败时恢复。更新客户端不会自动烧录设备。

手动下载可核对 ZIP 的 SHA-256 校验值（两个镜像相同）：

```text
35b5f8e1d8790502a13030ceab946837e9fa09ecf0b61eaebb5ddf63b21c0bb9
```

Windows 程序尚未进行 Authenticode 签名。T36 实机遥测读取已验证。电池参数写入尚未通过实机验收。

## 树莓派 Monitor 1.4.4

**下载 ThinUPS-Pi-1.4.4.tar.gz** · [Gitee](https://gitee.com/thinova/thinups/raw/main/apps/raspberrypi/1.4.4/ThinUPS-Pi-1.4.4.tar.gz) · [GitHub](https://raw.githubusercontent.com/Thinova/thinups/main/apps/raspberrypi/1.4.4/ThinUPS-Pi-1.4.4.tar.gz) · noarch，49 KiB

适用于 Raspberry Pi OS 桌面版。通过 USB 连接 T36，在原生 GTK 窗口和托盘查看电量、功率及续航。支持电池参数读写、低电关机、在线固件升级和本地 HEX 恢复，无需浏览器。

**低电关机行为有变。** 1.4.4 修复了系统更新期间低电关机要求交互认证的问题。升级会保留开关和阈值，取消倒计时。电池放电至阈值或以下时，应用再次读取 UPS，确认仍在低电放电就立即关闭树莓派，可能中断系统更新。复核时若已恢复市电则取消关机，已提交的请求无法撤回。

**从 1.4.0 及以上版本升级** 时，请保持市电稳定。在「更新与关于」点击「下载并升级」，按提示完成管理员认证。应用会自动重开，UPS 固件不变。

**首次安装或从更早版本升级** 时，请用日常桌面账号在下载目录核对 SHA-256。

```sh
sha256sum ThinUPS-Pi-1.4.4.tar.gz
```

确认结果为 `7463214faec1d79d1d3666e194b13c111099fc85b4f4520aba45063f3e379922` 后执行安装。

```sh
tar -xzf ThinUPS-Pi-1.4.4.tar.gz
cd ThinUPS-Pi-1.4.4
sudo bash install.sh
```

在应用菜单中打开「ThinUPS 电源监控」。重新登录桌面后托盘自动启动。首次安装默认关闭低电关机，预设阈值为 15%。仅在树莓派由这台 UPS 供电时启用。

## 群晖 DSM 7 套件 1.3.10-1

**下载 ThinUPS-1.3.10-1.spk** · [Gitee](https://gitee.com/thinova/thinups/raw/main/apps/synology/1.3.10/ThinUPS-1.3.10-1.spk) · [GitHub](https://raw.githubusercontent.com/Thinova/thinups/main/apps/synology/1.3.10/ThinUPS-1.3.10-1.spk) · noarch，120 KiB

修复 USB 直读时切换到电池供电后仍显示“已充满”的问题。即使电量仍为 100%，页面也会显示“电池供电 · 放电中”。低电量、过载等告警照常显示。

SHA-256 `5ac843d226220c5760e7b982d86736fac16416e91d5844e82ccc29dafcb91cdc`

适用于 DSM 7.0-41330 及以上版本，依赖群晖官方 Python 3.9。首次安装请核对文件摘要，在「套件中心 → 手动安装」选择 SPK。此包未经群晖签名，安装前请确认来源。使用旧版 MiniUPS 的用户请先停止旧套件，避免占用 8787 端口。

- **首次安装或从公开版 1.3.7-1 及更早版本升级** 请在套件中心手动安装一次 1.3.10-1。升级同名 ThinUPS 时无需卸载，已有 v3 USB 授权任务无需修改。
- **从 1.3.8-1 开始** 有新版时，用管理员账号从 DSM 桌面打开 ThinUPS，在「更新与关于」点击「在线升级」。核对目标版本和第三方套件提示后确认。更新会短暂中断监控，UPS 固件保持不变。若窗口自动关闭，请从主菜单重新打开核对版本。也可选择「下载并校验 SPK」后手动安装。
- **监控与授权** 开启 DSM 的 USB UPS 支持。优先使用 T36 双 HID 直读，无权限时回退到本机 NUT。固件一键升级需要 v3 自动授权。已有 v3 任务无需更改。首次配置请解开已校验的 SPK 和其中的 package.tgz，审核 usb-auto.sh 与 usb_access.py。由管理员在 DSM「控制面板 → 任务计划」建立名为 ThinUPS-T36-USB 的用户定义脚本任务，按分钟以 root 运行 usb-auto.sh 的完整内容。低电保护由 DSM 原生 UPS 功能管理。
- **固件升级** 新版并排显示在线升级和本地恢复，进度和结果集中显示。已实测 T36 从 1.0.28 在线升级到 1.0.30。烧录前请保持 UPS 外接供电、NAS 独立供电，确保负载允许短时断电。升级期间请勿拔线或停止套件。

## iStoreOS 1.3.3-r1

适用于使用 APK 软件包的 iStoreOS 25.12。按路由器的 CPU 架构选择安装包。x86_64 已在 iStoreOS 25.12.6 实机验证，aarch64 已通过容器升级测试。

- **x86_64** · [Gitee APK](https://gitee.com/thinova/thinups/raw/main/apps/istoreos/1.3.3/luci-app-thinups-1.3.3-r1-x86_64.apk) · [GitHub APK](https://raw.githubusercontent.com/Thinova/thinups/main/apps/istoreos/1.3.3/luci-app-thinups-1.3.3-r1-x86_64.apk) · 2.56 MiB
  - SHA-256 `1cbb3a07ae5ab25e24211cdc5a213c5fa581b29770a1a85564c5afc7f045242c`
- **aarch64** · [Gitee APK](https://gitee.com/thinova/thinups/raw/main/apps/istoreos/1.3.3/luci-app-thinups-1.3.3-r1-aarch64.apk) · [GitHub APK](https://raw.githubusercontent.com/Thinova/thinups/main/apps/istoreos/1.3.3/luci-app-thinups-1.3.3-r1-aarch64.apk) · 2.34 MiB
  - SHA-256 `12a560bc99c1eb38fd3b7c9e709878c4416f1465867d9ba274040fcf792992d2`

首次安装或从 1.2.0 及更早版本升级，请核对 SHA-256，在「iStore → 手动安装」选择 APK。安装包未由 iStore 签名。已有 1.3.x 用户可在「服务 → ThinUPS → 应用升级」中检查更新。更新应用会短暂重启监控服务，保留低电保护设置和 UPS 固件。

- **实时监控和低电保护** 可查看电量、输入输出功率和趋势。自动关机默认关闭，启用后可设置电量阈值和倒计时。倒计时期间来电、电量回升或通信中断会取消关机。关闭网页后保护仍有效。
- **参数和固件** T36 双 HID 直连支持电池参数读写、在线升级和本地 APP HEX 恢复。NUT 模式仅支持监控和低电保护。烧录前请确保路由器独立供电，保持 UPS 适配器和 USB 连接，输出可能短暂中断。
- **自动刷新** 打开 ThinUPS 页面后，设备读数每 3 秒更新一次，低电保护状态每秒更新一次。升级进度独立刷新。其他 LuCI 页面仍保留刷新开关。

## 飞牛 fnOS 应用 1.0.53

**下载 ThinUPS.fpk** · [Gitee](https://gitee.com/thinova/thinups/raw/main/apps/fnos/1.0.53/ThinUPS.fpk) · [GitHub](https://raw.githubusercontent.com/Thinova/thinups/main/apps/fnos/1.0.53/ThinUPS.fpk)

适用于 fnOS 0.8.20 及以上，通用包大小为 89,674 字节。更新飞牛应用会短暂中断监控，保留应用数据和 UPS 固件。

**新增电池参数设置。** 以管理员身份从飞牛桌面打开 ThinUPS，确认设备显示「USB 直读」，进入「参数设置」。可读取和写入单节电池容量、两节电池串联内阻和单节电池标称电压。写入前会提示确认，写入后自动读回校验。

两节电池串联时，容量按单节填写，内阻相加。每节 2600 mAh、25 mΩ 时，填写 2600 mAh 和 50 mΩ。标称电压按电芯规格选择。此功能需要双 HID 的 T36，NUT 模式和直接访问 8787 端口均不支持写入。

**旧版升级报错 10900 时**，请下载上方 FPK，以管理员身份打开「应用中心 → 手动安装」，选择文件并核对提示，无需先卸载。首次安装和原版 1.0.33、1.0.34 也请使用此方式。

- 从飞牛桌面以管理员身份打开 ThinUPS，在「更新与关于」点击「检查更新 → 下载并升级」。直接访问 8787 端口只能查看状态。
- 从 1.0.50 起，应用会在安装前显示飞牛要求的安全确认。ThinUPS 会验证发布清单签名和文件哈希。本包没有飞牛平台签名，应用以 root 权限运行，请核对来源、版本和安装卷后再选择「同意并升级」。
- 新版优先等待应用中心启动服务，避免重复启动。升级结束后会补做启动时错过的更新检查。

实时监控可查看输入、电池、USB 5 V、DC 12 V 的读数和功率趋势。设备固件需在「固件升级」中单独确认。T36 显示「USB 直读」时可自动进入 Bootloader。显示「NUT」或自动切换失败时，请按提示长按按键至屏幕显示 BOOT。烧录期间保持外部供电和 USB 连接，NAS 请独立供电。

FPK SHA-256 为 `234a748315152c1eec7eeeeca4ab9c45f47ac619412a5ea286745ecd70ac5a08`。
