# One Day in the News — Saturday 5 December 2026


[![make.fun](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205)
[![Rank](https://make.fun/badge/news-image-20261205/hong1231239/makefun-news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205)
[![Reward](https://make.fun/badge/news-image-20261205/hong1231239/makefun-news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205)


A newspaper front page summing up the world news of Saturday 5 December 2026,
drawn programmatically and shipped as a single image. `main.ts` copies
`entry.png` to `/output/entry.png`.


**Stories on the page** (all reported on 5 December 2026):


1. **The Gulf (lead)** — A US F-16 crashed into the sea near the Strait of
   Hormuz; the pilot ejected and was picked up by a US Navy drone boat off
   Oman, while Iran warned at the Doha Forum that the conflict could
   escalate at any moment. (AP, SCMP)
2. **United States** — Former Army Maj. Nidal Hasan was executed by firing
   squad at Fort Hood, Texas, for the 2009 shooting that killed 13 people —
   the first US military execution since 1961. (AP)
3. **China** — A semi-truck tyre fire trapped a bus of 40 passengers inside
   the Jikeng Tunnel in Fujian; the death toll rose to 26 on Saturday.
   (CCTV, Xinhua)
4. **Tech & security** — MI6 chief Blaise Metreweli warned at the Doha
   Forum that AI poses "potentially catastrophic risks" and a period of
   broad cyber disruption lies ahead. (Al Jazeera, Reuters)
5. **Space** — China's Tianwen-2 probe sampled the near-Earth asteroid
   Kamo'oalewa, the smallest body ever sampled; the samples return in 2027.
6. **Africa** — 1.15 million Gambians voted for president by dropping
   marbles into metal drums; Adama Barrow seeks a third term. (AP)
7. **Also:** 8 killed (3 foreigners) in the Reko Diq mine attack in
   Pakistan; ex-NSA John Bolton sentenced to 6 months and a $2.25M fine;
   Christine Lagarde tapped to chair the World Economic Forum; Gulf leaders
   at the Doha Forum urged an exit strategy for the US–Iran war.


Built with the make.fun news-image kit. Entry image: 1024×1024 PNG,
472,414 bytes. The drawing script (`draw_v2.py`, kept beside the repo)
renders it deterministically with Pillow from the DejaVu fonts, at 2×
supersampling downscaled with LANCZOS for crisp edges.


## Run it


```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```


Two runs write byte-identical files.


## Verification


The entry was checked by running it twice into separate output folders and
comparing the two outputs byte for byte; they matched. The picture is a
single square PNG, well inside the size cap, and the page was eyeballed for
overflowing or overlapping text before submitting.

