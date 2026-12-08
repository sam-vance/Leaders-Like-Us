# Leaders Like Us

Who gets to be the leader in an MBA case study? This project collected Kellogg School of Management case studies and estimated the gender and name-origin makeup of two groups: the **authors** who write the cases and the **protagonists** the cases are about.

Built in 2019 in Python. The original README tagged it "chipy", for the Chicago Python user group.

## What's here

| File | What it is |
|---|---|
| `LLU_Comprehensive.ipynb` | The analysis notebook: collects case metadata, parses author and protagonist names, and runs the demographic estimates |
| `LLU_full-data-set.zip` | Outputs from the December 2019 run: the full case table with demographics, author and protagonist tables, counts by discipline, industry and geography, and a second notebook (`value_counts.ipynb`) |
| `authors-protags-formatted.xlsx` | Cleaned author and protagonist table, one row per author (616 rows across 258 cases) |
| `protags_race_formatted.xlsx` | Protagonist name-origin estimates |

## How it works

1. **Collect cases.** The notebook pulls metadata (title, authors, summary, discipline, industry, geography) for Kellogg case numbers (KEL prefix) from the Harvard Business Publishing catalog API.
2. **Find the people.** Authors come from the author field. Protagonists are pulled from each case summary with NLTK named-entity recognition, keeping only full names (first and last).
3. **Estimate gender.** First names go to the [gender-api.com](https://gender-api.com) service, which returns male, female or unknown with a probability.
4. **Estimate name origin.** Names go to [ethnicolr](https://github.com/appeler/ethnicolr)'s Wikipedia-trained model (`pred_wiki_name`). It returns categories like "GreaterEuropean, British" or "Asian, IndianSubContinent" with a probability for each.

## What the data shows (authors)

Of the 616 author rows, gender-api classified 449 as male, 148 as female and 15 as unknown. Protagonist gender was harder to call: most protagonist rows came back unknown, because summaries often name companies rather than people.

## Read the numbers with care

- **These are estimates from names, not self-reported identity.** A name-based model can't tell you how anyone identifies. The results describe patterns across a catalog, not facts about individuals.
- **ethnicolr's categories are name-origin groups, not race.** They are best read as a rough signal of how Anglo- and European-named the authorship is.
- **Protagonist extraction misses people.** NER on short summaries skips protagonists who are named only by first name or title, and sometimes picks up names that aren't protagonists.
- **Known bug:** in the protagonist step (cell 21), the notebook reuses the authors' table (`authors_with_race`) instead of the protagonists' table. The protagonist name-origin columns built in that cell should be rerun before they are used.

## Running it

You need Python 3 with `pandas`, `requests`, `nltk`, `nameparser` and `ethnicolr`, plus your own gender-api.com key:

```bash
export GENDER_API_KEY="your-key-here"
jupyter notebook LLU_Comprehensive.ipynb
```

The case catalog's API may have changed since 2019, so the collection step may need updating.
