# Third-party dependencies / 第三方依赖

以下主表保留 2026-12-26 原稳定 EFI 的归档基线（对应 v1 ZIP），并非 12 月 27 日晚的全部启用状态。最新无线差异见下文。先尝试匹配版本，不要无条件升级。第三方软件由各自原作者提供；未核实许可的二进制、固件和系统组件均不在本仓库内。

| 组件 | 验证版本/说明 | 原作者或参考项目 |
|---|---|---|
| OpenCore / OpenRuntime / FirmwareSettingsEntry / ResetNvramEntry | 1.0.8 DEBUG | [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg/releases) |
| OpenHfsPlus.efi | OpenCore 1.0.8 配套档案中的版本 | [OcBinaryData](https://github.com/acidanthera/OcBinaryData) |
| AMD CPU kernel patches | 8 核；已存在于实际配置 | [AMD Vanilla](https://github.com/AMD-OSX/AMD_Vanilla) |
| NullMoth / NullMothSafe.efi | 3.4.1；图形组件安装于系统 | [NullMoth driver](https://github.com/nullmoth/nvidia-macos-driver/releases), [1401](https://github.com/nullmoth/1401) |
| Lilu | 1.7.3 | [Lilu](https://github.com/acidanthera/Lilu) |
| VirtualSMC / SMCBatteryManager | 1.3.8 | [VirtualSMC](https://github.com/acidanthera/VirtualSMC) |
| AppleMCEReporterDisabler | 1.2；按实际清单匹配 | [AMD Vanilla guide](https://dortania.github.io/OpenCore-Install-Guide/AMD/zen.html) |
| ForgedInvariant | 1.5.0；由用户自行获得并遵守原许可证 | [ForgedInvariant](https://github.com/ChefKissInc/ForgedInvariant) |
| RestrictEvents | 1.1.6 | [RestrictEvents](https://github.com/acidanthera/RestrictEvents) |
| NVMeFix | 1.1.3 | [NVMeFix](https://github.com/acidanthera/NVMeFix) |
| AMFIPass | 1.4.1 | [AMFIPass release](https://github.com/bluppus20/AMFIPass/releases) |
| VoodooPS2Controller | 2.3.7；启用 Keyboard 插件 | [VoodooPS2](https://github.com/acidanthera/VoodooPS2) |
| VoodooI2C + VoodooI2CHID | 2.9.1，含 Services/GPIO/Input 插件 | [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C/releases) |
| XHCILagFix | 0.1.0；实验性 USB 延迟缓解 | [XHCILagFix](https://github.com/hbyonly1/XHCILagFix) |
| AirportMtkWlan | 2.4.7 | [AirportMtkWlan](https://github.com/Arxusion/AirportMtkWlan/releases) |
| BlueToolFixup | 2.7.2 | [BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM/releases) |
| MtkBtIdMask | 1.0.0；来自 YYavicWiFi 0.8.0 Bluetooth 配套 | [YYavicWiFi](https://github.com/yusufcanyavic/YYavicWiFi/releases/tag/v0.8.0) |
| AppleALC-SN6140 | 1.9.9 社区定制版，非标准 AppleALC；layout 15 | [蛟龙社区适配参考](https://github.com/gqm321/macos15-rtx5070-jiaolong), [AppleALC](https://github.com/acidanthera/AppleALC) |

12 月 26 日归档的 Bluetooth 方案采用 MtkBtIdMask + BlueToolFixup，MT7922 的 USB VID/PID 为 13d3:3585，映射至 0489:e0d8。还需要从 YYavicWiFi 0.8.0 官方 release 获取对应固件 BT_RAM_CODE_MT7922_1_1_hdr.bin，并按上游说明安装至 /etc/bluetool/。该历史基线不开启 AirportMtkBtFw/Patcher；本机曾在固件上传阶段卡住。

HiDPI 文件对应 VendorID 2533 / ProductID 3422，只适用于匹配的内屏；安装于 /Library/Displays/Contents/Resources/Overrides/DisplayVendorID-9e5/DisplayProductID-d5e。原配置保留 nvfbhidpi=1。其他屏幕请先核对 ID。

## 2026-12-27 最新实机无线配置（未收入 v1 ZIP）

| 组件 | 当前状态 | 来源 |
|---|---|---|
| AirportMtkWlan | 2.4.8，Sequoia 完整版本，启用 AWDL；不是 Wi-Fi-only 版本 | [v2.4.8](https://github.com/Arxusion/AirportMtkWlan/releases/tag/v2.4.8) |
| AirportMtkBtPatcher | 2.4.9 **本地测试构建**，基于 2.4.8 加入本机 24H32 的 A2DP 时钟检查补丁 | [上游 v2.4.8](https://github.com/Arxusion/AirportMtkWlan/releases/tag/v2.4.8), [参考 BlueToolFixup commit](https://github.com/acidanthera/BrcmPatchRAM/commit/9fa6e54d85) |
| MtkBtIdMask | 保留 1.0.0，13d3:3585 → 0489:e0d8 | 同归档 |
| AirportMtkBtFw | 不启用，固件传输阶段曾卡住 | 同上游 |
| BlueToolFixup | 不启用，避免与本地 AirportMtkBtPatcher 叠加 | 同归档 |

在原稳定参数基础上新增 `-mtkawdl=1 -mtkbta2dpclock`。后者仅由本地实验性 Patcher 识别，并非官方 2.4.8 功能；不应在未确认系统构建与签名匹配的其他机器上照搬。

详细过程、限制及复测见 [无线适配记录](WIRELESS-2026-12-27.md)。`DEPENDENCY-SHA256.txt` 的历史散列对应 v1 归档，新无线组件的散列分区记录。未列出散列的系统组件仍需参照原作者的安装、签名与许可说明。第三方二进制、系统文件和固件不在本仓库分发。

