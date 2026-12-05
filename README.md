# news-image-20261204 — Sum up 4 December's world news in one image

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

- sha256 `d1c02f72df2c2bd29d930d3f5d8220fbfdc5477e81c1474251769e51fd5f72fe`
- 1024x1024 RGB, 82,332 bytes

## License

MIT — see `LICENSE`.
