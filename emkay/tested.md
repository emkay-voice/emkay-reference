# Emkay – what has been tried

Honest status, updated as we go. A part becomes *recommended* in the [BOM](BOM.md) when it is
ticked here.

## Tried

| What | On | Result |
|---|---|---|
| Emkay thinking with the house (Emkay Home over HiveMind) | Mycroft Mark II (Raspberry Pi 4, 2 GB) | Works: sentences up, Danish answers down and spoken on the device. About 0.8 GB used, 1 GB free. |
| The emkay-bootable image boots, panel, Wi-Fi by QR | Mark II and in a container | Works ([emkay-bootable](https://github.com/emkay-voice/emkay-bootable)) |

## The big one – the skills' screens from the house

- [x] **The house sends them.** Since ovos-bus-client 2.11.30a1 a skill's screen is sent as an answer
      to the sentence it handles, so HiveMind delivers it to the Emkay that asked. Tried on the house
      on 21 Dec 2026: "what time is it", sent as if from a satellite, came back as `gui.page.show`
      with that satellite as the destination.
- [ ] **An Emkay shows them.** Not seen on a real device yet. The plan – a hybrid that keeps a few
      skills of its own and asks the house the rest – is in
      [emkay-bootable/docs/hybrid.md](https://github.com/emkay-voice/emkay-bootable/blob/main/docs/hybrid.md)
      ([#1](https://github.com/emkay-voice/emkay-reference/issues/1), [emkay-bootable#15](https://github.com/emkay-voice/emkay-bootable/issues/15)).
      Until then a small Emkay that should show the skills' screens thinks on its own (the light
      profile), or has the memory to run everything (4 GB).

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
