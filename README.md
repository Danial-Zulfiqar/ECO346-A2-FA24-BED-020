# ECO346 – Assignment 2 (Fall 2026), Section A

 **Name:** Danial Zulfiqar

**Registration number:** FA24-BED-020  

**Section:** A

**Focus country:** Kenya (KEN)  **Other countries:** Indonesia (IDN), Namibia (NAM), Morocco (MAR), Chile (CHL), Pakistan (PAK)

**Language:** Python



## Reported numbers
| Item | Value |
|---|---|
| Q1: world rank of Kenya under I1 / I2 / I3 | **123 / 124 / 120** |
| Q2: least correlated indicator | **lfp_female** (women's labor force participation) |
| Q3: base year | **1963** |
| Q3: average annual growth of GDP per capita 1950–2022 (%) | **1.65** |
| Q4: doubling year of Kenya | **2005** |
| Q4: SD of log GDP per capita, six countries, 1950 / 2022 | **0.74 / 0.66** |

(SD uses n−1 in the denominator, as `sd()` in R and Stata; with n it would be 0.68 / 0.60.)

---
## Question 1 – Ranking the world three ways
![Figure 1](figures/fig1_slopegraph.svg)

World ranks (of 137, 1 = highest):

| Country | I1 | I2 | I3 |
|---|---|---|---|
| Kenya (focus) | 123 | 124 | 120 |
| Indonesia | 91 | 88 | 85 |
| Namibia | 110 | 104 | 106 |
| Morocco | 80 | 80 | 89 |
| Chile | 11 | 11 | 15 |
| Pakistan | 116 | 117 | 128 |

**Written answer.** By Changing the indicators changed my countries rankings more than changing the formula. On average, my six countries moved only 1.8 places from I1 to I2, but 6.3 places from I1 to I3. This is because the five indicators in I1 and I2 are closely linked. A country that does badly on one usually does badly on the others too, so the arithmetic mean and the geometric mean put countries in almost the same order. Women's labor participation is different, because it has almost no link with the other indicators. Adding it gives new information, so Morocco and Pakistan move down and Kenya moves up.Also one thing is that a league table only shows the order of countries, not how big the gaps are, and that order depends on the indicators and weights chosen.

---
## Question 2 – How the indicators move together
![Figure 2a](figures/fig2a_heatmap.svg)
![Figure 2b](figures/fig2b_profiles.svg)

**Written answer.** (i) Women's labor force participation is the indicator least connected to the others. On average, its rank correlation with the other seven is only 0.04, and none of its correlations is above 0.13.If we put it in an index, it works on its own and does not follow the other indicators. So it changes the ranking of countries instead of giving the same message as the others. Also, in a poor country many women may work because they have to, not because the country is doing well. 

(ii) Morocco stands out. Its internet (0.91), child survival (0.92) and life expectancy (0.85) scores are high for its income, as the heatmap would lead you to expect, but women's participation is only 0.20, near the bottom of the 137 countries. Kenya goes the other way: women's participation is high at 63% (88th percentile), but tertiary enrollment is just 10%.

(iii) I used small multiples because each country's own pattern is easy to read against the world median. The weakness is that exact comparisons across countries are harder, since the lines sit in separate panels.

---
## Question 3 – Kenya, four views (1950–2022)
![Figure 3](figures/fig3_kenya_four_views.svg)

**Written answer.** (i) The log axis (b) gives the truer picture because equal vertical distances mean equal percentage growth. On the linear axis (a), the curve looks like it takes off after 2005 partly because the level is already higher. The log axis shows the real pattern: about 1.7% a year in 1950–1970, 1.0% in 1970–1990, 1.3% in 1990–2005 and 2.7% in 2005–2022.

(ii) I chose 1963, Kenya's independence year, so the index shows performance since independence: income roughly tripled (about 299 in 2022). A different base changes the story: with 1990 as the base, 2022 would read only about 191, and with 1950 it would read 328.
(iii) The centered 5-year average needs two future years, so it stops in 2020 and has no values for 2021–2022. The HP trend uses the whole sample, so it continues to 2022 as a smooth line (about 2% a year) that mostly ignores the 2020 dip, though it is less reliable at the end of a sample.

Base year: **1963**. Average annual growth 1950–2022 = 100·(ln 3,403.9 − ln 1,038.0)/72 = **1.65 %**.

---
## Question 4 – Your countries among the world's trajectories
![Figure 4a](figures/fig4a_trajectories.svg)
![Figure 4b](figures/fig4b_event_time.svg)
![Figure 4c](figures/fig4c_sigma_convergence.svg)

Doubling years (first year at least 2 × the 1950 value): Kenya 2005, Indonesia 1977, Namibia 2011, Morocco 1998, Chile 1992, Pakistan 1983.

SD of log GDP per capita across my six countries: 1950 = 0.74, 2022 = 0.66. All 141 countries: 0.94 in 1950 and 1.27 in 2022.

**Written answer.** (i) My six countries moved a little closer together over time. The spread between them (the standard deviation) fell from 0.74 to 0.66, but not in a steady way. It went up to 0.83 in 1966, down to 0.58 in 1985, and then slowly rose again. The world as a whole went the other way: its spread grew from 0.94 to 1.27.

(ii) Figure 4b puts each country on its own clock, so we can compare how fast they grew after reaching the same milestone. It shows Namibia stalling: ten years after doubling, its index was only 95. Kenya, Morocco, Pakistan, and Chile did much better, reaching 132–138. Figure 4a hides this because the lines overlap when countries are lined up by calendar year.

(iii) These six countries were hand-picked, not chosen at random. One country can change the spread a lot, such as Chile at the top or Namibia's stagnation. So this does not tell us whether poor countries catch up in general. Also, a smaller spread alone does not prove that the poorer countries grew faster than the richer ones.
