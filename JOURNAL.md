---
title: "Devboard"
github: "https://github.com/poggersv2/devboard"
description: "my own very cool devboard with an ESP32-S3-WROOM-1 module"
created_at: "2026-12-09"
total_time: "2h 12m"
---

# December 9, 2026: Get started on the schematic
<!-- fabricate:entry 5579 -->

## Overview & MCU Selection
Today, I started on the schematic of my devboard. I chose the **ESP32-S3-WROOM-1** because it has native USB support without the need for a USB to UART IC, along with expandable PSRAM.

## Schematic
![ESP32-S3 Devboard Schematic](https://fabricate.hackclub-assets.com/b834da9426f641800cd46046dbca29b49bc0758701fb8c45d3a06adcc068a864/image-png/image.png)

## References
I referenced a couple of different YouTube tutorials in my design:
1. [ESP32-S3 Schematic Tutorial Playlist](https://www.youtube.com/watch?v=S_p0YV-JlfU&list=PLXvLToQzgzdehgGIB_mJdwagVTa91w8_s)
2. [Tutorial Video 2](https://www.youtube.com/watch?v=EdEwRXiQsfc&t=411s)
3. [Tutorial Video 3](https://www.youtube.com/watch?v=enlcWor7sPM&t=325s)

And of course, I also used Espressif's own documentation:
* [ESP32-S3-DevKitC-1 Hardware Reference](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide_v1.1.html#hardware-reference)

## Challenges
One thing I found difficult was finding parts on LCSC. Many listings either had low stock, confusing footprint naming, or multiple different variants (like capacitors and resistors with different tolerances or package sizes). Checking datasheets and cross-referencing footprints took **WAY** longer than expected because there where so many options to choose from.

**Total time spent: 2h 12m**
