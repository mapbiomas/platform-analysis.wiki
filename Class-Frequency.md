Script: [`codes/analysis_2_frequency.js`](https://github.com/mapbiomas/platform-analysis/blob/main/codes/analysis_2_frequency.js). The calculation is in the function `getClassFrequency`.

*Description:* Counts the total number of years the pixel was classified as the `targetClass` throughout the time series (1985–2024), consecutive or not.

*What it shows:* Unlike "Age," frequency does not require consecutive years, so it reveals the recurrence of a class. A pixel can have a low age and a high frequency when the class disappears and comes back, as in crop rotation or shifting cultivation. In the example, pixel A has a frequency of 23 (in three blocks) and an age of 11; pixel C, 20 years of pasture that ended in 2010, still has a frequency of 20.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mapbiomas/platform-analysis/main/docs/figures/analysis_2_frequency-dark.png">
  <img alt="Class frequency on the four example pixels: A 23, B masked, C 20, D 2" src="https://raw.githubusercontent.com/mapbiomas/platform-analysis/main/docs/figures/analysis_2_frequency-light.png">
</picture>

## Parameters

Set at the top of the script; change them before running.

| variable | default | meaning |
|---|---|---|
| `targetClass` | `15` (Pasture) | class of interest, a MapBiomas legend code |
| `asset` | Collection 10.1 coverage asset | the multi-band image read by the script |
| `years` | 1985 … 2024 | years included in the series |
| `bandPrefix` | `'classification_'` | band names are `bandPrefix + year` |

## Map layers

Besides a land cover reference layer (hidden by default), the script adds:

| layer | value | colors |
|---|---|---|
| `Class 15 Frequency` | years in the class | red (few) to green (many) |

Pixels with no result are masked and appear transparent.

## How to run

Copy the whole script into the [Google Earth Engine Code Editor](https://code.earthengine.google.com/), adjust the parameters and click **Run**. See [Home](Home) for the example pixels used in the figure.

<!-- nav -->

---

← [1. Class Age](Class-Age) · [Home](Home) · [3. Number of Distinct Classes](Number-of-Distinct-Classes) →

<!-- /nav -->
