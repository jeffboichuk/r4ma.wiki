This page is a working document meant to freely capture ideas, considerations, and goals for the outline of the book. 

**Target Audience**: 
 - *Students* - a classroom textbook giving theory + real life examples of quantitative marketing
 - *Senior Business Analyst* - a handbook of ideas and methods to implement at one's own company

## Book Structure
~10 chapters which build into 3 sections. At a high level: 

1. Intelligently approaching the problem 
2. Building foundations of R programming
3. Influencing marketing decisions

***

**SECTION 1** (Theme: Intelligently approaching the problem)  

> 0. Intro/Preface - outline the structure of the book  

> 1. What is marketing? (information processing activity)
>   - Are you focusing on the right things (cost, comp, supplier, regulation, understand how to bring to market) 
>   - Are you asking the right research questions
>   - Are you disseminating results effectively for decision making
> 2. Tools at your disposal (methods, datasets, programming) 
>   - Datasets - more broadly Free vs. Proprietary; Internal vs. External
>   - Datasets - specifically 84.51, Euromonitor, Delighted (NPS), comScore, Trends, area51 or 8451)
>     - Survey Data - the use of one time
>     - Customer Data
>     - Basket/Transaction/Scanner Data

***

**SECTION 2** (Theme: Building foundations of R programming)
  
> 3. Data Viz (typical plots in marketing)  
>   - Intro, First Steps, Aesthetics (including geoms), Facets (using products), Chart Types (compare/contrast, common)
> 4. Transformation (tidy data format - principles & why) 
>   - Almost verbatim (pull from complete journey dataset), `select_all`, `everything()`
>   - Talk about Excel IF -> `ifelse()`, VLOOKUP -> `left_join`, COUNTIF/SUMIF/PIVOT TABLE -> `group_by` + `summarize`
>   - Talk about functions? (inspiration from NPV calculation) 
> 5. Data Management/Relational Data/Tibbles/Tidy (maybe use Euromonitor)
>   - How to store the data (what is a row and what is a column)
>   - Maintaining data integrity
>   - Pick sample database, a figure for keys (VLOOKUP again), Entity-Relationship Diagram 
>   - Duplicate handling, `left_join`, `anti_join`
>   - Spread and Gather
> 6. The Measures of Marketing  
>   - Net Promoter Score (Likert Scale, Distributionally, Mean, Top 2 Box)
>   - Customer Lifetime Value
>   - Customer Satisfaction/Customer Delight
>   - Others? Consult [AMA dictionary](marketing-dictionary.org) for more?

***

**SECTION 3** (Theme: How to influence marketing decisions)

> 7. Marketing Field Experimentation in R (HBR)  
> 8. Marketing Mix (attribution to drivers & campaigns, weather, billboards)  
> 9. Pricing & Merchandising (trade promotion is just in store, Nielsen)  
> 10. Machine Learning (Customer Acquisition, Upselling/Recommendation)  
> 11. Effectiveness at work? Methods/Script/Storytelling  