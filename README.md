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
- **zlib level 9** — every candidate is weighed by a full-stream deflate at level 6 (its ranking
  matches level 9's on these images, and it is faster), and the winner's stream is retried at a
  few level-9 settings (default and filtered strategies, memLevel 8 and 9); the smallest file wins.
- **Optimal-parse deflate** — the winner's filtered data is re-compressed with the entry's own
  shortest-path deflate (hash-chain + row-above match finding, dynamic Huffman tables per 1 MB
  block); whichever of the zlib and the optimal-parse streams is smaller wins. On the practice
  set the optimal-parse stream beats zlib level 9 by 3–10% per instance.

Everything is deterministic: the work is budgeted by a fixed set of candidates, never by the clock,
and no clock, randomness or environment value is read. One run answers all 8 instances in about
32 seconds, well inside the 60-second wall.

## Practice-set score

Graded locally with the kit's scorer on the practice set: **736,594** (house baseline
fixed-paeth 1.0.0: 420,399; the reference compressor scores about 760,000–790,000), all 8
instances answered, byte-identical outputs across two runs, about 32 seconds wall for the set
(wall budget 60 seconds).

| instance | theme | bytes | scale bytes | points |
|----------|-------|------:|------------:|-------:|
| i001 | flat | 11,324 | 13,547 | 776.0 |
| i002 | rich | 49,205 | 55,063 | 737.6 |
| i003 | alpha | 101,449 | 107,892 | 706.5 |
| i004 | grey | 101,564 | 110,521 | 720.7 |
| i005 | flat | 15,481 | 18,669 | 780.5 |
| i006 | rich | 174,872 | 185,295 | 704.2 |
| i007 | alpha | 59,225 | 64,285 | 719.1 |
| i008 | grey | 23,530 | 26,807 | 748.2 |

## Run it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Licence

MIT — see [LICENSE](LICENSE).
