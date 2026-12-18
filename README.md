# Transformerless power supply

A single-layer PCB study for a compact AC-to-DC supply. The design uses a capacitor dropper to reduce the space needed for the power stage in low-current applications.

![Transformerless power supply PCB visualization](https://saleem-shahzad.vercel.app/uploads/1779341481931-screenshot-2026-05-21-103002-495eba07.jpg)

> [!CAUTION]
> This circuit has no galvanic isolation from mains. The DC output can be at a lethal potential relative to earth. Physical separation on the board does not make the output safe to touch. This page documents the layout only.

## Layout decisions

- **Single copper layer** — Component orientation determines how the power traces can run without crossing other nets.
- **Through-hole assembly** — The layout groups components by function while keeping solder joints accessible.
- **Board interfaces** — Screw terminals distinguish the AC input and DC output. An LED indicates power presence.

The rendering illustrates component placement. Electrical measurements and safety certification are outside the scope of this showcase.

---

**Saleem Shahzad** · [Project gallery](https://saleem-shahzad.vercel.app/projects/1) · [Discuss a project](https://saleem-shahzad.vercel.app/#contact)
