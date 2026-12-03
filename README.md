
# Physical Inactivity and Obesity Prevalence in US Adults (CDC BRFSS, 2021)

A reproducible data-science project analysing two publicly available CDC datasets to investigate whether state-level physical inactivity is associated with higher adult obesity prevalence in the United States. The project also compares obesity prevalence distributions across age, gender and race/ethnicity subgroups.

## Research / Business Question

**Is physical inactivity associated with higher obesity prevalence among US adults?**

Understanding this association matters because obesity and physical inactivity are major modifiable risk factors for chronic disease. If inactivity and obesity co-vary strongly across states and population groups, public-health interventions can be targeted more effectively.

The analysis has two parts:

- **Primary analysis (state level):** Do states with a higher percentage of physically inactive adults also show a higher adult obesity rate?
- **Secondary analysis (demographic subgroup level):** How does obesity prevalence differ across age, gender and race/ethnicity subgroups?

## Dataset & Usage Rights

This project uses two publicly available datasets from the CDC Behavioral Risk Factor Surveillance System (BRFSS).

- **Dataset 1 (state level):** [CDC BRFSS State-level Indicators](https://data.cdc.gov/api/v3/views/hn4x-zwk7/export.csv?accessType=DOWNLOAD). The original dataset covers 2011–2024. The analysis focuses on 2021, with 54 valid state records after cleaning.

- **Dataset 2 (demographic subgroup level):** [CDC BRFSS Demographic Subgroup Indicators](https://data.cdc.gov/api/v3/views/dttw-5yxu/export.csv?accessType=DOWNLOAD). This dataset contains indicators across demographic subgroups, including age, gender, race/ethnicity and income.

- **Key fields:** `Data_Value`, `Topic`, `Question`, `Break_Out`, `Break_Out_Category`, `Year`.

- **Usage rights:** Public aggregated CDC datasets. No personally identifiable information (PII), API keys or restricted data are used.

**Note:** The physical-activity question in the subgroup dataset is not fully equivalent to the state-level inactivity indicator. Therefore, the inactivity–obesity association is not tested at subgroup level; the subgroup analysis is descriptive only.

**Data availability:** The raw datasets are not included in this repository. Users can download them directly from the official CDC links above.

## Methods & Tools

- **Programming language and libraries:** Python 3.12, `pandas`, `numpy`, `seaborn`, `matplotlib`, `scikit-learn`.

- **Cleaning (Dataset 1):** Rename `YearStart` to `Year`, filter 2021, keep `Obesity / Weight Status` and `Physical Activity - Behavior`, pivot topics to columns, and remove missing rows, resulting in 54 state records.

- **Cleaning (Dataset 2):** Remove corrupted error rows, keep valid years 2021–2025, filter `BMI Categories` and `Exercise` topics, pivot long to wide format by location and demographic category, remove `Overall` summary rows and missing values, resulting in 1,349 subgroup records.

- **Exploratory Data Analysis (EDA):** Scatter plot with linear regression fit, Pearson correlation heatmap, and three separate boxplots for age, gender and race/ethnicity.

- **Modelling:** Ordinary least-squares simple linear regression predicting obesity prevalence from physical-inactivity rate; evaluated using R².

- **Outlier handling:** No outliers were removed. Boxplots rely on robust statistics (median and quartiles), so distribution conclusions are less affected.

## Key Findings

| Finding | Result |
|:---|:---|
| Valid state records (2021) | **54** |
| Pearson correlation (inactivity vs obesity) | **r = 0.627** (moderate-to-strong positive) |
| Regression slope | **0.2543** — each +1 percentage point in inactivity corresponds to +0.2543 percentage points in obesity on average |
| Intercept | 27.3125 |
| R² score | **0.3928** (approximately 39% of cross-state obesity variance explained) |
| Age subgroup pattern | Median obesity highest in middle-age groups; lower for 18–24 and 65+ |
| Gender pattern | Male median obesity higher than female |
| Race/ethnicity pattern | Median obesity differs visibly across groups; many outliers from small minority subgroups |

The two most salient results are the moderate-to-strong positive state-level association and the clear demographic distribution differences in obesity prevalence.

## Limitations

Both datasets contain aggregated group-level statistics rather than individual survey records, so correlation cannot prove causation.

Potential confounding factors, such as diet, socioeconomic status, education and state age distribution, are not controlled.

The physical-activity questions are inconsistent between the two datasets, so the state-level association test cannot be replicated at subgroup level.

Remaining outliers in race/ethnicity boxplots are caused by unstable percentage estimates for small minority subgroups.

State-level associations cannot be generalised to individual subgroups.

## Reproduce the Analysis

### 1. Clone the Repository

```bash
git clone https://github.com/cheng-zhaoyi/ass1-data-science-project
cd ass1-data-science-project
```

### 2. Download the Datasets

Download the two datasets directly from the official CDC websites:

- [Dataset 1: State-level Indicators](https://data.cdc.gov/api/v3/views/hn4x-zwk7/export.csv?accessType=DOWNLOAD)
- [Dataset 2: Demographic Subgroup Indicators](https://data.cdc.gov/api/v3/views/dttw-5yxu/export.csv?accessType=DOWNLOAD)

Place both downloaded CSV files in the project directory, using the filenames expected by the notebook.

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch the Notebook

```bash
jupyter notebook CISC7204-Assgn01-MC661221-PreliminaryProjectProposal.ipynb
```

Run the notebook cells in order to reproduce the data cleaning, exploratory data analysis, statistical analysis, regression modelling and visualisations.

## Project Structure

```text
data-science-project/
├── README.md
├── CISC7204-Assgn01-MC661221-PreliminaryProjectProposal.ipynb
├── CISC7204-Assgn01-MC661221-PreliminaryProjectProposal.docx
└── requirements.txt
```

**Note:** The datasets and generated figures are not included in this repository. The datasets can be downloaded from the official CDC links provided above, and figures will be generated when the notebook is executed.
