# ESP32-P4-WIFI6-DEV-KIT with the Arduino IDE

[![Compile sketches](https://github.com/CIRCUITBOSS1/esp32-p4-wifi6-devkit-arduino/actions/workflows/compile.yml/badge.svg)](https://github.com/CIRCUITBOSS1/esp32-p4-wifi6-devkit-arduino/actions/workflows/compile.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![arduino-esp32 3.3.12](https://img.shields.io/badge/arduino--esp32-3.3.12-00979D?logo=arduino)](https://github.com/espressif/arduino-esp32)

Working **Arduino IDE** examples for the **Waveshare ESP32-P4-WIFI6-DEV-KIT**: a Wi-Fi web
server (on your network or as its own access point), a test tone through the onboard ES8311
codec, and an MP3 internet radio.

Most public demos for this board are ESP-IDF. This repo records what actually worked in the
Arduino IDE, including the errors I hit and how I got past them.

## Examples
| # | Sketch | What it does | Status |
|---|---|---|---|
| 01 | [`01_WebServer_STA`](01_WebServer_STA) | Web server on your home Wi-Fi | Works on my board |
| 02 | [`02_WebServer_AP`](02_WebServer_AP) | Web server on the P4's own Wi-Fi network (SoftAP) | Works on my board |
| 03 | [`03_Audio_Tone`](03_Audio_Tone) | 440 Hz tone through the speaker (ES8311 + amplifier) | Works, tune the volume |
| 04 | [`04_Internet_Radio`](04_Internet_Radio) | Streams an MP3 internet radio station | Works, tune the volume |

"Works" means I ran it on my own board. On top of that, GitHub Actions compiles every sketch
on each change.

## Quick start
1. Install **Arduino IDE 2.x** and the board package **esp32 by Espressif Systems**.
2. For the audio examples (03, 04), install three libraries by Phil Schatzmann, from the
   Library Manager or as a ZIP from GitHub (Sketch > Include Library > Add .ZIP Library):
   [arduino-audio-tools](https://github.com/pschatzmann/arduino-audio-tools),
   [arduino-audio-driver](https://github.com/pschatzmann/arduino-audio-driver) and
   [arduino-libhelix](https://github.com/pschatzmann/arduino-libhelix).
3. Set the Tools menu:

   | Setting | Value |
   |---|---|
   | Board | ESP32P4 Dev Module |
   | PSRAM | Enabled |
   | Flash Size | 16MB (128Mb) |
   | Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
   | Chip Variant | Before v3.00 (the default), unless the boot log shows chip revision v3.0 or newer |

4. Open a sketch folder, put your Wi-Fi name and password into the sketch (01 and 04), and upload.

The partition scheme matters for the radio: that sketch is about 1.38 MB, and the default
1.25 MB app partition fails with "text section exceeds available space".

**Never commit your real Wi-Fi password.** The sketches only contain placeholders.

## Tested with
The versions installed when the examples were run on hardware (October 2026):

| | Version |
|---|---|
| Board | Waveshare ESP32-P4-WIFI6-DEV-KIT, Rev1.2 |
| esp32 core (Espressif) | 3.3.12 |
| arduino-audio-tools | 1.2.6 |
| arduino-audio-driver | 0.3.1 |
| arduino-libhelix | 0.9.4 |

GitHub Actions compiles every sketch with exactly these versions, and also with the newest
releases (esp32 core 4.0.0, arduino-audio-tools 1.3.0, arduino-audio-driver 0.3.2). In
December 2026 everything compiled with those too, but they haven't been tested on hardware.

## The board
**Waveshare ESP32-P4-WIFI6-DEV-KIT** (Waveshare SKU 32054, mine is silkscreened Rev1.2).

- ESP32-P4 dual-core RISC-V, 32 MB PSRAM in the chip package, 16 MB NOR flash
- ESP32-C6 on board for 2.4 GHz Wi-Fi 6 and Bluetooth 5 / BLE, connected over SDIO (the P4 has no radio of its own)
- 100M Ethernet, USB-A ports, MIPI-CSI camera and MIPI-DSI display connectors, TF card slot
- ES8311 audio codec, onboard microphone, speaker header (8 ohm 2 W), 3.5 mm headphone jack
- 2x20 GPIO header, RTC battery header, reserved PoE header

Waveshare sells it as a basic kit plus kits A, B and C (with camera and/or DSI display).

- Product page and purchase: https://www.waveshare.com/esp32-p4-wifi6-dev-kit.htm
- Official wiki and downloads (schematic, demos): https://docs.waveshare.com/ESP32-P4-WIFI6-DEV-KIT

Prices change, so check the store for the current price. I am not affiliated with Waveshare.

## Pins (from the Waveshare schematic)
| Function | GPIO |
|---|---|
| I2C SDA / SCL (codec control, ES8311 at 0x18) | 7 / 8 |
| I2S MCLK | 13 |
| I2S BCLK (SCLK) | 12 |
| I2S WS (LRCK) | 10 |
| I2S DOUT (P4 to codec, playback) | 9 |
| I2S DIN (codec to P4, microphone) | 11 |
| Amplifier enable (active high) | 53 |
| C6 Wi-Fi link (SDIO, handled by the core) | CLK 18, CMD 19, D0 to D3 14 to 17, reset 54 |

## Gotchas I hit
- **Wi-Fi is 2.4 GHz only** (the C6). Open the page with `http://`, not `https://`; some browsers rewrite a bare IP address to HTTPS.
- **Slow first pings** on a phone hotspot (15 to 225 ms) improved with `WiFi.setSleep(false)`.
- **Boot log warnings** about the coprocessor firmware version request and the core dump size did not stop Wi-Fi from working for me.
- **"Sketch too big"** is fixed by 16 MB flash plus a larger partition scheme.
- **Harsh, distorted radio audio** was clipping at volume 0.9. Start around 0.4 to 0.5.
- **Library names change between versions.** I needed `AudioTools/Communication/AudioHttp.h`, `AudioTools/AudioLibs/I2SCodecStream.h` and `addNotifyAudioChange`. If something does not compile, check the examples shipped with your installed version.
- **The headphone jack mutes the speaker.** The schematic has an earphone-detect circuit that keeps the amplifier off while a plug is inserted.
- **Antenna:** the Rev1.2 schematic shows one RF path with two connectors and no RF switch chip, so I found no way to switch antennas in software.
- **Internet radio streams:** plain `http://` MP3 streams work best. AAC and HTTPS streams need extra setup. Stations come and go, so replace dead URLs.

## Ideas / TODO
- [ ] Microphone echo (mic to speaker) on DIN = GPIO11
- [ ] Web page to change station and volume from a phone
- [ ] Camera, display, Ethernet
- [ ] Software echo cancellation (ESP-SR) for voice while music plays
- [ ] Video walkthrough

## Contributing
Got something else working on this board, or one of these examples failing on your setup?
Open an issue (the form asks for your core and library versions) or a pull request.

## Background
I bought this board and, for about four months, I couldn't really use it.

The ESP32-P4 is a powerful chip, but it has no Wi-Fi or Bluetooth radio of its own. This
board gets wireless from a second chip, the ESP32-C6, which talks to the P4 over SDIO. So
"just connect to Wi-Fi" depends on several things lining up at once: the Arduino core's
support for the P4, the ESP-Hosted layer, the firmware running on the C6, and the right pins.
When I first tried, that whole stack was too young for me to get working. It felt like I had
all this power I couldn't use. Most of what I could find was written for ESP-IDF or for other
boards, and the Arduino IDE path felt like a gap nobody had filled yet.

That changed. With the platform further along, and some patient debugging help from Claude,
I went from a board sitting in a drawer to a working web server, sound out of the speaker and
an internet radio playing Afrobeats, all in one sitting. Getting that first tone out of the
speaker was a joyous moment.

I'm sharing everything, including the errors, because this is a young platform. Library
names and APIs change quickly, and I lost time to things nobody had written down. If you
also have this board and it's sitting unused, this repo is for you.

## Credits
- Waveshare wiki and schematic: https://docs.waveshare.com/ESP32-P4-WIFI6-DEV-KIT
- Audio libraries by Phil Schatzmann (`arduino-audio-tools`, `arduino-audio-driver`, `arduino-libhelix`)
- Station list from the RCAST.NET directory
- Drafted with help from Claude; only the examples marked "Works" were confirmed on hardware.

## License
[MIT](LICENSE) © 2026 CircuitBoss
