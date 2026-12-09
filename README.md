# Instagram Follower Counts by Category: Sports vs. Music

## 1. Research Question
<!-- What are you investigating, and why does it matter? -->

Which types of Instagram accounts attract the most followers? Famous people, brands, and organizations reach millions of people on Instagram, so comparing follower counts across account categories shows which kinds of accounts draw the most attention on the platform.

This project compares two of the largest categories, **Sports** and **Music**: among the top public Instagram accounts in the November 3, 2026 snapshot, do Sports and Music accounts differ in mean follower count, and by how much?

Follower count indicates the level of reach an account has, and a higher average follower count suggests that a category has more influence among Instagram users. Follower count does not directly measure real-world influence, sentiment, or engagement, but it is a reasonable proxy for how much public attention a category receives on the platform. Because Instagram users are only a subset of the world's population, conclusions about influence beyond Instagram are suggestive rather than direct.

## 2. Hypothesis
<!-- State your null and alternative hypotheses clearly and succinctly. -->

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

**Size and key variables:** The original snapshot contains 12,008 account records. The main variables are `followers` (the account's follower count) and `category`. After cleaning and transformation, the comparison includes 3,615 Sports account listings and 2,433 Music account listings.

**Cleaning and transformation:** The EDA notebook removes seven records with zero followers, leaving 12,001 accounts. Thirty-seven accounts have additional categories in `also_in`; each additional category is expanded into its own row. The result, 12,039 rows, is exported as `cleaned_data.csv` after running the EDA notebook ([`eda.ipynb`](./eda.ipynb)), and the analysis notebook ([`analysis.ipynb`](./analysis.ipynb)) loads it.

## 4. Methods
<!--
Summarize how you analyzed the data:
* The test statistic for your permutation test
* How you simulated or resampled under the null hypothesis
* The metric(s) for which you created bootstrap confidence intervals
* Why the CLT does not apply to at least one metric
-->

### Permutation Test
- **Test statistic:** the difference in mean follower count between Sports and Music (Sports − Music).

- **Simulation:** To simulate under the null hypothesis that Sports and Music have the same average follower count, the permutation test keeps only Sports and Music records and shuffles the two category labels while holding follower counts and group sizes fixed. Shuffling breaks any link between category and follower count, so each shuffle produces a mean difference that could occur by random variation alone. The reference distribution is the set of these simulated mean differences under the null hypothesis, which the observed difference is compared against. It contains 1,000 values: the observed statistic and 999 shuffled-label statistics.

### Bootstrap Confidence Intervals
- **Metrics:** Bootstrap confidence intervals are calculated for the Music mean and median follower count.

- **Bootstrap Resamples:** Each resample contains 2,433 Music records sampled with replacement. The 2.5th and 97.5th percentiles of the bootstrap distribution are used for the 95% confidence intervals.

- **CLT:** The Central Limit Theorem describes the sampling distribution of a sample mean, so it does not apply to the median follower count metric.

## 5. Results
<!--
Present your main findings:
* Key summary statistics and visualizations
* Observed test statistic and p-value (if applicable)
* Bootstrap confidence intervals for relevant metrics
 -->

### Summary Statistics and Visualizations
- **Follower counts are strongly right-skewed.** Most accounts have relatively few followers, while a small number of accounts have hundreds of millions.
    ![Distribution of Instagram followers](images/followers-dist.png)

- **On a log scale, the spread is easier to see.** Most accounts fall between about 100,000 and 10 million followers.
    ![Distribution of Instagram followers (log scale)](images/log-followers-dist.png)

- **Sports has the most accounts**, followed by Film & TV and Music. Fashion & beauty and Creators have the fewest.
    ![Instagram accounts by category](images/category-counts.png)

- **Follower counts vary widely within every category.** Each dot is one account and the black line is the median.
    ![Instagram follower counts by category](images/followers-dist-category.png)

### Permutation Test (Sports vs Music)
| Category | Listings | Mean followers |
|---|---:|---:|
| Sports | 3,615 | 3,565,571 |
| Music | 2,433 | 6,368,456 |

- **Observed Test Statistic:** Observed mean difference (**Sports − Music**) is **−2,802,884 followers**.

- **Result p-value = 0.001:** There is statistically significant evidence that the mean follower counts differ between Sports and Music accounts.

![Permutation Reference Distribution](images/perm-dist.png)

### Bootstrap Confidence Intervals

| Metric | Estimate | Bootstrap 95% CI |
|---|---:|---:|
| Music account mean followers | 6,368,456 | [5,623,379, 7,184,997] |
| Music account median followers | 1,114,451 | [983,365, 1,273,032] |

We are 95% confident that the mean follower count for Music accounts is from 5,623,379 to 7,184,997, and the median is from 983,365 to 1,273,032.

![Music mean bootstrap](images/boot-mean.png)

![Music median bootstrap](images/boot-median.png)

## 6. Uncertainty Estimation
<!--
Discuss your resampling results:
* How many resamples you used
* What the bootstrap or randomization distributions looked like
* How you interpret the interval estimates
 -->
The permutation reference distribution has 1,000 values, including the observed statistic and 999 shuffled-label statistics. The reported p-value is 0.001, the smallest possible value with the 1,000 permutations used.

The bootstrap uses 1,000 resamples for each Music statistic. Both bootstrap distributions center around the observed mean and median. The boostrap distribution for the mean is normally shaped, while the median's one is approximately bell-shaped but is jagged and slightly right-skewed.

The confidence intervals give a range of plausible values for the mean and median based on the resamples. They reflect uncertainty due to sampling variability.

## 7. Limitations
<!-- Briefly note any limitations in data, assumptions, or methods, including sources of bias or missing data -->

- **The data cover Instagram only.** Followers on other platforms are not counted (for example, an athlete may have a larger audience on Facebook). Not every public figure, politician, or organization has an Instagram account, although in today's world, many do.
- The follower counts reflect Instagram users, not everyone in the world. Not all people use Instagram, and not every user shows interest by following public accounts. **The results can generalize to attention among Instagram users, but not to the level of interest in Sports or Music across the world's population.**

## 8. BS-Audit

1. **Question your source. Who produced your data, how do they know what they claim to record, and what were they trying to accomplish? What biases could that origin introduce?**

    FastSocial, a company that tracks and ranks public Instagram accounts for its "Most Followed Instagram Accounts" page, produced the data from the public follower counts shown on Instagram. According to the GitHub repository, "Candidate accounts come from Wikidata entries that list an Instagram username, plus a short hand-kept list." The dataset is therefore a single snapshot of about 12,000 selected public accounts, not a random sample of all Instagram accounts or users, so it describes top accounts rather than Instagram as a whole. Not every high-follower account is included. The top few hundred accounts are likely complete, but popular accounts at the lower end may be missing, which could affect the follower counts for some categories.

    It is also unclear where the category assignments come from. The categories (such as Sports and Music) are not formal Instagram category names, so there could be bias in which category an account is placed in.

2. **Check your comparisons. Are the groups or quantities you compare truly comparable? Name one way the comparison could be unfair, and how you guarded against it.**

    Both groups use the same follower-count measure, but they have different sample sizes and highly skewed distributions. Another possible unfairness is that accounts listed in more than one category are repeated in the expanded data, which would make the groups share records. To guard against this, I checked that no account appears in both Sports and Music, so the two groups are separate and exchangeable under the null. This check matters for other category pairs, where overlapping accounts would need to be handled, for example by using the non-exploded data with each account listed once under its primary category only.

3. **Interrogate a too-good (or too-bad) result. Is any finding suspiciously clean or convenient? Explain why it's real and not an artifact of cleaning, selection, or coincidence.**

    The result matches what I expected: Music has a higher follower count average than Sport does and the permutation p-value is 0.001, so there is statistically significant evidence that the mean follower counts differ between Sports and Music accounts. However, how FastSocial selects accounts for its list could affect the mean difference. If popular Sports accounts are missed for reasons I cannot fully verify, Sports would be undercounted and the gap between Music and Sports would be overstated. The test shows a difference in this dataset, but it is not evidence of causation or a conclusion about all Instagram accounts or users.

4. **Sanity-check the magnitude. Do your key numbers pass a back-of-the-envelope (Fermi) check? State one result in real-world terms and confirm the order of magnitude.**

    The observed means are about 3.6 million followers for Sports and 6.4 million for Music. Music's median is about 1.1 million, much lower than its mean, which is consistent with the real world expectation of a right-skewed distribution and a few very large accounts.

5. **Name your confirmation bias. What did you want to find, and where might that have shaped a choice? What would have changed your mind?**

    My confirmation bias is that I am more interested in music than sports, so I was happier to find that Music accounts have higher follower counts, and I may have been less critical of that result. The two-sided test allows for a difference in either direction, but choosing Sports and Music may still reflect my own interest.

    What would change my mind: follower counts aggregated across all social media platforms for every public figure in Sports and Music, not just the Instagram accounts in this list, showing a smaller gap or the reverse, would make me doubt my hypothesis.

## 9. References
<!-- List all datasets, tools, libraries, or papers you cited. -->
- FastSocial, [Instagram Top Accounts dataset](https://github.com/FastSocialCo/instagram-top-accounts) and [Most Followed Instagram Accounts](https://fastsocial.co/most-followed-instagram-accounts?ref=github-dataset).
- Analysis and visualizations: [`eda.ipynb`](./eda.ipynb) and [`analysis.ipynb`](./analysis.ipynb).
- Python libraries: `pandas` (data loading, cleaning, and resampling), `NumPy` (random shuffling, resampling, and percentiles), and `Matplotlib` (`pyplot` for plots and `matplotlib.ticker` for axis formatting).
