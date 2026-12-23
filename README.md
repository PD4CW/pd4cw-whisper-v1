# Whisper v1 — long-term nature sound recorder

A self-designed field recorder by **PD4CW**: a small board that you hide in a forest and leave for weeks. It records birds, soundscapes and the night in mono or stereo, straight to a microSD card, on a single Li-ion cell.

![Whisper v1](docs/board-angle.png)

## What it does
- **Weeks on one battery:** about 13 mA in mono and 17 mA in stereo (24-bit FLAC, 44 kHz). On a 10,000 mAh cell that is three to four weeks of continuous recording, or much longer on a schedule.
- **Mono or stereo:** one capsule in the middle, or two capsules left and right. A slide switch selects which ones are powered.
- **Lossless audio:** 24-bit FLAC at 32, 44 or 48 kHz. 96 kHz in mono is experimental, and a 192 kHz mode for bats is in the works.
- **Pure sound:** no filters in the audio band, no automatic gain, no processing. Only the ADC's own linear-phase anti-aliasing filter is in the chain.
- **Recording schedules:** fixed times or based on sunrise and sunset, with the right time zone. Files are cut into 4-hour blocks that follow the clock.
- **Never a gap in the timeline:** if a block is ever lost, the recorder fills it with silence and logs it, so the time in the file stays correct.
- **Set up by phone:** after switching on, Bluetooth is on for two minutes. An Android app and a web app set the mode, the schedule and the clock. During recording the radio is always off.
- **Easy to read out:** connect USB and the card shows up as a drive. A built-in charger fills the battery.
- **Battery gauge on board:** a precision current monitor measures what every mode really uses.

## Design in short
- Board 46 × 72 mm, 4 layers, almost fully assembled by JLCPCB.
- Seeed XIAO nRF52840 as the processor, TI TAA5212 audio ADC.
- PUI AOM-5024L-HD-R electret capsules (EM272 fits too): left and right in recessed slots in the board edge, the mono capsule facing forward in the middle, or all three on a cable.
- IP2312U charger on USB-C, TPS7A20 low-noise LDO, INA228 current monitor, RV-3028 real-time clock, push-push microSD.
- Own firmware: FLAC encoder, schedules, watchdog and deep sleep when the battery is empty.
- Measured, not guessed: current per mode with the on-board monitor, noise spectra of every mode, and overnight tests on four boards.

| | |
|---|---|
| ![Board top](docs/board-top.png) | ![Board bottom](docs/board-bottom.png) |

## Status (December 2026)
Built and in use: four boards run the field firmware. Everything learned from v1 went into [Whisper v3](https://github.com/PD4CW/pd4cw-whisper-v3).

---
*Private project by PD4CW.*
