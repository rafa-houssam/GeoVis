# Interactive geographic data visualization: ArcGIS Maps SDK + D3.js

Live site: `index.html` (final, real Kaggle data). `algeria.html` is the Task 1 to 9 stage on the starter dataset.
The same code drives both pages; only the data block differs.

## Where each task lives (`index.html`, section numbers are in the script comments)

| Task | What was done | Script section |
|---|---|---|
| 1 | `algeria.html`: 8 starter wilayas + 6 new ones (illustrative values). In `index.html` the data array is replaced by the real dataset (Task 10). | 2 |
| 2 | One colour per state, identical on map, pie, bars, ranking, scatter and timeline. Hue = region (5 colour-blind-safe hues), lightness separates states inside a region. Selected state: dark outline, others dimmed. | 4, 7 |
| 3 | `d3.pie()` + `d3.arc()`, 7 largest states + "Other" (20 states). | 11 |
| 4 | Bar chart driven by the dropdown, axis titles with units, zero baseline, grouped by region. Horizontal on narrow screens. | 9 |
| 5 | `updateSelection()` updates map, pie, bars, ranking, scatter, timeline and every selection message. Chart click zooms the map. | 7 |
| 6 | Rectangular Cartesian fisheye (Sarkar and Brown), fixed at 320 x 220 px and d = 3, `F` or the checkbox toggles it, `Shift` freezes it. Labels only inside the lens, leader lines to true positions, distortion grid. Only the marker geometry moves; longitude/latitude are never overwritten. | 15 |
| 7 | Measures width, density, touch, dark mode, reduced motion; visual-angle to pixel conversion; sqrt-scaled circle area; three tiers (compact, medium, wide); redraw on resize; light theme only (the page ignores the system dark setting); 0 ms transitions with reduced motion. | 3, 17 |
| 8 | Fit to the data extent, `minZoom = floor(zFit) - 1`, `maxZoom = 10`, no rotation, view limited to a box around India. Selecting a state pans if it is in the central 60%, otherwise zooms in by one level at most; 600 ms (0 ms with reduced motion). | 16 |
| 9 | Scatter plot with medians and log x axis, sorted dot plot, proportional circles coloured by unemployment (toggle). Justification table and answers are in the page ("Why these views..."). | 10, 12, 14 |
| Extra | Time dimension: month bars that act as a control, play button, one month shown in every view (scales stay fixed). Dorling cartogram that morphs to true geography. State x month heat map with rows ordered by similarity. | 13a, 13b, 13c |
| 10 | Kaggle "Unemployment in India" (CMIE), 27 states, Jan to Oct 2020, averaged with `d3.rollup`. | 2 |

## Research behind the extra views

* Robertson et al., *Effectiveness of Animation in Trend Visualization*, IEEE TVCG 2008: animation is weakest for analysis, so it is paired with static views.
* Pena-Araya et al., *A Comparison of Visualizations for Identifying Correlation over Space and Time*, 2019: Dorling cartograms and proportional symbols for geo-temporal data.
* Guo et al., *VIS-STAMP*, IEEE TVCG 2006: ordering space-time small multiples by similarity.

## Data notes

* Source file: `Unemployment_Rate_upto_11_2020.csv` (267 rows, 27 states, January to October 2020). Cite: CMIE via Kaggle. Check the licence on the Kaggle page.
* In that file the `longitude` column holds latitudes and the `latitude` column holds longitudes. They are swapped back in the embedded data.
* Jammu & Kashmir did not report in April and Sikkim not in January and February; those cells are grey and those states show hollow markers in that month.
* "Employed" is the mean monthly estimate, in millions. "Unemployment" is the mean monthly rate, in %.

## Publishing on GitHub Pages

1. Put `index.html` (and optionally `algeria.html`, `README.md`) in the repository root.
2. Settings, Pages, Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. Open the live link and check the browser console (F12) for errors.