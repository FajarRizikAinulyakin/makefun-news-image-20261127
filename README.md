# Front page: the world news of Friday 27 November 2026

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/FajarRizikAinulyakin/makefun-news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/FajarRizikAinulyakin/makefun-news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

This repository holds a single image: a 1024 by 1024 newspaper front
page for Friday 27 November 2026, published under the MIT license.

The front page, "THE WORLD TODAY", sums up the day's world news:

- **Lead:** A drone strike in Kuwait killed two Italian technicians
  working for German arms maker Rheinmetall at an air defence station
  — an attack Italy and Kuwait blamed on Iran. Tehran denied any
  role and called it a false flag (Reuters, BBC).
- **Oil:** A Houthi-blamed strike on Saudi Aramco's Jazan refinery
  killed a Nepali worker and halted some operations; Brent crude
  settled at $96.57 a barrel, up 2.1% (Reuters).
- **Gaza:** Israeli strikes killed at least 10 people in Gaza,
  including Hamas deputy education minister Khaled Abu Nada. Hamas
  said it would consult other factions on a response as the
  year-old ceasefire strains (Reuters).
- **United States:** A Thanksgiving nor'easter battered the East
  Coast, cutting power to more than 900,000 homes and cancelling
  over 400 flights; New York postponed the Macy's parade for the
  first time in its 100 years (Reuters, BBC).
- **Ukraine:** In a BBC interview, Zelensky said delays to Patriot
  missiles cost lives and called Trump's embrace of Putin as "my
  friend" very strange; Trump said he asked Putin to pull back in
  Europe (BBC).
- **Britain:** UK net migration fell to 77,000 in the year to June,
  down 92% from the 944,000 peak of 2023, official figures showed;
  asylum claims also fell (ONS via BBC, Reuters).

In brief: Diesel tanker Med Emre capsized off Ibiza, killing one of
17 crew; China accused the US of political manipulation over its new
tariffs; New Zealand's final election count confirmed the make-up of
parliament; French actor Gerard Depardieu will stand trial over an
alleged rape in 2018; Trump sought a probe into allegedly fake US GDP
figures after growth was revised up to 4.3%.

## The program

`main.py` is a standard-library-only Python program. Run it and it
draws the front page from scratch — text with a built-in 5x7 bitmap
font, rules and panels on a raster canvas, encoded as a PNG with
`zlib` and `struct` — and writes it to the output directory
(`$MAKEFUN_OUTPUT_DIR`, or `/output` by default). It takes no
arguments, uses no network, and produces identical bytes on every
run; the output is checked against the SHA-256 digest recorded in
the program.

## Files

- `entry.png` — the 1024 by 1024 front page (23,401 bytes)
- `main.py` — the drawing program
- `LICENSE` — MIT license
