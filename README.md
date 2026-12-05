# news-image-20261204 — Sum up 4 December's world news in one image

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/mmbyxxxyds-ctrl/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/mmbyxxxyds-ctrl/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

Entry for the make.fun bounty
[Sum up 4 December's world news in one image](https://make.fun/bounty/news-image-20261204)
(prize $100, first place $20, top 50 paid; deadline 2026-12-06 08:00 Beijing time).

## What it does

`main.py` draws a single 1024x1024 infographic of the six biggest world
stories of December 4, 2026: a navy banner, six cards (2 columns x 3 rows)
each with a number badge, a hand-drawn vector icon, a headline and a
summary, and a sources footer.

The six stories:

1. **Blast at Russia's Nuclear Arms Center** — explosion and fire at the
   Sarov research centre kills five; officials say no radiation leak.
2. **Fake Transcript Fuels Russia-West Row** — the Kremlin circulates a
   fake Macron-Burnham call record; London and Paris call it a forgery.
3. **Houthi Strike Kills Syrian Navy Chief** — missile strike on a Saudi
   military base kills Syria's navy chief and three officers.
4. **Gonzalez Returns to Venezuela** — opposition leader Edmundo Gonzalez
   returns home after two years in exile.
5. **Nvidia CEO Grilled by U.S. Senate** — Jensen Huang tells a Senate
   hearing that advanced chips were smuggled abroad.
6. **U.S. Jobs Miss Expectations** — the U.S. economy sheds 6,000 jobs in
   November, missing expectations.

Sources: AP, SCMP, The Hindu, Just Security — Dec 4, 2026.

## Usage

```sh
python3 main.py
```

Requires Python 3.13 and the standard library only — no third-party
packages, no network, no font files. Writes `/output/entry.png`
(1024x1024 RGB, under 1 MiB). Set `ENTRY_OUTPUT` to write somewhere else;
if `/output` cannot be written, it falls back to `output/entry.png` next
to `main.py`.

## Determinism

The program reads no clock, no randomness and no environment except
`ENTRY_OUTPUT`. Text is rendered from glyph alpha masks baked into
`main.py` (rasterised at build time from DejaVu Sans / DejaVu Sans Bold),
and the PNG is encoded by hand (IHDR / IDAT / IEND, filter 0 per row,
`zlib.compress(..., 6)`, no time chunks). Three runs produce byte-identical
output:

- sha256 `bfed8235f30f21adfecaa98df72c3f2db336f8e3882c348d9a2232e4f2a77090`
- 1024x1024 RGB, 82,386 bytes

Revision (2026-12-06): the missile icon on card 3 was redrawn — the old
nose cone was a tiny sliver, the old fins were drawn in the same dark
colour as the body and sat on its centreline, so neither read at all.
The new icon has a larger pointed red nose cone, red fins that protrude
past the body's edge on both sides, and the flame trailing behind the
tail instead of over the body.

## License

MIT — see `LICENSE`.
