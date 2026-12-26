# MECHREVO Jiaolong 16 Pro (Ryzen 7 H255 + RTX 5050) · macOS Sequoia

这是机械革命蛟龙16 Pro 潮玩版的真机适配记录与脱敏 OpenCore 配置，由 Dream-Jiaozi 分享。希望能帮到同型号的朋友少走弯路。

> **这是配置参考包，不是开箱即用的完整 EFI、macOS 镜像或驱动合集。** 第三方驱动、OpenCore 引导程序及固件请从原作者渠道取得。不要照搬至不同硬件；不保证未来的 macOS、BIOS 或驱动更新兼容。

## 测试环境

| 项目 | 规格 |
|---|---|
| 电脑 | 机械革命 蛟龙16 Pro 潮玩版 |
| CPU | AMD Ryzen 7 H255（8 核 16 线程） |
| GPU | NVIDIA GeForce RTX 5050 Laptop 8 GB |
| 内存 | 16 GB DDR5 |
| 屏幕 | 2560 × 1600，180 Hz |
| 无线网卡 | MediaTek MT7922（蓝牙 USB ID 13d3:3585） |
| 内置摄像头 | 04f2:b85c USB UVC |
| 系统 | macOS Sequoia 15.8.1 (24H32)，独立 SSD 真机双系统 |
| OpenCore | 1.0.8 DEBUG |
| SMBIOS | MacPro7,1 |
| NVIDIA 驱动 | NullMoth 3.4.1（原作者实验性驱动，安装于系统中，不只在 EFI） |

## 实际使用状态

| 功能 | 状态 |
|---|---|
| NVIDIA 独显、Metal 枚举 | 已识别，日常界面可用；非完整专业软件兼容认证 |
| HiDPI | 实测 2048×1280 等效 125% 缩放 |
| 触控板、键盘 | 已实测，多指手势正常 |
| 扬声器、麦克风 | 已实测 |
| Wi-Fi、蓝牙 | 已实测；偶有热重启后蓝牙消失，冷关机可恢复 |
| AirPods | 已实测播放、降噪控制 |
| 电池 | 已实测电量变化、拔插电源状态 |
| iCloud、iMessage、通用剪贴板 | 已实测 |
| AirDrop | Mac → iPhone 已实测，反向发现失败；AWDL 未完整适配 |
| 内置摄像头 | 可识别、指示灯亮，但 UVC 视频流 0 帧；Iriun 识别成功，视频待验证 |
| 硬件背光 | 尚未完整适配，软件替代方案不等同于调背光 |
| 睡眠 / iPhone 镜像 | 未适配 / 不可用 |
| 有线网络 | 未实测 |

## 文件说明

- `EFI/OC/config.plist`：稳定配置副本，序列号、MLB、SystemUUID、ROM 均已清除/置零。
- `EFI/OC/ACPI/`：本机专用 SSDT-EC-USBX、SSDT-CPU16、SSDT-DJ-BAT；不要用于不同主板或不同 CPU 核数。
- `ACPI-source/SSDT-DJ-BAT.dsl`：电池适配源码，按字节读取 EC 数据，保留非 Darwin 的原生方法分支。
- `display-override/`：内屏 HiDPI 覆盖文件，仅包含厂商/产品 ID 与缩放模式。它不是 EFI 文件。
- `DEPENDENCIES.md` 与 `DEPENDENCY-SHA256.txt`：实际使用的依赖版本、上游来源及对应文件哈希。

## 使用前必读

1. 保留已能引导的 EFI、Windows 引导入口及可启动恢复 U 盘。不要直接覆盖硬盘 EFI。
2. 按依赖列表补齐 OpenCore 1.0.8 DEBUG 的 BOOT/OC 文件、UEFI 驱动、Kext、工具和所需系统驱动。仅下载本仓库不会得到完整 EFI。保留配置中的顺序和启用状态；如路径指向禁用条目，仍需自行核对。
3. 使用 GenSMBIOS 等工具生成 **属于你自己的** MacPro7,1 SystemSerialNumber、MLB、SystemUUID 与 ROM；不要在共享截图、日志、Issue 或其他仓库公开它们。测试前将配置填完整。
4. 使用对应版本的 `ocvalidate` 校验。此脱敏副本的 plist 解析与 1.0.8 ocvalidate 已通过，但发布副本未独立引导实测。
5. 先在外部 U 盘启动验证，再考虑部署到内置磁盘。USB 端口、BIOS 版本、屏幕、音频拓扑和 CPU/GPU 型号差异都可能造成不兼容；务必按自己的硬件核对。
6. NVIDIA 驱动依赖 NullMoth 系统安装程序，并含有降低 SIP/AMFI 等安全保护的设置。它是实验性第三方驱动，不代表苹果正式支持。了解风险、备份数据并关注原作者说明；不要直接在生产环境或存储重要数据的系统上测试。

## 致谢

感谢 OpenCore、AMD Vanilla、NullMoth、Acidanthera、VoodooI2C、AirportMtkWlan、YYavicWiFi、XHCILagFix 等开发者，以及社区机型适配研究。各第三方组件的著作权与许可归各原作者，本仓库不再分发未核实授权的驱动和固件；不包含 Apple 系统镜像、OEM 原始 ACPI 转储、旧配置或个人身份信息。

English summary: bare-metal macOS Sequoia 15.8.1 on a MECHREVO Jiaolong 16 Pro (Ryzen 7 H255, RTX 5050 Laptop). This repository provides a sanitized, machine-specific OpenCore configuration and custom ACPI/display patches, not a ready-to-boot EFI. See DEPENDENCIES.md for upstream projects and exact tested versions. No personal SMBIOS identifiers or macOS image are included.
