# Security policy

## Report a security concern privately

Please keep security details out of public issues, discussions and pull requests. In the affected repository, open **Security → Advisories** and choose **Report a vulnerability** if available.

- [ESP32 advisories](https://github.com/IoT-Liberator/Xiaomi-ESP32-Matter/security/advisories) for Matter, Wi-Fi and the ESP32 firmware.
- [STM32 advisories](https://github.com/IoT-Liberator/Xiaomi-STM32-Embassy/security/advisories) for purifier controllers and their firmware.
- [XDUMPER advisories](https://github.com/IoT-Liberator/Xiaomi-ESP32-XDUMPER/security/advisories) for the temporary backup firmware and BLE client.

If several projects are involved, send one report and name the affected repositories.

**If the private reporting button is missing**, open an issue titled “Request for a private security contact” containing only “How can I reach a maintainer privately?” Wait for a private channel before sharing any details.

## What to include in a private report

- The affected model, firmware version or commit and build configuration. Include the companion firmware revision if relevant.
- What you observed, the expected behavior and the potential impact.
- Whether you observed it in a host test, a simulator, a bench setup or an assembled appliance. A short, redacted excerpt can help.

Keep keys, credentials, pairing codes, network details, unique device identifiers and raw firmware dumps out of the report. There is no need to repeat a potentially unsafe test on a physical appliance.

## Versions and disclosure

All three projects are under active development. Please identify the exact revision you tested, even if it predates the current default branch. We do not guarantee fixes for older builds or a specific response time.

Please coordinate public disclosure with the maintainers so they can assess the impact and prepare guidance for affected users.
