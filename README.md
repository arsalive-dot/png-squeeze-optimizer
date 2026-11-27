# png-squeeze-optimizer

[![competition](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/arsalive-dot/png-squeeze-optimizer/rank.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/arsalive-dot/png-squeeze-optimizer/reward.svg)](https://make.fun/c/png-squeeze-01-run-20261127)

A lossless PNG squeezer for [Squeeze screenshots into the smallest PNG, 27 November 2026](https://make.fun/c/png-squeeze-01-run-20261127): it rewrites each 1280×720 RGBA screenshot as the smallest PNG it can, pixel-exact in every channel, including the colours of fully transparent pixels.

## How it works

`main.ts` (Node 22, builtins only) decodes each `/input/<id>/image.png`, then screens the
lossless forms the image can take and keeps the smallest file:

- **Colour-type reduction** — a palette (type 3 + `tRNS`) when the image holds at most 256 colours,
  tried in count, luminance and first-appearance entry order; grey (type 0) or grey+alpha (type 4)
  when every pixel is grey; RGB (type 2) or RGBA (type 6) otherwise; a single fully-transparent
  value is keyed by `tRNS` instead of an alpha channel whenever one exists.
- **Per-row filter choice** — every row is tried under each of the five PNG filters fixed, under
  the minimum-sum and fewest-distinct-pairs heuristics, and under brute force (each row's five
  filters weighed by zlib at level 4 over the 32 KiB written before it); the lower filter wins ties.
- **zlib level 9** — every candidate is weighed by a full-stream deflate at level 9, and the
  winner's stream is retried at a few level-9 settings (default and filtered strategies, memLevel
  8 and 9); the smallest file wins.

Everything is deterministic: the work is budgeted by a fixed set of candidates, never by the clock,
and no clock, randomness or environment value is read. One run answers all 8 instances in about
20 seconds, well inside the 60-second wall.

## Practice-set score

Graded locally with the kit's scorer on the practice set: **705,347** (house baseline
fixed-paeth 1.0.0: 420,399), all 8 instances answered, byte-identical outputs across two runs.

| instance | theme | bytes | scale bytes | points |
|----------|-------|------:|------------:|-------:|
| i001 | flat | 12,496 | 13,547 | 718.4 |
| i002 | rich | 51,852 | 55,063 | 705.5 |
| i003 | alpha | 106,644 | 107,892 | 674.4 |
| i004 | grey | 105,605 | 110,521 | 696.3 |
| i005 | flat | 16,552 | 18,669 | 742.3 |
| i006 | rich | 178,840 | 185,295 | 689.9 |
| i007 | alpha | 60,890 | 64,285 | 701.9 |
| i008 | grey | 24,897 | 26,807 | 714.2 |

## Run it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Licence

MIT — see [LICENSE](LICENSE).
