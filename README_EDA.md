# Exploratory Data Analysis (EDA) -- Used Car Listings

## Project Overview

This project performs Exploratory Data Analysis (EDA) on a used-car
listings dataset. The goal is to understand the dataset, inspect data
quality, summarize important variables, visualize patterns, and identify
questions for further analysis before building a machine-learning model.

## Dataset

-   **File:** `used_car_listings.csv`
-   **Source:** Virtual Works internship Task 1 -- Project Files
-   **Rows in original dataset:** 4,269
-   **Columns:** 13
-   **Rows after removing exact duplicate records:** 4,244

The dataset includes listing ID, car make, body type, fuel,
transmission, manufacturing year, kilometres driven, previous owners,
city, seller type, engine capacity, mileage, and price in lakhs.

**License:** The internship task instructions do not specify a dataset
license. Check the provider's terms before redistributing the CSV
publicly. The notebook and this README can be shared separately if
redistribution of the data is not permitted.

## Tools and Libraries

-   Python
-   Google Colab
-   pandas
-   NumPy
-   Matplotlib
-   Seaborn

## Project Workflow

1.  Import the required Python libraries.
2.  Upload and load the CSV dataset.
3.  Inspect the dataset shape, first rows, data types, and column names.
4.  Check missing values and duplicate records.
5.  Standardize inconsistent categorical labels.
6.  Generate descriptive statistics and categorical value counts.
7.  Create six visualizations:
    -   Histogram of car prices
    -   Box plot of price by body type
    -   Bar chart of the ten most common car makes
    -   Scatter plot of kilometres driven versus price
    -   Correlation heatmap for numerical columns
    -   Count plot of fuel types
8.  Summarize five evidence-based observations.
9.  List three questions for further analysis.

## Data Cleaning

-   Removed 25 exact duplicate rows, leaving 4,244 records.
-   Trimmed leading and trailing whitespace from text columns.
-   Standardized fuel labels by capitalization and consolidated `CNG`
    labels.
-   Standardized transmission abbreviations (`M` → `Manual`, `A` →
    `Automatic`).
-   Retained missing values for analysis rather than dropping records or
    filling values without a justified method.
-   Did not automatically merge city labels such as `Bangalore` and
    `Bengaluru`, or `Delhi` and `New Delhi`, because that mapping should
    be confirmed before changing the source categories.

After exact duplicate removal, missing values remain in: - `owners`:
66 - `engine_cc`: 44 - `mileage_kmpl`: 197

## Key Findings

The following findings are based on the cleaned dataset of 4,244
records:

1.  **Most common manufacturer:** Maruti Suzuki has 1,119 listings, the
    highest count among the manufacturers.
2.  **Most common body type:** Hatchbacks are the largest body-type
    group, with 1,813 listings.
3.  **Fuel distribution:** Petrol is the most common fuel type, with
    2,836 listings, followed by Diesel with 1,097.
4.  **Price distribution:** The median listed price is ₹3.41 lakh, while
    the mean is approximately ₹4.99 lakh. The mean being higher than the
    median, along with very high maximum values, indicates a
    right-skewed distribution and potential extreme values that deserve
    checking.
5.  **Median price by body type:** SUVs have a median listed price of
    ₹5.83 lakh, followed by MUVs at ₹5.275 lakh, Sedans at ₹4.005 lakh,
    and Hatchbacks at ₹2.36 lakh.

These are descriptive patterns in the available listings. They do not
establish cause-and-effect relationships or guarantee market-wide
trends.

## Questions for Further Analysis

1.  How do manufacturing year and kilometres driven relate to listed car
    prices?
2.  How do median prices differ across manufacturers, fuel types, and
    body types?
3.  Are the unusually high or low listed prices valid records, or could
    they be data-entry issues?

## How to Run

1.  Open the notebook `Exploratory_Data_Analysis.ipynb` in Google Colab.
2.  Run the cells from top to bottom.
3.  When prompted, upload `used_car_listings.csv`.
4.  Review the outputs, charts, findings, and further-analysis
    questions.

## Repository Contents

``` text
Exploratory-Data-Analysis/
├── Exploratory_Data_Analysis.ipynb
└── README.md
```

Add the CSV file to the repository only if the internship provider's
terms allow redistribution.

## Important Note

Correlation shows association, not causation. The dataset contains
missing values and extreme price values, so these limitations should be
considered before drawing conclusions or building predictive models.
