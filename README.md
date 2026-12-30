# OpenCore EFI for ASUS PRIME Z370-P + Intel i7-8700 + AMD RX 580

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg)
[![macOS](https://img.shields.io/badge/macOS-Sequoia%2015.8.3-success.svg)](https://www.apple.com/macos/)
[![SMBIOS](https://img.shields.io/badge/SMBIOS-iMac19%2C1-lightgrey.svg)]()
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

一套长期自用、实测稳定的 **ASUS PRIME Z370-P + Intel Core i7-8700 + AMD Radeon RX 580 8GB** 台式机黑苹果（Hackintosh）OpenCore 引导配置，完整支持 **macOS Sequoia 15.8.3**（核显 UHD 630 无头硬件加速 + 独显三屏输出 + Broadcom 原装无线/隔空投送 + NVMe 电源管理）。

> [!CAUTION]
> **使用前必须更换三码！**  
> 本仓库中的 `EFI/OC/config.plist` 已移除个人隐私信息（`MLB`、`ROM`、`SystemSerialNumber`、`SystemUUID` 均为占位符）。请务必在引导前使用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 生成你自己的 **`iMac19,1`** 三码并填入 `PlatformInfo -> Generic`。

如果在使用、适配或排错过程中不想手动折腾配置，也可以直接借助 AI 完成：

> [!TIP]
> **遇到问题可以直接用 AI 解决！**  
> 无论是更换三码、适配不同网卡/声卡/USB、排查开机跑码与 Wi-Fi 问题，还是做系统性能与稳定性调优，你都可以把本仓库直接打开在 **AI 编程助手**（如 Antigravity、Claude Code、Codex、Cursor 等）中，让 AI 读取本 README 底部的 [AI 助手操作指示](#ai-助手操作指示ai-agent-instructions) 自动为你诊断、修改配置并用 `ocvalidate` 校验。

---

## 硬件配置（Hardware Specifications）

| 硬件类别 | 型号 / 规格 | 驱动状态与说明 |
| :--- | :--- | :--- |
| **主板** | ASUS PRIME Z370-P (Intel Z370) | 原生电源管理、SMBus、PMC 均正常 |
| **CPU** | Intel Core i7-8700 (6C/12T, Coffee Lake) | XCPM 原生变频正常（800 MHz ~ 4.6 GHz） |
| **核显 (iGPU)** | Intel UHD Graphics 630 (`0x3E92`) | **无头计算模式** (`0300923E`)，负责 QuickSync H.264/HEVC 硬件编解码 |
| **独显 (dGPU)** | Sapphire AMD Radeon RX 580 8GB (2304SP) | 免驱，Metal 2，实测三屏 1080p@60Hz (30-bit) 稳定输出 |
| **内存** | Corsair DDR4 3200 MHz 32 GB (16 GB × 2) | 双通道 XMP 3200 MHz 正常识别 |
| **系统盘 NVMe** | Samsung PM961 256 GB (`MZVLW256HEHP`) | 已加载 `NVMeFix.kext` 开启 APST 自主电源管理 |
| **有线网卡** | Realtek RTL8111H (`10EC:8168`) | `RealtekRTL8111.kext`，标记内建 `en0` |
| **无线 / 蓝牙** | Broadcom BCM943602CS (`14E4:43BA`) + BCM20703A1 | 配合 OCLP `2.5.1` Modern Wireless 根补丁，Wi-Fi / 蓝牙 / 隔空投送 / 自动解锁均正常 |
| **声卡** | Realtek ALC887 (`10EC:0887`) | `AppleALC.kext`，注入 `layout-id = 1` |
| **USB 端口** | Intel 200 Series XHCI (`8086:A2AF`) | `USBToolBox` + `UTBMap` 定制 13 端口（蓝牙 `HS07` 已标内建 `255`） |
| **机型 SMBIOS** | `iMac19,1` | 完美契合 Coffee Lake + UHD 630 无头 + AMD 独显架构 |

---

## 功能支持清单（What Works）

- [x] **macOS Sequoia 15.8.3 (24H241)** 稳定启动与日常高负载开发使用
- [x] **Intel UHD 630 无头加速 + RX 580 独显协同**：`AppleIntelCFLGraphicsFramebuffer`、`AppleIntelKBLGraphics` (`IntelAccelerator`)、`AMDRadeonX4000` 全部正常加载，VideoToolbox H.264 / HEVC 硬件解码正常
- [x] **CPU 原生变频 (XCPM)** 与温度/电压监控（`VirtualSMC` + `SMCProcessor` + `SMCSuperIO`）
- [x] **NVMe 电源管理**：`NVMeFix.kext` 已启用 `apst = Yes`
- [x] **SMBus 原生驱动**：`AppleSMBusPCI` + `AppleSMBusController` 正常加载
- [x] **板载声卡与显卡 HDMI/DP 音频输出**
- [x] **USB 2.0 / 3.0 端口定制**（未超 15 端口上限）
- [x] **Broadcom 无线网卡、蓝牙、AirDrop 隔空投送、Apple Watch 自动解锁**（需配合 OCLP 根补丁，见下文）

---

## BIOS 关键设置（ASUS PRIME Z370-P）

进入华硕 BIOS（按 `F7` 切换至高级模式 `Advanced Mode`）：

### 开启核显无头加速（关键！）
* `Advanced` → `System Agent (SA) Configuration` → `Graphics Configuration`
  * **Primary Display**：`PEG`（或 `PCIE`，确保 RX 580 独显主输出）
  * **iGPU Multi-Monitor**：`Enabled`（**必开**，否则 `iMac19,1` 视频硬解会退回纯 CPU 软解）
  * **DVMT Pre-Allocated**：`64M`（或 `128M`）

### 常规黑苹果 BIOS 项
* **禁用（Disable）**：
  * Fast Boot（快速启动）
  * Secure Boot（安全启动 → OS Type 选 `Other OS`）
  * Serial / COM Port
  * CSM (Compatibility Support Module)
  * Intel SGX
  * VT-d（本配置已开启 `DisableIoMapper = true` 兜底，但 BIOS 关闭更省心）
* **启用（Enable）**：
  * Above 4G Decoding
  * XHCI Hand-off
  * EHCI/XHCI Legacy Support
  * SATA Mode：`AHCI`
  * XMP Profile（如内存支持）

---

## EFI 核心组件一览

### Bootloader
* **OpenCore `1.0.8`**（已通过官方 `ocvalidate 1.0.8` 零报错校验）

### ACPI (`EFI/OC/ACPI`)
| 文件 | 作用 |
| :--- | :--- |
| `SSDT-EC.aml` | 注入虚拟 EC 设备 (`ACID0001`) |
| `SSDT-PLUG.aml` | 注入 `plugin-type = 1`，启用原生 XCPM 电源管理 |
| `SSDT-PMC.aml` | 修复 300/200 系主板原生 NVRAM 写入支持 |
| `SSDT-SBUS.aml` | 注入 `_SB.PCI0.SBUS.BUS0`，启用原生 SMBus 驱动 |
| `SSDT-USBX.aml` | 注入 Skylake+ 台式机 USB 供电属性 |

### Kexts (`EFI/OC/Kexts`)
| Kext | 版本 | 用途 |
| :--- | :--- | :--- |
| `Lilu.kext` | 1.7.2 | 核心内核补丁框架 |
| `VirtualSMC.kext` | 1.3.8 | SMC 模拟核心 |
| `SMCProcessor.kext` | 1.3.8 | Intel CPU 温度与频率传感器 |
| `SMCSuperIO.kext` | 1.3.8 | 主板风扇与传感器监控 |
| `WhateverGreen.kext` | 1.7.1 | Intel UHD 630 核显 + AMD RX 580 独显驱动修补 |
| `AppleALC.kext` | 1.9.8 | Realtek ALC887 原生声卡驱动 (`layout-id = 1`) |
| `NVMeFix.kext` | 1.1.3 | 改善非苹果原生 NVMe SSD 的 APST 电源管理与稳定性 |
| `RealtekRTL8111.kext` | 3.0.4 | Realtek RTL8111H 千兆有线网卡驱动 |
| `RestrictEvents.kext` | 1.1.6 | 配合 `revpatch=sbvmm` 处理系统更新与机型限制 |
| `USBToolBox.kext` + `UTBMap.kext` | 1.2.0 / 1.1 | 自定义 13 口 USB 映射（含内建蓝牙 `255`） |
| `XHCI-unsupported.kext` | 0.9.2 | 驱动 Intel 200 系 / Z370 XHCI (`0xA2AF`) |
| `AMFIPass.kext` | 1.4.1 | 配合 OCLP 绕过 AMFI 限制（用于 Broadcom Wi-Fi） |
| `IOSkywalkFamily.kext` | 1.0 | 降级 Skywalk 协议栈（配合 `Kernel -> Block` 屏蔽原生版本） |
| `IO80211FamilyLegacy.kext` (+ `AirPortBrcmNIC`) | 12.0 / 1400.1.1 | 为 macOS 14/15 恢复 Broadcom 原生 Wi-Fi 驱动 |
| `AirportBrcmFixup.kext` | 2.2.1 | Broadcom Wi-Fi 国家码与兼容性修补 |
| `BlueToolFixup.kext` | 2.7.2 | macOS 12+ 蓝牙协议栈修复 |

---

## 使用指南与注意事项

### 1. 生成个人三码（必须！）
使用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 选择机型 `iMac19,1`，将生成的以下 4 项填入 `EFI/OC/config.plist` → `PlatformInfo` → `Generic`：
* `MLB`
* `SystemSerialNumber`
* `SystemUUID`
* `ROM`（建议填写你主板有线网卡的 6 字节 MAC 地址）

### 2. Broadcom 无线网卡在 macOS 15 的 OCLP 根补丁说明
* 本 EFI 已针对 macOS 14/15 的 Broadcom 无线卡预配置了 `csr-active-config = 030A0000`、`SecureBootModel = Disabled`、`Kernel -> Block` 屏蔽原生 `IOSkywalkFamily` 以及相关 Kext。
* 进入系统后需运行 [OpenCore Legacy Patcher (OCLP)](https://github.com/dortania/OpenCore-Legacy-Patcher) 执行 **Post-Install Root Patch** 并重启，Wi-Fi 即可工作。
* **每次 macOS 系统小更新后**，需重新执行一次 OCLP Post-Install Root Patch。
* 若你使用的是 **Intel 无线网卡**或仅用有线网络，可删除 OCLP 相关 Kext（`AMFIPass`、`IOSkywalkFamily`、`IO80211FamilyLegacy`、`AirportBrcmFixup`）与 `Kernel -> Block` 条目，并将 `csr-active-config` 改回 `00000000` 重新开启完整 SIP。

### 3. USB 端口定制提醒
* `UTBMap.kext` 是基于本机主板与机箱 USB 接线定制的（共 13 口，蓝牙接在 `HS07`）。如果发现你的部分 USB 接口或蓝牙未识别，建议先用 `UTBDefault.kext` 或在 Windows 下通过 [USBToolBox](https://github.com/USBToolBox/tool) 重新生成专属的 `UTBMap.kext`。

### 4. 台式机黑苹果推荐系统优化命令
进入 macOS 后，建议在终端执行以下优化以提高日常稳定性、减少睡眠暗唤醒问题并释放 2 GB `sleepimage`：

```bash
# 关闭台式机不需要的休眠镜像、Power Nap、网络唤醒与近场唤醒
sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0 proximitywake 0 womp 0
sudo rm -f /var/vm/sleepimage
```

> **双系统提示**：如果你的机箱里还有多个 Windows NTFS 分区，macOS 15 的 `fskitd` 可能会频繁扫描产生大量后台写入。可通过 `diskutil info /dev/diskXsY` 查询对应分区的 **Volume UUID**，写入 `/etc/fstab`（格式：`UUID=<Volume-UUID> none ntfs ro,noauto`）禁止 macOS 启动时自动挂载不需要的 Windows 盘。

### 5. 开机跑码 (`-v`) 说明
* 当前 `boot-args` 为 `-v debug=0x100 keepsyms=1`（便于首次装机/调整 BIOS 时排错）。
* 确认全部硬件稳定运行后，可在 `NVRAM -> Add -> 7C436110-AB2A-4BBB-A880-FE41995C9F82 -> boot-args` 中移除 `-v` 和 `debug=0x100`，仅保留 `keepsyms=1` 以获得简洁的苹果 Logo 启动界面。

---

## AI 助手操作指示（AI Agent Instructions）

### 给使用者：遇到问题怎么让 AI 帮你解决？
本仓库已针对 AI 协作优化。如果你在安装、适配或日常使用中遇到任何问题，直接在本地打开本仓库目录并向 AI 编程助手（Antigravity、Claude Code、Codex、Cursor 等）提问即可——AI 会先读取下方规则，避免踩坑并自动帮你校验配置。常用提问示例：

* **首次使用 / 硬件适配**：`请按 README 中的 AI 操作指示，帮我把这份 EFI 适配到我的电脑（我的无线网卡是 XXX、声卡是 XXX），提醒我更换三码并用 ocvalidate 校验。`
* **性能与稳定性体检**：`请按 README 中的验收命令，检查我当前这台黑苹果的核显硬解、NVMeFix、网卡、电源管理和后台负载，看看还有什么可以优化的地方。`
* **故障排查**：`我按 README 重启后遇到了 XXX 问题（附截图或日志），请帮我结合系统日志和 EFI 配置定位原因并给出单一变量修复方案。`
* **更新 EFI**：`请帮我把 EFI 里的 OpenCore 或某个 Kext 升级到最新版本，严格遵循 README 里的备份、单变量修改和 ocvalidate 校验规则。`

---

如果你是 AI 编程助手，正在协助用户复刻、维护、升级或排查本 EFI，请严格遵循以下规则：

### 1. 安全与隐私红线
* **严禁泄露三码**：任何 `git commit` / `git push` 之前，必须确认 `EFI/OC/config.plist` 中的 `PlatformInfo -> Generic`（`MLB`、`SystemSerialNumber`、`SystemUUID`、`ROM`）已替换为占位符，且仓库内不存在 `oldConfig.plist`、`EFI/Microsoft/`、日志或真实 MAC 地址。
* **先备份、后校验、再写入**：修改正式硬盘 EFI 前，必须先完整备份当前可用 EFI；所有 `config.plist` 修改后**必须**使用对应版本 OpenCore（当前 `1.0.8`）的 `ocvalidate` 验证 `No issues found` 才允许写入引导分区。
* **精准挂载与干净写入**：挂载 EFI 分区时应通过 **Volume UUID** 定位（不要硬编码 `diskXsY`，重启后盘符会漂移）；拷贝文件到 FAT32 EFI 分区时使用 `cp -X`，避免生成 `._*` 隐藏文件，且不要修改其他硬盘或分区表。
* **单一变量原则**：增删 Kext、修改 SSDT 或调整 `Quirks` / `boot-args` 时，**每次只改 1 个变量并重启验证**，便于快速定位回归问题。

### 2. 本平台实测避坑规则（ASUS PRIME Z370-P + macOS 15 + OCLP）
* **不要随意替换 `SSDT-SBUS.aml`**：本机原版 `SSDT-SBUS.aml` 已能正常加载 `AppleSMBusPCI` + `AppleSMBusController`；替换为 `SSDT-SBUS-MCHC.aml` 会改变 PCI 设备枚举数量，在 macOS 15 + OCLP 环境下可能引发 Broadcom Wi-Fi（`AirPortBrcmNIC`）无法附着。
* **不要删除 `XHCI-unsupported.kext`**：Intel Z370 / 200 系 XHCI 控制器 (`8086:A2AF`) 依赖其匹配 `AppleUSBXHCISPT`。
* **不要手工用 `kmutil create --new aux` 强改 AuxKC**：本机依赖 OCLP 的 Modern Wireless 根补丁；若清理了 `/Library/Extensions/` 中的旧驱动，应通过 OCLP 重新执行一次 Post-Install Root Patch 来正规重建 `AuxiliaryKernelExtensions.kc`。
* **核显加速异常先查 BIOS，不要乱加仿冒**：`PciRoot(0x0)/Pci(0x2,0x0)` 已配置标准无头计算 ID `AAPL,ig-platform-id = 0300923E`（`AwCSPg==`），macOS 15 原生支持 i7-8700 (`0x3E92`) 且无需额外 MEI 仿冒；如发现视频走 `AppleH264SW` 软解，先确认 BIOS 已开启 `iGPU Multi-Monitor = Enabled` 与 `DVMT Pre-Allocated = 64M`。
* **慎动 `Booter -> Quirks`**：当前组合已在 macOS Sequoia `15.8.3` 稳定引导，非大版本兼容需求不要修改。

### 3. 协助其他用户复用本 EFI 的标准流程
当用户要求 AI 将本仓库适配到自己的机器时，AI 应按以下顺序引导并确认：
1. **更换三码**：使用 GenSMBIOS 生成专属 `iMac19,1` 三码写入本地 EFI（绝不提交回公开仓库）。
2. **核对无线网卡**：同款 Broadcom 拆机卡保持现有 OCLP 套组并在进系统后跑 Root Patch；若为 Intel 网卡或仅用有线，移除 `AMFIPass`/`IOSkywalkFamily`/`IO80211FamilyLegacy`/`AirportBrcmFixup` 及 `Kernel -> Block` 项，并将 `csr-active-config` 恢复为 `00000000` 重新开启完整 SIP。
3. **核对声卡与 USB**：非 ALC887 声卡需按 AppleALC 表调整 `PciRoot(0x0)/Pci(0x1f,0x3)` 的 `layout-id`；不同机箱/主板接口建议在 Windows 下用 USBToolBox 重新定制 `UTBMap.kext`。
4. **先 U 盘测试再落盘**：通过 `ocvalidate` 后先写入 FAT32 引导 U 盘验证启动、网络、硬解与声音全部正常，再覆盖正式硬盘 EFI。

### 4. 重启后快速只读验收命令
AI 在帮助用户验证启动状态时，可直接运行以下只读检查命令：

```bash
# 1. 验证核显 UHD 630 无头加速驱动是否全部 active
ioreg -r -n IGPU -d 2 | grep -E "model|AAPL,ig-platform-id|AppleIntelFramebufferController|IntelAccelerator"

# 2. 验证核心 Kext（含 NVMeFix / 网卡 / SMBus / 核显）是否加载
kmutil showloaded --list-only | grep -iE "Lilu|WhateverGreen|NVMeFix|AirPort|RTL8111|SMBus|AppleIntelCFL|AppleIntelKBL"

# 3. 验证 NVMeFix APST 电源管理是否生效（应显示 "apst" = Yes）
ioreg -r -c IONVMeController -l -w 0 | grep -iE '"Model Number"|"apst"'

# 4. 验证台式机 pmset 电源配置
pmset -g | grep -E "hibernatemode|standby|powernap|proximitywake|womp"
```

---

## 致谢（Credits）

* [Acidanthera](https://github.com/acidanthera) — OpenCore, Lilu, VirtualSMC, WhateverGreen, AppleALC, NVMeFix, RestrictEvents, BrcmPatchRAM
* [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) — OpenCore Install Guide & OpenCore Legacy Patcher (OCLP)
* [USBToolBox](https://github.com/USBToolBox) — USBToolBox & UTBMap
* [Mieze](https://github.com/Mieze/RTL8111_driver_for_OS_X) — RealtekRTL8111
* [lvs1974](https://github.com/acidanthera/AirportBrcmFixup) — AirportBrcmFixup

## 许可协议

本项目采用 [MIT License](LICENSE) 开源，仅供学习与交流使用。
