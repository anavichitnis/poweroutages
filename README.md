# From Shorter to Stranger: How Major Power Outages Changed, 2000–2016
# Shorter but Stranger: How Major Power Outages Changed from 2000 to 2016

Project for DSC 80 at UCSD

By Anavi Chitnis

# Introduction

In this project, I analyze a dataset of major power outages in the continental U.S. from January 2000 to July 2016. The U.S. Department of Energy counts an outage as "major" if it affected at least 50,000 customers or caused an unplanned loss of at least 300 megawatts of demand. The data were compiled by Purdue University's Laboratory for Advancing Sustainable Critical Infrastructure (LASCI) and also include climate, economic, and land-use information about the affected states.

**My central question is: how have the characteristics of major power outages, especially their duration, changed between 2000-2010 and 2011-2016, and can era and cause help predict how long an outage will last?**

This matters because duration is the part of an outage people feel most: it determines whether food spoils, whether hospitals run on backup generators, and how much an outage costs the economy. If outages are getting shorter, we want to know why. If we can predict how long an outage will last as it begins, utilities and emergency planners can allocate crews and resources earlier.

The raw dataset has **1,534 outages (rows)** and **57 columns**. The columns relevant to my question are:

| Column | Description |
| --- | --- |
| `YEAR`, `MONTH` | Year and month the outage started |
| `OUTAGE.START` | Start timestamp (built from the original start date and time columns) |
| `OUTAGE.RESTORATION` | Restoration timestamp (built from the original restoration date and time columns) |
| `OUTAGE.DURATION` | Duration of the outage in minutes (my measure of severity) |
| `CUSTOMERS.AFFECTED` | Number of customers who lost power |
| `CAUSE.CATEGORY` | Category of event that caused the outage (severe weather, intentional attack, ...) |
| `CLIMATE.REGION` | NOAA climate region of the affected state (9 regions) |
| `CLIMATE.CATEGORY` | Whether the period was climatically cold, normal, or warm |
| `ANOMALY.LEVEL` | Oceanic El Nino / La Nina (ONI) index for the season |
| `POPDEN_URBAN` | Population density of the state's urban areas (people per square mile) |
| `PC.REALGSP.STATE` | Per-capita real gross state product |
| `TOTAL.PRICE` | Average monthly electricity price in the state (cents per kWh) |

# Data Cleaning and Exploratory Data Analysis

## Data Cleaning

The Excel file is not in a ready-to-use format, and the cleaning steps below are tied to how the data were generated:

1. **Skipped the banner rows and units row.** The sheet has a few title rows above the real header, a junk `variables` column, and a units row directly under the header. I loaded the file starting at the header row and dropped the units row. Because the units row is text, every numeric column was read in as text, so I converted the numeric columns (`OUTAGE.DURATION`, `CUSTOMERS.AFFECTED`, `DEMAND.LOSS.MW`, `ANOMALY.LEVEL`) back to numbers.
2. **Combined dates and times into timestamps.** The start and restoration dates and times were stored in separate columns. I combined each pair into a single timestamp (`OUTAGE.START` and `OUTAGE.RESTORATION`) so I can pull out things like the hour of day, and then dropped the original columns.
3. **Replaced impossible zeros with missing values.** A *major* outage cannot last 0 minutes, affect 0 customers, or lose 0 MW. These zeros are placeholders for "not reported," so I replaced them with `NaN`. Leaving them would have pulled averages down and made unreported outages look like very short, tiny ones.
4. **Added a period label.** I created a `PERIOD` column marking each outage as 2000-2010 or 2011-2016, because the exploratory plots below showed the character of outages changing around 2011.

After cleaning, there are still 1,534 outages. The first few rows, showing a subset of columns, are:

|   YEAR | U.S._STATE   | CAUSE.CATEGORY     | OUTAGE.START        |   OUTAGE.DURATION |   CUSTOMERS.AFFECTED |
|-------:|:-------------|:-------------------|:--------------------|------------------:|---------------------:|
|   2011 | Minnesota    | severe weather     | 2011-07-01 17:00:00 |              3060 |                70000 |
|   2014 | Minnesota    | intentional attack | 2014-05-11 18:38:00 |                 1 |                  nan |
|   2010 | Minnesota    | severe weather     | 2010-10-26 20:00:00 |              3000 |                70000 |
|   2012 | Minnesota    | severe weather     | 2012-06-19 04:30:00 |              2550 |                68200 |
|   2015 | Minnesota    | severe weather     | 2015-07-18 02:00:00 |              1740 |               250000 |

