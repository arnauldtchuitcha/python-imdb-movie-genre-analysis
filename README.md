# Movie Genre Analysis (Python)

A **pandas** analysis of 10,800 IMDb movies to find which genres are the most produced, the most profitable and the most popular.

![Average profit by genre](images/profit_by_genre.png)

## Data
10,866 movies with budget, revenue, popularity, runtime, genres (several per movie, separated by `|`), votes and release date.

## Approach
1. **Cleaning**: removed 1 duplicate and 22 movies without a genre (10,843 kept), created a **profit** column.
2. **Reshaping**: split the multi-genre column so each movie counts in every genre it belongs to.
3. **Analysis**: counts, averages and Spearman correlations, visualised with Matplotlib and Seaborn.

## Key results
- **Drama** (4,761 movies), Comedy (3,793) and Thriller (2,908) are the most produced genres.
- **Adventure**, Fantasy and Animation have the highest average budget, revenue and profit.
- Popularity is strongly linked to the number of votes (Spearman 0.77) and to revenue (0.59).

| Movies per genre | Budget and revenue by genre |
| --- | --- |
| ![Movies per genre](images/movies_per_genre.png) | ![Budget and revenue](images/budget_revenue_by_genre.png) |

## Tools
Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter

## Files
| Path | Content |
| --- | --- |
| `data/imdb_movies.csv` | Dataset |
| `notebooks/movie_genre_analysis.ipynb` | Full analysis |
| `images/` | Charts used in this README |

---
**Arnauld Tchuitcha** · Data & Reporting Analyst (Excel · Power BI · SQL · Python)
[More projects on my GitHub profile](https://github.com/arnauldtchuitcha)
