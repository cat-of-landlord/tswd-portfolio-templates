| [home page](https://cat-of-landlord.github.io/tswd-portfolio-templates/) | [ai critique](https://cat-of-landlord.github.io/tswd-portfolio-templates/ai-critique) | [data viz examples](https://cat-of-landlord.github.io/tswd-portfolio-templates/dataviz-examples) | [critique by design](https://cat-of-landlord.github.io/tswd-portfolio-templates/critique-by-design) | [final project I](https://cat-of-landlord.github.io/tswd-portfolio-templates/final-project-part-one) | [final project II](https://cat-of-landlord.github.io/tswd-portfolio-templates/final-project-part-two) | [final project III](https://cat-of-landlord.github.io/tswd-portfolio-templates/final-project-part-three) |

# Data sources — where the numbers in the story come from

This folder is the source register for my final project. It records, for each dataset, where the values came from and which figure they ended up in, so that any number in the story can be traced back to a published table.

The archaeology articles and their supplementary tables are **not** copied into this repository; I transcribed only the values I plotted and cited the table each came from. The one workbook archived here is the life-expectancy file used for the critique-by-design chart, which sits at the repository root.

| Dataset | Source | What it supplied | Where it is used |
|---|---|---|---|
| Marciniak et al. (2022), *PNAS* Dataset S1 (n = 167) | https://www.pnas.org/doi/10.1073/pnas.2106743119 | Stature means by period and sex | Height evidence chart |
| Larsen et al. (2019), *PNAS* article and SI | https://www.pnas.org/doi/10.1073/pnas.1904345116 | Caries and infection prevalence by period and sex; Table 1 direction of change | Caries and infection charts, workload matrix |
| Open Context, Çatalhöyük Zooarchaeology | https://opencontext.org/projects/1b426f7c-99ec-4322-4069-e8dbd927ccf1 | Faunal record behind the diet-breadth comparison | Diet comparison card (qualitative) |
| Çatalhöyük Research Project guidebook | https://catalhoyuk.com/sites/default/files/Catalhoyuk-Guidebook-ENGLISH.pdf | Site extent (~13 ha), occupation span, 470 individuals | Site-scale range chart, story facts |
| World Bank / WHO life expectancy, 1960–2015, via MakeoverMonday 2017/W45 | https://makeovermonday.vercel.app/dataset/life-expectancy-at-birth-by-country | Country-level life expectancy; regional averages | Critique-by-design redesign (`Life Expectancy at Birth.xlsx`) |
| Rosenstock et al. (2019), *Archaeological and Anthropological Sciences* | https://doi.org/10.1007/s12520-019-00850-3 | Comparative Near Eastern stature context | Cited in the source list; not plotted |
| Neotoma Paleoecology Database | https://www.neotomadb.org | Regional environmental context | Considered in Part I; not plotted |

## How I transcribed values

- File names follow `source_author_year_description`, and each transcribed table keeps a note of the original table or page it came from.
- Every plotted value keeps a link back to the published table so it can be re-checked — which is how two citation errors (a wrong issue number and a shortened article title) were caught in the final pass.
- Where a source reports a direction rather than a magnitude, the chart encodes direction only; where published estimates disagree, the chart shows the range rather than a midpoint. Two planned charts were dropped rather than filled with invented values.
