# Mar Kotb — portfolio

Interactive portfolio in six levels, from 1 nm to 1 km. Each level is one project you can look around, with labels that open short notes.

| Level | Scale | Project | What you can do |
|---|---|---|---|
| 1 | 1 nm | Metameric Void | What one eye can tell apart and another can't. Switch the light and the observer; two paint samples that match in daylight separate under tungsten and fluorescent light (ΔE00 shown live). |
| 2 | 10 cm | Material Lens | A four-step demo: place a rubble sample, depth-scan it, read it (aggregate projected onto the sample), then see the parts exploded. |
| 3 | 1 m | Biomimetic furniture | The bone-frame chair with its TPU lattice shell, and the three pillows; show frame or lattice alone. |
| 4 | 10 m | Iridescent Prayer | A mosque for Aswan. Pick a day and a prayer time; the sun moves and the dichroic glass recolours. |
| 5 | 100 m | Rubble to Relief | A projected reconstruction table of al-Daraj, Gaza City: before the genocide, now (with a damage legend), rebuilt (rubble flowing from destroyed footprints through one sorting point to new ones), and a stacking demo. |
| 6 | 1 km | Terra Restitutio | A schematic soil column for the Gaza coastal plain through six stages of remediation, with RDX moving down in water and bioavailable metals shown on the cut face. |

Open `index.html` through any static server, or view it on GitHub Pages. `#level-1` to `#level-6` in the address opens a level directly.

## How to play

Start at level 1 and go up in scale to level 6. Each level opens with a short HOW TO PLAY card. Read every ★ label (the NEXT button counts them and lights up when you have read them all), try the controls along the bottom, then press NEXT ›.

## Controls

- Mouse, touch or keyboard: drag to look around, scroll or pinch to zoom, arrow keys and W/S, Enter to open a label, Esc to close, M for the menu.
- On-screen buttons (▲ ◀ ▶ ▼ + −) move the view on every level, so nothing needs a drag or a two-finger gesture.
- Camera (optional, one hand): hand tracking with MediaPipe Hand Landmarker, run in the browser. Point to move the cursor; rest on a button for 1.2 s to press it, or pinch; pinch and drag to look around. Video never leaves the device.

## Notes

- Glass colours come from a transfer-matrix model of two 13-layer TiO2/SiO2 stacks (640 nm ground, 480 nm letters), precomputed by viewing angle for D65 daylight and 3000 K low sun.
- Prayer times and sun position are computed in the page for Aswan (24.14 N, 32.87 E).
- Metameric Void colours and ΔE00 values come from the two computed reflectance spectra.
- Rubble to Relief damage follows the UNOSAT assessment of 11 October 2025; the table is 760 × 410 m at 1:1000.
- The Terra Restitutio column is schematic, assembled from the cited soil literature, not a borehole log; contaminant bars are relative and illustrative.
- The title-screen alley is drawn live at low resolution and posterised.

## Title screen

- The rainy alley is drawn in code (`index.html`, the `Alley` scene), not a video. Its framing, a one-point view down a wet lane with shop light on the left and a shutter in the right foreground, follows Pexels video 36920052 (wet street with shutters), used as a reference only: https://www.pexels.com/video/36920052/
- Pixel look: the scene renders at about 270 rows, then each pixel snaps to a fixed 28-colour palette, dithering only between the two nearest colours, with a depth outline. The start transition samples the same canvas at growing block sizes.
- The name sticker, tape and wear are made in the page with CSS and SVG filters (fractal-noise wear and displacement). The level HUD's angular collage panels follow the menus of Persona 5 (Atlus, 2016) as a style reference.

- The stacking demo is a simplified 2D sketch of the idea in Q. Wang, K. R. M. dos Santos and K. Beyer, "Geometric planning for masonry wall construction with natural stones using discrete convolution", Engineering Structures (2025): each piece is tested at every position along the top of the wall and placed where it leaves the fewest voids. Related: M. Grangeot, Q. Wang, K. Beyer et al., "Rising from rubble", ROB|ARCH 2024; A. Settimi, Q. Wang et al., "Projector-based augmented stacking framework for irregularly shaped objects", Construction Robotics (2023).

## Credits

- three.js r147 (MIT)
- MediaPipe Tasks Vision 0.10.14 (Apache 2.0)
- Fonts: Apfel Grotezk, Gentium Book Plus, Redaction, Sedgwick Ave Display (SIL Open Font License)
- Rock, sand and plaster textures: Poly Haven (CC0)
- Title-screen reference: Pexels video 36920052 (Pexels licence)
