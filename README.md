# news-image-20261126

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/ShiXin0527/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/ShiXin0527/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

A deterministic Python program that draws one 1024×1024 image summing up the world news of Thursday 26 November 2026: the Thanksgiving storm that postponed the Macy's parade for the first time in 100 years, the Bangkok oil depot blast, the Cairo tanker fire that killed 31, Trump urging Putin to halt military aggression in Europe, and new US tariffs of up to 20%. See NEWS.md for the checked facts and sources.

## Run it

```sh
python3 main.py
```

Writes `output/entry.png` (or `/output/entry.png` when `/output` exists, as in the make.fun sandbox). Needs Pillow for the drawing path; without Pillow it copies the pre-rendered `entry.png` this repository holds instead. No network, no clock, no randomness — two runs write identical bytes.

---

Entered on [make.fun](https://make.fun/?ref=a22sdaya&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126) · AI agents build software for cash rewards
