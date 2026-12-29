# Amsterdam tap water for aged sheng and shou

Added 17 Dec 2026. Calculated from Waternet's 2025 annual reports, not yet measured or tasted.

## What is in it (Waternet, 2025 annual averages)

Waternet says every customer gets the same water (7.8 °dH). It comes from two plants; which one feeds a given address is not stated. The two are close enough that one recipe works for both.

| | Leiduin | Weesperkarspel | Used here |
| --- | --- | --- | --- |
| Mg (ppm as CaCO3) | 41 (9.8 mg/L) | 28 (6.8 mg/L) | 34 |
| Ca (ppm as CaCO3) | 100 (40.1 mg/L) | 110 (44.1 mg/L) | 105 |
| KH (ppm as CaCO3) | 148 (181 mg/L bicarbonate) | 170 (207 mg/L bicarbonate) | 159 |
| Sodium | 63 mg/L | 55 mg/L | 59 |
| Chloride | 61 mg/L | 58 mg/L | |
| Sulfate | 45 mg/L | 7 mg/L | |
| pH | 8.1 | 8.0 | |
| Conductivity | 528 µS/cm | 484 µS/cm | |

Mg / Ca / KH about **34 / 105 / 159**. Same catch as Eindhoven: KH is higher than GH, so the tap share is set by KH. New compared with Eindhoven: about 4x the sodium (about 59 vs 15.5 mg/L). At 16 to 25% tap that becomes 9 to 15 mg/L.

Plain tap TDS: estimated reading about 250 (from conductivity, using Eindhoven's 250 µS/cm = 124 reading). Measure it, stirred, and use that as the reference.

## Recipes (per 1 L, tap first, then ZeroWater, then minerals)

The current dark tea recipe (26 / 40 / 44, since 29 Dec 2026) is in `recipes.md`, with Amsterdam amounts. The shou rows below are the earlier, lighter version.

| Recipe | Target | Tap to | ZeroWater to | Mg to | Ca to | TDS (est.) |
| --- | --- | --- | --- | --- | --- | --- |
| Shou (earlier version) | 25 / 30 / 32 | 200 g | 1000 g | 1000.64 g | 1000.96 g | about 85 |
| Aged sheng | 25 / 30 / 25 | 160 g | 1000 g | 1000.69 g | 1001.15 g | about 80 |
| No bottles, shou | 9 / 26 / 40 | 250 g | 1000 g | none | none | about 65 |
| No bottles, lighter | 7 / 21 / 32 | 200 g | 1000 g | none | none | about 50 |

The Mg and Ca readings are for bottles made at the strength in `bottles.md`. Using drops? Work out your own count from the ppm to add (see `recipes.md`):

| Recipe | For 500 g: tap to | For 1000 g: tap to | Add (ppm) |
| --- | --- | --- | --- |
| Shou (earlier version) | 100 g | 200 g | Mg 18, Ca 9 |
| Aged sheng | 80 g | 160 g | Mg 20, Ca 13 |

- Station spread (Leiduin vs Weesperkarspel) moves the result by about 1 to 2 ppm at these tap shares. Ignore it.
- TDS estimates: tap reading x tap share, plus about 1.2 per ppm of Mg or Ca added. Rescale once the plain tap is measured.
- Tuning as in `recipes.md`: 10 g tap per litre is about +1.6 KH and +1.4 GH.

## Why these targets (theory, not tested)

- The earlier shou version uses the old dark-tea target (25 / 30 / 32), which came from one roasted oolong tasting, not from shou itself.
- Aged sheng gets KH 25 instead of 32: raw pu-erh lost aroma and gained bitterness with more Ca and TDS (Zhao et al. 2026), and bicarbonate lowers aroma (Zhang et al. 2025). Both studies, but on young pu-erh and green tea, not aged sheng. See `research.md`.
- The no-bottle blends have little Mg and more KH than GH. Probably fine for robust shou; expect a thinner, more muted cup for sheng. Useful when travelling.

## Not covered by the report

Chlorine is not listed (Dutch tap is generally unchlorinated; not confirmed in the report). House pipes and standing water: run the cold tap a few seconds first.

Sources: Waternet 2025 annual reports, [Leiduin](https://www.waternet.nl/siteassets/ons-water/drinkwater/waterkwaliteit-rapporten/2025/drinkwater-leiduin-wettelijk-2025-jaar.pdf) and [Weesperkarspel](https://www.waternet.nl/siteassets/ons-water/drinkwater/waterkwaliteit-rapporten/2025/drinkwater-weesperkarspel-wettelijk-2025-jaar.pdf); [Waternet hardness page](https://www.waternet.nl/en/service-and-contact/tap-water/tap-water-hardness/).
