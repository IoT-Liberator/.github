![IoT Liberator](./local.svg)

**IoT Liberator builds open-source firmware and tools for appliances you already own.** Our community adds Matter over Wi-Fi so you can control them on your local network.

On the **Xiaomi Mi Air Purifier 3H**, you can set the fan speed, check PM2.5 levels and see how much filter life remains from a Matter controller. You can keep the original motor controller firmware.

[**♡ Sponsor development**](https://github.com/sponsors/d3vi1) · [Explore the code](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter) · [Read the guides](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/blob/main/docs/README.md)

Sponsorship goes to **@d3vi1**, the project maintainer. It helps us buy test hardware, check compatibility across revisions, run regression tests and keep the guides up to date.

## What works today

| Appliance | Tested on hardware | Still in development |
| --- | --- | --- |
| Mi Air Purifier 3H | [Real purifiers](https://github.com/IoT-Liberator/Xiaomi-STM32-Embassy/blob/main/docs/rust-rewrite/PROGRESS.md) have run both community firmware images together. | Some [Matter features](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/blob/main/docs/MATTER_FEATURES.md), including scheduling, still need on-device verification. |
| Mi Robot Vacuum-Mop Essential | [One assembled robot](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/blob/main/robot/README.md) paired, cleaned, paused and resumed. | Docking tests used a simulator. The test unit reported a charging fault. |

**Release status** · These are development builds. A demo, bench test or simulation covers a specific setup. Check [ESP32 releases](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/releases) and [STM32 releases](https://github.com/IoT-Liberator/Xiaomi-STM32-Embassy/releases) for published builds.

## Before you switch firmware

[**XDUMPER**](https://github.com/IoT-Liberator/Xiaomi-ESP32-XDUMPER) backs up the ESP32 in your purifier or robot vacuum without opening the case. It arrives over the air and runs entirely in RAM. That leaves its update slot free for a verified copy of the original Xiaomi firmware.

One boot is enough. XDUMPER sends the backup straight to your computer over authenticated Bluetooth LE. When the appliance restarts, it runs Xiaomi firmware again.

**Three appliances, three verified backups.** We backed up two Mi Air Purifier 3H units and one Mi Robot Vacuum-Mop Essential. Each 4 MiB backup matched the SHA-256 digest calculated by the appliance.

[Read the backup guide](https://github.com/IoT-Liberator/Xiaomi-ESP32-XDUMPER/blob/main/docs/BACKUP.md) · [See the hardware results](https://github.com/IoT-Liberator/Xiaomi-ESP32-XDUMPER#tested-on-three-appliances)

## Choose a starting point

- **Add Matter** with [Xiaomi ESP32 Matter](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter). The [purifier](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/blob/main/docs/BUILDING.md) and [robot](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/blob/main/robot/README.md) use different builds.
- **Explore the 3H controls** with [Xiaomi STM32 Embassy](https://github.com/IoT-Liberator/Xiaomi-STM32-Embassy). This optional Rust firmware runs the fan, sensors, buttons and display.
- **Try it without hardware** by [running a virtual 3H](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/blob/main/sim/e2e/README.md). Both processors run together in simulation.

## Help us reproduce a problem

Open an issue for [Matter or Wi-Fi](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/issues), [3H hardware controls](https://github.com/IoT-Liberator/Xiaomi-STM32-Embassy/issues) or [XDUMPER backups](https://github.com/IoT-Liberator/Xiaomi-ESP32-XDUMPER/issues). Include the model, firmware version, steps and what you observed. Remove personal and device data first. Keep flash backups and credentials private.

---

Independent community project. These builds are uncertified and have no affiliation with Xiaomi or the Connectivity Standards Alliance.
