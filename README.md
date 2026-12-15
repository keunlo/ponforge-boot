# PonForge Boot · Web U-Boot 救援与超频引导

> 本仓库 **仅发布编译成品二进制与签名校验文件（`.fip` / `.sig` / `SHA256SUMS`），不含源码**。  
> 适用平台：**Airoha AN7581 系列 XG-PON 光猫 / 网关**（**Nokia XG-040G-MD 已实机全流程验证**；其余机型基于板级设备树与同平台配置编译）。

---

> **PonForge Boot 当前版本：V1.3**（2026-12-15）
>
> 本版是**版本对齐 + 构建链路整改 + 全机型覆盖**：Web U-Boot 页面版本由构建注入（原写死 V1.0），
> 首次覆盖 **11 个机型**（此前 V1.1 只发了 Nokia 一个 fip）、U-Boot 改动已固化补丁入库（构建可复现）。
> **BL31 与 V1.1 逐字节一致**，只重建了 U-Boot 段，升级风险与旧版相同。
>
> 日常升级系统请只用 **sysupgrade `.itb`**；写 `.fip` 属高风险操作（救砖/超频场景才需要）。


## 三件套版本矩阵（当前）

| 组件 | 版本 | 说明 |
|---|---|---|
| PonForge OS | **V1.3** | 系统镜像（`.itb`），日常升级只用它 |
| PonForge Boot | **V1.3** | 本仓库；11 机型 fip，Nokia 为 `PonForge-V1.3-bl31-uboot.fip` |
| PonForge Flash | **V1.3** | Windows 刷机工具（`PonForge-Flash-V1.3.exe`） |

OS 与 Boot 是独立升级部件；Boot 升级风险较高（写坏需编程器/串口），日常请只刷 OS。

---

## 一、官方三件套仓库（国际 GitHub + 国内 Gitee 直连）

| 组件 | 说明 | GitHub | Gitee 国内源 |
|---|---|---|---|
| **PonForge OS** | 主系统 OpenWrt 固件（`.itb` + 签名） | <https://github.com/keunlo/ponforge-os/releases> | <https://gitee.com/th-one/ponforge-os/releases> |
| **PonForge Boot** | 独立 Web U-Boot 救砖引导（`.fip`） | <https://github.com/keunlo/ponforge-boot/releases> | <https://gitee.com/th-one/ponforge-boot/releases> |
| **PonForge Flash** | Windows 一键三态刷机与运维台（`.exe`） | <https://github.com/keunlo/ponforge-flash/releases> | <https://gitee.com/th-one/ponforge-flash/releases> |

---

## 界面实拍预览

| Web U-Boot 救援首页（`192.168.1.1`） | 关于与支持机型清单 |
|---|---|
| ![Web U-Boot 首页](docs/screenshots/01-home.png) | ![Web U-Boot 关于](docs/screenshots/02-about.png) |

---

## 二、支持设备与对应 `.fip` 文件

| 设备型号 | `.fip` 文件名 | 验证状态 |
|---|---|---|
| **Nokia XG-040G-MD (UBI)** | `PonForge-V1.2-bl31-uboot.fip` | ✅ **实机完整验证** |
| **Nokia XG-040G-TF (UBI)** | `PonForge-V1.2-nokia-xg-040g-tf-uboot.fip` | 同平台编译（未实机） |
| **FiberHome 烽火 HG5382A** | `PonForge-V1.2-fiberhome-hg5382a-uboot.fip` | 同平台编译（未实机） |
| **FiberHome 烽火 HG5585F (CT 电信)** | `PonForge-V1.2-fiberhome-hg5585f-ct-uboot.fip` | 同平台编译（未实机） |
| **FiberHome 烽火 HG5585F (CU 联通)** | `PonForge-V1.2-fiberhome-hg5585f-cu-uboot.fip` | 同平台编译（未实机） |
| **Gemtek 智易 XG2010G** | `PonForge-V1.2-gemtek-xg2010g-uboot.fip` | 同平台编译（未实机） |
| **Gemtek 智易 XR1710G** | `PonForge-V1.2-gemtek-xr1710g-uboot.fip` | 同平台编译（未实机） |
| **H3C 华三 HM2004-DU** | `PonForge-V1.2-h3c-hm2004-du-uboot.fip` | 同平台编译（未实机） |
| **Unionman 九联 UNG00A** | `PonForge-V1.2-unionman-ung00a-uboot.fip` | 同平台编译（未实机） |
| **ZNXT 兆能 ZN504XG-D** | `PonForge-V1.2-znxt-zn504xg-d-uboot.fip` | 同平台编译（未实机） |
| **ZNXT 兆能 ZN515XG-D** | `PonForge-V1.2-znxt-zn515xg-d-uboot.fip` | 同平台编译（未实机） |

---

## 三、核心特性与使用注意事项

- **默认恢复地址**：`http://192.168.1.1`（内置 DHCP 自动给电脑分配 IP，默认子网 `192.168.1.0/24`）。
- **网口限制（必读）**：U-Boot 阶段交换芯片尚未接管 2.5G 口，**有线必须接入 1G LAN 口**。
- **防变砖启动闸门**：联动系统 `oc_pending` 环境变量，若系统或超频测试挂死、未完成启动确认即断电，下次开机自动停留在本恢复界面并支持 1.0–1.3 GHz 回退。
- **独立安全升级**：日常升级系统固件无需重刷 U-Boot；仅首次迁移或更新 U-Boot 时通过 PonForge OS「系统 → 固件与 U-Boot 更新 → 独立升级」或 `PonForge Flash` 写入，自带固件结构检查与写后逐字节 SHA256 回读验证。
- **交流反馈**：QQ 群 `711079978`。
