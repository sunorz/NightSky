# NightSky
Moon phases and stars in the page.

The positions and sizes of the stars and planets, and the angle of the Moon on this site do not reflect actual conditions.

# Effects

## BaseCode
- Stars position randomized
- Stars size randomized
- Stars flashing randomly

## ChangedLog

### v2.1.0
- 3D Shenzhou spacecraft (Three.js) now orbits the moon; click the moon to show or hide it
- 3-step onboarding guide: tap the moon, tap a planet, then go play; auto-advances, skippable, reopens with ?; desktop card 800px, text unified to one soft gray
- Guide step 1 notes iOS/macOS users must turn off system silent mode to hear the music
- Text selection disabled everywhere (no iOS long-press magnifier); tap highlight disabled everywhere
- References show URLs as plain text instead of links
  
### v2.0.0
- All imagery is now NASA public domain: Moon phase sprite from the NASA Lunar Reconnaissance Orbiter mosaic, planet thumbnails from NASA photos (MESSENGER, Hubble, Cassini, Voyager 2, Juno); copyright/credits sections removed
- Real moon phase from a free API (Asia/Shanghai); Milky Way follows NASA-shaped reality (65-degree band, Great Rift gap)
- Responsive starfield: stars regenerate on resize/zoom (150 ms debounce), count scales with viewport area (up to 5000 desktop / 2000 mobile), size compensates zoom; zooming out blocked
- Help button now shows an information (i) icon; Information page holds references and implementation notes
- Background music no longer preloads; it loads only when the moon is tapped. bgm.mp3 is no longer in the repo (local-only on the live server)
- Moon double-click always creates a planet (mobile double-tap supported); moon no longer shows through the loading cover; the click-the-moon spaceship was removed; license changed to Sunplace Non-Commercial Attribution License (SNCAL) v1.0
  
### v1.1.1
- Replacing the planet's big picture
- Fixed the problem of incomplete display of horizontal screen on mobile devices
- Make certain elements unselectable by users
  
### v1.1.0

- Decrease twinkle frequency
- Reduce the number of twinkling stars
- Increase the total number of stars
- Clicking on a planet or double clicking on a moon phase will jump to a larger view of the planets (not randomized to any planet will not be implemented)

### v1.0.0
- Random color of stars
- Add moon phase changes
- Moon phases vary with hourly patterns
- Planets appear randomly
- Planets position are randomized
- Gaussian blurring of planets and stars
- Random angle of the moon and planets
- Find message appears when planets appear

### v1.0.1
- Remove tips
- Mouse over planets zooms in and becomes clearer
- Reduced size of planet size
- Randomized the length of the stars' blinking animation
- Modified the probability of stars' colors appearing
  
# 其他语言
[简体中文](README.zh_CN.md)
