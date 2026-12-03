| [home page](https://cat-of-landlord.github.io/tswd-portfolio-templates/) | [ai critique](ai-critique) | [data viz examples](dataviz-examples) | [critique by design](critique-by-design) | [final project I](final-project-part-one) | [final project II](final-project-part-two) | [final project III](final-project-part-three) |

# Prompt script — the GenAI session behind the redesign

*Supporting evidence for [Critique by design](critique-by-design): this is the prompt sequence I ran, and the resulting conversation is recorded in [AI chat transcript](ai_chat_transcript). Tools: Google Gemini, provided free through CMU.*

These are the prompts I wrote for that session, in order, sent to one Gemini chat with **`Life Expectancy at Birth.xlsx`** attached. I treated the spreadsheet as the single source of truth: if a number could not be found in the file, I asked the tool to recompute and report it rather than accept whatever it printed, then checked the reported values against the workbook myself.

The session did not run cleanly — the tool errored twice on the combined refine-and-export request — and the prompts below changed after that failure. What actually came back, including the errors and the retry, is in the [AI chat transcript](ai_chat_transcript).

---

## Prompt 1 — load, verify, and aggregate

> I'm redesigning a data visualization for a course and I've attached `Life Expectancy at Birth.xlsx` (World Bank life expectancy, 1960–2015). Columns: Country, Country Code, Region, Income Group, Year, Life Expectancy. First load it and confirm in text: (1) the number of rows and columns; (2) how many countries have a non-null value for 2015 (rows where Region is not null); (3) the 2015 "World" average; and (4) the mean life expectancy for each of the seven regions in 2000 and in 2015, plus the change between them.

## Prompt 2 — build the focused chart

> Now build a dumbbell chart (connected range dots) of the regional averages. One row per region, sorted by the 2015 value. For each region, draw a hollow dot for 2000 and a solid dot for 2015 connected by a line; label the 2000 and 2015 values and the gain in years. Add a vertical dashed reference line at the 2015 World average (71.7) labeled "world avg 71.7". Use a clean sans-serif font, remove the top/right/left spines, and use light horizontal gridlines.

## Prompt 3 — emphasize the story and export

> Refine it to make the argument clear. Highlight Sub-Saharan Africa in a distinct accent color (its connector and 2015 dot) and keep the other regions a single muted blue. Use the declarative title "The world is living longer and converging — Africa is catching up fastest" and a subtitle noting that Sub-Saharan Africa gained 8.2 years but still sits about 11 years below the world average. Add a source line: "Source: World Bank via MakeoverMonday 2017/W45". Verify the palette is distinguishable in grayscale and export a high-resolution PNG (at least 1600 px on the short edge) on a white background. Before finalizing, recompute and report the min, max, and mean so I can confirm nothing was invented.

## Prompt 4 — companion view (written, not run in this session)

> As a companion view, build a small slopegraph for 2000 and 2015 of these countries: Ethiopia, Nigeria, Swaziland, Lesotho, India, China, United States, Japan. I want to show that the regional average hides variation — Ethiopia gained 12.6 years while Swaziland gained only 0.2.

---

## What the session produced

1. **`final_redesign.png`** — the exported chart, saved in this repository.
2. **[`ai_chat_transcript.md`](ai_chat_transcript)** — the full conversation across both chats, with the share links.
3. **`final_reference.png`** — the hand-built design target I checked the export against: seven regions, hollow 2000 and solid 2015 dots, the world-average line, Sub-Saharan Africa highlighted, values matching the workbook.
