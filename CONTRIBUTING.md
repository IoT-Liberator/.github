# Contributing to IoT Liberator

Pick the repository that owns the behavior you want to change.

- [ESP32](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter) handles Wi-Fi and Matter. Start with the [developer guide](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/blob/main/docs/DEVELOPER_GUIDE.md).
- [STM32](https://github.com/IoT-Liberator/Xiaomi-STM32-Embassy) covers the optional 3H controller firmware and four additional Renode targets. Start with the [Rust workspace](https://github.com/IoT-Liberator/Xiaomi-STM32-Embassy/blob/main/mcu/README.md).
- [XDUMPER](https://github.com/IoT-Liberator/Xiaomi-ESP32-XDUMPER) includes the one-boot backup firmware and the [Bluetooth LE client](https://github.com/IoT-Liberator/Xiaomi-ESP32-XDUMPER/blob/main/docs/BACKUP.md).

## Report a problem

Choose [ESP32](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/issues), [STM32](https://github.com/IoT-Liberator/Xiaomi-STM32-Embassy/issues) or [XDUMPER](https://github.com/IoT-Liberator/Xiaomi-ESP32-XDUMPER/issues). If the problem spans projects, open one issue and include all affected versions.

Describe the model, build or commit, test environment, steps, expected result and actual result. Say whether you used a simulation, a bench setup or an assembled appliance. For a documentation issue, link to the confusing step and suggest wording.

Keep device identifiers, network details, pairing codes and credentials private. Never upload a firmware dump. For security concerns, follow the [security policy](https://github.com/IoT-Liberator/.github/blob/main/SECURITY.md).

## Propose a change

Keep the pull request focused. Describe what changed and how you tested it. For a bug fix, include a regression test when possible. A useful first contribution is to follow a guide from a clean checkout and fix the first missing step.

You can work without hardware. Try the [purifier simulation](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/blob/main/sim/e2e/README.md) or run `cargo xtask test --locked` from the STM32 repository's `mcu/` directory. Include skipped tests and anything you could not verify on hardware in your report.
