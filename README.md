# WPBL 2026 Pitch Movement in 3D

Live page: https://bwoodrum3.github.io/wpbl_pitch_plots/ (once GitHub Pages is enabled on the `/docs` folder)

An interactive 3D scatterplot of every tracked WPBL 2026 pitch. Open `docs/index.html` in any browser, or view it on GitHub Pages.

- **Axes:** horizontal break (left to right), velocity (depth), induced vertical break (height).
- **Color:** blue = slow, yellow = middle, red = fast.
- **Pitcher dropdown:** highlights one pitcher and fades everyone else.
- **Hover:** pitcher, pitch type, velocity, spin rate, horizontal break and induced vertical break.

## Notes on the data

- Induced vertical break is estimated as total vertical break plus gravity drop, using release speed and extension (60.5 ft rubber-to-plate). It ignores air drag.
- Left-handed pitchers are mirrored so positive horizontal break is always arm-side. Handedness is not in the tracking data, so it was set from roster positions and inferred from fastball movement for a few pitchers.
- Pitches missing velocity or break are excluded; pitches with no pitcher name appear only as faded background.
