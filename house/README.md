# The house – Emkay Home

The one that thinks, for the whole home. It runs OpenVoiceOS with all of Emkay's skills, understands
what the Emkays in the rooms hear, talks to the home's lamps and sockets, and keeps the house's
calendar, lists and music. It has no screen, microphone or speaker of its own – it sits next to the
router, like a smart-home hub.

Every Emkay works without it. The house is what ties them together.

## What to buy

List prices in US dollars without tax, checked 21 December 2026.

| Part | Choice | Price | Status |
|---|---|---|---|
| Computer | **Raspberry Pi 5, 8 GB** (recommended) | $180 | not tried yet |
| | Raspberry Pi 5, 4 GB (the least) | $110 | not tried yet |
| Storage | **Raspberry Pi M.2 HAT+ with a 256 GB NVMe SSD** (recommended – it lasts, and it's fast) | about $12 + $30 | not tried yet |
| | – or a 64 GB high-endurance microSD | about $15 | |
| Power | Raspberry Pi 27 W USB-C power supply | about $12 | |
| Cooling | Raspberry Pi Active Cooler (the house works hard while it listens for several rooms) | about $5 | |
| Case | Any Raspberry Pi 5 case that fits the M.2 HAT+ (a round printed "puck" in Capsule's style is an idea) | about $10 | |
| Network | An Ethernet cable to the router | | |

**About $250** recommended (8 GB, NVMe), **about $165** at the least (4 GB, microSD).

## Or what you already have

The cheapest house is one you don't buy: Emkay Home also installs with one line on an old PC, a NAS
or a server running Linux, as a container, or as a Home Assistant app on a machine that is strong
enough. See [emkay.ai/home](https://emkay.ai/home/). A machine with a GPU can also do the speech for
all the rooms quickly.

## Putting it together

1. Fit the M.2 HAT+ and the SSD as in Raspberry Pi's
   [M.2 HAT+ guide](https://www.raspberrypi.com/documentation/accessories/m2-hat-plus.html), and the
   cooler.
2. Write Emkay Home's Raspberry Pi image from
   [emkay-home-bootable](https://github.com/emkay-voice/emkay-home-bootable) to the SSD (or the card).
   It becomes the house on first boot.
3. Plug in the network cable and power. Open the address it shows in a browser and follow the house
   page.

## Not tried yet

Tracked in [#2](https://github.com/emkay-voice/emkay-reference/issues/2).

- [ ] Emkay Home on a Raspberry Pi 5 (4 GB and 8 GB): memory with all skills, how many rooms it can
      listen for at once, how fast the speech is.
- [ ] Danish and English speech for three rooms at the same time on a Pi 5 – or whether the house
      needs a bigger machine for that.

## Sources

- Raspberry Pi 5 prices: [Phoronix, 1 Oct 2026](https://www.phoronix.com/news/Raspberry-Pi-5-2GB-Price-77.50) (4 GB $110, 8 GB $180)
- M.2 HAT+, power supply, cooler: list prices at Raspberry Pi resellers
