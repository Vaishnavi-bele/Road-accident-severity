# Road Accident Severity Analysis (2005–2015)

## Executive summary

This project analyzes the UK STATS19 collision-level dataset from 2005–2015. The main file contains **1,780,653 reported collision records**.

- Slight: 1,515,575 (85.11%)
- Serious: 242,080 (13.60%)
- Fatal: 22,998 (1.29%)

The revised project uses five selected visualizations with different chart types and three beginner-friendly statistical tests: Chi-square, independent samples t-test and one-way ANOVA.

**Important:** These are reported collision records, not exposure-adjusted road-risk rates. Statistical association or a difference in averages does not prove causation.

## 1. Business problem

Road-safety authorities need to understand how recorded collision severity varies across weather, lighting, speed-limit and area conditions. This analysis provides descriptive evidence that can guide further investigation and road-safety planning.

## 2. Dataset and preparation

The uploaded archive contains:
- `Accidents0515.csv` – collision-level records used in this project.
- `Casualties0515.csv` – casualty-level supporting data.
- `Vehicles0515.csv` – vehicle-level supporting data.
- `contextCSVs/` – code dictionaries.

The collision data covers **2005–2015**, not 2021–2025. The target field is `Accident_Severity`:
- 1 = Fatal
- 2 = Serious
- 3 = Slight

Notebook 02 checks duplicates and missing values, parses the date and time fields, creates `Year` and `Time_Period`, adds severity and lighting labels, and saves `dataset/cleaned/collisions_cleaned.csv`. It preserves the original dataset.

## 3. Exploratory data analysis

### 3.1 Accident severity distribution

![Accident severity distribution](visualizations/01_severity_distribution.png)

Slight accidents form the largest category (85.11%), followed by Serious (13.60%) and Fatal (1.29%).

### 3.2 Reported accidents by year

![Reported accidents by year](visualizations/02_accidents_by_year.png)

Reported collision counts declined from 198,735 in 2005 to 140,056 in 2015. This is a change in recorded counts, not necessarily a change in risk. Traffic exposure and reporting practices are not controlled for.

## 4. Bivariate and multivariate analysis

### 4.1 Weather and lighting heatmap

![Weather and lighting heatmap](visualizations/03_weather_light_heatmap.png)

The heatmap displays the percentage of Fatal and Serious accidents for combinations of weather and lighting codes. Rows are weather codes, columns are lighting codes, and cell colour represents the severe-accident percentage. Combinations with fewer than 500 records are hidden to avoid highlighting very small groups.

### 4.2 Speed-limit distribution by severity

![Speed limit boxplot](visualizations/04_speed_limit_boxplot.png)

The boxplot compares posted speed-limit distributions across Slight, Serious and Fatal collision groups. It helps compare the median and spread of posted speed limits. Posted speed limit is not the same as the actual speed of a vehicle.

### 4.3 Urban and rural severe-accident share

![Urban rural severe share](visualizations/05_urban_rural_severe_share.png)

Fatal plus Serious accidents account for approximately **12.96%** of recorded Urban accidents and **18.37%** of recorded Rural accidents. These are percentages among recorded collisions, not exposure-adjusted risk rates.

## 5. Statistical inference / hypothesis testing

The significance level for all tests is **0.05**.

- If p-value < 0.05, reject H0.
- If p-value >= 0.05, do not reject H0.

### Hypothesis 1: Weather conditions and accident severity

- **H0:** Weather conditions and accident severity are independent.
- **H1:** Weather conditions and accident severity are associated.
- **Test:** Chi-square test of independence.
- **Why:** Both variables are categorical.
- **Result on the supplied data:** χ² = 1,944.69; p < 0.001.
- **Decision:** Reject H0.
- **Interpretation:** The data provides evidence of an association between weather category and accident severity. This does not show that weather caused the severity outcome.

### Hypothesis 2: Average speed limit in Urban and Rural areas

- **H0:** The average posted speed limit is the same in Urban and Rural accident locations.
- **H1:** The average posted speed limit differs between Urban and Rural accident locations.
- **Test:** Welch independent samples t-test.
- **Why:** We compare the average of a numeric variable across two independent groups. Welch's version does not assume equal group variances.
- **Urban mean:** 31.82 mph.
- **Rural mean:** 52.06 mph.
- **Result on the supplied data:** t = -1,039.55; p < 0.001.
- **Decision:** Reject H0.
- **Interpretation:** The average posted speed limit differs between the recorded Urban and Rural collision groups. This is expected to reflect differences in road environments; it does not mean vehicles were travelling at those speeds.

### Hypothesis 3: Average speed limit across accident severity groups

- **H0:** The average posted speed limit is the same for Slight, Serious and Fatal accident groups.
- **H1:** At least one severity group has a different average posted speed limit.
- **Test:** One-way ANOVA.
- **Why:** We compare the average of a numeric variable across three independent groups.
- **Slight mean:** 38.64 mph.
- **Serious mean:** 40.55 mph.
- **Fatal mean:** 48.77 mph.
- **Result on the supplied data:** F = 7,487.94; p < 0.001.
- **Decision:** Reject H0.
- **Interpretation:** At least one severity group has a different average posted speed limit. ANOVA alone does not identify which pairs of groups differ.

**Statistical caution:** Speed limits are discrete posted values. The t-test and ANOVA treat them as numeric to compare group averages. These tests are simple educational comparisons and should be interpreted with that limitation in mind. Very large sample sizes can produce very small p-values.

## 6. Business insights

1. Slight collisions make up most reported records.
2. The yearly number of recorded collisions declined between 2005 and 2015, but exposure data is needed to assess risk.
3. Severe-accident percentages vary across weather and lighting combinations.
4. Rural collisions have a higher Fatal-plus-Serious share than Urban collisions in this dataset.
5. Average posted speed limits differ across area and severity groups.

## 7. Recommendations

1. Investigate rural routes with higher severe-accident shares, considering road design, junctions and emergency response access.
2. Review lighting and visibility on roads with a higher severe-outcome share.
3. Prioritize further investigation of higher-speed road environments, without assuming posted speed limit alone explains severity.
4. Obtain traffic volume or vehicle-kilometre data before making claims about relative road risk.
5. In future work, consider a multivariable model to account for overlapping factors such as road type, area, lighting and speed limit.

## 8. Limitations

- The dataset contains reported collisions, not every journey or traffic exposure.
- The data is historical (2005–2015).
- Special and unknown category codes need careful interpretation.
- The tests are unadjusted and do not establish causation.
- The t-test and ANOVA compare posted speed-limit averages, not actual vehicle speeds.
- Rare combinations in the heatmap are hidden when fewer than 500 records are available.

## Conclusion

The project demonstrates data cleaning, EDA, bivariate and multivariate analysis, visualization and three common statistical tests. Its findings describe patterns in historical UK collision records and can guide further investigation, but they should not be presented as proof of cause or exposure-adjusted road risk.