## Univariate Analysis

First, I looked at how outage durations are distributed. Durations are extremely right-skewed, so I used a logarithmic x-axis.

<iframe
  src="assets/duration-dist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Most major outages last hours to a couple of days, but a long tail of events lasts for many days or weeks. Because a handful of extreme outages dominate the mean, I use medians and log scales throughout this project.

Next, I looked at how many major outages occurred each year and what caused them.

<iframe
  src="assets/outages-per-year.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The number of reported major outages jumps in 2011, and the mix of causes shifts sharply: intentional attacks are almost absent before 2011 and a large share of events afterwards, while severe weather stays the biggest single cause. (2016 only covers January to July.) This is a first hint that "outages changed" partly means "what is being reported changed."

## Bivariate Analysis

I compared outage duration across causes of outage.

<iframe
  src="assets/duration-by-cause.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Different causes have very different duration profiles: fuel supply emergencies and severe weather tend to last the longest, while intentional attacks and islanding events are typically short. Cause is therefore likely to be useful for predicting duration.

Then I compared durations in the two periods I am interested in.

<iframe
  src="assets/duration-by-period.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The typical outage in 2011-2016 (median about 375 minutes) is much shorter than in 2000-2010 (median about 1,588 minutes). This comparison is the basis for my hypothesis test below.

Finally, I checked whether the two severity measures, duration and customers affected, tell the same story.

<iframe
  src="assets/duration-vs-customers.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Duration and customers affected are positively related but only loosely: many outages that affected hundreds of thousands of customers were short, and some very long outages affected few customers. They are different aspects of severity, which is part of why I chose to model duration, since it is missing far less often than customers affected.

## Interesting Aggregates

This pivot table shows the number of outages and the median duration (in minutes) for each cause, split by period.

| CAUSE.CATEGORY                |   count (2000-2010) |   count (2011-2016) |   median (2000-2010) |   median (2011-2016) |
|:------------------------------|--------------------:|--------------------:|---------------------:|---------------------:|
| equipment failure             |                  46 |                   8 |                  282 |                  132 |
| fuel supply emergency         |                   9 |                  29 |                10080 |                 3600 |
| intentional attack            |                   2 |                 330 |                 1330 |                   92 |
| islanding                     |                  20 |                  24 |                  140 |                   38 |
| public appeal                 |                  41 |                  28 |                  510 |                  426 |
| severe weather                |                 431 |                 310 |                 2855 |                 1935 |
| system operability disruption |                  74 |                  46 |                  243 |                  200 |

Two things stand out. First, the period shift is partly one of composition: intentional attacks went from 2 events to 330, and they are short (median 92 minutes). Second, durations are also shorter *within* nearly every cause (for example, severe weather fell from a median of 2,855 to 1,935 minutes), so the change is not only a change in the cause mix.

# Assessment of Missingness

## NMAR Analysis

I believe `CUSTOMERS.AFFECTED` (missing for about 43% of outages once placeholder zeros are treated as missing) is likely **NMAR** (not missing at random). The data are assembled from many different reports, and whether a customer count appears probably depends on the number itself: a utility may be less likely to report, or be unable to estimate, the number of customers for a small, unusual, or embarrassing event. Because the chance of being missing plausibly depends on the missing value, I can't explain it using other columns alone. Additional data that could make it MAR would be the identity and size of the reporting utility and the type or source of each report (for example, an official filing versus a news report). If missingness were fully explained by those columns, it would be MAR.

## Missingness Dependency

I tested whether the missingness of `CUSTOMERS.AFFECTED` depends on other columns, using permutation tests (1,000 shuffles, significance level 0.05) with the total variation distance (TVD) between the distribution of the other column when `CUSTOMERS.AFFECTED` is missing versus present.

### Cause Category

