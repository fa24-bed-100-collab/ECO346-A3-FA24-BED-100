# ECO346 — Assignment 3 (Fall 2026, Section B)

- **Course:** Data Visualization Techniques for Economists (ECO346)
- **Instructor:** Dr. Rafi Amir-ud-Din
- **Student Registration Number:** FA24-BED-100
- **Focus Country:** Kazakhstan (`KAZ`, $k = ((100 - 1) \bmod 217) + 1 = 100$)
- **Code:** [`code/code.py`](code/code.py) (run in Google Colab)
- **Language:** Python (`pandas`, `geopandas`, `matplotlib`, `numpy`)
- **Data Source:** Course GitHub repository (`rafi-amiruddin/DVTE/main/data/`) — all files read directly from URLs.

---

## Quick Summary of Results

| Item | Result |
| :--- | :--- |
| Economies after removing aggregates / with a 2023 value | 217 / 174 |
| Map units with a value: ISO_A3 / ISO_A3_EH / ADM0_A3 | 141 / 143 / 142 |
| Recovered unit (recode) | Kosovo: -99 to XKX |
| Final map units with a 2023 value | 144 |
| Focus country (k = 100) | Kazakhstan (KAZ), 2023 value 0.1% of GDP, has a map unit |
| Countries with a 2013-2023 change / falls | 141 / 57 |
| Largest rise / largest fall | Nicaragua +16.3 pp / Armenia -13.3 pp |

---

## Repository Structure

```text
ECO346-A3-FA24-BED-100/
├── code/
│   └── code.py
├── figures/
│   ├── q1_remittances_2023_equal_earth.svg
│   ├── q2_projection_comparison.svg
│   ├── q3_remittances_change_2013_2023.svg
│   └── bonus_dorling_cartogram_2023.svg
└── README.md
```

---

## 1. From a Raw World Bank File to a World Map

### 1.1 Cleaning & Reshaping
- **Merge check:** `both = 17,490`, `left_only = 66`, `right_only = 0`
- **Economies remaining after removing aggregates:** `217`
- **Economies with a 2023 value:** `174`

### 1.2 Joining 2023 Values on Three Keys
| Join Key | Map Units Receiving a 2023 Value (out of 177) |
| :--- | :---: |
| `ISO_A3` | 141 |
| `ISO_A3_EH` | 143 |
| `ADM0_A3` | 142 |

### 1.3 Anti-Joins & Recoding
- **Best key used:** `ISO_A3_EH`
- **Map unit recovered by recoding:** `Kosovo: -99 to XKX`
- **Final map units with a 2023 value:** `144`

**Why `ISO_A3` misses two large countries, and why many map units still have no value:**
> Natural Earth assigns `-99` instead of standard ISO codes to countries with overseas territories or disputed borders, so `ISO_A3` misses France and Norway. Meanwhile, many World Bank economies still lack a map unit because the coarse 1:110m world map omits small island states and microstates entirely. Additionally, several territories on the map (such as Greenland or Western Sahara) do not report separate remittances data to the World Bank.

### 1.4 Focus Country
- **Number ($k$):** `100`
- **Country Name:** Kazakhstan (`KAZ`)
- **2023 Remittances (% of GDP):** `0.1%` (exact: `0.116%`)
- **Has a map unit after join?** `Yes`

### 1.5 World Map of 2023 Remittances (Equal Earth)
![Personal Remittances Received (% of GDP), 2023 — Equal Earth](figures/q1_remittances_2023_equal_earth.svg)

---

## 2. Projections Change What a Map Says

### 2.1 Continent Share of Total Area (Excluding Antarctica)
| Continent | Web Mercator (EPSG:3857) (%) | Equal Earth (EPSG:8857) (%) |
| :--- | :---: | :---: |
| **Africa** | **10.2** | **22.2** |
| Asia | 14.4 | 23.1 |
| **Europe** | **31.1** | **17.1** |
| North America | 34.6 | 18.1 |
| Oceania | 3.3 | 6.3 |
| Seven seas (open ocean) | 0.0 | 0.0 |
| South America | 6.4 | 13.2 |

### 2.2 Side-by-Side Projection Comparison
![Projection Comparison: Web Mercator vs Equal Earth](figures/q2_projection_comparison.svg)

### 2.3 Which Projection Should a Choropleth Use, and Why?
> A choropleth map should use an equal-area projection like Equal Earth (EPSG:8857) because readers visually associate a country's shaded area with its importance. Web Mercator heavily distorts size away from the equator: Europe looks nearly twice its real share at 31.1% instead of 17.1%, while Africa shrinks to 10.2% despite actually being 22.2% of total land area. Equal Earth keeps land areas strictly proportional to reality, ensuring fair visual comparison across continents.

---

## 3. Mapping Change (2013–2023)

### 3.1 Summary of Change (Percentage Points of GDP)
- **Countries on the map with a change (2013–2023):** `141`
- **Countries showing a fall:** `57`
- **Largest rise:** Nicaragua (`+16.3 pp`, exact: `16.34 pp`)
- **Largest fall:** Armenia (`-13.3 pp`, exact: `-13.32 pp`)
- **Focus country (Kazakhstan) change:** `0.0 pp` (exact: `-0.03 pp`)

### 3.2 Diverging Map Centered at Zero
![Change in Personal Remittances (% of GDP), 2013–2023](figures/q3_remittances_change_2013_2023.svg)

### 3.3 Why the Midpoint Must Be Zero, and What Unequal Sides Would Do
> Zero is the natural dividing line between a rise and a fall in remittances. Setting the neutral midpoint at zero ensures positive and negative changes get distinct colors, preventing a country with a slight drop from appearing positive. If the two sides of the color scale had unequal lengths, the color intensity would mislead readers: the shorter side would look artificially saturated and extreme compared to an equal-sized change on the longer side.

---

## Bonus: Dorling Cartogram (2023 Population)

![Dorling Cartogram: Personal Remittances (% of GDP), 2023](figures/bonus_dorling_cartogram_2023.svg)

**What the cartogram shows that the Question 1 map hides:**
> A standard choropleth emphasizes physical land area, so large, sparsely populated countries (like Canada or Kazakhstan) dominate visually while heavily populated nations look small. By sizing each circle by 2023 population, the Dorling cartogram reveals how many people actually live in economies with high or low remittance shares. It highlights the huge population weight of countries like India, China, Nigeria, and Bangladesh, while also making small, densely populated nations easier to spot.