# Emkay mini – no screen (idea)

> **Idea only** – nothing here works yet.

The screen is what makes an Emkay an Emkay. But a bathroom, a hallway or a garage may only need
"Hey Emkay, turn on the light" – so a small device without a screen could hear and answer there,
and leave everything else to the house.

## What it could be

| Part | Choice | Price |
|---|---|---|
| All-in-one | Seeed ReSpeaker XMOS XVF3800 **with XIAO ESP32-S3** – 4 mics, echo cancellation, Wi-Fi, speaker out | about $60 |
| Speaker | 4 Ω, 5 W on the board's speaker connector | about $5 |
| Power | Any 5 V USB-C power supply | about $5 |

About **$70**. The same idea as Home Assistant's Voice Preview Edition – an ESP32 with an XMOS voice
chip – and it could run ESPHome.

## What is missing

An ESP32 can't run OpenVoiceOS, so the house would have to talk to it: Emkay Home would need to
accept ESPHome or Wyoming voice satellites, as Home Assistant does. That is new work in
[emkay-home](https://github.com/emkay-voice/emkay-home), and it only makes sense once the Emkay with
a screen is done.

## Sources

- [Seeed: ReSpeaker XVF3800 with XIAO ESP32-S3](https://www.switch-science.com/products/10749) (list price $59.90)
