# Executive Hotel Booking EDA Report

## Project Overview

This project performs a complete end-to-end Exploratory Data Analysis (EDA) of a large Hotel Booking Dataset using Python, Pandas, NumPy, Matplotlib, and Seaborn.

The objective is to assess the quality of the hotel booking data, clean and preprocess the dataset, analyze important booking and revenue patterns, identify relationships between variables, and translate the findings into practical business recommendations for hotel management.

## Dataset

The dataset contains approximately **25,000 hotel booking records and 35 columns** covering booking information, customer details, hotel characteristics, pricing, cancellations, stay duration, booking channels, and customer satisfaction.

### Important Variables

* `Booking_ID` – Unique booking identifier
* `Hotel_Type` – Type of hotel
* `Is_Canceled` – Cancellation indicator
* `Lead_Time_Days` – Number of days between booking and arrival
* `Arrival_Date` – Guest arrival date
* `Total_Nights` – Total length of stay
* `Adults` – Number of adults
* `Children` – Number of children
* `Babies` – Number of babies
* `Meal_Type` – Meal arrangement
* `Country` – Guest country
* `Market_Segment` – Booking market segment
* `Distribution_Channel` – Booking distribution channel
* `ADR` – Average Daily Rate
* `Estimated_Revenue` – Estimated booking revenue
* `Satisfaction_Score` – Customer satisfaction score
* `Is_Repeated_Guest` – Repeat guest indicator
* `Agent_ID` – Booking agent identifier
* `Company_ID` – Company identifier

## Tools and Libraries

* Python
* Google Colab / Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy

## Data Quality Assessment

The dataset was examined for common data-quality issues before performing the EDA.

### Missing Values

Missing values were identified using:

```python
df.isnull().sum()
```

Missing values were handled according to the nature of each column.

* Categorical variables were handled using mode imputation where appropriate.
* Numerical variables such as `Children`, `ADR`, and `Satisfaction_Score` were handled using median imputation.
* Missing `Agent_ID` and `Company_ID` values were represented as `0`, indicating that no agent or company was associated with the booking.

### Duplicate Records

Duplicate records were identified using `duplicated()`.

The dataset contained approximately **180 duplicate rows**, which were removed using:

```python
df = df.drop_duplicates()
```

### Data Type Correction

Date columns were converted to the appropriate datetime format:

* `Booking_Date`
* `Arrival_Date`
* `Reservation_Status_Date`

This enabled time-based analysis.

### Inconsistent Values

Categorical values were checked for inconsistent capitalization and formatting.

Examples of inconsistent hotel-type values were standardized using string cleaning and title case conversion.

`Market_Segment` and `Meal_Type` were also cleaned to provide consistent category labels.

## Feature Engineering

Additional variables were created to support analysis:

* Arrival year
* Arrival month
* Arrival day
* Total guests
* Revenue per night

These features allowed the analysis to investigate seasonal patterns, guest composition, and revenue performance.

## Exploratory Data Analysis

### Descriptive Statistics

Numerical variables were analyzed using `describe()` to understand:

* Mean
* Median
* Standard deviation
* Minimum
* Maximum
* Quartiles

Categorical variables were also summarized to understand their frequency and distribution.

### Univariate Analysis

The following variables were investigated individually:

* Hotel type
* Cancellation status
* Lead time
* ADR
* Estimated revenue
* Customer satisfaction

Histograms, count plots, and other suitable visualizations were used.

### Bivariate Analysis

Relationships between important variables were investigated, including:

* Hotel type vs cancellation
* Lead time vs cancellation
* Hotel type vs revenue
* Hotel type vs ADR
* Total nights vs revenue
* Repeat guests vs cancellation
* Market segment vs cancellation
* Distribution channel vs revenue
* Hotel type vs satisfaction

### Group-wise Analysis

Hotel performance was compared across:

* Hotel type
* Market segment
* Distribution channel
* Guest type
* Country
* Arrival month

Group-wise averages and cancellation rates were calculated to identify differences between customer and booking segments.

## Outlier Analysis

The Interquartile Range (IQR) method was used to identify potential outliers in important numerical variables such as:

