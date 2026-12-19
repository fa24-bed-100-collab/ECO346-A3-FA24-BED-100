# ECO346-A3-FA24-BED-100

**Name:** Ibrahim | **Reg. no.:** FA24-BED-100 | **Section:** B | **Language:** Python (Google Colab)

Code: `code/eco346_a3_colab.py` | Figures: `figures/` (SVG)

**Focus country:** N = 100, k = ((100 - 1) mod 217) + 1 = 100 -> row 100 of `countries.csv` = **[COUNTRY NAME, CODE]**

---

## Question 1: From a raw World Bank file to a world map

**1.1** Join check: [all / X of Y codes matched the metadata]. Economies remaining after removing aggregates: **[__]**. Economies with a 2023 value: **[__]**.

**1.2** Map units (of 177) receiving a value:

| Join key | Map units with a value |
|---|---|
| ISO_A3 | [__] |
| ISO_A3_EH | [__] |
| ADM0_A3 | [__] |

Best key: **[__]**

**1.3** Unit recovered by recoding: **[name, old key -> new key]**. Final number of map units with a value: **[__]**.

Explanation (max 80 words) - write in your own words. Cover:
- which two large countries ISO_A3 misses, and what code Natural Earth gives them instead of a real ISO code;
- which key fixes that;
- why many map units still have no value (what kinds of units are on the map but not in the World Bank file, and what kinds are in the WB file but have no value for 2023 or no polygon on a 110m map).

> [YOUR TEXT HERE]

**1.4** Focus country **[name]**: 2023 value = **[value / "no value"]**. Has a map unit after the join: **[yes / no]**. [If no: one sentence on why.]

**1.5** Figure: `figures/q1_remittances_2023_equal_earth.svg` (Equal Earth, EPSG:8857, Antarctica excluded, sequential palette).

![Q1 map](figures/q1_remittances_2023_equal_earth.svg)

---

## Question 2: Projections change what a map says

**2.1** Share of total area by continent (excluding Antarctica), %:

| Continent | Web Mercator (EPSG:3857) | Equal Earth (EPSG:8857) |
|---|---|---|
| [copy the table printed by the script] | | |

**2.2** Figure: `figures/q2_mercator_vs_equal_earth.svg`

![Q2 maps](figures/q2_mercator_vs_equal_earth.svg)

**2.3** Explanation (max 100 words) - write in your own words, using your own Africa and Europe numbers. Cover:
- how each projection changes the size of Africa and Europe (quote your numbers from both columns);
- what a choropleth encodes with colour and why distorted areas mislead the reader;
- which projection you recommend.

> [YOUR TEXT HERE]

---

## Question 3: Mapping change

**3.1**
- Countries on the map with a change (2023 minus 2013): **[__]**
- Countries showing a fall: **[__]**
- Largest rise: **[country, +__ pp]**
- Largest fall: **[country, -__ pp]**
- Focus country change: **[value pp / "no change can be computed"]**

**3.2** Figure: `figures/q3_change_2013_2023_equal_earth.svg` (diverging palette, midpoint 0, symmetric limits +/- [__] pp).

![Q3 map](figures/q3_change_2013_2023_equal_earth.svg)

**3.3** Explanation (max 80 words) - write in your own words. Cover:
- what zero means for this variable (no change) and what the two colours mean on either side of it;
- what goes wrong visually if the two sides of the scale have different lengths (where does the neutral colour end up, and how does that mislead).

> [YOUR TEXT HERE]

---

## Bonus: Dorling cartogram

Figure: `figures/bonus_dorling_2023.svg` (circle area = population 2023, colour = remittances % of GDP)

![Bonus](figures/bonus_dorling_2023.svg)

Explanation (max 80 words) - write in your own words: what does the cartogram show that the Question 1 map hides? (Think about which countries dominate by area vs by population.)

> [YOUR TEXT HERE]
