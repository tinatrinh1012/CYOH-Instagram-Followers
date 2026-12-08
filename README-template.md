# Instagram Follower Counts by Category: Sports vs. Music

## 1. Research Question

Which types of Instagram accounts attract the most followers? Famous people, brands, and organizations reach millions of people on Instagram, so comparing follower counts across account categories shows which kinds of accounts draw the most attention on the platform.

This project compares two of the largest categories, **Sports** and **Music**: among the top public Instagram accounts in the November 3, 2026 snapshot, do Sports and Music accounts differ in mean follower count, and by how much?

Follower count indicates the level of reach an account has, and a higher average follower count suggests that a category has more influence among Instagram users. Follower count does not directly measure real-world influence, sentiment, or engagement, but it is a reasonable proxy for how much public attention a category receives on the platform. Because Instagram users are only a subset of the world's population, conclusions about influence beyond Instagram are suggestive rather than direct.

## 2. Hypothesis

- **Null hypothesis (H₀):** The Sports average follower count is equal to the Music average follower count. Any observed difference is due to random variation.
- **Alternative hypothesis (Hₐ):** The Sports average follower count is not equal to the Music average follower count.
- **Expectation:** Because music is a widely consumed form of entertainment, Music accounts will have higher mean follower counts than Sports accounts.

## 3. Data Description

<!--
Describe your data source(s):

* Where it comes from (URL, API, dataset name)
* What each observation represents (unit of analysis)
* Number of observations and key variables
* Any filtering, cleaning, or transformation steps
-->

**Source:** The data come from FastSocial's [Instagram Top Accounts GitHub repository](https://github.com/FastSocialCo/instagram-top-accounts), specifically the [`latest.csv`](https://github.com/FastSocialCo/instagram-top-accounts/blob/main/data/latest.csv) snapshot dated November 3, 2026. FastSocial collects public Instagram account information for its [Most Followed Instagram Accounts page](https://fastsocial.co/most-followed-instagram-accounts?ref=github-dataset).

**Unit of analysis:** Each row represents one Instagram account in one category, with the account's username, name, follower count, category, country, and rank. An account listed in more than one category has one row per category, with the same follower count repeated.

**Size and key variables:** The original snapshot contains 12,008 account records. The main variables are `followers` (the account's follower count) and `category`. After cleaning, the comparison includes 3,615 Sports rows and 2,433 Music rows. Country values are missing for some rows, but country is not used in this analysis.

**Cleaning and transformation:** The EDA notebook removes seven records with zero followers, leaving 12,001 accounts. Thirty-seven accounts have additional categories in `also_in`; each additional category is expanded into its own row. The result, 12,039 rows, is exported as `cleaned_data.csv` after running the EDA notebook ([`eda.ipynb`](./eda.ipynb)), and the analysis notebook ([`analysis.ipynb`](./analysis.ipynb)) loads it.

## 4. Methods

The test statistic is the difference in mean follower count, **Sports − Music**. The two-sided permutation test keeps only Sports and Music records, shuffles those two category labels while holding follower counts and group sizes fixed, and compares the resulting differences with the observed difference. The reference distribution contains 1,000 values: the observed statistic and 999 shuffled-label statistics.

The test returns **p = 0.001**. This p-value is based on the assumption that follower counts are exchangeable between the two categories under the null. That is a stronger assumption than equal means alone, especially given the skewed distributions and repeated account-category records.

Bootstrap confidence intervals are calculated for the Music mean and median. Each resample contains 2,433 Music records sampled with replacement. The 2.5th and 97.5th percentiles of 1,000 bootstrap estimates form the percentile 95% confidence intervals. The usual mean-based Central Limit Theorem does not directly provide an interval for the sample median, so the median interval is estimated by bootstrap.

## 5. Results

| Category | Records | Mean followers |
|---|---:|---:|
| Sports | 3,615 | 3,565,571 |
| Music | 2,433 | 6,368,456 |

The observed mean difference (**Sports − Music**) is **−2,802,884 followers**. The Music mean is about 1.8 times the Sports mean. The two-sided permutation test returns **p = 0.001**: there is statistically significant evidence that the mean follower counts differ between Sports and Music accounts.

For Music:

| Metric | Estimate | Bootstrap 95% interval |
|---|---:|---:|
| Mean followers | 6,368,456 | [5,623,379, 7,184,997] |
| Median followers | 1,114,451 | [983,365, 1,273,032] |

The follower-count histogram is strongly right-skewed: a small number of extremely popular accounts pull the mean well above the median. The EDA also includes a log10 follower-count histogram, account counts by category, and follower-count distributions by category. See [`eda.ipynb`](./eda.ipynb) and [`analysis.ipynb`](./analysis.ipynb) for the visualizations and analysis.

## 6. Uncertainty Estimation

The bootstrap uses 1,000 resamples for each Music statistic. Every resample draws 2,433 records with replacement and recalculates the mean or median. The percentile intervals describe resampling uncertainty for the Music records in this snapshot; they do not account for selection bias or repeated accounts across categories.

The permutation reference distribution has 1,000 values, including the observed statistic and 999 shuffled-label statistics. The reported p-value is 0.001, the smallest possible value with this observed-inclusive calculation.

## 7. Limitations

- The data are a single snapshot of selected, top public accounts, not a random sample of all Instagram accounts or users.
- Follower count measures account reach, not sentiment, engagement, or influence.
- Follower counts are highly skewed, making the mean sensitive to a few exceptionally large accounts.
- Expanding `also_in` repeats accounts across categories. These repeated records may not be independent, which affects both the permutation test and bootstrap uncertainty.
- A label-permutation test assumes exchangeability under the null, which is stronger than equality of means when group distributions differ in shape or spread.
- The analysis compares only two categories (Sports and Music), so it does not show how other categories such as Fashion & beauty or Public figures compare.
- FastSocial's account selection and category assignments may introduce coverage and classification bias.

## 8. BS-Audit

1. **Question the source:** FastSocial publishes rankings of public, highly followed accounts. This makes the data suitable for describing top accounts, but not representative of all Instagram accounts or users. Selection and category-assignment choices may affect the results.
2. **Check the comparison:** Both groups use the same follower-count measure, but they have different sample sizes and highly skewed distributions. Multi-category accounts create repeated records, and the permutation test relies on exchangeability between groups.
3. **Interrogate the result:** The mean difference is large and the permutation p-value is 0.001 under the test's exchangeability assumption. There is statistically significant evidence that the mean follower counts differ between Sports and Music accounts, but this is not evidence of causation or a conclusion about all Instagram users.
4. **Sanity-check the magnitude:** The observed means are about 3.6 million followers for Sports and 6.4 million for Music. Music's median is about 1.1 million, much lower than its mean, which is consistent with a right-skewed distribution and a few very large accounts.
5. **Name the confirmation bias:** The expectation that Music accounts have higher follower counts reflects a prior belief about music's popularity. The two-sided test allows for a difference in either direction, but the choice of Sports and Music may still reflect that expectation. Other category pairs might show different results.

## 9. References

- FastSocial, [Instagram Top Accounts dataset](https://github.com/FastSocialCo/instagram-top-accounts) and [Most Followed Instagram Accounts](https://fastsocial.co/most-followed-instagram-accounts?ref=github-dataset).
- Analysis and visualizations: [`eda.ipynb`](./eda.ipynb) and [`analysis.ipynb`](./analysis.ipynb).
- Python libraries: pandas, NumPy, and Matplotlib.
