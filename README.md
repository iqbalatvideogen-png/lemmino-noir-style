# Noir Investigative Documentary

> Dark minimal dossier look: evidence boards, archival grain, measured pacing, mystery structure.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Explainer animation styles). Version 1.2.0.

Produces dark investigative documentaries in a noir dossier look (LEMMINO-style restraint, ColdFusion-style corporate saga, corkboard evidence boards): near-black frames, thin elegant type, typewritten statements with redactions, red thread between pinned exhibits, cyan survey plans, chalk-mounted quotes, film grain, gate weave and slow deliberate camera. Covers palette, type, textures, evidence-board grammar, timeline and plan graphics, shot recipes, sound and a narration tone, plus a runnable Canvas2D template in 16:9 and 9:16. Use when the user says "LEMMINO-style", "noir documentary", "mystery explainer", "unsolved case video", "corporate scandal documentary", "evidence board", "dossier look", "rise and fall story" or wants a slow, suspenseful investigation.

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/lemmino-noir-style.git ~/.claude/skills/lemmino-noir-style
```

Project-only install: clone into `<your-project>/.claude/skills/lemmino-noir-style` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `lemmino-noir-style` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the lemmino-noir-style skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  missing-ledger-request.md
references/
  shot-recipes.md
  style-bible.md
templates/
  scene.html
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Inspired by the publicly visible techniques of LEMMiNO, ColdFusion, MagnatesMedia. This is an independent, original skill: it is not affiliated with or endorsed by them, and it contains none of their assets. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
