| [home page](https://cat-of-landlord.github.io/tswd-portfolio-templates/) | [ai critique](ai-critique) | [data viz examples](dataviz-examples) | [critique by design](critique-by-design) | [final project I](final-project-part-one) | [final project II](final-project-part-two) | [final project III](final-project-part-three) |

# Data visualization examples

*Telling Stories with Data, Fall 2026. Four charts from this course, each built around one decision about encoding. Every figure states its source, and the full-size images are in the `charts` folder of this repository.*

Most of what I learned in this class came down to one question asked before any styling: **what does the data actually support — a magnitude, a direction, a range, or only a comparison?** The four examples below are the clearest cases where answering that question changed the chart type.

---

## 1. From three panels to one chart: global life expectancy

The starting point was a WHO dashboard for MakeoverMonday 2017/W45: a green choropleth, a long country table, and an unlabeled ranking strip, all on one screen. It packs a lot of verified data and still hides its own finding, because the three panels share no common scale and the ranking never names a country.

![Original WHO dashboard: map, country table and unlabeled country ranking](w45_full.png)

The rebuild collapses all three panels into a single sorted dumbbell chart, one row per region, 2000 against 2015:

![Redesign: regional average life expectancy in 2000 and 2015, Sub-Saharan Africa highlighted](final_redesign.png)

**The decisions.** Life expectancy is encoded as position on one shared axis rather than as colour area on a map, since people read position and length far more accurately than they read shades of green. Seven regional averages, computed from every country, replace a curated subset so no extreme is silently dropped. The dashed 71.7 world-average line does the interpretive work the old dashboard never did: Sub-Saharan Africa gained the most of any region (+8.2 years) and still ends about 11 years below the average.

**Source:** World Bank / WHO life expectancy at birth, 1960–2015, via MakeoverMonday 2017/W45. The full critique, Few scoring and peer testing are on the [critique by design](critique-by-design) page.

---

## 2. A range instead of a point estimate: how big was Çatalhöyük?

![Population band for the peak of Çatalhöyük: 3,500 to 8,000 residents in about 13 hectares](charts/chart_scale.png)

**The decision.** Published estimates for the site's peak population disagree by more than a factor of two. A line chart through the middle of that disagreement would have produced a confident, precise and unsupported curve, so the figure shows the band itself — 3,500 to 8,000 residents in roughly 13 hectares — and says plainly that it is a range from published estimates, not a census. The caption keeps the facts that are solid (occupation from 7100 to 5950 cal BCE, about 1,150 years, 470 individuals studied) separate from the number that is not.

**Source:** Larsen et al. (2019), *PNAS* 116(26), 12615–12623, doi:10.1073/pnas.1904345116; Çatalhöyük Research Project site guidebook.

---

## 3. A comparison without invented counts: diet breadth

![Two-column comparison of forager and early-farmer diets](charts/chart_diet.png)

**The decision.** The interesting contrast is breadth — dozens of wild species versus a handful of cereals, legumes and herd animals — and no dataset in the literature gives a clean count of species per period. Plotting bar lengths would have required making those counts up. A two-column card carries the comparison in words, with a caption stating that no counts are implied.

**Source:** after Larsen et al. (2019), *PNAS* 116(26), and the dietary evidence reviewed there.

---

## 4. When the finding is a direction, not a magnitude

![Direction-of-change matrix for four skeletal indicators across early, middle and late periods](charts/chart_stress.png)

**The decision.** Larsen et al.'s Table 1 reports the *direction* of change for each indicator — workload up, localised infection down, cranial fractures up — not effect sizes. A matrix that colour-codes rise and fall is the honest encoding for that; a bar chart would have implied magnitudes the table does not contain. The cells describe change, not prevalence, and the caption says so.

**Source:** Larsen et al. (2019), *PNAS* 116(26), Table 1.

---

## What these four have in common

Each one is a case where the obvious chart type would have overstated the data. The dashboard overstated its own legibility; a single population line would have overstated precision; bars would have overstated measurement; and a magnitude chart would have overstated what Table 1 reports. Choosing the weaker encoding on purpose is the part of this course I expect to keep using.

Examples 2 to 4 also appear, with source notes and alt text, in my final story: [What Did Agriculture Cost?](https://carnegiemellon.shorthandstories.com/what-did-agriculture-cost/index.html).

---

## References

- Larsen, Clark Spencer, et al. (2019). "Bioarchaeology of Neolithic Çatalhöyük Reveals Fundamental Transitions in Health, Mobility, and Lifestyle in Early Farmers." *PNAS*, 116(26), 12615–12623. https://doi.org/10.1073/pnas.1904345116
- Çatalhöyük Research Project. *Neolithic Site Guidebook.* https://catalhoyuk.com/sites/default/files/Catalhoyuk-Guidebook-ENGLISH.pdf
- MakeoverMonday 2017/W45, "Life Expectancy at Birth by Country (1960–2015)," sourced from the World Bank / World Health Organization. https://makeovermonday.vercel.app/dataset/life-expectancy-at-birth-by-country
- Berinato, S. (2016). *Good Charts: The HBR Guide to Making Smarter, More Persuasive Data Visualizations.* Harvard Business Review Press.
- Few, S. *Data Visualization Effectiveness Profile.* Perceptual Edge.

## AI acknowledgements

The charts were drawn in Python/matplotlib from published source values that I transcribed and checked myself. An AI assistant helped with layout code and caption wording; the chart-type decisions, the choice to show a range rather than a point estimate, and the judgement that Table 1 supports direction only were mine.
