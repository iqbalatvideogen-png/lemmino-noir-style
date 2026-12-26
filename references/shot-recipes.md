# Shot recipes (noir dossier)

## N1 Typed statement cold open (5 s)
- Black. 0.3 raking light rises on a document. 0.6 typing starts (20 chars/s, `keystroke`).
- 3.0 redaction bars stamp over two phrases (`stamp`). Push 1.0 → 1.04.

## N2 Title (3 s)
- Thin caps title fades in with tracking closing 0.6 → 0.25 em over 2 s; red rule draws under it (0.5 s); italic subtitle 0.8 s later.

## N3 Exhibit reveal (6 s)
- Light pool moves onto one exhibit; others at 25 %. Exhibit tag stamps in. Slow push 3 %.

## N4 Red thread link (5 s)
- Camera pans from exhibit A to B following the thread as it draws (0.8 s per link). Timestamps above each exhibit.

## N5 Highlighted line (6 s)
- Document full frame; a bone underline or red box draws on one line; everything else dims to 40 %. Hold for two readings.

## N6 Survey plan (5 s)
- Cyan plan draws (walls first 1 s, furniture 0.5 s), subject building outline in red, dashed route animates with time labels, pulsing point at the last known position.

## N7 Timeline scrub (6 s)
- Horizontal timeline, date tag top left updates as the playhead moves; events pop as typed labels.

## N8 Filing / chart (6 s, corporate)
- Filing excerpt on the left, a thin line chart on the right (bone line, red segment where the problem starts). Source line always visible.

## N9 Quote mount (5 s)
- Bone card, serif quote reveals line by line (0.4 s each); last line in red if it is the turn. Attribution typed.

## N10 Black-dip transition (0.4 s)
- Fade to black 0.15 s, hold 0.1 s, fade up 0.15 s; `sub_drop` optional.

## N11 Voyage survey (8–9 s)
- Schematic map in survey cyan, labelled "SCHEMATIC MAP, NOT TO SCALE". Coasts draw in 1.2 s each. Graticule at 12 % opacity.
- The logged track draws as a dashed amber line with a dot at its tip; a leader label marks the departure (date, place).
- Push in (log-space zoom) to the last logged position: amber dot plus a typed leader ("25 NOV, 08:00 / LAST LOG ENTRY").
- The unknown leg is a sparse red dotted line with a thin red "?" above it; the end point pulses red with its own leader. Facts in labels; uncertainty in the line style.

## N12 Verdict stamps (10 s)
- Four exhibits on the board; the camera pans along them. Typed stamps land on each exhibit (scale 1.5 → 1, 0.25 s, `stamp`): brass for what was found, red for what was missing. Each stamp has a dark backing so it reads over the art.
- The red thread joins only the missing items. One sentence under the board per beat ("MISSING: …", then "LEFT BEHIND: …").

## N13 Cross-section with a measured level (8 s)
- Cyan hull or room section draws in (outline 1.2 s, decks, ribs). Contents as outlines. A dashed level line rises to the recorded value; a measuring rod with ticks appears beside it; a typed leader gives the value ("≈ 3½ FT / OF WATER IN THE HOLD").
- Then the counter-fact in thin caps with an italic serif line under it.

## Demo timing (42 s)
`examples/demo/demo.html`: N1 + N2 (0–5.6) → N11 (5.6–15.4) → N12 (15.4–25.6) → N13 (25.6–33.4) → N9 closing mount with the last line in red (33.4–42). Every cut dips through black (N10).
