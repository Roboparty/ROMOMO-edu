<a id="top"></a>

<div align="center">

# ROMOMO EDU 关节模组资料库

[![模组数量](https://img.shields.io/badge/Modules-4-1971c2?style=flat-square)](#关节模组)
[![官网模组产品页](https://img.shields.io/badge/Product-ROMOMO-0b7285?style=flat-square)](https://roboparty.com/romodynamics_actuator)
[![开源协议](https://img.shields.io/badge/License-CERN--OHL--W--2.0%20%26%20CC--BY--SA--4.0-2f9e44?style=flat-square)](LICENSES.md)

[English](README.md) · [快速上手](#快速上手) · [文档手册](#文档手册) · [下载](#下载) · [许可声明](#许可声明) · [社区交流](#community)

</div>

## 介绍

ROMOMO EDU 是 [RoboParty（萝博派对）](https://roboparty.com/romodynamics_actuator) 面向教学与科研的关节模组系列，支持 CAN FD 通信和 USB 串口调试。

> [!IMPORTANT]
> **本仓库是 ROMOMO EDU 关节模组的产品资料库，并非开源项目仓库。**

## 关节模组

| 型号 | 尺寸 / 重量 | 减速比 | 额定 / 峰值转速 | 额定 / 峰值扭矩 | 资料 |
|---|---|---:|---:|---:|---|
| [**EDU5552-2CV1.0**](modules/EDU5552/) | ∅55×52 mm · &lt;380 g | 36 | 153/189 rpm | 9/30 N·m | [规格书](modules/EDU5552/EDU5552-2C-Spec-V1.0.pdf) · [STEP](modules/EDU5552/EDU5552-2C-V1.0.STEP) · [硬件图纸](modules/EDU5552/EDU5552-2C-Hardware-Drawings.pdf) |
| [**EDU12055-2CV1.0**](modules/EDU12055/) | ∅120×55 mm · &lt;1420 g | 9 | 167/200 rpm | 40/120 N·m | [规格书](modules/EDU12055/EDU12055-2C-Spec-V1.0.pdf) · [STEP](modules/EDU12055/EDU12055-2C-V1.0.STEP) · [硬件图纸](modules/EDU12055/EDU12055-2C-Hardware-Drawings.pdf) |
| [**EDU5757-2CV1.0**](modules/EDU5757/) | ∅57×57 mm · &lt;416 g | 42 | 60/117 rpm | 9/30 N·m | [规格书](modules/EDU5757/EDU5757-2C-Spec-V1.0.pdf) · [STEP](modules/EDU5757/EDU5757-2C-V1.0.STEP) · [硬件图纸](modules/EDU5757-EDU5747-Hardware-Drawings.pdf) · [测试报告](modules/EDU5757/EDU5757-2C-Load-Test-Report-V1.0.zh-CN.xlsx) |
| [**EDU5747-2CV1.0**](modules/EDU5747/) | ∅57×47 mm · &lt;310 g | 10 | 330/410 rpm | 3/7 N·m | [规格书](modules/EDU5747/EDU5747-2C-Spec-V1.0.pdf) · [STEP](modules/EDU5747/EDU5747-2C-V1.0.STEP) · [硬件图纸](modules/EDU5757-EDU5747-Hardware-Drawings.pdf) |

> RMM 系列请参阅 [ROMOMO](https://github.com/Roboparty/ROMOMO)。

## 快速上手

下载 [RoboDrive 上位机](https://github.com/Roboparty/ROMOMO-GUI/releases)，按 [CAN FD](docs/Quick-Start-CAN-FD.zh-CN.pdf) 或 [USB 串口](docs/Quick-Start-Serial.zh-CN.pdf)连接指南接线并扫描模组。

## 文档手册

- [CAN FD 通信协议手册 V1.1](docs/CAN-FD-Protocol-Manual-V1.1.zh-CN.docx)
- [RMM / EDU 关节模组硬件介绍 V1.0](docs/RMM-EDU-Hardware-Introduction-V1.0.zh-CN.docx)
- [USB 串口连接指南](docs/Quick-Start-Serial.zh-CN.pdf)
- [CAN FD 连接指南](docs/Quick-Start-CAN-FD.zh-CN.pdf)
- [上位机使用手册 V1.1](docs/Host-Software-User-Manual-V1.1.zh-CN.docx)
- [固件升级故障排查](docs/Firmware-Upgrade-Troubleshooting.zh-CN.pdf)

## 下载

```bash
git clone https://github.com/Roboparty/ROMOMO-edu.git
```

## 许可声明


| 资料范围                              | 适用协议                                                            | 备注                               |
| --------------------------------- | --------------------------------------------------------------- | -------------------------------- |
| **硬件设计**（STEP 模型、技术图纸、规格书文件）      | [CERN-OHL-W-2.0](LICENSE)                                       | 完整范围见 [LICENSES.md](LICENSES.md) |
| **文档与测试资料**（README、图片、手册、测试报告与用例） | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | 完整范围见 [LICENSES.md](LICENSES.md) |
| **软件、固件与源代码**                     | `GPL-3.0-only`                                                  | 本仓库不包含代码，详见对应代码仓库声明              |


第三方及供应商文件保留原有许可条款。上述协议不授予商标、专利、隐私或肖像权，RoboParty、Roboto Origin 及相关产品标识仍受适用商标规则约束。

> **免责声明**：本仓库资料按现状提供，仅供参考、开发与测试使用。测试报告和测试用例不构成安全保证、性能保证或适用于特定用途的保证，使用前请结合实际硬件、软件版本与运行环境独立验证。

<a id="community"></a>

<h2 align="center">社区交流</h2>

<p align="center">
  <a href="https://roboparty.com"><img src="https://img.shields.io/badge/Website-RoboParty-2563EB?style=flat-square&labelColor=6B7280" alt="Website: RoboParty" height="24"></a>
  <a href="https://qm.qq.com/q/JqZNKhqNWK"><img src="https://img.shields.io/badge/QQ-546376843-12B7F5?style=flat-square&logo=tencentqq&logoColor=white" alt="QQ 群：546376843" height="24"></a>
  <a href="assets/wechat.png"><img src="https://img.shields.io/badge/WeChat-RoboParty-07C160?style=flat-square&logo=wechat&logoColor=white" alt="微信：RoboParty 交流群" height="24"></a>
  <a href="https://x.com/RoboParty_DEV"><img src="https://img.shields.io/badge/X-%40RoboParty_DEV-181818?style=flat-square&logo=x&logoColor=white" alt="X：@RoboParty_DEV" height="24"></a>
  <a href="https://discord.gg/DTcW6rR3Xa"><img src="https://img.shields.io/badge/Discord-roboparty-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord：roboparty" height="24"></a>
  <a href="https://t.me/RoboParty_channel1"><img src="https://img.shields.io/badge/Telegram-RoboParty-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram：RoboParty_channel1" height="24"></a>
  <a href="https://space.bilibili.com/3546938634930456"><img src="https://img.shields.io/badge/Bilibili-roboparty-FB7299?style=flat-square&logo=bilibili&logoColor=white" alt="哔哩哔哩：roboparty" height="24"></a>
</p>

<p align="center">

  <a href="LICENSES.md">CERN-OHL-W-2.0 &amp; CC BY-SA 4.0</a> &nbsp; · &nbsp; © <a href="https://roboparty.com">RoboParty</a> &nbsp; · &nbsp; <a href="#top">返回顶部</a>

</p>