# pivolmoney

A Raspberry Pi Pico touchscreen panel. It sends Windows media keys over USB and shows the volume of each running audio app.

<!-- TODO(owner): add photo/screenshot/GIF -->

## What it does and why

The Pico appears to Windows as a USB HID media-control device, so Play/Pause, Next, Previous and Mute work without a driver. A Windows script sends the list of audio apps and their icons to the Pico over USB serial. The Pico draws that list on a 480x320 touchscreen and updates it as levels change.

Per-app volume is read-only for now. The Pico sends volume and mute requests to the PC, but the PC script does not apply them yet. See [Status and known limitations](#status-and-known-limitations).

## Features

- USB HID consumer-control device with four controls: Mute, Play/Pause, Next Track and Previous Track.
- Touchscreen buttons for Prev, Play, Next and Mute, with on-screen highlight.
- App list with 48x48 icons from the PC, sent as RGB565 pixel data.
- Per-app volume and mute state. The PC checks the audio sessions every second and sends only the changes.
- Rotary encoder input on the Pico for the selected app's level.
- Backlight brightness on a PWM pin.
- The UI starts when you press the BOOTSEL button.
- Device log written to `device.log` on the Pico.

## Hardware

Parts:

- Raspberry Pi Pico. TODO(owner): state the board revision used (Pico or Pico 2 / RP2350).
- ILI9488 480x320 SPI LCD with an FT6236 capacitive touch controller (I2C).
- Rotary encoder with a push switch.
- A Windows PC with a USB port.

Wiring. Pin numbers come from `pico/new_code/core/config.py`.

| Signal | Pico GPIO | Code constant | Notes |
|---|---|---|---|
| LCD SCK | GP18 | `PIN_SPI_SCK` | SPI0 clock. LCD header pin 7 |
| LCD MOSI | GP19 | `PIN_SPI_MOSI` | SPI0 TX. LCD header pin 6 |
| LCD MISO | GP16 | `PIN_SPI_MISO` | SPI0 RX. LCD header pin 9 |
| LCD CS | GP17 | `PIN_CS` | LCD header pin 3 |
| LCD DC | GP20 | `PIN_DC` | Data/command. LCD header pin 5 |
| LCD RST | GP21 | `PIN_RST` | Reset. LCD header pin 4 |
| LCD backlight | GP22 | `PIN_LED` | PWM brightness. LCD header pin 8 |
| Touch SDA | GP4 | `PIN_TOUCH_SDA` | I2C0 data |
| Touch SCL | GP5 | `PIN_TOUCH_SCL` | I2C0 clock |
| Touch RST | GP7 | `PIN_TOUCH_RST` | Touch controller reset |
| Touch INT | GP6 | `PIN_TOUCH_INT` | Defined but not used. Touch is polled |
| Encoder CLK | GP14 | `PIN_ROT_CLK` | Internal pull-up. Common pin to GND |
| Encoder DT | GP15 | `PIN_ROT_DT` | Internal pull-up. Common pin to GND |
| Encoder SW | GP13 | `PIN_ROT_SW` | Internal pull-up. Common pin to GND |

TODO(owner): document the supply voltage and power wiring for the LCD and touch module.

<!-- TODO(owner): add wiring photo -->

Host component. The Windows side is in `pc/`:

- `pc/volume_monitor.py` reads the audio sessions with pycaw, talks to the Pico over pyserial, and handles the protocol.
- `pc/icon_handler.py` gets each app's icon with the Win32 API, converts it to RGB565 with Pillow, and sends it to the Pico.

## How it works

- The PC script finds the Pico's serial port by its "Board in FS mode" description. If that match fails, it uses COM7.
- The Pico sends a request for the app list. The PC replies with the config, then one icon per app, then `init_complete`. Each icon is sent as base64 and decodes to 4608 bytes (48 x 48 pixels, 2 bytes each, RGB565).
- The Pico checks each icon's size, then replies `icon_parsed` and `ready_for_icon`. Once every expected icon has arrived, the Pico switches from the simple media screen to the full UI.
- After that, the PC sends `app_changes` when apps start, stop, or change level or mute state.
- Media keys go out as HID reports. The consumer-control report has one bit per control. Each press sends a report with the bit set, holds it for 100 ms, then sends an all-zero release report.

## Setup

### PC (Windows)

Run these from the repo root in a Command Prompt:

```bat
python -m venv .venv
.venv\Scripts\activate
pip install -r pc\requirements.txt
python pc\volume_monitor.py
```

### Pico

1. Flash the Pico with a MicroPython build that includes `usb.device`. TODO(owner): name the exact MicroPython build and version used.
2. Copy the contents of `pico/new_code/` to the root of the Pico's filesystem. That is `boot.py`, `main.py`, and the `core/`, `communication/`, `drivers/` and `ui/` folders. Thonny works for this, for example.
3. Reset the Pico. The screen shows "Press BOOTSEL to start". Press BOOTSEL to start the UI.
4. Run `pc\volume_monitor.py` with the Pico connected. The PC script answers the Pico's request for the app list.

## Configuration

- Pins, display size and rotation, SPI speed, and the log file name: `pico/new_code/core/config.py`.
- Serial port: `pc/volume_monitor.py` finds the port by description. The fallback is hardcoded as `COM7`. Change that line if the Pico does not match "Board in FS mode". The baud rate is 115200.
- Poll interval: `update_interval` in `pc/volume_monitor.py` is 1.0 second.

## Status and known limitations

- Per-app volume is read-only. The encoder and the app-list mute button send `set_volume` and `toggle_mute` to the PC. `pc/volume_monitor.py` has no handler for either message, so changing a level on the Pico does not change the PC.
- Volume Up and Volume Down HID codes are defined in the Pico firmware but never sent. The Mute, Play/Pause, Next and Previous codes are sent.
- The touch INT pin is defined but not used. Touch is read by polling over I2C.
- The PC script is Windows only. It uses pycaw and pywin32.
- The PC serial fallback (`COM7`) is hardcoded.
- TODO(owner): state what hardware and Windows version the project was tested on.

## Credits

The PC side uses pycaw, pyserial, pywin32, Pillow and psutil.

TODO(owner): credit any display, touch or font code that was adapted from another project. The drivers in `pico/new_code/drivers/` have no attribution in their headers.

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Danny Lamphere.
