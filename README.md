# Whisper v1 — long-term nature sound recorder

A self-designed field recorder by **PD4CW**: a small board that you hide in a forest and leave for weeks. It records birds, soundscapes and the night in mono or stereo, straight to a microSD card, on a battery pack of two 21700 cells.

![Whisper v1](docs/board-angle.png)

## What it does
- **Weeks on one charge:** a pack of two 21700 cells in parallel (5000 mAh each, 10 Ah in total) with its own BMS. Measured on the board: about 11.6 mA in mono and 17.4 mA in stereo (44 kHz FLAC). That is about a month of continuous recording in mono and three weeks in stereo, and much longer on a schedule.
- **Mono or stereo:** one capsule in the middle, or two capsules left and right. A slide switch powers the capsules that are used; no audio runs through the switch.
- **Lossless audio:** FLAC in 24-bit files at 32, 44 or 48 kHz. An extra-frugal 31 kHz mode and an experimental 96 kHz mode are available in mono, and a 192 kHz mode for bats is planned.
- **Pure sound:** no filters in the audio band, no automatic gain, no processing. Only the ADC's own linear-phase anti-aliasing filter is in the chain.
- **Recording schedules:** fixed times, day or night, with the right time zone. Files are cut into 4-hour blocks that follow the clock.
- **Never a gap in the timeline:** if a block is ever lost, the recorder fills it with silence and logs it, so the time in the file stays correct.
- **Set up by phone:** after switching on, Bluetooth is on for two minutes. An Android app and a web app set the mode, the schedule and the clock, and keep a history of every placement with location and photo. During recording the radio is always off.
- **Battery counter like a shunt monitor:** an on-board precision current monitor counts the mAh used since the last full charge, learns the real capacity of the pack and measures what every mode uses on that board. The app turns this into the expected recording time.
- **Simple handling:** charge through USB-C on the top edge; take out the card and read it in any card reader.

## Design in short
- Board 46 × 72 mm, 4 layers, almost fully assembled by JLCPCB. The battery pack sits behind the board.
- Seeed XIAO nRF52840 as the processor, TI TAA5212 audio ADC.
- PUI AOM-5024L-HD-R electret capsules (EM272 fits too): left and right in recessed slots in the board edge, the mono capsule facing forward in the middle, or all three on a cable.
- IP2312U charger on USB-C, TPS7A20 low-noise LDO, INA228 current monitor, RV-3028 real-time clock, push-push microSD with switched power.
- Own firmware: FLAC encoder, schedules, watchdog, and a clean stop and deep sleep before the battery runs out.
- Measured, not guessed: current per mode with the on-board monitor, noise spectra of every mode, and overnight tests on four boards.

| | |
|---|---|
| ![Board top](docs/board-top.png) | ![Board bottom](docs/board-bottom.png) |

## Status (December 2026)
Built and in use: four boards run the field firmware. Everything learned from v1 went into [Whisper v3](https://github.com/PD4CW/pd4cw-whisper-v3).

---
*Private project by PD4CW.*
