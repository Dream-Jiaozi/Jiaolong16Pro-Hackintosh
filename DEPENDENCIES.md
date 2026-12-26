# Third-party dependencies / 第三方依赖

以下版本来自原稳定 EFI 中实际存在并启用的 Kext。先尝试匹配版本，不要无条件升级。第三方软件由各自原作者提供；未核实许可的二进制、固件和系统组件均不在本仓库内。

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

稳定配置的 Bluetooth 方案采用 MtkBtIdMask + BlueToolFixup，MT7922 的 USB VID/PID 为 13d3:3585，映射至 0489:e0d8。还需要从 YYavicWiFi 0.8.0 官方 release 获取对应固件 BT_RAM_CODE_MT7922_1_1_hdr.bin，并按上游说明安装至 /etc/bluetool/。不要同时开启 AirportMtkBtFw/Patcher；本机曾在其固件上传阶段卡住。

HiDPI 文件对应 VendorID 2533 / ProductID 3422，只适用于匹配的内屏；安装于 /Library/Displays/Contents/Resources/Overrides/DisplayVendorID-9e5/DisplayProductID-d5e。原配置保留 nvfbhidpi=1。其他屏幕请先核对 ID。

DEPENDENCY-SHA256.txt 中的散列用于核对原实际文件，不保证所有上游最新发布文件与其一致。未列出散列的系统组件仍需参照原作者的安装、签名与许可说明。
