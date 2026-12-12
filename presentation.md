# Instagram Followers: Sports vs. Music
Slides summarizing your project:
- question
- data
- hypothesis
- methods
- key results
- uncertainty
- and limitations on your scope of inference

## Slide 1 — The question

**Between Sports and Music, which category of Instagram accounts has more followers on average?**

*Presenter notes:* For this project, we are using average follower count as a measure of reach on Instagram. A higher average means that an account category tends to have more public attention on the platform. However, follower count is not a direct measure of real-world influence, sentiment, or engagement, so we should be careful with that interpretation. It is also important to remember that Instagram users are only a subset of the world's population. As a result, these findings tell us about visibility within Instagram, rather than influence everywhere else.

## Slide 2 — Data and scope
- **Source:** FastSocial's Instagram Top Accounts dataset, snapshot dated **November 3, 2026**.
- **Captured data:** 12,008 *selected* top public-account records.
- **Unit:** An account-category listing with follower count and assigned category.

![Instagram accounts by category](images/category-counts.png)

![Instagram follower counts by category](images/followers-dist-category.png)

*Presenter notes:*
- We are working with a curated snapshot of selected public accounts, not an exhaustive ranking or a random sample of Instagram accounts or users.
- Some accounts have more than one assigned category, so we created separate listings for additional categories. This means that an account may appear in more than one category.
- Looking at the first chart, Sports has the most listings, followed by Film & TV and Music. The smallest groups are Fashion & Beauty and Creators.

- The follower-count chart shows that the distributions are strongly right-skewed: most accounts have relatively modest audiences, while a few have hundreds of millions of followers. The y-axis uses an exponential scale.
- Follower counts also vary widely within each category. Each dot represents an account-category listing, and the black line shows the median.

## Slide 3 — Hypotheses
- **Test statistic:** Sports mean minus Music mean
- **Null hypothesis (H₀):** The Sports average follower count is equal to the Music average follower count. Any observed difference is due to random variation.
- **Alternative hypothesis (Hₐ):** The Sports average follower count is not equal to the Music average follower count.

*Presenter notes:* Read the hypotheses aloud. This is a two-sided test, even though our expectation is directional.

## Slide 4 - Permutation Test

| Category | Listings | Mean followers |
|---|---:|---:|
| Sports | 3,615 | 3.57 million  |
| Music | 2,433 | 6.37 million |

- **Observed difference (Sports − Music):** −2,802,884 followers or roughly −2.80 million
- **Simulation under the null:** Shuffle the Sports and Music labels
- **Two-sided permutation p-value:** 0.001
- **Conclusion:** In this snapshot, there is statistically significant evidence that the mean follower counts differ between Sports and Music accounts, with Sports having a lower mean follower count than Music.

![Permutation Reference Distribution](images/perm-dist.png)

*Presenter Notes:*
- I used the difference in mean followers, with Sports minus Music, as the test statistic. Sports accounts average about 3.57 million followers, compared with 6.37 million for Music, so the observed difference is about 2.8 million fewer followers for Sports.
- Under the null hypothesis, category does not provide information about follower count. Therefore, I shuffled the Sports and Music labels while keeping the follower counts fixed and calculated 999 differences. This created a reference distribution of differences we might observe by chance.
- Only 1 out of 1,000 values in the reference distribution was as extreme as the observed difference (which is the observed difference itself), giving a p-value of 0.001. The observed difference was rare under the null hypothesis. Thus, the data provide statistically significant evidence that the mean follower counts differ.


## Slide 5 - Bootstrap Confidence Intervals

| Metric | Estimate | 95% CI | CLT Method Applicable |
|---|---:|---:|---|
| Music mean followers | 6.37 million | [5.62 – 7.18 million] | Yes |
| Music median followers | 1.11 million | [983k - 1.27 million] | No |

- **Simulation:** Resample the 2,433 Music listings **with replacement** 1,000 times and calculate the mean and median for every resample.
- **95% CI:** The interval between the 2.5th and 97.5th percentiles.

![Bootstrap distribution of the Music mean](images/boot-mean.png)

![Bootstrap distribution of the Music median](images/boot-median.png)

*Presenter notes:*
- The mean is much larger than the median, consistent with a right-skewed distribution and a small number of exceptionally large accounts.
- The interval suggests that resampling these observed Music listings would typically produce means between 5.62 and 7.18 million and medians between 983,000 and 1.27 million.
- The bootstrap intervals describe **resampling variability** within the observed Music listings. It does not mean that 95% of Instagram accounts fall within these intervals.
- The CLT describes the sampling distribution of a mean, not a median. The mean can be estimated with either bootstrap resampling or a CLT-based normal approximation.
- The median is different: it does not have a simple CLT approximation, so we estimate its sampling distribution directly through bootstrap resampling.

## Slide 7 — Takeaway and limits

### Takeaway
- Music mean > Sports mean in this snapshot (p-value = 0.001)
- Association, not causation.
- Right-skewed Instagram follower counts: mean 6.37M; median 1.11M (Music).

### Limits
- Not a random sample, account coverage may be incomplete.
- Category assignments may be subjective.
- Measure Instagram accounts and users only, not worldwide interest

*Presenter notes:*
- To wrap up, Music listings have a higher average follower count than Sports listings in this snapshot. The permutation test found a statistically significant difference, but that does not mean the category caused it.
- The Music mean is about 6.37 million, compared with a median of 1.11 million. That gap reminds us that a relatively small number of very large accounts can pull the average upward.
- There are a few important limits. This is a curated snapshot, not a random sample, and some popular accounts may be missing. Different account selection could change the averages and the gap between categories.
- Category assignments may also be subjective, so some accounts could be classified differently.
- Finally, follower counts tell us about audience size on Instagram, and Instagram accounts and users do not necessarily represent global interest. They also do not capture audiences on other platforms.

## Sources

- FastSocial, [Instagram Top Accounts dataset](https://github.com/FastSocialCo/instagram-top-accounts).
- FastSocial, [Most Followed Instagram Accounts](https://fastsocial.co/most-followed-instagram-accounts?ref=github-dataset).
- Project workflow and analysis: [eda.ipynb](./eda.ipynb), [analysis.ipynb](./analysis.ipynb).
