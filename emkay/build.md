# Emkay – putting it together

About 20 minutes and a small screwdriver. No soldering. Nothing here has been built yet as one
device – see [tested.md](tested.md) – so treat this as the plan, and tell us where it is wrong.

## 1. Flash the card

1. Download the newest **pi** image from
   [emkay-bootable's releases](https://github.com/emkay-voice/emkay-bootable/releases).
2. Write it to the microSD card with [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
   You may set Wi-Fi and a name there; you don't have to.
3. Put the card in the Pi.

## 2. The screen and the Pi

1. Follow Raspberry Pi's own
   [Touch Display 2 guide](https://www.raspberrypi.com/documentation/accessories/touch-display-2.html):
   the Pi screws onto the back of the display, the ribbon goes into the Pi's DSI port, and the two
   power wires go to the GPIO header.
2. Turn the display so it stands up (portrait) – the long side vertical.

## 3. Ears and voice

1. Plug the speaker into the XVF3800's speaker connector (4 Ω, 5 W).
2. Plug the XVF3800 into one of the Pi's USB ports with a USB-C cable that carries data.
3. Mount the board with its microphones facing the room, not the wall or the inside of a case.

## 4. Switch on

1. Plug in the 27 W power supply.
2. Emkay starts with its own boot screen and says hello after about a minute.
3. With no network yet, the screen shows a QR code: scan it with a phone, pick your Wi-Fi.
4. In Emkay's ⚙ → *Where should Emkay think?*, choose **with the house** if you have an Emkay Home.

The control panel is at `http://emkay-NNNN.local` (the four digits are on the screen). SSH is off
until you turn it on there.

## 5. A body

The [Emkay Capsule](https://github.com/emkay-voice/emkay-capsule) is getting a Raspberry Pi variant
([emkay-capsule#1](https://github.com/emkay-voice/emkay-capsule/issues/1)):
the display in front, the mic array under the white cap, the speaker in the foot, one USB-C cable
out of the back. Until then, any case that keeps the microphones free and lets the speaker breathe.
