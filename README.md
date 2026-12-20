# IoT Liberator community

IoT Liberator develops open-source firmware and tools for appliances you already own. This repository hosts our [public organization profile](https://github.com/IoT-Liberator) and the community guidelines shared across our projects.

## Where to contribute

| Area | Start here |
| --- | --- |
| Matter, Wi-Fi and ESP32 firmware for air purifiers and robot vacuums | [Xiaomi ESP32 Matter](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter) |
| Air purifier controllers, Rust and Renode simulation | [Xiaomi STM32 Embassy](https://github.com/IoT-Liberator/Xiaomi-STM32-Embassy) |
| One-boot ESP32 flash and eFuse backups over authenticated Bluetooth LE | [Xiaomi ESP32 XDUMPER](https://github.com/IoT-Liberator/Xiaomi-ESP32-XDUMPER) |
| A broken link, unclear instructions or a suggested change to the organization profile | [Open a community issue](https://github.com/IoT-Liberator/.github/issues/new/choose) |

[Compare Matter features by model](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/blob/main/docs/MATTER_FEATURES.md) for standard controls, vendor settings, hardware requirements and functions still missing. The [controller project](https://github.com/IoT-Liberator/Xiaomi-STM32-Embassy/blob/main/docs/README.md) maintains its own hardware and driver documentation.

**Back up before you switch.** [XDUMPER](https://github.com/IoT-Liberator/Xiaomi-ESP32-XDUMPER#how-one-boot-is-enough) runs from RAM for one boot. It returns to the previous Xiaomi or Matter firmware after the backup. Installation replaces the inactive application slot. The snapshot includes the full flash after replacement and a separate file for the readable eFuse registers.

Read the [contribution guide](CONTRIBUTING.md) and [code of conduct](CODE_OF_CONDUCT.md) before posting. For sensitive reports, follow the [security policy](SECURITY.md).

## Editing the community pages

- Edit [the profile](profile/README.md) or [its banner](profile/local.svg) to change what visitors see on the organization page.
- Edit the [issue templates](.github/ISSUE_TEMPLATE/) or [pull request template](.github/PULL_REQUEST_TEMPLATE.md) to change the defaults for projects without their own templates. Each firmware project maintains its own templates.
- The [funding file](.github/FUNDING.yml) points to [@d3vi1 on GitHub Sponsors](https://github.com/sponsors/d3vi1). Sponsorship helps fund test hardware, compatibility testing and documentation.

## License

The contents of this repository, including the banner, are available under the [Apache License 2.0](LICENSE).
