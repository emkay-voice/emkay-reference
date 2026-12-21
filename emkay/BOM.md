# Emkay – what to buy

List prices in US dollars without tax, checked 21 December 2026. They move – memory prices most of
all – so check before you buy. *Not tried yet* means the part fits the [rules](../rules.md) on paper
but has not been tried in an Emkay ([tested.md](tested.md)).

| Part | Choice | Price | Status |
|---|---|---|---|
| Computer | **Raspberry Pi 5, 2 GB** (recommended) | $77.50 | not tried yet |
| | Raspberry Pi 5, 1 GB (the least that may work) | $45 | being measured |
| Microphones + sound out | **Seeed ReSpeaker XMOS XVF3800 USB 4-Mic Array** – the USB version *without* the XIAO ESP32-S3 | about $50–60 | not tried yet |
| Speaker | 4 Ω, 5 W full-range speaker with a JST plug for the XVF3800's speaker connector | about $5 | not tried yet |
| Screen | **Raspberry Pi Touch Display 2, 5″** (720 × 1280, touch) | $40 | not tried yet |
| | – or the 7″ Touch Display 2 | $60 | not tried yet |
| Power | Raspberry Pi 27 W USB-C power supply | about $12 | |
| Storage | 32 GB microSD, A2 class | about $10 | |
| Cooling | A passive heatsink; the Raspberry Pi Active Cooler only if it gets hot (its fan should stay off when Emkay is idle) | about $5 | not tried yet |
| Body | [Emkay Capsule](https://github.com/emkay-voice/emkay-capsule), Raspberry Pi variant (planned) – or any case that fits | printed | planned |

**About $205** with 2 GB (recommended), **about $170** with 1 GB.

## Why these

- **Raspberry Pi 5** – made in large numbers, with years of software support, and the 1 GB model has
  kept its price through the memory shortage. A Raspberry Pi 4 (1–2 GB) works too, a little slower.
- **XVF3800 over USB** – a USB Audio Class device: Linux sees it without drivers. It does the echo
  cancellation, beamforming and noise suppression itself, using what is played through it as the
  echo reference. That is why the speaker hangs on it rather than on the Pi ([rule 6](../rules.md)).
- **Touch Display 2** – the screen Raspberry Pi makes itself: it plugs into the Pi's DSI port, takes
  power from the GPIO header and works in Raspberry Pi OS as it comes. It stands up (portrait) like
  the screen in the 2018 Mark II concept, and the Pi screws onto its back.

## In place of …

| If this goes away | Use |
|---|---|
| XVF3800 USB | Another USB Audio Class mic array with echo cancellation (e.g. the older ReSpeaker USB Mic Array v2.0, XVF3000) – or a USB conference speakerphone, which sounds worse for music |
| Touch Display 2 | Any DSI or HDMI touch screen that works in Raspberry Pi OS without a driver |
| Raspberry Pi 5 | Raspberry Pi 4 with the same memory |

## Sources

- Raspberry Pi 5 prices: [Phoronix, 1 Oct 2026](https://www.phoronix.com/news/Raspberry-Pi-5-2GB-Price-77.50) (2 GB $77.50), [OMG! Ubuntu, Feb 2026](https://www.omgubuntu.co.uk/2026/02/raspberry-pi-annouce-more-price-rises/amp) (1 GB $45, unchanged)
- Touch Display 2: [raspberrypi.com](https://raspberrypi.com/products/touch-display-2) (5″ $40, 7″ $60, in production until at least January 2030)
- ReSpeaker XVF3800: [The Pi Hut](https://thepihut.com/products/respeaker-xmos-xvf3800-ai-powered-4-mic-array-for-clear-voice-even-in-noise) (£47.90), [Seeed wiki](https://wiki.seeedstudio.com/respeaker_xvf3800_introduction/), [XMOS XVF3800 documentation](https://xmos.com/download/XVF3800-Documentation(v3_2_0).pdf) (USB Audio Class 2.0, AEC reference over USB or I2S)
- Power supply, microSD and cooling: list prices at Raspberry Pi resellers
