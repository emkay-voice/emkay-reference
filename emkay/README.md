# Emkay – with a face, in each room

An Emkay on a kitchen counter, a desk or a bedside table: it listens for "Hey Emkay", talks, and shows
its face and whatever it is helping with on a 5″ touch screen. It thinks with the house (Emkay Home)
when there is one, and on its own when there isn't.

- [BOM.md](BOM.md) – what to buy
- [build.md](build.md) – how to put it together
- [tested.md](tested.md) – what has been tried, and what hasn't

## What's inside

```
   ┌──────────────────────────┐
   │  Touch Display 2, 5″     │   720 × 1280, standing up (portrait)
   │  ┌────────────────────┐  │
   │  │   ◉        ◉       │  │   Emkay's face
   │  └────────────────────┘  │
   └────────────┬─────────────┘
                │ DSI ribbon + 5 V from the GPIO header
   ┌────────────┴─────────────┐        USB        ┌──────────────────────┐
   │  Raspberry Pi 5, 1–2 GB  │ ◄───────────────► │ ReSpeaker XVF3800    │
   │  (screwed to the back    │                   │ 4 mics, echo cancel. │
   │   of the display)        │                   │ speaker out ──► 3–5 W│
   └────────────┬─────────────┘                   └──────────────────────┘
                │ USB-C, 27 W
```

Everything plugs together: one ribbon, one USB cable, two speaker wires, one power supply.
