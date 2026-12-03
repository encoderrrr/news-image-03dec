# news-image-03dec

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/encoderrrr/news-image-03dec/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/encoderrrr/news-image-03dec/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

Entry for the [make.fun "Sum up 3 December's world news in one image" bounty](https://make.fun/bounty/news-image-20261203).

## The image

A newspaper front page for **Thursday, 3 December 2026**, drawn entirely in
code (flat vector art + DejaVu type, no external images):

- **Lead — Kyiv:** Russian drone strikes across Ukraine killed at least 25
  people, officials said, and damaged the German embassy and the National
  Opera House in Kyiv. Ten died in the capital; six at a bus station in
  Kharkiv.
- **Beijing:** Xi Jinping and Kim Jong Un vowed deeper ties as Kim's first
  state visit to China ended, after talks and tea in Beijing.
- **Washington:** President Trump declared Syria eligible for U.S. military
  aid, a step toward restoring military ties with Damascus.
- **Also today:** Rubio warns the Ukraine war could spill into NATO
  territory; the Pentagon confirms China tested an orbital weapon in late
  October; the UAE pulls out of the U.S.-led Sudan peace group.

All facts as reported on 3 December 2026 (BBC, Reuters, Al Jazeera, Yonhap,
AP via Manila Times).

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# writes out/entry.png — a 1024x1024 PNG, byte-identical on every run
```

`main.ts` (Node 22, standard library only) copies the shipped `entry.png`
to the output directory and refuses to run if the image is past the gate's
limits (over 1 MiB, over 1024x1024, or not exactly 1024x1024).
