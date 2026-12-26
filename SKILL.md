---
name: lemmino-noir-style
description: "Produces dark investigative documentaries in a noir dossier look (LEMMINO-style restraint, ColdFusion-style corporate saga, corkboard evidence boards): near-black frames, thin elegant type, typewritten statements with redactions, red thread between pinned exhibits, cyan survey plans, chalk-mounted quotes, film grain, gate weave and slow deliberate camera. Covers palette, type, textures, evidence-board grammar, timeline and plan graphics, shot recipes, sound and a narration tone, plus a runnable Canvas2D template in 16:9 and 9:16. Use when the user says \"LEMMINO-style\", \"noir documentary\", \"mystery explainer\", \"unsolved case video\", \"corporate scandal documentary\", \"evidence board\", \"dossier look\", \"rise and fall story\" or wants a slow, suspenseful investigation."
---

# Noir Investigative Documentary

Build suspense from documents. Frames are mostly black; light falls on one piece of evidence at a time; type is thin and quiet; red is reserved for the thread that connects things. The skill turns a researched case or company story into a style bible, a shot list and deterministic Canvas2D scenes for 16:9 and 9:16.

## When to use

- Unsolved mysteries, disappearances, hoaxes, internet mysteries, historical puzzles.
- Corporate rise-and-fall stories, frauds, collapses, scandals told through filings and memos.
- Any story where the viewer should weigh evidence rather than be told the answer.

## When not to use

- A single location reconstructed in 3D with a moving figure: use `fern-style`.
- Bright upbeat explainers: use `vox-style` or `kurzgesagt-style`.
- Map-heavy geopolitics: use `johnny-harris-style`.
- Long-form cinematic documentaries with filmed footage as the main layer: use `cinematic-documentary-playbook`.

## Inputs

Read `brief.md`, `research/ledger.md`, `research/sources.md`, `script/script.md`, `voice/words.json`, `storyboard/shots.json`. If missing, ask once:

1. The case or company, and the one open question.
2. Length and aspects.
3. Real documents available (court filings, reports, archive scans) and their rights.
4. People involved: which are public figures, which are private (private people get initials or are omitted).
5. Variation or "default".

## Workflow

1. **Evidence inventory.** Every exhibit gets an ID (E01…), a source, a date and a status (verified / disputed / unknown) in `research/ledger.md`. **Gate:** user confirms the inventory and how private individuals are handled.
2. **Act structure.** Outline in three or four acts: the event, the record, the contradictions, what remains open. Mark the reveal beats. **Gate:** outline approved.
3. **Style frame.** Adapt `templates/scene.html` (typed statement, evidence board, survey plan, chalk quote) with placeholder exhibits. Stills at t = 4.2, 9.5, 14.8, 19 in both aspects. **Gate.**
4. **Animated sample (10–20 s)**, usually the cold open: typed statement then title. Render with `deterministic-canvas-engine/scripts/render_scene.py` in both aspects. **Gate:** pace, grain and sound approved; record in `brief.md` `## Decisions`.
5. **Shot list** from `references/shot-recipes.md`. Average shot 5–8 s; hold documents long enough to read the highlighted line twice.
6. **First full scene** (cold open + Act I). **Gate.**
7. **Full production**, readcheck, `events` to `sound-design-mix`, `video-assembly-render`, then `video-quality-review` with a legal/ethics pass.

## Style bible

Full detail in `references/style-bible.md`.

### Palette (default "Dossier Black")

| Role | Hex | Use |
| --- | --- | --- |
| Black | `#101010` | 70–90 % of every frame |
| Bone | `#EAE9E5` | Type, paper, chalk |
| Thread red | `#D83D43` | Red thread, one key word, the final line |
| Survey cyan | `#98B7BA` | Plans, maps, timelines |
| Brass | `#C7AD79` | Pins, stamps, dates, old paper tint |

Rules: one light pool per frame; red never covers more than 3 % of the frame; no saturated colours outside the palette.

### Typography

- Titles: `Inter` 200 (thin), caps, tracking that closes from 0.6 em to 0.25 em over 2 s, 56–72 px.
- Quotes and subtitles: `Cormorant Garamond` italic 500 (fallback EB Garamond), 36–56 px.
- Documents: `Special Elite` or `Courier Prime` (fallback Courier 10 Pitch, then `Nimbus Mono PS` on Linux), 22–30 px, typed at 18–24 characters per second. Check `fc-list | grep -i -E 'courier|nimbus mono'` first; a sans mono fallback kills the typewriter feel.
- Exhibit tags: Inter 600 caps 18–22 px, brass, e.g. "EXHIBIT 03".

### Texture

- Film grain: 6 seeded tiles, overlay 10–14 %.
- Gate weave: seeded 0.3–0.8 px drift per frame plus 0.1° rotation; flicker ±3 % luminance.
- Dust and hairs: 2–5 seeded specks per frame, 0.1 s lifetime.
- Raking light: a radial or linear light pool over the document; the rest falls to black.
- Redactions: solid black bars with 1 px jagged edge, drawn after the text types out.

### Graphic grammar

- Evidence board: dark cork or felt, exhibits as photos or documents with brass pins, red thread sagging in a catenary between pins (draw as a quadratic curve with sag 6–10 % of span).
- Survey plan: cyan 1.5 px lines on black, subject building in red outline, dashed amber route, time labels in mono.
- Timeline: horizontal thin line, ticks per day/hour, events as short vertical marks with typed labels.
- Quote mount: bone paper card, chalk-like serif, last line in red when it is the turning point.
- Reconstructions are labelled "Reconstruction" or "Illustration"; invented testimony never appears in a real-case video.