**Null hypothesis:** The distribution of `CAUSE.CATEGORY` is the same whether or not `CUSTOMERS.AFFECTED` is missing.
**Alternative hypothesis:** The distribution of `CAUSE.CATEGORY` is different when `CUSTOMERS.AFFECTED` is missing.

<iframe
  src="assets/missing-cause-dist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The observed TVD was about 0.76, and none of the 1,000 permuted TVDs was as large (p-value < 0.001), shown below. I reject the null hypothesis: the missingness of `CUSTOMERS.AFFECTED` **does depend** on cause category (it is MAR with respect to cause). For example, intentional attacks are rarely accompanied by a customer count.

<iframe
  src="assets/missing-cause.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

### Climate Category

**Null hypothesis:** The distribution of `CLIMATE.CATEGORY` (cold, normal, warm) is the same whether or not `CUSTOMERS.AFFECTED` is missing.
**Alternative hypothesis:** The distribution of `CLIMATE.CATEGORY` is different when `CUSTOMERS.AFFECTED` is missing.

The observed TVD was only about 0.03, with a p-value of roughly 0.5 (shown below). I fail to reject the null hypothesis: the data do not show that missingness of `CUSTOMERS.AFFECTED` depends on climate category.

<iframe
  src="assets/missing-climate.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Because customer counts are missing so often and in a way that is tied to cause, I use `OUTAGE.DURATION` (missing far less often) as my measure of severity in the rest of the project.

# Hypothesis Testing

I test whether outages became shorter after 2011. The relevant columns are `OUTAGE.DURATION` and `YEAR` (used to define the two periods).

**Null hypothesis:** The durations of major outages in 2000-2010 and 2011-2016 come from the same distribution; any difference is due to random chance.

**Alternative hypothesis:** Outages in 2011-2016 are shorter than outages in 2000-2010.

**Test statistic:** The median duration in 2011-2016 minus the median duration in 2000-2010. I use medians rather than means because durations are heavily right-skewed, so means are dominated by a few extreme outages. A negative value supports the alternative.

**Test and significance level:** A one-sided permutation test (the periods are the groups being compared, and a permutation test makes no assumptions about the shape of the distribution), with 5,000 shuffles and a significance level of 0.05.

**Result:** The observed statistic was about **-1,213 minutes** (median ~375 vs ~1,588). None of the 5,000 permuted statistics were as small, so the **p-value is below 0.001**. I reject the null hypothesis: the data are consistent with major outages being shorter in 2011-2016.

<iframe
  src="assets/hypothesis-test.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

As a robustness check, I repeated the test using only severe-weather outages, since the mix of causes changed over time. The difference remained (about -920 minutes, p-value about 0.0002), so the shift is not only caused by a change in the mix of causes.

Two caveats: this is an observational comparison, so I cannot say *why* durations fell (changes in reporting, grid improvements, and the rise of short intentional-attack events are all possible), and I chose 2011 as the cutoff after looking at exploratory plots, which makes the test somewhat optimistic.

# Framing a Prediction Problem

**Prediction problem:** Predict how long a major power outage will last. This is a **regression** problem.

**Response variable:** `log10(OUTAGE.DURATION)`, the base-10 log of the outage duration in minutes. I chose duration because it is the most directly felt measure of severity and is far more complete than customers affected (about 43% missing) or demand loss. I model its logarithm because raw durations are extremely skewed: RMSE in raw minutes is controlled by a handful of multi-week outages and makes every model look equally poor. On the log scale, an error of 0.5 means a typical prediction that is off by a factor of about 3.

**Evaluation metric:** Root mean squared error (RMSE) on the log10 scale, along with R². I chose RMSE over alternatives like mean absolute error because it penalizes large misses more heavily, and because it is a standard regression metric that I can also use in the fairness analysis.

**Time of prediction:** I assume we are predicting just after an outage begins, once a preliminary cause is reported. The model uses only information available at that point: cause category, climate region, ocean anomaly level, year, month, start time, and state-level population density, per-capita GSP and electricity price. I do **not** use restoration time, customers affected, or demand loss, since those are known only after or during the outage. A caveat is that the final cause label may sometimes be assigned after the fact.

