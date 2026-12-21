# The rules

What a part must meet to be in the reference. They are short on purpose: each one is something the
Mycroft Mark II taught us.

1. **Nothing made for Emkay.** Every part is a finished product you can buy today. No board of our
   own, no part that only exists because of us.
2. **Standard drivers only.** Sound is USB Audio Class; the screen works in Raspberry Pi OS as it
   comes. No kernel modules to build, no DKMS, no device-tree overlays, no firmware we have to ship.
3. **Two shops at least.** Every part can be bought from at least two resellers, and we write down
   how long the maker promises to keep making it where they say (Raspberry Pi Touch Display 2: until
   at least January 2030).
4. **Swappable.** If a part goes away, the BOM names what takes its place – a part with the same
   kind of connection (USB, DSI), not a redesign.
5. **One image, nothing installed afterwards.** The software is
   [emkay-bootable](https://github.com/emkay-voice/emkay-bootable): flash, switch on, and Emkay says
   hello. Updates are the whole image, with a way back.
6. **Sound goes out through the microphone board.** The speaker hangs on the mic array, so its echo
   cancellation knows what is playing and "Hey Emkay, stop" works while music is on.
7. **Quiet.** A device in a bedroom must not hum. No fan that runs when Emkay is idle.
8. **Enough memory to feel good.** At least 1 GB in an Emkay, 2 GB recommended; at least 4 GB in the
   house, 8 GB recommended. A premium product must not feel slow because we saved a few dollars.
9. **Tried before it is listed.** A part is in a BOM as *recommended* only when it has been tried on
   real hardware – see [emkay/tested.md](emkay/tested.md). Until then it says *not tried yet*.