### Camera grammar

- Slow pushes only (2–6 % per shot), occasional 1–2° drift. Rack-focus simulated with blur on the background exhibit.
- Cuts through black (6–12 frames of black between scenes).
- Pan along the red thread from exhibit to exhibit at 150–250 px/s.

### Timing

- Cold open 20–45 s before the title. Shots 5–8 s, documents 6–10 s.
- Leave 1–2 s of silence before reveals. Never more than one reveal per minute.

### Sound palette

Bed `docu_drone` (low pads, sparse piano), ducked −9 dB. Spot: `keystroke` per typed character group, `paper_flip` on documents, `stamp` on exhibit tags and redactions, low `sub_drop` before reveals, room tone under everything. Silence is a cue.

### Narration

Calm, low, precise; facts and uncertainty separated in the wording ("the report says", "no record shows"). Use the **Cinematic documentary** preset in `voiceover-direction` (130–145 WPM, `[serious]`, `[thoughtful]`, `[long pause]` before reveals). Corporate sagas may lift to the **News explainer** preset for financial passages.

### Dual aspect

16:9: document or board in the right two thirds, title at left. 9:16: one exhibit at a time, centred, title above it, caption band below; boards become vertical stacks connected by a vertical thread.

## Variations

1. **Dossier Black** (default): palette above.
2. **Corkboard Amber**: cork `#3B2A1E`, paper `#EFE3C8`, thread `#C8102E`, pins brass. Warmer, for crime and corporate boards.
3. **Corporate Collapse**: black `#0C0F14`, cool white `#E6EEF5`, accent blue `#3FA9F5`, red for losses `#E5484D`; stock lines and filings. For company sagas.
4. **Archive Microfilm**: sepia-green `#1A1F17`, film text `#D9E4C8`, scanlines and microfilm scratches. For historical mysteries.
5. **Shorts Case File**: one exhibit per shot (2–4 s), typed caption top band, red thread vertical, cold open in 3 s.

## Demo

`examples/demo/demo.html` is a finished 42 s, 16:9 silent film with captions: "The Empty Ship", the Mary Celeste (1872). A raking light finds a typed case summary (labelled as written for the film) and the title develops. A cyan survey map traces the logged track from New York to the last log entry off Santa Maria (25 Nov), then a dotted red unknown leg to where she was found (4 Dec). On the evidence board, stamps mark what was missing (lifeboat, sextant) and what was left (1,701 barrels, 9 empty), with a red thread joining the missing items. A hull cross-section shows about 3.5 ft of water in the hold, and a closing mount reads "The ship was found. The ten people aboard never were." No people are shown. Outputs next to it: `demo-16x9.mp4`, `preview.gif`, `poster.jpg`, `cc.srt`.

Rebuild: `python3 tools/make_demo.py lemmino-noir-style --workers 2` from the library root. Film grain and dust encode large (18 MB at the tool's CRF 23), so the shipped MP4 was re-encoded at CRF 30 (`ffmpeg -i demo-16x9.mp4 -c:v libx264 -preset slow -crf 30 -c:a copy out.mp4`) and the GIF rebuilt at 10 fps with a 64-colour palette, to keep the demo folder under 12 MB.

## Quality checklist

- [ ] Every exhibit has a source, date and status in `research/ledger.md`; disputed items say so on screen.
- [ ] Private individuals are not identifiable without consent; minors never.
- [ ] Reconstructions and illustrations carry a visible label.
- [ ] No invented quotes in a real case; the template's demo text is replaced.
- [ ] Red covers ≤ 3 % of any frame; black ≥ 70 %.
- [ ] Documents hold long enough to read the highlighted line twice (≈ 2× reading time).
- [ ] Text inside safe areas; readcheck passes; both aspects checked at 3+ timestamps.
- [ ] Deterministic: grain, weave and dust use seeded PRNG.

## Common mistakes

- Implying guilt by editing or music. State what the record shows and what it does not.
- Too much grain and weave: the text becomes unreadable. Keep weave below 1 px.
- Red on everything. It loses meaning; keep it for the connection.
- Typing animations too slow for long documents. Type the first line, fade in the rest.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Frames look grey, not black | Raise black point; vignette 50–60 %; remove fog layers. |
| Typed text shimmers | Disable weave during the typing shot or snap text to whole pixels. |
| Stamps vanish into exhibit art | Give each stamp a dark backing (`rgba(16,16,16,0.8)`) under the outline and text. |
| Leader labels lost in the vignette | Keep labels within the light pool; place them beside the subject, not at the frame edge. |
| Board looks cluttered | Max 5 exhibits on screen; dim the rest to 30 %. |
| Banding in dark gradients | Add grain before encode; render CRF 14–16. |
| Viewer gets lost in the timeline | Add a persistent date tag top left with the current point in time. |

## Works with

- Receives from: `deep-topic-research`, `source-verification`, `story-architecture`, `retention-scriptwriting`, `cinematic-documentary-playbook`.
- Uses: `deterministic-canvas-engine`, `camera-direction-cinematics`, `voiceover-direction`.
- Hands off to: `sound-design-mix`, `video-assembly-render`, `video-quality-review`.
- Alternatives: `fern-style`, `vox-style`, `history-3d-reconstruction-style`.

References: `references/style-bible.md`, `references/shot-recipes.md`, `templates/scene.html` (20 s: typed statement, evidence board with red thread, survey plan, chalk quote), `examples/missing-ledger-request.md`, `examples/demo/demo.html` (42 s finished film).
