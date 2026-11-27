# Build report — news-image-20261127

Built 27 November 2026 (session started after the bounty opened at
2026-11-27T00:00:00Z). Bounty: "Sum up 27 November's world news in
one image", free entry, pot $100 (1st $20), deadline
2026-11-29T00:00:00Z.
Kit downloaded from https://make.fun/c/news-image-20261127/kit and read
(RULES.txt, competition.yaml, kit.json) before building.

## Stories chosen (all verified against real reporting)

1. **Lead — Drone strike in Kuwait kills two Italians.** Several
   Iranian-made drones targeted Kuwaiti military installations,
   including an air defence detection station where two Italian
   technicians for Rheinmetall Italia were working; both died of
   their injuries, and a Pakistani national and a Kuwaiti army
   captain were also hurt. Italy and Kuwait blamed Iran; Tehran
   denied any role and called it a false flag. Source: Reuters
   (27 Nov 2026, via carriers), BBC, 27 Nov 2026.
2. **Oil jumps on Jazan refinery strike.** A hostile aerial
   projectile hit Saudi Aramco's Jazan refinery (400,000 barrels a
   day), killing a Nepali worker, injuring several others and
   temporarily halting some operations. The Saudi-led coalition
   blamed the Houthis. Brent front-month futures settled at $96.57,
   up $1.96 (+2.1%); WTI was up 1.4% at $84.84 (no US settlement,
   Thanksgiving). Source: Reuters, 26 Nov 2026.
3. **Gaza — Hamas weighs response as Israel kills 10.** Israeli
   strikes killed at least 10 people in Gaza, including Hamas
   deputy education minister Khaled Abu Nada (killed with his wife
   in Deir al-Balah). Hamas chief Khalil al-Hayya said the group
   would consult other Palestinian factions on a response as the
   year-old ceasefire strains. Source: Reuters, 26 Nov 2026.
4. **Thanksgiving storm batters the US East Coast.** A nor'easter
   cut power to more than 900,000 homes and businesses, cancelled
   over 400 flights and delayed more than 2,000; New York postponed
   the Macy's Thanksgiving Day Parade to Saturday, the first
   postponement in its 100-year history. Source: Reuters / BBC,
   26 Nov 2026.
5. **Zelensky: US too focused on Middle East.** In a BBC interview
   in Kyiv, Zelensky said delays to Patriot missile deliveries cost
   Ukrainian lives, that the US is not pushing Russia hard enough,
   and called Trump's embrace of Putin as "my friend" very strange.
   Trump said he asked Putin to pull back military aggression in
   Europe. Source: BBC, 26 Nov 2026.
6. **UK net migration falls to lowest since 1997.** Net migration
   fell to 77,000 in the year to June 2026, down from 204,000 a
   year earlier and 92% below the 944,000 peak of March 2023;
   asylum claims also fell. Source: ONS via BBC / Reuters,
   26 Nov 2026.

In brief: diesel tanker Med Emre capsized off Ibiza, killing one of
17 crew, with up to 7,000 tonnes of diesel aboard (Reuters); China
accused the US of political manipulation over its new tariffs on
factory overcapacity (Reuters); New Zealand's final election count
confirmed the make-up of parliament (Reuters); French actor Gerard
Depardieu will stand trial over an alleged rape in 2018, a court
ruled (BBC); Trump sought a probe into allegedly fake US GDP figures
after growth was revised up to 4.3% (Mint).

Note on dates: built at ~00:54 UTC on 27 Nov, so the page uses the
freshest news first reported late on 26 Nov UTC / early 27 Nov — the
same approach as the previous daily editions. Every fact above was
verified against at least one real source; nothing was invented.

## Files

- `entry.png` — 1024x1024 PNG, 23,401 bytes (limit 1 MiB)
  SHA-256: 7f76fbae0e5775f3af3c7d4f69ccca31b5f9b63a6467bf7f7e68d1db1453ae0d
- `main.py` — 14,131 bytes; stdlib only (hashlib, os, struct, sys,
  zlib). Draws the page from scratch with a built-in 5x7 bitmap font
  and a hand-rolled PNG encoder; no PIL, no network, no arguments.
- `README.md` — 3,247 bytes
- `LICENSE` — MIT license (kit starter text), 1,104 bytes
- `BUILD-REPORT.md` — this file

## Verification

- `main.py` run twice into two different output dirs: outputs
  byte-identical (`cmp` clean), and identical to `entry.png`.
- SHA-256 digest check inside `main.py` (EXPECTED_SHA256) passes on
  every run.
- PNG header valid, dimensions exactly 1024x1024, size 23,401 bytes
  (<= 1,048,576), all chunk CRCs valid, no trailing bytes after IEND.
- Imports verified stdlib-only; `py_compile` clean.
- Layout verified by decoding the PNG and rendering an ASCII
  downsample: masthead, dateline, lead headline, oil panel, two
  story columns, IN BRIEF box and footer all render in place; ink
  bounding box x 36..987, y 30..991 — no ink at the right edge
  (x >= 990) or bottom (y >= 1000).
- One layout overflow (38 px) during the first run was fixed by
  tightening line leading and trimming two texts; no content was cut.

## Blockers

None. Entry is complete and ready for repo creation, kit check and
submit (handled by the parent run — not done in this session).
