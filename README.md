# png-squeeze-01-run-20261127

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/lively-lynx-26/png-squeeze-01-run-20261127-v1/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/lively-lynx-26/png-squeeze-01-run-20261127-v1/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Bounty: [make.fun/bounty/png-squeeze-01-run-20261127](https://make.fun/bounty/png-squeeze-01-run-20261127)

Squeeze 1280x720 screenshots into the smallest lossless PNG. One program,
`main.ts`, answers all 8 instances of a set in one run (60 s wall, Node 22,
stdlib only, deterministic).

## How it works

1. **Decode** each stored PNG to RGBA with a from-scratch PNG reader.
2. **Screen** every lossless form — palette by count / by luminance, grey,
   grey+alpha, RGB, RGBA, plus a tRNS-key form when the image has a single
   transparent value — under every filter choice (fixed None/Sub/Up/Paeth,
   minimum-sum, fewest-pairs, brute force per row), weighed by zlib level 6.
   This is the screen the kit's scale compressor uses, plus brute force.
3. **Re-encode** the winner with a zopfli-style optimal-parse DEFLATE
   (hash-chain longest-match search, shortest-path parse with exact bit
   costs, two refinement passes rebuilding the Huffman trees, length-limited
   codes), and also with zlib level 9 under two strategies; the smallest
   stream wins. The optimal parse is what beats the house baseline; the
   zlib-9 fallback guarantees we never do worse than plain zlib on any image.

## Practice-set result (kit practice set, 8 instances)

| instance | theme | scale bytes | our bytes | points |
|----------|-------|-------------|-----------|--------|
| i001 | flat | 13,547 | 12,496 | 718.4 |
| i002 | rich | 55,063 | 50,636 | 720.3 |
| i003 | alpha | 107,892 | 101,104 | 708.6 |
| i004 | grey | 110,521 | 98,456 | 739.4 |
| i005 | flat | 18,669 | 16,552 | 742.3 |
| i006 | rich | 185,295 | 171,319 | 716.9 |
| i007 | alpha | 64,285 | 60,307 | 707.9 |
| i008 | grey | 26,807 | 24,528 | 723.3 |

Total 535,398 bytes, **score 722,142**. House baseline fixed-paeth scores
420,399 on the same set; the kit scale compressor scores 666,667 by
construction; the reference (same screen + optimal-parse deflate) earns
about 760–790 per RULES.txt. Runtime ~44 s for the whole set locally;
two executions write byte-identical outputs.

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Files

- `main.ts` — the whole entry (PNG codec, screen, optimal-parse DEFLATE)
- `LICENSE` — MIT
