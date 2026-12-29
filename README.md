# 📊 Exploratory Data Analysis — Digital Marketing Campaign Dataset

![Records](https://img.shields.io/badge/records-8%2C000-blue)
![Features](https://img.shields.io/badge/features-20-green)
![Observed conversion](https://img.shields.io/badge/observed%20conversion-87.65%25-teal)
![Embedded tables](https://img.shields.io/badge/embedded%20tables-76-purple)
![Embedded figures](https://img.shields.io/badge/embedded%20figures-62-orange)
![Notebook](https://img.shields.io/badge/notebook-analysis.ipynb-yellow)

## 🚀 Overview

This repository contains a notebook-based exploratory data analysis of a digital marketing campaign customer dataset. The analysis is intentionally business-question driven and focuses on understanding conversion patterns, customer engagement, campaign metadata, data quality, and the limits of what can be concluded from observational records.

The notebook treats each row as a customer record. It uses `Conversion` as the binary outcome and keeps it separate from `ConversionRate`, which is a distinct rate-like feature in the source data. Channel, objective, spend, engagement, loyalty, and history relationships are reported as associations, not causal effects.

## 📁 Repository Structure

```text
digital-marketing-conversion-analysis/
├── analysis.ipynb                              # 🔬 Complete EDA notebook with comprehensive analysis
├── digital_marketing_campaign_dataset.zip      # 🗃️ Raw digital marketing campaign dataset (compressed)
├── Presentation - Data Science Insights.pdf    # � Executive summary presentation
├── README.md                                   # 📖 Project documentation
└── .venv/                                      # 🐍 Virtual environment (local setup)
```

## 📊 Dataset Overview

| Item                     |                                           Value |
| ------------------------ | ----------------------------------------------: |
| Records                  |                          8,000 customer records |
| Columns                  |                                              20 |
| Missing values           |                                               0 |
| Converted records        |                                           7,012 |
| Non-converted records    |                                             988 |
| Observed conversion rate |                                          87.65% |
| CustomerID range         |                                    8,000–15,999 |
| Age range                |                                           18–69 |
| Income range             |           20,014–149,986 (currency unspecified) |
| AdSpend range            |          100.05–9,997.91 (currency unspecified) |
| Campaign channels        |         Email, PPC, Referral, SEO, Social Media |
| Campaign objectives      | Awareness, Consideration, Conversion, Retention |
| Gender categories        |                                    Female, Male |
| AdvertisingPlatform      |                            Constant: `IsConfid` |
| AdvertisingTool          |                          Constant: `ToolConfid` |

The dataset does **not** include timestamps, campaign IDs, exposure denominators, revenue, profit, attribution windows, or customer lifetime value. True time trends, cadence, decay, funnel drop-off, ROAS, and causal lift are therefore not measurable from these files.

## 🧾 Feature Groups

| Group                       | Columns                                                                                |
| --------------------------- | -------------------------------------------------------------------------------------- |
| Identifier                  | `CustomerID`                                                                           |
| Demographics                | `Age`, `Gender`, `Income`                                                              |
| Campaign metadata           | `CampaignChannel`, `CampaignType`, `AdSpend`, `AdvertisingPlatform`, `AdvertisingTool` |
| Advertising response        | `ClickThroughRate`, `ConversionRate`                                                   |
| Website engagement          | `WebsiteVisits`, `PagesPerVisit`, `TimeOnSite`                                         |
| Social and email engagement | `SocialShares`, `EmailOpens`, `EmailClicks`                                            |
| Customer history            | `PreviousPurchases`, `LoyaltyPoints`                                                   |
| Outcome                     | `Conversion`                                                                           |

### Important measurement notes

- `Conversion` is the binary target used for observed conversion rates.
- `ConversionRate` is a separate reported rate-like feature with unclear timing and is never substituted for the target.
- `AdvertisingPlatform` and `AdvertisingTool` are constant, so they are retained as metadata and excluded from comparisons.
- The notebook flags unresolved measurement inconsistencies, including email clicks exceeding opens, positive email clicks with zero opens, and zero-visit records with positive pages-per-visit or time-on-site values.

## 🔍 Analysis Features

### 1. Data Loading & Initial Exploration

- Loads `digital_marketing_campaign_dataset.csv`.
- Prints shape, schema, first records, missing-value summary, and descriptive statistics.
- Builds a data dictionary with observed ranges, categories, business relevance, and known limitations.

### 2. Data Cleaning & Preprocessing

- Documents data-quality decisions instead of silently modifying source values.
- Reviews zero values, rate bounds, duplicate identifiers, target coding, constant fields, and engagement inconsistencies.
- Creates an analytical dataframe with engineered features, including:
  - `TotalEngagementIndex`
  - `WebsiteEngagementScore`
  - `EmailEngagementScore`
  - `CTOR` and `CTORValidityFlag`
  - `IncomeBracket`
  - `AgeGroup`
  - `AdSpendTier`
  - `EngagementTier`
  - `PurchaseHistorySegment`
  - `DigitalEngagementIntensity`

### 3. Univariate Analysis

- Summarizes numerical variables with percentiles, skewness, kurtosis, and unique-value counts.
- Examines income and ad spend distributions with histograms, density plots, boxplots, and concentration curves.
- Analyzes the top five customer records for selected numerical variables.

### 4. Categorical Analysis

- Profiles Gender, CampaignChannel, CampaignType, AdvertisingPlatform, AdvertisingTool, and engineered categorical segments.
- Compares record counts, proportions, spend, and observed conversion by category.
- Reviews the baseline conversion outcome and top category levels.

### 5. Ordered Cross-Sectional Analysis

- States clearly that no explicit timestamp or observation period exists.
- Uses purchase history, loyalty points, customer ID blocks, and cumulative segment composition only as ordered cross-sectional diagnostics.
- Marks growth, cadence, decay, and funnel drop-off as not measurable.

### 6. Bivariate Analysis & Correlations

- Computes Pearson and Spearman correlation matrices for targeted numerical features.
- Tests relationships involving ad spend, click-through rate, recorded conversion rate, income, purchase history, and loyalty points.
- Includes scatter plots and spend-band conversion diagnostics.

### 7. Statistical Evidence

- Uses chi-square independence tests, point-biserial correlations, Spearman correlations, Mann-Whitney U tests, and a logistic likelihood-ratio diagnostic.
- Reports raw p-values, Holm-adjusted p-values, effect sizes, confidence intervals where applicable, and sensitivity checks.
- Interprets results as associations and requires randomized validation before intervention.

### 8. Multi-dimensional & Multivariate Analysis

- Profiles income × campaign objective, age × objective, channel × income, channel × objective, and objective × spend tier segments.
- Analyzes engagement and loyalty relationships by income tier and campaign channel.
- Includes outlier detection, pair plots, engineered-feature distributions, robustness checks, and structural diagnostics.

### 9. Business Insights & Recommendations

- Summarizes key findings into an evidence register.
- Builds a recommendation matrix and proposed experiment designs.
- Provides a 30/60/90-day roadmap focused on measurement foundation, controlled experiments, and later strategic decisions.
- Keeps causal, revenue, profit, and ROI claims explicitly excluded.

## 📈 Outputs

All outputs are embedded in `analysis.ipynb`:

| Output type       | Count | Examples                                                                                                                                                                                             |
| ----------------- | ----: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Analytical tables |    76 | `data_dictionary.csv`, `quality_decision_log.csv`, `business_kpis.csv`, `b1_channel_conversion_kpis.csv`, `statistical_tests.csv`, `recommendation_matrix.csv`                                       |
| Figures           |    62 | `u2_income_distribution.png`, `b1_channel_conversion_rates.png`, `bivariate_targeted_correlation_heatmaps.png`, `m2_channel_campaign_conversion_heatmap.png`, `engineered_feature_distributions.png` |

The notebook explicitly reports: **“No derived analysis file was exported.”** The table and figure names are embedded artifact labels, not standalone files in this repository.

## 💡 Business & Research Applications

- Establish a defensible conversion baseline and class-balance diagnostic.
- Compare campaign channels and objectives without treating associations as causal effects.
- Explore how recorded spend relates to CTR, recorded conversion rate, and the binary conversion outcome.
- Segment customers using income, age, engagement, purchase history, loyalty, and spend tiers.
- Audit event definitions and instrumentation before optimizing email or website engagement.
- Design controlled experiments for objective-specific messaging, landing pages, spend bands, and high-history re-engagement.
- Identify future data requirements: timestamps, campaign IDs, exposure data, attribution windows, revenue, profit, and documented KPI definitions.

## ⚙️ How to Run

1. Keep `analysis.ipynb` and `digital_marketing_campaign_dataset.csv` in the same directory, or place the notebook one directory below the CSV.
2. Install the required Python packages:

```bash
pip install pandas numpy matplotlib scipy ipython
```

3. Open `analysis.ipynb` in Jupyter or another IPython-compatible notebook environment.
4. Run all cells. Tables and figures are displayed inline.

## ⚠️ Limitations

- Cross-sectional data with no explicit timestamp or observation period.
- No revenue, profit, ROAS, campaign IDs, exposure, attribution windows, or customer lifetime value.
- `ConversionRate` has unclear timing and is not the binary outcome.
- Email and website engagement fields contain unresolved measurement inconsistencies.
- CustomerID block differences are structural diagnostics, not actionable segments.
- Sampling design is unknown, limiting generalization.
- All recommendations are hypotheses for controlled validation, not proven causal improvements.
