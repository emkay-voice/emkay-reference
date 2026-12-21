# Emkay – what has been tried

Honest status, updated as we go. A part becomes *recommended* in the [BOM](BOM.md) when it is
ticked here.

## Tried

| What | On | Result |
|---|---|---|
| Emkay thinking with the house (Emkay Home over HiveMind) | Mycroft Mark II (Raspberry Pi 4, 2 GB) | Works: sentences up, Danish answers down and spoken on the device. About 0.8 GB used, 1 GB free. |
| The emkay-bootable image boots, panel, Wi-Fi by QR | Mark II and in a container | Works ([emkay-bootable](https://github.com/emkay-voice/emkay-bootable)) |

## Missing – the big one

- [ ] **The skills' screens from the house.** An Emkay that thinks with the house shows its face, but
      not yet what the skills show – the teachers' pictures, the board games, the recipe steps. That
      comes through HiveMind's GUI, which isn't done ([#1](https://github.com/emkay-voice/emkay-reference/issues/1), [emkay-bootable#10](https://github.com/emkay-voice/emkay-bootable/issues/10)).
      The screen is the reason for this device, so until it works a small Emkay must think on its own
      (the light profile) to show the skills' screens – or have the memory to run everything (4 GB).

## Not tried yet

- [ ] **Memory on 1 GB**: an Emkay with the house on a Raspberry Pi 5, 1 GB – listener, voice, face
      (Chromium), with zram. If it doesn't feel good, 2 GB is the floor. ([emkay-bootable#13](https://github.com/emkay-voice/emkay-bootable/issues/13))
- [ ] **Memory on 2 GB**, the recommended one – the same measurement, and Emkay alone (no house) with
      the light profile.
- [ ] **XVF3800 over USB on a Raspberry Pi 5**: found without drivers, which channel to listen on,
      echo cancellation while music plays ("Hey Emkay, stop" during a song), wake word from across a
      room. XMOS notes low playback volume on Linux for the USB firmware – check the speaker gets loud
      enough.
- [ ] **Touch Display 2 standing up**: Emkay's face in portrait on the bootable image, touch working
      the right way round. ([emkay-bootable#14](https://github.com/emkay-voice/emkay-bootable/issues/14))
- [ ] **Heat and noise**: does the Pi 5 stay cool enough with a passive heatsink in a closed body,
      with the fan never running while Emkay is idle?
- [ ] **The whole thing as one device**, built from this repo's steps by someone who hasn't built one
      ([#3](https://github.com/emkay-voice/emkay-reference/issues/3)).
