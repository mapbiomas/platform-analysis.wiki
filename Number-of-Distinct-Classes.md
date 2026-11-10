Script: [`codes/analysis_3_number_of_classes.js`](https://github.com/mapbiomas/platform-analysis/blob/main/codes/analysis_3_number_of_classes.js). The calculation is in the function `getNumberOfClasses`.

*Description:* Counts how many different classes have occupied the pixel over the 40 years. A class that appears in several separate periods counts once.

*What it shows:* It is a proxy for land use diversity. A pixel with a value of 1 has always been the same class; a higher value means it went through that many categories. In the example, pixel A went through Forest, Pasture, Mosaic of Uses and Soybean (4 classes), and pixel C, which returned to forest, has only 2.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mapbiomas/platform-analysis/main/docs/figures/analysis_3_number_of_classes-dark.png">
  <img alt="Number of classes on the four example pixels: A 4, B 1, C 2, D 3" src="https://raw.githubusercontent.com/mapbiomas/platform-analysis/main/docs/figures/analysis_3_number_of_classes-light.png">
</picture>

## Parameters

Set at the top of the script; change them before running.

| variable | default | meaning |
|---|---|---|
| `asset` | Collection 10.1 coverage asset | the multi-band image read by the script |
| `years` | 1985 … 2024 | years included in the series |
| `bandPrefix` | `'classification_'` | band names are `bandPrefix + year` |

## Map layers

Besides a land cover reference layer (hidden by default), the script adds:

| layer | value | colors |
|---|---|---|
| `Number of Classes` | number of distinct classes | grey (few) to dark purple (many) |

Pixels with no result are masked and appear transparent.

## How to run

Copy the whole script into the [Google Earth Engine Code Editor](https://code.earthengine.google.com/), adjust the parameters and click **Run**. See [Home](Home) for the example pixels used in the figure.

<!-- nav -->

---

← [2. Class Frequency](Class-Frequency) · [Home](Home) · [4. Number of Changes](Number-of-Changes) →

<!-- /nav -->
