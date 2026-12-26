[简体中文](README.zh_CN.md)

# ✨ NightSky

**Open this page tonight, and the Moon in it is tonight's Moon.**

Not a stock picture, not a random phase — NightSky computes the Moon's actual age from the synodic month and shows you the phase that's really up there, named in the corner: *Waxing Crescent*, *Waning Gibbous*… Around it, a procedural starfield twinkles, seven planets drift by, and music plays. It's a window you keep open.

[![▶ Live demo](https://img.shields.io/badge/%E2%96%B6_Live_demo-x.kkii.org-2ea44f?style=for-the-badge)](https://x.kkii.org)
[![GitHub stars](https://img.shields.io/github/stars/sunorz/NightSky?style=for-the-badge&color=f5c518)](https://github.com/sunorz/NightSky/stargazers)

[![NightSky live demo](screenshots/nightsky-moon.jpg)](https://x.kkii.org)

[![NightSky references](screenshots/nightsky-references.jpg)](https://x.kkii.org)

## Why it's worth a tab

- 🌙 **The Moon is real.** Its age is calculated from a known new moon (2000-01-06 18:14 UTC) modulo the synodic month (29.530588853 days), rendered in 24 frames with a hard terminator — and labelled with its proper phase name. Come back in a week; it will have changed, because the sky did.
- ⭐ **No two visits alike.** Star positions, sizes and twinkle are generated fresh every load — your sky is yours.
- 🪐 **Seven planets on parade.** Mercury through Neptune drift through the field, each with its own face.
- 🎵 **Made to linger.** Background music, slow motion, nothing to click, nothing to win. Put it on a second screen and let the room get quieter.
- 📚 **It shows its homework.** A built-in references page collects the NASA and astronomy sources behind the Milky Way notes — a toy that cites its sources.

> Honest fine print: the Moon's *phase* is computed from the real date; star and planet positions and sizes are artistic, not an ephemeris. This is a poem with correct moonlight.

## How the Moon works

```js
// Moon age in days, from the 2000-01-06 new moon,
// modulo the synodic month (29.530588853 days).
// Frame = floor(ageDays / 29.53 * 24), clamped to 0-23.
```

The age picks one of 24 Moon frames and one of the eight named phases (New Moon → Waxing Crescent → … → Waning Crescent), so the label in the corner always matches the light.

## Run locally

It's a static page — no build step:

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

## Tech

- Canvas starfield with procedurally placed, sized and twinkling stars
- Moon phase from synodic-month arithmetic, 24-frame rendering
- Vanilla JavaScript + jQuery, planet and Moon imagery in `images/`

## ⭐ Like the view?

Give it a star — it's the one kind of star this page can't generate by itself. Stars help other night owls find their window.

**More tiny worlds by Sunplace:** [🌕 Take Care of the Moon](https://github.com/sunorz/toys) — press, rub and spin a Moon that lives in a swim ring.

© 2026 Sunplace