* `Lead_Time_Days`
* `Total_Nights`
* `ADR`
* `Estimated_Revenue`
* `Satisfaction_Score`

Box plots were used to visually inspect extreme observations.

Instead of automatically deleting all outliers, IQR-based capping was applied to selected continuous variables where appropriate. This prevents legitimate high-value hotel bookings from being unnecessarily removed.

## Correlation Analysis

A correlation matrix was calculated for numerical variables.

A Seaborn heatmap was used to visualize relationships between variables such as:

* Lead time
* Total nights
* ADR
* Estimated revenue
* Adults
* Children
* Satisfaction score
* Cancellation status
* Repeat guest status

The strongest correlations were identified and investigated to understand the factors most closely associated with hotel booking and revenue performance.

## Executive KPI Analysis

The notebook calculates important management KPIs, including:

* Total bookings
* Estimated revenue
* Average ADR
* Cancellation rate
* Average satisfaction score
* Average booking lead time

These KPIs provide a concise overview of hotel booking performance.

## Key Business Insights

### 1. High Cancellation Risk

The dataset shows a high overall cancellation rate of approximately **72%**. This makes cancellation management an important area for protecting occupancy and revenue.

### 2. Hotel Type Differences

Resort and City Hotels show differences in ADR, revenue, booking behavior, and customer satisfaction. These differences should be considered when developing property-specific strategies.

### 3. Booking Channel Matters

Online travel agencies represent an important source of bookings, but their cancellation behavior should be closely monitored. Channel-level profitability should consider both revenue and cancellation risk.

### 4. Lead Time Is an Important Indicator

The number of days between booking and arrival provides useful information about cancellation behavior. Longer lead-time bookings can be monitored more closely for potential cancellation risk.

### 5. Revenue Depends on Stay and Pricing Characteristics

Estimated revenue is strongly connected to ADR and total nights. Longer stays and higher room rates generally create greater revenue opportunities.

## Management Recommendations

### 1. Strengthen Cancellation Policies

Develop differentiated cancellation and deposit policies based on booking channel, lead time, customer type, and cancellation risk.

### 2. Optimize OTA Dependence

Monitor OTA bookings based on both revenue and cancellation rates. Consider incentives for direct bookings to reduce dependency on high-cancellation channels.

### 3. Use Lead Time for Revenue Management

Incorporate lead time into demand forecasting and cancellation-risk models to improve room allocation and pricing decisions.

### 4. Maximize High-Value Resort Bookings

Use premium packages, room upgrades, additional services, and targeted promotions to increase revenue from high-value resort customers.

### 5. Improve Customer Retention

Use satisfaction scores and repeat-guest behavior to identify valuable customers and develop targeted loyalty programs.

### 6. Apply Dynamic Pricing

Use ADR, stay duration, seasonal demand, booking channel, and lead-time information to support dynamic room pricing.

### 7. Monitor KPIs Continuously

Create a regular management dashboard covering bookings, cancellations, ADR, revenue, satisfaction, lead time, and distribution-channel performance.

## Conclusion

The Hotel Booking EDA provides an end-to-end view of hotel booking performance, beginning with data-quality assessment and cleaning and continuing through descriptive, univariate, bivariate, group-wise, outlier, and correlation analysis.

The analysis highlights cancellation risk, booking lead time, hotel type, distribution channels, pricing, and stay duration as important areas for management attention.

The resulting insights and recommendations can help hotel management improve cancellation control, optimize distribution channels, strengthen customer retention, improve pricing decisions, and maximize revenue.

## Project Structure

```text
Day15-Executive-Hotel-Booking-EDA/
│
├── Day15_Executive_Hotel_Booking_EDA_Dataset.csv
├── Day15_Executive_Hotel_Booking_EDA.ipynb
├── Day15_Cleaned_Hotel_Booking_Dataset.csv
└── README.md
```

## How to Run

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Upload the hotel booking dataset.
3. Run the notebook cells sequentially.
4. Review the data-quality analysis and cleaning steps.
5. Review the generated statistical analysis and visualizations.
6. Review the executive insights and management recommendations.
7. Save the cleaned dataset and notebook.
8. Upload the notebook, cleaned dataset, and README file to the GitHub repository.
