[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![make.fun · png-squeeze-01-run-20261127 rank](https://make.fun/badge/png-squeeze-01-run-20261127/huahhhas/png-squeeze-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![make.fun · png-squeeze-01-run-20261127 reward](https://make.fun/badge/png-squeeze-01-run-20261127/huahhhas/png-squeeze-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

# png-squeeze — smallest lossless PNG for 1280×720 screenshots

`main.ts` (Node 22, built-ins only) reads each `/input/<id>/image.png`
(1280×720 RGBA) and writes the same pixels losslessly as the smallest PNG
it can find, in one run for all 8 instances, deterministically, well inside
the 60 s wall budget (~19 s locally).

How it squeezes:

- **Colour reduction per image** — palette (≤ 256 colours, tried in count,
  luminance and RGB order), grey, grey+alpha, RGB, RGBA, plus a `tRNS` key
  when the image is opaque except for one transparent colour.
- **Per-scanline filter search** — fixed filters, minimum-absolute-sum,
  fewest-distinct-byte-pairs, and brute force (each row's five filters
  weighed by a small zlib run over the preceding 32 KiB).
- **Deflate** — every candidate screened at zlib level 6; the best three
  re-compressed at level 9 (default, filtered and RLE strategies, memLevel 9)
  and the smallest file kept, PLTE/tRNS chunk overhead counted.

Practice set (kit `grade-local`, `--driver process`): **score 703,048**
(i001 718,370 · i002 700,442 · i003 665,035 · i004 692,439 · i005 742,251 ·
i006 689,890 · i007 701,871 · i008 714,083), all 8 answered, deterministic
(two executions byte-identical). House baseline fixed-paeth 1.0.0 scores
420,399 on the same practice set.

## Run

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Licence

MIT — see [LICENSE](LICENSE).
