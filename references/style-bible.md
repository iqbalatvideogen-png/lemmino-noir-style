# Noir dossier style bible (full)

## 1. Palette and light

| Role | Hex | Max area | Notes |
| --- | --- | --- | --- |
| Black | `#101010` | — | Ground; never `#000` (crushes on YouTube) |
| Bone | `#EAE9E5` | 25 % | Paper and type |
| Thread red | `#D83D43` | 3 % | Thread, final line, one word |
| Survey cyan | `#98B7BA` | 15 % | Plans, timelines |
| Brass | `#C7AD79` | 5 % | Pins, tags, stamps |

Light pool: radial gradient centred on the exhibit, inner radius 25 % of the short side at 0 % darkening, outer at 85 % darkening. Raking light: add a linear gradient across the document at 15–25° so one edge is brighter.

## 2. Type

| Element | 16:9 px | 9:16 px | Font |
| --- | --- | --- | --- |
| Title | 56–72 | 60–76 | Inter 200 caps, tracking 0.25 em |
| Subtitle | 30–38 | 32–40 | Cormorant Garamond italic |
| Document | 22–30 | 24–32 | Special Elite / Courier Prime |
| Exhibit tag | 18–22 | 20–24 | Inter 600 caps, brass |
| Quote | 40–56 | 44–60 | Cormorant Garamond 500 |
| Source line | 18–22 | 20–24 | Inter 400, 60 % bone |

## 3. Texture numbers

- Grain: overlay 10–14 %, 6 tiles cycled per frame.
- Weave: x/y offset = 0.6·(fbm(t·8) − 0.5) px; rotation 0.1°·(fbm − 0.5).
- Flicker: luminance multiplier 1 ± 0.03, seeded per frame.
- Dust: 2–5 specks (1–3 px) per frame, 50 % bone; one hair (curved 30–80 px) every 3–5 s.
- Black dip between scenes: 0.2–0.4 s.

## 4. Evidence board construction

- Board: felt `#1A1717` with fbm at 4 %, or cork with speckle.
- Exhibit card: white border 10–14 px, 1–3° rotation, drop shadow 12 px blur 40 % black.
- Pin: brass circle 10 px with a highlight dot and a 4 px shadow.
- Thread: 2 px red, quadratic Bézier from pin to pin, control point lowered by 6–10 % of the span; draw-on with dash offset over 0.8 s.
- Labels: typed tag under each exhibit; timestamps above.

## 5. Plan / timeline construction

- Plan: cyan 1.5 px walls, 0.75 px furniture, red outline for the subject, dashed amber `#E0A458` route with arrowheads every 120 px, pulsing red point (scale 1 → 1.6, alpha 1 → 0 over 1.2 s).
- Timeline: 1 px bone line, ticks 8 px, event marks 24 px, labels typed above/below alternately to avoid collisions.
- Always add "NOT TO SCALE" or a scale bar.

## 6. Sound map

| Event | Cue |
| --- | --- |
| Typing | `keystroke` every 3–4 characters, gain 0.25 |
| Document in | `paper_flip` |
| Redaction / tag | `stamp` |
| Thread draw | soft `whoosh` |
| Before reveal | `sub_drop` + 1–2 s silence |

Bed: `docu_drone`, −9 dB under voice, room tone at −40 dBFS under silences.

## 7. Narration

**Cinematic documentary** preset. Separate fact from inference in wording. No sound-alike impressions of real people. Read real quotes verbatim and attribute them.
