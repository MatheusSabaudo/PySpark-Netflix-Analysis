# PySpark Netflix Analysis

Exploratory analysis of the Netflix catalog using PySpark, aimed at data-driven recommendations on *what type of content to produce* and *how to grow in different countries*. The framing assumes findings are presented to business executives, so the goal is clear, jargon-free insight backed by data.

## Dataset

Uses `netflix_data.csv` — a list of TV shows and movies available on Netflix, with columns:

`show_id`, `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in` (genre), `description`.

> The CSV is **not** included in this repo. Download the "Netflix Movies and TV Shows" dataset (commonly available on Kaggle) and place `netflix_data.csv` in the project root before running.

## What it does

- Loads the catalog with header/schema inference and reports row & column counts.
- Cleans the data: trims whitespace on all string columns, fills missing `director` / `cast` / `country` / `rating` / `listed_in` with `Unknown`.
- Parses `date_added` into a date and derives `added_year` and `added_month`.
- Splits `duration` into a numeric `duration_int` and a `duration_type` (`min` vs `Season`).
- Drops duplicate titles by `show_id`.

## Questions explored

- What type of content is available across different countries?
- How has the number of titles released per year changed over recent decades?
- TV shows vs. movies — and whether Netflix's focus has shifted recently.
- Best time of year to launch a show.
- Notable actors/directors by content type.

## Tech stack

- Python 3.9+
- Apache Spark (PySpark) 3.5+
- pandas, NumPy, matplotlib, seaborn, plotly (for analysis & visualization)

## Getting started

```bash
git clone https://github.com/MatheusSabaudo/pyspark-netflix-analysis.git
cd pyspark-netflix-analysis
pip install -r requirements.txt
# place netflix_data.csv in this folder, then:
jupyter notebook netflix_analysis.ipynb
```

## License

[MIT](LICENSE) © Matheus Sabaudo
