![IoT Liberator](./local.svg)

**Control Xiaomi appliances locally with Matter.** The ESP32 firmware connects a purifier or robot vacuum to your home over Wi-Fi. You can keep the original motor controller. On the 3H, an optional Rust application also controls the fan, sensors and display.

[**See Matter features by model**](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/blob/main/docs/MATTER_FEATURES.md) · [ESP32 downloads](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/releases) · [♡ Sponsor development](https://github.com/sponsors/d3vi1)

## Which firmware fits my appliance?

| Appliance | Matter controls and readings | Controller firmware |
| --- | --- | --- |
| [Mi Air Purifier 3H](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/blob/main/docs/BUILDING.md) | Power, fan speed and mode, PM2.5, air quality, temperature, humidity, filter condition and operating state | Keep the original STM32 firmware or use [Xiaomi STM32 Embassy](https://github.com/IoT-Liberator/Xiaomi-STM32-Embassy/releases) for additional panel features. Continuous AutoCurve control runs in simulation only. |
| [Mi Robot Vacuum-Mop Essential · MJSTG1](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/blob/main/robot/docs/RVC_MAPPING.md) | Start, stop, pause, resume, return to dock, locate, select a cleaning route and suction level, read battery and fault state | Keep the original Amicro firmware |
| [Elite, 4, 4 Pro and Smartmi](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/blob/main/docs/PRODUCTS.md) | Model-specific ESP32 candidates with purifier controls and sensor reporting | The accompanying STM32/GD32 images run in Renode only |

Earlier firmware has run on physical 3H purifiers and an assembled MJSTG1. The Matter firmware for the four additional purifier profiles has simulator coverage only. On the 4 Pro, only the XDUMPER backup has run on hardware. Check the release notes for the exact build and use the [OTA package guide](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/blob/main/docs/OTA.md) to match the model and the installed firmware.

Standard controls appear according to the Matter controller's capabilities. Advanced settings such as the purifier's child lock and display brightness use a vendor cluster. A setting available in Xiaomi Home may have no equivalent in your Matter app.

## Back up the ESP32

[XDUMPER](https://github.com/IoT-Liberator/Xiaomi-ESP32-XDUMPER) runs from RAM for one boot. Choose the Xiaomi OTA package for compatible stock firmware or the signed companion matching your installed Matter version. The next boot returns to the previous firmware.

**Installation overwrites the inactive application slot.** The backup captures the full flash after slot replacement and saves the readable eFuse registers separately. The authenticated Bluetooth LE transfer goes directly to your computer. Each of two 3H units and an MJSTG1 produced a verified 4 MiB snapshot and 124 bytes of eFuse readback in the Matter backup trials. The Xiaomi package from XDUMPER 0.9.2 produced the same on one Smart Air Purifier 4 Pro running Xiaomi firmware 2.2.10, which then restarted on that firmware.

[Prepare the backup client](https://github.com/IoT-Liberator/Xiaomi-ESP32-XDUMPER/blob/main/docs/BACKUP.md) · [Read about the hardware tests](https://github.com/IoT-Liberator/Xiaomi-ESP32-XDUMPER#tested-on-appliances)

## Get involved

- [Build the ESP32 firmware](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter) or [run a virtual purifier](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/blob/main/sim/e2e/README.md).
- [Explore the controller hardware, drivers and simulation](https://github.com/IoT-Liberator/Xiaomi-STM32-Embassy/blob/main/docs/README.md).
- Report problems with [Matter or Wi-Fi](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/issues), [purifier controllers](https://github.com/IoT-Liberator/Xiaomi-STM32-Embassy/issues) or [backups](https://github.com/IoT-Liberator/Xiaomi-ESP32-XDUMPER/issues). Include the model, version and steps. Keep credentials, backups and identifiers private.
- [Sponsor @d3vi1](https://github.com/sponsors/d3vi1) to help fund test hardware, compatibility work and documentation.

Independent community project using development attestation. These builds are uncertified. IoT Liberator is independent of Xiaomi and the Connectivity Standards Alliance.
