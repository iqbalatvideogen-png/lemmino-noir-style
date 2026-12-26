# Worked example: a fictional "missing ledger" case

This example uses an invented case for training the pipeline. For a real case every exhibit must come from `research/ledger.md`.

## Request

> "LEMMINO-style mystery video, 12 minutes, about a ledger that vanished from a bank vault in a small town. Make it slow and tense. Also a 45-second teaser Short."

## Decisions (brief.md)

- Variation: Dossier Black. Voice: ElevenLabs expressive v3 with the Cinematic documentary preset; sample approved at the voice gate.
- Private individuals appear as initials (e.g. "M.R."), portraits as silhouettes.
- All exhibits for this fictional case are drawn in code and labelled "Illustration".

## Acts (story/outline.md)

1. The night (statement, plan of the building).
2. The record (log book, two conflicting timestamps).
3. The contradictions (red thread between E02 and E04).
4. What remains open (quote mount, final line in red).

## Shot list extract

```json
[
  {"id": "S01", "beat": "B01", "start": 0.0, "end": 5.0, "visual": "typed statement with two redactions", "camera": "push 4%", "text_on_screen": "statement text", "sfx": "keystroke, stamp", "style_skill": "lemmino-noir-style"},
  {"id": "S02", "beat": "B01", "start": 5.0, "end": 8.0, "visual": "title THE QUIET LEDGER", "camera": "static", "text_on_screen": "THE QUIET LEDGER", "sfx": "sub_drop", "style_skill": "lemmino-noir-style"},
  {"id": "S03", "beat": "B02", "start": 8.0, "end": 13.0, "visual": "evidence board, thread E02-E04, timestamps 03:30 and 04:45", "camera": "pan along thread", "text_on_screen": "EXHIBIT 02 / 04", "sfx": "whoosh", "style_skill": "lemmino-noir-style"},
  {"id": "S04", "beat": "B02", "start": 13.0, "end": 18.0, "visual": "cyan survey plan, amber route, red pulse", "camera": "push 3%", "text_on_screen": "SURVEY, NOT TO SCALE", "sfx": "radar_ping", "style_skill": "lemmino-noir-style"}
]
```

The template already implements S01–S04 plus a closing quote; replace `STORY` and exhibit drawing functions per project.

## Teaser Short

Shorts Case File variation: N1 (2 s), N3 ×3 (3 s each), N9 (4 s), black card with the title and "full story on the channel".
