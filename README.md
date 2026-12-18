# DataLit_Project

## Different Gender, Different Rating?
### Analyzing the relationship between lead gender and IMDb ratings


Group 7: Lilly Balzer, Ida Knecht , Paul Sawitzki, Klara Zwettler
GitHub repository: https://github.com/K-Zwettler/DataLit_Project/

### 1. Research Question
To what extent do IMDb ratings differ between female-led and male-led movies released between 1990 and 2025, before and after accounting for relevant movie characteristics?

### 2. Hypotheses
Let θ denote the mean difference in IMDb ratings between male-led and female-led movies (μ_male − μ_female), and θ_adj the corresponding adjusted difference after accounting for the movie characteristics as listed in Section 4.

Since we expect a large sample size, even small differences may be statistically significant. Therefore, we will consider both the statistical significance and the magnitude of the estimated rating differences when interpreting our results.

To address our research question, we formulate the following hypotheses:

- H0,1: There is no difference in IMDb ratings between male-led and female-led movies (θ = 0).
- H1,1: There is a difference in IMDb ratings between male-led and female-led movies (θ ≠ 0).

- H0,2: There is no difference in IMDb ratings between male-led and female-led movies after adjusting for relevant movie characteristics (θ_adj = 0).
- H1,2: There is a difference in IMDb ratings between male-led and female-led movies after adjusting for relevant movie characteristics (θ_adj ≠ 0).

Both hypothesis tests will be two-sided, as we aim to identify differences in either direction.

### 3. Data Source & Inclusion Criteria
We use the official IMDb Non-Commercial Datasets (https://datasets.imdbws.com), merging the following tables via unique movie (tconst) and person (nconst) identifiers :

- title.basics.tsv.gz: tconst, startYear, genres, runtimeMinutes, titleType, isAdult
- title.principals.tsv.gz: tconst, nconst, ordering, category
- title.ratings.tsv.gz: tconst, averageRating, numVotes

The unit of observation is an individual movie, and the target variable is its IMDb weighted average rating.

Filtering & Lead Definition
- Movies released between 1990 and 2025 (inclusive), with titleType == "movie" (e.g. no series) and isAdult == 0 (no "adult" movies).
- Exclude animated movies and documentaries, as well as movies below a minimum vote threshold. The threshold is fixed before comparing ratings between groups. If feasible, results are repeated with alternative thresholds as a sensitivity analysis.
- Lead definition: First-listed actor/actress according to the ordering variable in title.principals. The IMDb category (actor/actress) is used to classify the lead for this analysis, as principals may also contain other professions.
- Exclude movies for which a lead cannot be classified or for which ratings or included movie characteristics are missing.

### 4. Included Movie Characteristics
To keep the scope of our project manageable, our primary analysis focuses on the following potential confounding variables:
- Genre
- Release year
- Runtime
Further cast characteristics, such as the age and experience of the lead actor/actress, are not part of the primary analysis, even though they may act as confounders. Differences in the rating gap across genres or over time may be explored if it fits into the time schedule, but are not part of the primary research question.

### 5. Planned Analysis
1. Descriptive analysis to determine a minimum vote threshold (based on movie count and lead availability).
2. Exploratory analysis of the rating distributions, as well as relevant movie characteristics.
3. Estimate the unadjusted rating difference and its 95% confidence interval (H0,1) using a linear regression model with lead category as the sole predictor.
4. Fit a multiple linear regression to estimate the adjusted rating difference and its 95% confidence interval (H0,2) while controlling for genre, release year, and runtime.
5. Compare the unadjusted and adjusted rating differences using the same sample of movies.
6. Evaluate the method and consider alternatives, if needed.

### 6. Interpretation of Results
When interpreting our results, we will consider the magnitude and uncertainty of the estimated rating differences rather than relying solely on statistical significance (see Section 2).

An estimated rating difference close to zero with a narrow confidence interval would challenge our expectation of a meaningful difference between male-led and female-led movies. A wide confidence interval would indicate greater uncertainty while not necessarily providing evidence of no difference.

We will also examine whether accounting for movie characteristics changes the estimated difference between male-led and female-led movies.

### 7. Limitations
- IMDb users are not necessarily representative of the general movie-viewing population.
- The principal cast ordering is an imperfect proxy for identifying lead roles, particularly in movies with multiple leads.
- Movies and their ratings may not be independent.
- Relevant characteristics, such as production budget and cast popularity, will not be accounted for due to the scope of the project and very limited availability of this data.
- While our analysis allows us to investigate associations, it does not necessarily imply a causal effect since our analysis is purely observational.
- The minimum vote threshold may introduce selection bias by excluding less popular movies.
- Current IMDb ratings do not necessarily reflect audience opinions at the time of a movie's release.
