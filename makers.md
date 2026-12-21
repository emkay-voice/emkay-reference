# For makers

You make things for the home – furniture, lamps, speakers, appliances – but not a voice assistant.
This page is for you.

## Why

- **A screen that talks.** Emkay is not another speaker that answers. It shows a face, teaches
  children with pictures, plays board games, walks you through a recipe, shows the house's buttons
  room by room, and is a photo frame or a candle when nobody talks to it.
- **Private by default.** It listens, understands and speaks on the device or in the house. Nothing
  has to leave the home, there is no account and no cloud behind it, and the user can see what was
  sent where.
- **No subscription, no servers to run.** You don't host anything for it to keep working.
- **Open.** Built on [OpenVoiceOS](https://openvoiceos.org); everything is on GitHub. Your customers
  can add skills from the [Emkay store](https://store.emkay.ai), and anyone can make new ones.
- **Off-the-shelf.** The [reference](README.md) is made of parts you can buy today, with standard
  drivers – no board of our own to keep alive.

## What you can make your own

Most of it is already a setting, not a fork:

| You want | Emkay has |
|---|---|
| Your own look | Face packs in [ovos-gui-web](https://github.com/emkay-voice/ovos-gui-web), colours and branding in the control panel's settings |
| Your own name and wake word | An [openWakeWord](https://github.com/dscripka/openWakeWord) model, trained the way [hey-emkay-wakeword](https://github.com/emkay-voice/hey-emkay-wakeword) was |
| Your own voice | Any [Piper](https://github.com/rhasspy/piper) voice |
| Your own products in the home | A "home brand" plugin for [ovos-PHAL-plugin-home](https://github.com/emkay-voice/ovos-PHAL-plugin-home), like the ones for Home Assistant, Philips Hue, Shelly and other hubs |
| Set up from the factory | `emkay-setup.json` on the image's boot partition: skills, settings, language, where it thinks |
| Your own skills | [Emkay Dev](https://dev.emkay.ai) – Blocks or VS Code |
| Updates | The whole image, A/B with a way back ([emkay-bootable](https://github.com/emkay-voice/emkay-bootable)) |
| Your own body | [Emkay Capsule](https://github.com/emkay-voice/emkay-capsule) as a start, or your own |

## What stays

- **The user decides.** Local by default; going online, using a cloud voice or an assistant is
  something the user turns on – and Emkay shows it.
- **Open source.** Changes to Emkay's software are welcome back as pull requests, and anything that
  helps OpenVoiceOS goes there too.
- **The languages.** Emkay speaks 14 languages. A product should not lose any of them.

## Name and credit

Call your product what you like – your name, not "Emkay", so people can tell your product from the
open project. Then, somewhere a customer can find it – on the box, in the manual, and on the
device's *About* screen:

> **Built on Emkay and OpenVoiceOS** – https://emkay.ai

Emkay's *About Emkay* skill already tells where it comes from (Mycroft, OpenVoiceOS); please keep it.

The licences don't force this – it is what we ask in return.

## Licences

| What | Licence |
|---|---|
| This reference (hardware documentation) | [CERN-OHL-P-2.0](LICENSE) – permissive: build it, change it, sell it |
| Emkay Capsule (the 3D-printed body) | [CERN-OHL-S-2.0](https://github.com/emkay-voice/emkay-capsule/blob/main/LICENSE) – share changes to the body |
| Emkay's software | Apache-2.0 |
| OpenVoiceOS and the parts it uses | their own (mostly Apache-2.0) |
| Voices, wake words and speech models | each their own – check before you ship one |

This page is not legal advice.

## Talk to us

Open a discussion in [Ideas](https://github.com/orgs/emkay-voice/discussions/categories/ideas) in
Emkay's discussions – reading needs no account.
