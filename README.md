# Netflix vs Prime Video: Catalogue Comparison (Power BI)

![Dashboard](dashboard.png)

## Overview
An interactive Power BI dashboard comparing the Netflix and Amazon Prime Video catalogues (18,475 titles in total). It looks at the mix of movies and TV shows, titles by release year and the most common genres, with slicers for platform and type.

## Key findings
- Both catalogues lean towards movies, but Prime more so: **80.8% movies on Prime vs 69.6% on Netflix** (75.5% overall).
- Prime's catalogue keeps growing for newer release years, while Netflix's peaks around 2018. 2021 is a partial year in the Netflix data.
- Drama is the largest genre once genre names are standardised across the two platforms.

## Data
- [Netflix Movies and TV Shows (Kaggle)](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- [Amazon Prime Movies and TV Shows (Kaggle)](https://www.kaggle.com/datasets/shivamb/amazon-prime-movies-and-tv-shows)

Both files list the titles currently in each catalogue. The Netflix data runs to September 2021, so it is a snapshot, not today's catalogue. `date_added` is mostly blank for Prime, so the trend chart uses `release_year`, which is complete for both platforms.

## Data preparation (Power Query)
- Fixed a CSV loading issue where line breaks inside text fields split rows (`QuoteStyle.Csv`).
- Added a `Platform` column to each file and appended them into one `Titles` table.
- Created a composite key, `title_key` (Platform + show_id), because both files reuse the same ID numbers.
- Replaced blank `director`, `cast` and `country` values with "Unknown" instead of deleting rows, which would have skewed the movie vs TV show split.
- Found three titles with the runtime stored in `rating`, moved it into `duration` with a conditional column and set those ratings to "Unknown".
- Split the multi-value `listed_in` column into rows to build a `Genres` table (one row per title per genre).
- Standardised matching genre names (Dramas, Comedies, Documentaries) and left ambiguous names unchanged.

## Data model
`Titles` (one) to `Genres` (many) on `title_key`, with single-direction filtering.

## DAX measures
```
Total Titles = COUNTROWS(Titles)
Movies = CALCULATE([Total Titles], KEEPFILTERS(Titles[type] = "Movie"))
Movie Share = DIVIDE([Movies], [Total Titles])
Titles per Genre = DISTINCTCOUNT(Genres[title_key])
```
`KEEPFILTERS` makes the movie filter combine with the type slicer. Without it, `CALCULATE` overrides the slicer and Movie Share went above 100% when TV Show was selected.

## Validation
- Row counts reconciled: 8,807 Netflix + 9,668 Prime = 18,475.
- Slicer states (none, Netflix, Prime, Movie, TV Show) checked against reconciled totals.
- Chart labels checked against table totals.

## Files
- `netflix_vs_prime_dashboard.pbix`: the Power BI report
- `dashboard.png`: dashboard screenshot

## Tools
Power BI, Power Query, DAX
