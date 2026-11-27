[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Kace2122/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Kace2122/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

# png-squeeze-01-run-20261127

Entry for make.fun's **Squeeze screenshots into the smallest PNG, 27 November 2026**
($100 pot, top 50 pay). One program, `main.ts`, reads 8 screenshots of
1280×720 RGBA from `/input/<id>/image.png` and writes the smallest lossless
PNG it can for each to `/output/<id>/image.png`.

## How it squeezes

- **Own PNG decoder** (colour types 0/2/3/4/6, bit depth 8, all five filters)
  and **own encoder** — pure Node.js built-ins, no dependencies, no network.
- **Adaptive colour form per image**: palette (ordered by count, and by
  luminance, transparent entries first) when the image holds at most 256
  colours; grey / grey+alpha when every pixel is grey; RGB / RGBA otherwise;
  a single fully-transparent value is keyed with `tRNS` instead of carrying
  an alpha channel.
- **Filter search**: each form is screened with per-row minimum-sum and
  fewest-distinct-pairs heuristics at zlib level 6, then the winning form
  gets a true brute-force per-row filter search — every filter weighed by its
  actual deflated size against the previous 32 KiB.
- **Final write** at zlib level 9 (plus the filtered strategy on small
  images, keeping whichever stream is smaller). Only IHDR / PLTE / tRNS /
  IDAT / IEND chunks, bit depth 8, one zlib stream — exactly what the
  checker reads.

Deterministic: same input bytes give same output bytes on every run, and the
work budget is fixed by the data, never by the clock, so it fits the 60 s
wall for the whole set of 8.

## Run

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
