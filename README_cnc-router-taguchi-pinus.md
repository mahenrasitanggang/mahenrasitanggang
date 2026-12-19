# Laptop-Based Mini CNC Router and Taguchi Optimization for Pinus merkusii

Designed, built, and commissioned a 3-axis CNC router, then used a Taguchi L9 experiment to find the spindle speed, feed rate, and depth of cut that give the smoothest surface on Pinus merkusii wood. Lowest roughness: **Ra 4.690 µm**, 58% lower than the roughest trial (Ra 11.226 µm).

![CNC router, full machine](images/cnc-router-machine.jpg)

**Context:** Final project, D3 Mechanical Engineering, Politeknik Negeri Medan, May to Jul 2026. Defended before a 3-member examiner panel (Jul 2026).
**My role:** [designed, built, programmed, tested, and analyzed myself / with ...].

## Problem
Machining parameters strongly affect surface quality, and wood is harder to finish than metal because of grain and fibre tear-out. A low-cost machine needs tuned parameters to give an acceptable surface. [Add 1 to 2 sentences on why Pinus merkusii and why a mini CNC.]

## Machine
| Item | Detail |
|---|---|
| Type | 3-axis CNC router, laptop-controlled |
| Work area | 300×300×100 mm |
| Frame | Aluminum extrusion |
| Motors | NEMA 23 and NEMA 17 steppers |
| Drive | T8 lead screws, TB6600 drivers |
| Controller | Mach3 |
| Spindle and tool | [spindle power and tool type: verify against the machine] |
| Component cost | Rp 7.2 million |

Designed in SolidWorks. Toolpaths and G-code: [software used, e.g. Vectric Aspire].

![Electronics and wiring](images/electronics-wiring.jpg)

## Validation
- Mechanical, electrical, software, and spindle-speed (tachometer) tests.
- Dimensional accuracy test: 40 mm square and Ø40 mm circle with **1.0 to 1.5% error** (square 39.4 mm = 1.50%, circle 39.6 mm = 1.00%).

![Accuracy test pieces](images/accuracy-test.jpg)

## Experiment
- **Design:** Taguchi L9 (3 factors × 3 levels), 9 trials instead of 27 for a full factorial.
- **Factors and levels:** spindle speed [levels] RPM, feed rate [levels] mm/min, depth of cut [levels] mm.
- **Specimen:** [size, one specimen per trial].
- **Measurement:** Ra with Mitutoyo SJ-210, 3 points per specimen.
- **Analysis:** S/N ratio, main effects, and ANOVA in Minitab.

![Machined specimens](images/specimens.jpg)

## Results
| Result | Value |
|---|---|
| Best trial | 18,000 RPM, 600 mm/min, 0.5 mm depth of cut, **Ra 4.690 µm** |
| Roughest trial | Ra 11.226 µm (18,000 RPM, 800 mm/min, 0.7 mm) |
| Improvement | 58% lower than the roughest trial |
| ANOVA contribution | Depth of cut 49.1%, feed rate 44.9%, spindle speed 2.8% |
| Combined | Depth of cut and feed rate account for about 94% of roughness variation |

![Main effects plot](images/main-effects-plot.png)

## Limitations
- All ANOVA p-values are above 0.05, so the effects are not statistically significant at 95% confidence. I report them as contributions.
- Each trial used one specimen with three measurement points, not repeated trials.
- The S/N response ranks feed rate first, while ANOVA ranks depth of cut first. [Add one sentence on why you think this happens, e.g. few trials and few error degrees of freedom.]
- The best setting matched trial 8, so no separate confirmation run was made.

## What I would do next
[e.g. repeat each trial, add a confirmation run, test more factor levels and tool types.]

## Files
- `src/` G-code and CAM files
- `docs/` thesis report (PDF), Minitab data
- `images/` machine, test, and specimen photos

Contact: mahenrasitanggang000@gmail.com | [LinkedIn](https://www.linkedin.com/in/mahenra-sitanggang-480606290)
