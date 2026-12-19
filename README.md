<a id="top"></a>

<div align="center">

# ROMOMO EDU Joint Modules

[![Modules](https://img.shields.io/badge/Modules-4-1971c2?style=flat-square)](#joint-modules)
[![Product Page](https://img.shields.io/badge/Product-ROMOMO-0b7285?style=flat-square)](https://roboparty.com/romodynamics_actuator)
[![License](https://img.shields.io/badge/License-CERN--OHL--W--2.0%20%26%20CC--BY--SA--4.0-2f9e44?style=flat-square)](LICENSES.md)

[中文说明](README.zh-CN.md) · [Quick Start](#quick-start) · [Documentation](#documentation) · [Download](#download) · [License](#license) · [Community](#community)

</div>

## Introduction

ROMOMO EDU is a series of joint modules from [RoboParty](https://roboparty.com/romodynamics_actuator) for teaching and research. All four models support CAN FD communication and debugging over USB serial.

> [!IMPORTANT]
> **This repository is a product resource library for ROMOMO EDU joint modules, not an open-source project.**

## Joint Modules

| Model | Dimensions / Weight | Gear Ratio | Rated / Peak Speed | Rated / Peak Torque | Resources |
|---|---|---:|---:|---:|---|
| [**EDU5552-2CV1.0**](modules/EDU5552/) | ∅55×52 mm · &lt;380 g | 36 | 153/189 rpm | 9/30 N·m | [Spec](modules/EDU5552/EDU5552-2C-Spec-V1.0.pdf) · [STEP](modules/EDU5552/EDU5552-2C-V1.0.STEP) · [Hardware drawings](modules/EDU5552/EDU5552-2C-Hardware-Drawings.pdf) |
| [**EDU12055-2CV1.0**](modules/EDU12055/) | ∅120×55 mm · &lt;1420 g | 9 | 167/200 rpm | 40/120 N·m | [Spec](modules/EDU12055/EDU12055-2C-Spec-V1.0.pdf) · [STEP](modules/EDU12055/EDU12055-2C-V1.0.STEP) · [Hardware drawings](modules/EDU12055/EDU12055-2C-Hardware-Drawings.pdf) |
| [**EDU5757-2CV1.0**](modules/EDU5757/) | ∅57×57 mm · &lt;416 g | 42 | 60/117 rpm | 9/30 N·m | [Spec](modules/EDU5757/EDU5757-2C-Spec-V1.0.pdf) · [STEP](modules/EDU5757/EDU5757-2C-V1.0.STEP) · [Hardware drawings](modules/EDU5757-EDU5747-Hardware-Drawings.pdf) · [Test report](modules/EDU5757/EDU5757-2C-Load-Test-Report-V1.0.en.xlsx) |
| [**EDU5747-2CV1.0**](modules/EDU5747/) | ∅57×47 mm · &lt;310 g | 10 | 330/410 rpm | 3/7 N·m | [Spec](modules/EDU5747/EDU5747-2C-Spec-V1.0.pdf) · [STEP](modules/EDU5747/EDU5747-2C-V1.0.STEP) · [Hardware drawings](modules/EDU5757-EDU5747-Hardware-Drawings.pdf) |

> For RMM series joint modules, see [ROMOMO](https://github.com/Roboparty/ROMOMO).

## Quick Start

Download the [RoboDrive host software](https://github.com/Roboparty/ROMOMO-GUI/releases). Follow the [CAN FD connection guide](docs/Quick-Start-CAN-FD.en.pdf) or the [USB serial connection guide](docs/Quick-Start-Serial.en.pdf) to connect your joint modules, then scan for them in RoboDrive.

## Documentation

- [CAN FD Protocol Manual V1.1](docs/CAN-FD-Protocol-Manual-V1.1.en.docx)
- [USB Serial Connection Guide](docs/Quick-Start-Serial.en.pdf)
- [CAN FD Connection Guide](docs/Quick-Start-CAN-FD.en.pdf)
- [Host Software User Manual V1.1](docs/Host-Software-User-Manual-V1.1.en.docx)
- [Firmware Upgrade Troubleshooting](docs/Firmware-Upgrade-Troubleshooting.en.pdf)

## Download

```bash
git clone https://github.com/Roboparty/ROMOMO-edu.git
```

## License

| Material Scope | License | Notes |
|---|---|---|
| **Hardware designs** (STEP models, technical drawings, spec sheets) | [CERN-OHL-W-2.0](LICENSE) | Full mapping in [LICENSES.md](LICENSES.md) |
| **Documentation & test materials** (READMEs, images, manuals, test reports and cases) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | Full mapping in [LICENSES.md](LICENSES.md) |
| **Software, firmware & source code** | `GPL-3.0-only` | No code in this repository; see the license notice of each code repository |

Third-party and vendor-supplied files retain their original terms. These licenses do not grant trademark, patent, privacy, or publicity rights; RoboParty, Roboto Origin, and related marks remain subject to applicable trademark rules.

> **Disclaimer:** Materials in this repository are provided as-is for reference, development, and testing only. Test reports and test cases do not constitute safety, performance, or fitness-for-purpose guarantees. Independently validate against your actual hardware, software versions, and operating environment before use.

<a id="community"></a>

## Community

<p align="center">
  <a href="https://roboparty.com"><img src="https://img.shields.io/badge/Website-RoboParty-2563EB?style=flat-square&labelColor=6B7280" alt="Website: RoboParty" height="24"></a>
  <a href="https://qm.qq.com/q/JqZNKhqNWK"><img src="https://img.shields.io/badge/QQ-546376843-12B7F5?style=flat-square&logo=tencentqq&logoColor=white" alt="QQ group 546376843" height="24"></a>
  <a href="assets/wechat.png"><img src="https://img.shields.io/badge/WeChat-RoboParty-07C160?style=flat-square&logo=wechat&logoColor=white" alt="WeChat: RoboParty community QR code" height="24"></a>
  <a href="https://x.com/RoboParty_DEV"><img src="https://img.shields.io/badge/X-%40RoboParty_DEV-181818?style=flat-square&logo=x&logoColor=white" alt="X: @RoboParty_DEV" height="24"></a>
  <a href="https://discord.gg/DTcW6rR3Xa"><img src="https://img.shields.io/badge/Discord-roboparty-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord: roboparty" height="24"></a>
  <a href="https://t.me/RoboParty_channel1"><img src="https://img.shields.io/badge/Telegram-RoboParty-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram: RoboParty_channel1" height="24"></a>
  <a href="https://space.bilibili.com/3546938634930456"><img src="https://img.shields.io/badge/Bilibili-roboparty-FB7299?style=flat-square&logo=bilibili&logoColor=white" alt="Bilibili: roboparty" height="24"></a>
</p>

<p align="center">
  <a href="LICENSES.md">CERN-OHL-W-2.0 &amp; CC BY-SA 4.0</a> &nbsp; · &nbsp; © <a href="https://roboparty.com">RoboParty</a> &nbsp; · &nbsp; <a href="#top">Back to top</a>
</p>
