# WLED-MM Waveshare ESP32-S3 HUB75 Matrix Build

Custom WLED-MM firmware build for the **Waveshare ESP32-S3 RGB Matrix board** with **64×64 HUB75/HUB75E RGB LED matrix panels**.

This repository contains a working WLED-MM build configuration, Waveshare HUB75 pinout support and a ready-to-flash firmware binary.

---

## Supported Hardware

Tested setup:

| Part       | Description                         |
| ---------- | ----------------------------------- |
| Controller | Waveshare ESP32-S3 RGB Matrix Board |
| MCU        | ESP32-S3-N32R16                     |
| Flash      | 32 MB                               |
| PSRAM      | 16 MB                               |
| Display    | 64×64 RGB HUB75 / HUB75E LED Matrix |
| Scan rate  | 1/32 scan / 32scan                  |
| Voltage    | 5 V                                 |

---

## Ready-to-Flash Firmware

The ready-to-flash firmware file is available in the **Releases** section.

File name:

```text
waveshare_wled_full.bin
```

Flash address:

```text
0x0
```

Example flash command:

```cmd
python -m esptool --chip esp32s3 --port COM5 --baud 460800 write-flash 0x0 waveshare_wled_full.bin
```

Replace `COM5` with your actual COM port.

---

## First Start / Access Point

After flashing, the board starts its own WLED access point:

```text
SSID: WLED-Matrix
Password: wled1234
```

Open this address in your browser:

```text
http://4.3.2.1
```

After that, configure your normal Wi-Fi network in WLED.

---

## Default LED Configuration

This build is configured for one 64×64 HUB75 matrix panel.

Expected LED Preferences:

```text
LED output: Hub75Matrix 64x64
Chain Length: 1
Total LEDs: 4096
```

Recommended 2D setup:

```text
Strip or panel: 2D Matrix
Panel dimensions: 64 x 64
Horizontal panels: 1
Vertical panels: 1
Matrix dimensions: 64 x 64 = 4096
```

---

## What Was Changed

This build adds a custom PlatformIO environment:

```ini
[env:waveshare_hub75_wifi]
```

Main changes:

* Added Waveshare ESP32-S3 RGB Matrix board build environment
* Set board target to `esp32-s3-devkitc-1`
* Enabled 32 MB flash support
* Enabled OPI PSRAM / OPI memory configuration
* Added Waveshare HUB75 pinout
* Set default LED type to `Hub75Matrix 64x64`
* Set default HUB75 chain length to `1`
* Included merged ready-to-flash firmware binary

---

## Waveshare HUB75 Pinout

The build uses the following HUB75 pin mapping:

| Signal | GPIO |
| ------ | ---: |
| R1     |    4 |
| G1     |    5 |
| B1     |    6 |
| R2     |    7 |
| G2     |   15 |
| B2     |   16 |
| A      |   18 |
| B      |    8 |
| C      |    3 |
| D      |   42 |
| E      |    9 |
| LAT    |   40 |
| OE     |    2 |
| CLK    |   41 |

Additional HUB75 options:

```cpp
mxconfig.clkphase = false;
mxconfig.driver = HUB75_I2S_CFG::SHIFTREG;
```

---

## Build from Source

To build the firmware yourself, use PlatformIO:

```cmd
platformio run -e waveshare_hub75_wifi
```

The regular firmware output will be created here:

```text
.pio/build/waveshare_hub75_wifi/firmware.bin
```

The included `waveshare_wled_full.bin` is a merged binary intended to be flashed at address `0x0`.

---

## Notes

* This firmware is intended for **64×64 HUB75/HUB75E panels**.
* It is not intended for WS281x LED strips.
* Outdoor or special-scan HUB75 panels may need additional changes.
* Use a proper 5 V power supply for the LED panel.
* If WLED effects work but images or GIFs look wrong, check the 2D setup and make sure the matrix is set to `64 x 64`.

---

## Credits

This project is based on **WLED-MM / MoonModules**.

Original project:

```text
https://github.com/MoonModules/WLED-MM
```

WLED-MM is based on WLED and adds additional matrix, audio-reactive and advanced features.

---

## License

This repository keeps the original WLED-MM license files. Check the included license information for details.
