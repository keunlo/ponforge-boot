# PonForge Boot · Web U-Boot 救援与超频引导

> 本仓库 **仅发布编译成品二进制与签名校验文件（`.fip` / `.sig` / `SHA256SUMS`），不含源码**。  
> 适用平台：**Airoha AN7581 系列 XG-PON 光猫 / 网关**（**Nokia XG-040G-MD 已实机全流程验证**；其余机型基于板级设备树与同平台配置编译）。

---

> **PonForge Boot 当前版本：V1.9.1**（2026-12-21 · 紧急热修）
>
> 仅页面文案更新：**加强「重建 UBI」警告 + 醒目警告**——重建 UBI 会连 U-Boot 所在的 `fip` 卷、`ri/bosa` 一起清掉；必须同时写入 BL2 + FIP + 固件三样再重启，否则只剩电源灯。U-Boot 逻辑与 BL31 未变（BL31 与 V1.9 逐字节一致），页面版本注入为 V1.9.1。
>
> ⚠️ 注意：**U-Boot 的 FIP 就在 UBI 的 `fip` 卷里**——「清空/格式化/重建 UBI」会把它一起擦掉（V1.9 文档曾写错成"不会伤到"，已更正）。系统只是进不去时请用「日常刷机」，不要点「重建 UBI」。
---

## 一、官方三件套仓库（国际 GitHub + 国内 Gitee 直连）

| 组件 | 说明 | GitHub | Gitee 国内源 |
|---|---|---|---|
| **PonForge OS** | 主系统 OpenWrt 固件（`.itb` + 签名） | <https://github.com/keunlo/ponforge-os/releases> | <https://gitee.com/th-one/ponforge-os/releases> |
| **PonForge Boot** | 独立 Web U-Boot 救砖引导（`.fip`） | <https://github.com/keunlo/ponforge-boot/releases> | <https://gitee.com/th-one/ponforge-boot/releases> |
| **PonForge Flash** | Windows 刷机 / TTL 串口救砖与运维台（`.exe`） | <https://github.com/keunlo/ponforge-flash/releases> | <https://gitee.com/th-one/ponforge-flash/releases> |

---

## 界面实拍预览

| Web U-Boot 救援首页（`192.168.1.1`） | 关于与支持机型清单 |
|---|---|
| ![Web U-Boot 首页](docs/screenshots/01-home.png) | ![Web U-Boot 关于](docs/screenshots/02-about.png) |

---

## 二、支持设备与对应 `.fip` 文件

| 设备型号 | `.fip` 文件名 | 验证状态 |
|---|---|---|
| **Nokia XG-040G-MD (UBI)** | `PonForge-V1.9.1-bl31-uboot.fip` | ✅ **实机完整验证** |
| **Nokia XG-040G-TF (UBI)** | `PonForge-V1.9.1-nokia-xg-040g-tf-uboot.fip` | 同平台编译（未实机） |
| **FiberHome 烽火 HG5382A** | `PonForge-V1.9.1-fiberhome-hg5382a-uboot.fip` | 同平台编译（未实机） |
| **FiberHome 烽火 HG5585F (CT 电信)** | `PonForge-V1.9.1-fiberhome-hg5585f-ct-uboot.fip` | 同平台编译（未实机） |
| **FiberHome 烽火 HG5585F (CU 联通)** | `PonForge-V1.9.1-fiberhome-hg5585f-cu-uboot.fip` | 同平台编译（未实机） |
| **Gemtek 智易 XG2010G** | `PonForge-V1.9.1-gemtek-xg2010g-uboot.fip` | 同平台编译（未实机） |
| **Gemtek 智易 XR1710G** | `PonForge-V1.9.1-gemtek-xr1710g-uboot.fip` | 同平台编译（未实机） |
| **H3C 华三 HM2004-DU** | `PonForge-V1.9.1-h3c-hm2004-du-uboot.fip` | 同平台编译（未实机） |
| **Unionman 九联 UNG00A** | `PonForge-V1.9.1-unionman-ung00a-uboot.fip` | 同平台编译（未实机） |
| **ZNXT 兆能 ZN504XG-D** | `PonForge-V1.9.1-znxt-zn504xg-d-uboot.fip` | 同平台编译（未实机） |
| **ZNXT 兆能 ZN515XG-D** | `PonForge-V1.9.1-znxt-zn515xg-d-uboot.fip` | 同平台编译（未实机） |

---

## 三、核心特性与使用注意事项

- **默认恢复地址**：`http://192.168.1.1`（内置 DHCP 自动给电脑分配 IP，默认子网 `192.168.1.0/24`）。
- **网口限制（必读）**：U-Boot 阶段交换芯片尚未接管 2.5G 口，**有线必须接入 1G LAN 口**。
- **防变砖启动闸门**：联动系统 `oc_pending` 环境变量，若系统或超频测试挂死、未完成启动确认即断电，下次开机自动停留在本恢复界面并支持 1.0–1.3 GHz 回退。
- **独立安全升级**：日常升级系统固件无需重刷 U-Boot；仅首次迁移或更新 U-Boot 时通过 PonForge OS「系统 → 固件与 U-Boot 更新 → 独立升级」或 `PonForge Flash` 写入，自带固件结构检查与写后逐字节 SHA256 回读验证。
- **交流反馈**：QQ 群 `278338957`。
