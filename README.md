# NanoPlay

Wireless CarPlay and AirPlay on a microcontroller.

NanoPlay is firmware that turns a small ESP32 board with a touch screen into a receiver for an iPhone: CarPlay with picture, touch and sound, and AirPlay audio. There is no Linux and no Raspberry Pi inside. Sound comes from the board's own speaker or from a USB speakerphone plugged into the board.

<img src="nanoplay-mosaico.jpg" width="420" alt="CarPlay on an ESP-Mosaico board running NanoPlay">

*CarPlay on an ESP-Mosaico: music apps and AI assistants from the phone.*

## What works today

- Sound two ways: AirPlay audio, or CarPlay with picture and touch.
- Most music apps out of the box, because CarPlay brings them: Apple Music, Spotify, Podcasts, SoundCloud.
- Most AI voice assistants, and Siri.
- Phone calls: make a call and take a call.

The hardest part was video. CarPlay sends H.264 High profile, and the board decodes it in software, so NanoPlay carries its own fork of FFmpeg tuned for the chip.

## Status

Not released yet. It runs on my desk on two boards:

- Espressif ESP-Mosaico (ESP32-S31, 480x480 touch screen)
- Waveshare ESP32-P4 board with a 3.5 inch touch screen

The code is not in this repository yet. I am cleaning it up for the first release.

## Follow the project

Star the repository, or choose Watch, then Custom, then Releases. GitHub will notify you once, when the first release is out.

---

CarPlay, AirPlay and iPhone are trademarks of Apple Inc. NanoPlay is an independent hobby project. It is not affiliated with Apple or endorsed by it.
