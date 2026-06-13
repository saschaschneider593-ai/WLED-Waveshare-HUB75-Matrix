WLED-MM for Waveshare ESP32-S3 RGB Matrix Board

Custom WLED-MM build for the Waveshare ESP32-S3 RGB Matrix board with 64x64 HUB75/HUB75E RGB LED matrix panels.

Hardware

Tested with:

Waveshare ESP32-S3 RGB Matrix board
ESP32-S3-N32R16
32 MB flash
16 MB PSRAM
64x64 RGB HUB75/HUB75E panel
1/32 scan / 32scan panel
5 V power supply
What this build changes

This build adds a custom PlatformIO environment:

[env:waveshare_hub75_wifi]

Main changes:

ESP32-S3 board target
OPI PSRAM / OPI memory configuration
32 MB flash support
Waveshare HUB75 pinout
Default LED type set to Hub75Matrix 64x64
Default chain length set to 1
Ready-to-flash merged firmware binary included
Ready-to-flash firmware

The ready firmware file is:

waveshare_wled_full.bin

Flash address:

0x0

Example flash command:

python -m esptool --chip esp32s3 --port COM5 --baud 460800 write-flash 0x0 waveshare_wled_full.bin

Replace COM5 with your actual COM port.

First setup

After flashing, WLED starts an access point:

SSID: WLED-Matrix
Password: wled1234

Open in browser:

http://4.3.2.1

Then configure your Wi-Fi network.

Recommended WLED settings

LED Preferences should show:

LED output: Hub75Matrix 64x64
Chain Length: 1
Total LEDs: 4096

2D setup:

Panel dimensions: 64 x 64
Horizontal panels: 1
Vertical panels: 1
Matrix dimensions: 64 x 64 = 4096
Notes

This is based on WLED-MM / MoonModules and only adds support for the Waveshare ESP32-S3 RGB Matrix board setup.

Original project:

https://github.com/MoonModules/WLED-MM