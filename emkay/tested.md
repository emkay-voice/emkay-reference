# Emkay – what has been tried

Honest status, updated as we go. A part becomes *recommended* in the [BOM](BOM.md) when it is
ticked here.

## Tried

| What | On | Result |
|---|---|---|
| Emkay thinking with the house (Emkay Home over HiveMind) | Mycroft Mark II (Raspberry Pi 4, 2 GB) | Works: sentences up, Danish answers down and spoken on the device. About 0.8 GB used, 1 GB free. |
| The emkay-bootable image boots, panel, Wi-Fi by QR | Mark II and in a container | Works ([emkay-bootable](https://github.com/emkay-voice/emkay-bootable)) |

## Not tried yet

- [ ] **Memory on 1 GB**: an Emkay with the house on a Raspberry Pi 5, 1 GB – listener, voice, face
      (Chromium), with zram. If it doesn't feel good, 2 GB is the floor. ([emkay-bootable#3](https://github.com/emkay-voice/emkay-bootable/issues/3))
- [ ] **Memory on 2 GB**, the recommended one – the same measurement, and Emkay alone (no house) with
      the light profile.
- [ ] **XVF3800 over USB on a Raspberry Pi 5**: found without drivers, which channel to listen on,
      echo cancellation while music plays ("Hey Emkay, stop" during a song), wake word from across a
      room. XMOS notes low playback volume on Linux for the USB firmware – check the speaker gets loud
      enough.
- [ ] **Touch Display 2 standing up**: Emkay's face in portrait on the bootable image, touch working
      the right way round.
- [ ] **Heat and noise**: does the Pi 5 stay cool enough with a passive heatsink in a closed body,
      with the fan never running while Emkay is idle?
- [ ] **The whole thing as one device**, built from this repo's steps by someone who hasn't built one.
