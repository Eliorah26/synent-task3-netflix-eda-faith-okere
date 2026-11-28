# Netflix Exploratory Data Analysis (EDA)

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) of the Netflix Movies and TV Shows dataset. The objective is to identify trends, patterns, and insights about the content available on Netflix using Python.

## Dataset
The dataset contains 8,807 Netflix titles, including Movies and TV Shows, with information such as title, director, cast, country, release year, rating, duration, and date added.

## Tools and Libraries
- Python
- Google Colab
- Pandas
- Matplotlib
- Seaborn

## Analysis Performed
1. Summary statistics and dataset exploration.
2. Missing values and duplicate checks.
3. Content distribution analysis.
4. Analysis of the top 10 countries by content entries.
5. Correlation analysis between movie release year and duration.
6. Trend analysis of Netflix titles added per year.
7. Comparison of Movies and TV Shows added over time.

## Key Findings

- The dataset contains 8,807 titles: 6,131 Movies and 2,676 TV Shows.
- Movies account for approximately 69.62% of the dataset, while TV Shows account for 30.38%.
- The United States has the highest number of country entries, followed by India and the United Kingdom.
- The correlation between movie release year and duration is approximately -0.21, indicating a weak negative relationship.
- Movie additions peaked in 2019, with 1,424 titles.
- TV Show additions peaked in 2020, with 594 titles.
- Both Movies and TV Shows recorded fewer additions in 2021 than in their respective peak years.

## Data Quality Observations
- Missing values were found in columns such as director, cast, country, date_added, rating, and duration.
- No duplicate records were found.
- A few duration values appeared incorrectly in the rating column.

## Project Files
- `Synent_Task3_Netflix_Exploratory_Data_Analysis.ipynb` – Complete analysis notebook with Python code, outputs, and visualizations.
- `netflix_titles.csv` – Original dataset.
- `netflix_yearly_additions.csv` – Yearly Netflix title additions.
- `netflix_yearly_additions_by_type.csv` – Yearly comparison of Movies and TV Shows.
- `netflix_movie_correlation.csv` – Correlation analysis results.

## Conclusion
The analysis shows that Movies make up the majority of titles in the Netflix dataset. It also highlights trends in content additions over time and a weak relationship between movie release year and duration.

This project improved my understanding of data exploration, statistical analysis, data visualization, and insight generation using Python.
