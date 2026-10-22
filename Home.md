# PicoUart

**Six UARTs over one USB connection.**

PicoUart runs on Raspberry Pi Pico and Pico 2 boards. It exposes six USB CDC serial ports and a separate HID interface for bridge health and diagnostics. UART payloads travel over CDC; HID is for status and limited controls.

## Get Started

1. Choose the firmware for your board: [`pico` or `pico2` releases](https://github.com/djwinter29-oss/PicoUart/releases).
2. Flash the `.uf2` using BOOTSEL and the USB drive: [flashing instructions](https://github.com/djwinter29-oss/PicoUart/blob/main/docs/deployment/releasing.md#usb-drive-uf2).
3. Connect UART devices using the [pin map and wiring rules](https://github.com/djwinter29-oss/PicoUart/blob/main/docs/hardware-setup.md).

## Host Applications

| Application | Use |
| --- | --- |
| [Python](https://github.com/djwinter29-oss/PicoUart/blob/main/host/python/README.md) | CLI, Python API, and local dashboard |
| [.NET](https://github.com/djwinter29-oss/PicoUart/blob/main/host/dotnet/README.md) | CLI and local dashboard |
| [WebHID](https://github.com/djwinter29-oss/PicoUart/blob/main/host/webhid/README.md) | Browser dashboard in desktop Chrome or Edge |

Host tools report bridge diagnostics; they do not capture UART payloads or replace your serial terminal or test runner.

## Hardware Compatibility

- [Pico W and Pico 2 W](https://github.com/djwinter29-oss/PicoUart/blob/main/docs/hardware-setup.md#wireless-boards) require board-specific builds. Wi-Fi and Bluetooth are not enabled.
- [PicoUART6 carrier](https://github.com/djwinter29-oss/PicoUart/blob/main/docs/hardware-setup.md#picouart6-carrier-compatibility) has matching default UART TX/RX pins. Carrier LEDs and USB-to-I2C are not supported; keep RTS/CTS disabled.
- Use 3.3 V UART logic and share ground. PIO UART ports support 8N1 only.

Successful builds do not qualify physical behavior. See the HIL test plan and recorded results below.

## Development and Testing

- [Firmware build and configuration](https://github.com/djwinter29-oss/PicoUart/blob/main/firmware/build-and-config.md)
- [Host tools development](https://github.com/djwinter29-oss/PicoUart/blob/main/docs/development/host-tools.md)
- [Automated and hardware test index](https://github.com/djwinter29-oss/PicoUart/blob/main/docs/tests/README.md)
- [HIL fixture setup](https://github.com/djwinter29-oss/PicoUart/blob/main/docs/tests/hil-fixture-setup.md)
- [HIL test plan](https://github.com/djwinter29-oss/PicoUart/blob/main/docs/tests/hil-fixture-test-plan.md)
- [Historical test records and limitations](https://github.com/djwinter29-oss/PicoUart/blob/main/docs/tests/records/README.md)

## Design and Release

- [System architecture and core ownership](https://github.com/djwinter29-oss/PicoUart/blob/main/docs/design/architecture.md)
- [CDC/HID report reference](https://github.com/djwinter29-oss/PicoUart/blob/main/docs/design/usb/hid-report-reference.md)
- [UART subsystem designs](https://github.com/djwinter29-oss/PicoUart/blob/main/docs/design/uart/README.md)
- [Release process and qualification gates](https://github.com/djwinter29-oss/PicoUart/blob/main/docs/deployment/releasing.md)
- [Security policy](https://github.com/djwinter29-oss/PicoUart/blob/main/SECURITY.md)

Hardware qualification applies only to the tested artifacts and recorded conditions.