I split the data into 80% training and 20% test sets, and I tuned models using 5-fold cross-validation on the training set only, so the test set is never used for model selection.

# Baseline Model

My baseline is a `LinearRegression` model inside a single scikit-learn `Pipeline`. It uses **4 features**:

- **2 nominal:** `CAUSE.CATEGORY` and `CLIMATE.REGION`, which I one-hot encoded.
- **2 quantitative:** `ANOMALY.LEVEL` and `YEAR`, left as-is (missing values filled with the median).
- There are no ordinal features.

On the held-out test set, the baseline achieves an **RMSE of about 0.81** (log10 minutes) and an **R² of about 0.41**. For comparison, always predicting the training mean gives an RMSE of about 1.05, so the baseline captures real signal, mostly from cause category. However, I don't consider it *good*: an average error of 0.8 on the log scale is still a factor of about 6 in minutes, and a linear model can't capture interactions (such as a cause behaving differently in different regions or eras) or effects like time of day and season.

# Final Model

My final model is a `GradientBoostingRegressor` inside a single `Pipeline`, using the same train/test split as the baseline. I engineered the following features, each motivated by how outages actually unfold:

- **Hour of day** (quantitative, from `OUTAGE.START`): outages that begin overnight or during peak evening demand can take longer to detect and repair because of crew availability and visibility.
- **Season** (nominal, from `MONTH`): winter storms, summer heat, and hurricane season cause different kinds of damage with different repair times. Four seasons capture this with less noise than twelve months.
- **Era indicator** (binary, from `YEAR` using a `Binarizer` at 2011): encodes the shift I found in the hypothesis test, letting the model learn different duration patterns before and after 2011.
- **State context** (quantitative): urban population density, per-capita GSP, and electricity price, since denser, wealthier areas may restore power more quickly.

I chose gradient boosting because it can learn interactions that the linear baseline cannot. I tuned four hyperparameters with `GridSearchCV` (5-fold, on the training set only): the number of trees, the tree depth, the learning rate (which trade off against each other), and the minimum leaf size (fixed at 10 to stop leaves from memorizing individual outages). The best settings were **250 trees, depth 3, learning rate 0.05**.

The final model reaches a test **RMSE of about 0.74 and R² of about 0.51**, an improvement over the baseline's 0.81 and 0.41. To check that this isn't luck of a single split, I repeated the comparison over five random splits, and the final model won every time (average RMSE 0.833 for the baseline versus 0.761 for the final model).

<iframe
  src="assets/predicted-vs-actual.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

**Limitation:** In a harder forward-in-time check (training on 2000-2013 and testing on 2014-2016), the final model did *not* beat the baseline (RMSE about 1.11 versus 1.04). This is consistent with my hypothesis test: outage patterns changed over time, so a flexible model trained mostly on older outages may not carry over well to newer ones.

# Fairness Analysis

I ask whether my final model performs worse for outages from one period than the other.

- **Group X:** test-set outages from 2000-2010.
- **Group Y:** test-set outages from 2011-2016.
- **Evaluation metric:** RMSE of log10 duration (lower is better). I use RMSE because this is a regression model, so classification metrics such as precision do not apply.

**Null hypothesis:** The model is fair: its RMSE for 2011-2016 outages and 2000-2010 outages is the same, and any difference is due to random chance.

**Alternative hypothesis:** The model is unfair: its RMSE is higher for 2011-2016 outages than for 2000-2010 outages.

**Test statistic:** RMSE for 2011-2016 minus RMSE for 2000-2010. **Significance level:** 0.05, using a permutation test with 5,000 shuffles of the group labels and the already-fitted final model.

**Result:** The RMSE was about 0.63 for 2000-2010 outages and about 0.81 for 2011-2016 outages, an observed difference of about 0.18. The p-value was about 0.004, so I reject the null hypothesis: the model appears to be less accurate for more recent outages.

<iframe
  src="assets/fairness-test.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

A possible (untested) explanation is that the recent period contains many short intentional-attack events and a more varied mix of outages, which are harder to predict from my features. This is a gap across time periods rather than across people, and it reinforces the forward-in-time limitation noted above.
