# Automobile Insurance Claims Analysis

An exploratory data analysis project using automobile insurance claims data. The analysis examines how customer, vehicle, policy, and coverage characteristics relate to claim amounts and customer lifetime value (CLV), then presents business questions and recommendations.

## Project overview

- **Dataset:** 6,249 automobile insurance claims
- **Tools:** R, tidyverse, ggplot2, R Markdown
- **Analysis:** Eight business questions supported by grouped summaries, visualisations, and an executive discussion

## Questions explored

1. Does vehicle class affect total claim amount?
2. What is the relationship between coverage plans and the number of claim records / monthly premium?
3. Does vehicle size relate to customer lifetime value?
4. How does customer lifetime value vary by state?
5. How does customer lifetime value vary by employment status?
6. How do policy type and coverage relate to customer lifetime value?
7. Is monthly premium associated with customer lifetime value?
8. How do customer lifetime value and claim amount vary across education groups?

## Repository structure

```text
├── README.md
├── code/
│   └── automobile_insurance_claims_analysis.Rmd
├── report/
│   └── project_report.html   # Add the rendered HTML report here
└── data/
    └── README.md
```

## How to run

1. Install R and RStudio.
2. Install the required package:

   ```r
   install.packages("tidyverse")
   ```

3. Open `code/automobile_insurance_claims_analysis.Rmd` in RStudio.
4. Knit the R Markdown file to HTML. The source retrieves the dataset from the URL in the R Markdown document.

## Data

The project source reads `claims_df.rds` from the course-hosted URL included in the R Markdown file. The dataset is not included in this repository.

## Important interpretation notes

- This is an exploratory analysis of claims, premiums, and customer lifetime value. It does **not** calculate company profit or establish that any customer segment is profitable.
- Several charts and summaries use raw totals, which can be affected by the number of records in each group. They should not be interpreted as per-customer comparisons without normalisation.
- In Question 2, the code uses `n()` to count claim records. It does not measure the number of months a policy was active, despite the original question and narrative wording.
- Observed associations, including the relationship between monthly premium and CLV, do not establish causation.
- Recommendations in the report should be treated as exploratory suggestions for further investigation, not proven profit-improvement strategies.

## Files

The R Markdown source is in `code/`. Place the accompanying rendered HTML report in `report/` as `project_report.html` before publishing if you want both source and rendered report available in the repository.
