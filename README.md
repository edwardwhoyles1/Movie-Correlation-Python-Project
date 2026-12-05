**# Movie-Correlation-Python-Project** # What Drives Box Office Success? A Correlation Analysis of ~5,400 Films

## TL;DR

- **Question:** Which measurable factors (budget, audience engagement, review score, runtime, release year) are most strongly linked to a film's gross earnings?
- **Approach:** Cleaned and validated ~5,400 films (1980–2020) in pandas, then used correlation analysis and regression plots to quantify each relationship.
- **Answer:** **Budget** and **audience votes** are the strongest predictors of gross earnings. **Review score is a weak one.** Spending more makes a film earn more on average, but it does not make it better rated.

---

## Key Results

| Relationship with gross earnings | Pearson r | Variance explained (r²) | Reading |
|---|---|---|---|
| **Budget** | **0.74** | **≈ 55%** | Strong. The single best predictor in the data. |
| **Audience votes** | **0.61** | **≈ 38%** | Moderate to strong. More-watched films earn more. |
| Release year | 0.27 | ≈ 8% | Weak. Earnings drift upward over time. |
| Runtime | 0.28 | ≈ 8% | Weak. |
| **Review score** | **0.22** | **≈ 5%** | Weak. Being well reviewed barely moves earnings. |

**Other notable relationships**

- **Score ↔ Budget: r = 0.07.** Higher spending shows almost no link to better ratings.
- **Votes ↔ Score: r = 0.47** and **Runtime ↔ Score: r = 0.41.** Widely seen and longer films tend to score higher.
- **Year ↔ Budget: r = 0.33.** Budgets have risen over time (nominal dollars, not inflation-adjusted).
- **Highest-grossing films in the dataset:** Avatar, Avengers: Endgame, Titanic, Star Wars: The Force Awakens, Avengers: Infinity War.

### What this suggests

1. **Big budgets are a bet with a wide range of outcomes.** The regression plot below fans out as budget rises. Among the biggest-budget films, gross ranges from well below the trend line to several times above it. A large budget raises the *average* result but also the *risk*.
2. **Popularity matters more than praise.** Votes are tied to earnings about three times as strongly as review score in terms of variance explained.
3. **Spending doesn't buy quality.** The near-zero link between budget and score argues against assuming money produces critical success.

*These are associations, not proof of cause and effect. See Limitations.*

---

## Visuals

**Budget vs. gross earnings with fitted trend line (≈ 5,400 films)**

![Budget vs Gross](images/budget-vs-gross-regression.png)

**Correlation matrix of numeric features**

![Correlation Matrix](images/correlation-heatmap-numeric.png)

---

## Approach

| Step | What I did |
|---|---|
| **1. Data quality audit** | Checked every column for missing values and dropped incomplete rows, leaving ~5,400 films. |
| **2. Type correction** | Converted `budget`, `gross`, and `votes` to integers. |
| **3. Validation** | Extracted the release year from the full release date with a regular expression and compared it with the `year` column (r = 0.9987), confirming the year data is reliable. |
| **4. Exploration** | Plotted budget vs. gross as a scatter and regression plot to check for linearity and outliers. |
| **5. Correlation analysis** | Built a Pearson correlation matrix and heatmap for all numeric features. |
| **6. Pair ranking** | Unstacked the full matrix, sorted every feature pair by correlation, and filtered for strong relationships (|r| > 0.5). |

**Code highlights**

```python
# Validate the year column against the full release date
df['yearcorrect'] = df['released'].astype(str).str.extract(r'(\d{4})')

# Rank every feature pair by correlation strength
corr_pairs = df_numerized.corr().unstack()
sorted_pairs = corr_pairs.sort_values()
high_corr = sorted_pairs[sorted_pairs > 0.5]
```

---

## Limitations

I want to be clear about what this analysis can and can't support:

- **Correlation is not causation.** Studios give bigger budgets to films they already expect to do well, so budget and earnings partly reflect the same expectations.
- **Linear measure only.** Pearson r captures straight-line relationships. The fanning-out pattern in the regression plot suggests a log transform would fit better.
- **Outliers.** A small number of blockbusters have a large pull on the trend line and the correlations.
- **No inflation adjustment.** Budget and gross are nominal dollars, so a 1980s film and a 2019 film aren't directly comparable.
- **Text columns are excluded from my conclusions.** I converted columns like genre, director, and company to numeric codes to include them in the matrix, but the codes are assigned alphabetically, so those correlations aren't meaningful. All findings above are based on the numeric features only.

---

## Data Source

This project uses a movie dataset (title, rating, genre, release date, score, votes, director, writer, star, country, budget, gross earnings, production company, and runtime) from Kaggle: [movies.csv by Daniel Grijalva https://www.kaggle.com/datasets/danielgrijalvas/movies.
