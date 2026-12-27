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
| 音频 Codec | Senary SN6140（14f1:1f87），定制 AppleALC layout 15 |
| 内置摄像头 | 04f2:b85c USB UVC |
| 系统 | macOS Sequoia 15.8.1 (24H32)，独立 SSD 真机双系统 |
| OpenCore | 1.0.8 DEBUG |
| SMBIOS | MacPro7,1 |
| NVIDIA 驱动 | NullMoth 3.4.1（原作者实验性驱动，安装于系统中，不只在 EFI） |

## 最新实测状态（2026-12-27，北京时间）

12 月 27 日晚已完成 MT7922 AWDL 与 AirPods A2DP 适配，迁移到内置 SSD EFI 后独立重启成功，并复测双向 AirDrop 与通用剪贴板。详见 [无线适配与验证记录](WIRELESS-2026-12-27.md)。

> **下载包版本说明：** `Jiaolong16Pro-Hackintosh-Reference-v1.zip` 是 2026-12-26 的脱敏基线参考包，不包含 12 月 27 日晚的无线改动、上游新 Kext 或本地实验补丁。下表是最新实机状态，不能据此认为 v1 ZIP 已同步更新。不要混用旧配置与新蓝牙驱动。

| 功能 | 状态 |
|---|---|
| NVIDIA 独显、Metal 枚举 | 已识别，日常界面可用；非完整专业软件兼容认证 |
| HiDPI | 实测 2048×1280 等效 125% 缩放 |
| 触控板、键盘 | 已实测，多指手势正常 |
| 扬声器、麦克风 | 已实测 |
| Wi-Fi、蓝牙 | MT7922：完整 AirportMtkWlan 2.4.8 + 本地 AirportMtkBtPatcher 2.4.9；重启后实测正常，长期稳定性待观察 |
| AirPods | 新补丁后系统提示音和 Apple Music 均实机出声；重启后正常 |
| 电池 | 已实测电量变化、拔插电源状态 |
| iCloud、iMessage | 已实测 |
| 通用剪贴板 | iPhone ↔ Mac 双向实测通过（内置 SSD EFI 独立重启后） |
| AirDrop | 同一 Apple 账户的 iPhone ↔ Mac 双向传输实测通过；陌生设备发现尚未单独复测 |
| AirPlay | 尚未确认可用 |
| SSD 独立引导 | 已实测：无需安装 U 盘；Windows 系统及 Windows ESP 保持不变 |
| 内置摄像头 | 可识别、指示灯亮，但 UVC 视频流 0 帧；Iriun 识别成功，视频待验证 |
| 硬件背光 | 尚未完整适配，软件替代方案不等同于调背光 |
| 睡眠 / iPhone 镜像 | 未适配 / 不可用 |
| 有线网络 | 未实测 |

## 文件说明（v1 历史基线）

- `EFI/OC/config.plist`：稳定配置副本，序列号、MLB、SystemUUID、ROM 均已清除/置零。
- `EFI/OC/ACPI/`：本机专用 SSDT-EC-USBX、SSDT-CPU16、SSDT-DJ-BAT；不要用于不同主板或不同 CPU 核数。
- `ACPI-source/SSDT-DJ-BAT.dsl`：电池适配源码，按字节读取 EC 数据，保留非 Darwin 的原生方法分支。
- `display-override/`：内屏 HiDPI 覆盖文件，仅包含厂商/产品 ID 与缩放模式。它不是 EFI 文件。
- `DEPENDENCIES.md` 与 `DEPENDENCY-SHA256.txt`：分别标注 12 月 26 日归档基线及 12 月 27 日无线变更的版本和散列。
- `WIRELESS-2026-12-27.md`：最新无线适配的故障定位、配置差异、补丁校验与实机结果。未包含完整 EFI 或本地源码文件。

## 使用前必读

1. 保留已能引导的 EFI、Windows 引导入口及可启动恢复 U 盘。不要直接覆盖硬盘 EFI。
2. 如使用 v1 ZIP，应参考依赖列表中标注为 12 月 26 日历史基线的版本；12 月 27 日无线方案另见适配记录。按对应基线补齐 OpenCore 1.0.8 DEBUG 的 BOOT/OC 文件、UEFI 驱动、Kext、工具和所需系统驱动。仅下载本仓库不会得到完整 EFI。保留配置中的顺序和启用状态；如路径指向禁用条目，仍需自行核对。
3. 使用 GenSMBIOS 等工具生成 **属于你自己的** MacPro7,1 SystemSerialNumber、MLB、SystemUUID 与 ROM；不要在共享截图、日志、Issue 或其他仓库公开它们。测试前将配置填完整。
4. 使用对应版本的 `ocvalidate` 校验。此脱敏副本的 plist 解析与 1.0.8 ocvalidate 已通过，但发布副本未独立引导实测。
5. 先在外部 U 盘启动验证，再考虑部署到内置磁盘。USB 端口、BIOS 版本、屏幕、音频拓扑和 CPU/GPU 型号差异都可能造成不兼容；务必按自己的硬件核对。
6. NVIDIA 驱动依赖 NullMoth 系统安装程序，并含有降低 SIP/AMFI 等安全保护的设置。它是实验性第三方驱动，不代表苹果正式支持。了解风险、备份数据并关注原作者说明；不要直接在生产环境或存储重要数据的系统上测试。

## 许可证与署名 / License and attribution

本仓库中 Dream-Jiaozi 有权授权的原创内容采用 [GNU GPL-3.0](LICENSE)（GPL-3.0-only）。允许商用与收费，但分发时需遵守 GPLv3 的源码与许可义务，并按第 7(b) 条保留合理的来源署名。详见 [NOTICE.md](NOTICE.md)，第三方组件及非原创部分保持各自原许可证。

Suggested attribution: **Portions derived from Jiaolong16Pro-Hackintosh by Dream-Jiaozi** — [source repository](https://github.com/Dream-Jiaozi/Jiaolong16Pro-Hackintosh).

## 致谢

感谢 OpenCore、AMD Vanilla、NullMoth、Acidanthera、VoodooI2C、AirportMtkWlan、YYavicWiFi、XHCILagFix 等开发者，以及社区机型适配研究。各第三方组件的著作权与许可归各原作者，本仓库不再分发未核实授权的驱动和固件；不包含 Apple 系统镜像、OEM 原始 ACPI 转储、旧配置或个人身份信息。

English summary: bare-metal macOS Sequoia 15.8.1 on a MECHREVO Jiaolong 16 Pro (Ryzen 7 H255, RTX 5050 Laptop). This repository provides a sanitized, machine-specific OpenCore configuration and custom ACPI/display patches, not a ready-to-boot EFI. See DEPENDENCIES.md for upstream projects and exact tested versions. No personal SMBIOS identifiers or macOS image are included. As of Dec 27, 2026, bidirectional AirDrop and Universal Clipboard with the owner's iPhone, AirPods playback, and independent SSD boot were verified by the owner. The v1 archive remains the Dec 26 baseline; the newer wireless changes are documented separately, not bundled.

