# <img src='https://raw.githubusercontent.com/emkay-voice/design/main/icons/emkay.png' card_color='#000000' width='50' height='50' style='vertical-align:bottom'/> Emkay Reference

> **Concept** – an idea being tried out: built, but not yet used day to day.
> It may change a lot, or be dropped. Not in the Emkay store yet.

Off-the-shelf hardware for [Emkay](https://emkay.ai) and Emkay Home: what to buy, how to put it
together, and how a maker can turn it into a product of their own. Nothing in it is made for Emkay –
every part can be bought from more than one shop today.

## The idea

Most voice assistants are a speaker that answers. Emkay has a **screen**, and uses it: a face that
listens and talks, teachers that show what they explain, board games, recipes step by step, the
house's buttons, a photo frame, candles and fish when nobody is talking to it. That is what sets it
apart – so the reference has a screen too.

It is also a lesson learned. The Mycroft Mark II was built around a board of its own (the SJ201).
Keeping it running today takes kernel drivers, overlays, firmware and board detection – and a board
nobody makes any more. This reference has none of that: every part is a standard part with standard
drivers, so it keeps working when one shop or one board is gone.

## The family

| | What it is | Built from | Parts, list price |
|---|---|---|---|
| [**The house**](house/) | Emkay Home: the one that thinks, for the whole home | Raspberry Pi 5 (4–8 GB) | about $165–250 |
| [**Emkay**](emkay/) | An Emkay with a face, in each room | Raspberry Pi 5 (1–2 GB), USB mic array, 5″ touch screen | about $170–205 |
| [**Emkay mini**](mini/) | No screen – for a bathroom or a hallway | One board with mics and an ESP32 | idea only |

The house has the memory; the Emkays in the rooms listen, talk and show the face, and let the house
do the heavy thinking. That keeps each Emkay cheap – memory is the most expensive part of a small
computer today – and every Emkay still works on its own if there is no house (with a lighter set of
skills on the smallest ones).

Prices are list prices in US dollars without tax, checked December 2026 – see each BOM for the
sources. A maker buying thousands pays far less.

## Memory

- **An Emkay: at least 1 GB, 2 GB recommended.** An Emkay that thinks with the house runs the
  listener, the voice and the face – measured at about 0.8 GB on a Mark II. 1 GB is tight; we would
  rather the product feels good than save a few dollars.
- **The house: at least 4 GB, 8 GB recommended.** OpenVoiceOS with all of Emkay's skills and speech
  for several rooms.

The skills' screens – the teachers', games' and recipes' – already come from the house to the Emkay
that asked; that still has to be seen on a real device – see
[emkay/tested.md](emkay/tested.md#the-big-one--the-skills-screens-from-the-house).

How we measure it: [emkay-bootable#13](https://github.com/emkay-voice/emkay-bootable/issues/13), and the house in
[#2](https://github.com/emkay-voice/emkay-reference/issues/2).

## Read more

- [rules.md](rules.md) – what a part must meet to be in the reference
- [makers.md](makers.md) – for a manufacturer: what you can make your own, and what stays
- [emkay/tested.md](emkay/tested.md) – what has been tried on real hardware, and what hasn't
- The software is [emkay-bootable](https://github.com/emkay-voice/emkay-bootable): flash it and
  switch on, nothing is installed afterwards.
- A body for it: [Emkay Capsule](https://github.com/emkay-voice/emkay-capsule) (a Raspberry Pi
  variant is planned), or build one from LEGO® bricks:
  [Emkay Brick](https://github.com/emkay-voice/emkay-brick).
- On the web: [emkay.ai/makers](https://emkay.ai/makers/)

## Questions and ideas

Ask, share an idea or show what you made in [Emkay's discussions](https://github.com/orgs/emkay-voice/discussions) – reading needs no account. Something that doesn't work goes in this repo's [issues](https://github.com/emkay-voice/emkay-reference/issues).

## License

The hardware documentation in this repo is [CERN-OHL-P-2.0](LICENSE) (permissive): a maker may
build, change and sell it, also without sharing their changes. Emkay's software is Apache-2.0.
We ask products built on it to say so – see [makers.md](makers.md#name-and-credit).

Made by [emkay-voice](https://github.com/emkay-voice), maintained by Andreas Lorensen.
LEGO® is a trademark of the LEGO Group, which does not sponsor, authorize or endorse this project.
Raspberry Pi is a trademark of Raspberry Pi Ltd; other product names belong to their owners.
