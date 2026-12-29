# Guition ESP32-2432S024C (2.4-inch capacitive touch "CYD")

- [Board Wishlist Link](https://tessera-maxgramser.on-forge.com/wishlist/74)
- [https://www.guition.com/esp32-display-module/esp32-development-board-screen](https://www.guition.com/esp32-display-module/esp32-development-board-screen)
- [Spec Sheet](./ESP32-2432S024%20Specifications-EN_1776484013101.pdf)

ESP32-D0WD-V3 rev 3.1 (4 MB flash, no PSRAM), ILI9341 240x320 SPI display, CST820 capacitive touch over I2C.

## Pinout from board silkscreen/spec (Guition ESP32-2432S024C)

- Display SPI (HSPI): CLK GPIO14, MOSI GPIO13, MISO GPIO12, CS GPIO15, DC GPIO2 (no RESET pin)
- Backlight LEDC PWM: GPIO27 (1000 Hz)
- Touch I2C: SDA GPIO33, SCL GPIO32 (400 kHz); CST820 at 0x15, reset GPIO25 (50 ms polling; INT GPIO21 omitted)
- RGB LED (common anode, active-low): R GPIO4, G GPIO16, B GPIO17
- Standby key: BOOT button (GPIO0)

## Verified on glass with work/panel.yaml (ESPHome 2026.11.1)

- Chip: ESP32 rev3.1, 4 MB flash, 0 KB PSRAM
- I2C scan: 0x15 (CST820)
- Display: ILI9341 240x320, BGR, invert_colors: false, 40 MHz — R/G/B match, readable, fills edges, no flicker
- Touch: CST820 did not fire with interrupt_pin: GPIO21; 50 ms I2C polling, no mirror/swap transforms
- Touch calibration: raw range pinned to 240x320 (portrait native). LVGL's hardware rotation 90 makes ESPHome's `cst816` pick 320x240 raw limits otherwise, which stretched X and made taps land below the finger. Verified on glass with `work/touch_offset.yaml`: all five landscape test points land where tapped.

## Tessera Links

- [Website](https://tessera-maxgramser.on-forge.com/)
- [GitHub](https://github.com/MaxGramser/homeassistant_espscreen)
