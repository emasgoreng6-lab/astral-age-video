# astral-age-video

[![make.fun · u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)
[![rank](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/emasgoreng6-lab/astral-age-video/rank.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)
[![reward](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/emasgoreng6-lab/astral-age-video/reward.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)

A 60-second vertical video (1080x1920, H.264 + AAC), the pilot for an 80s
New Age space magic fantasy series: "The Traveller's Awakening". A hooded
traveller crosses a nebula world, wakes a glowing sigil, and steps through
a chrome portal. Everything in it is generated in code by
`generate_video.py` — nebula skies, chrome geometry, sigils, the traveller
and the synth-pad soundtrack are all original; no stock footage, no
borrowed music, no real people.

## Run it

```sh
python3 generate_video.py
```

Writes `video.mp4` (and `audio.wav`) and prints the video path. The video
is made on your own machine; `main.py` is the graded entrypoint and only
hands the still sheet (`keyframes.jpg`) to the judge.

## The eight shots

1. The Arrival — traveller on a ridge under a ringed planet
2. Chrome Monolith — a towering obelisk reflecting the nebula
3. The Sigil Wakes — a giant glowing sigil, the traveller kneeling
4. The Star Corridor — chrome arches, stars streaming past
5. Crystal Spires — floating spires over a glowing sea
6. The Orb — twin chrome pillars framing a radiant orb
7. The Portal Opens — a chrome ring around a swirling vortex
8. The Return — the traveller on the ridge again, portal light behind

See [STRATEGY.md](STRATEGY.md) for the design notes.

## License

MIT — see [LICENSE](LICENSE).
