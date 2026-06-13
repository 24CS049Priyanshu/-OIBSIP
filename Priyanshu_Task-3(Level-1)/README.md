# Task 2 — Data Cleaning & Exploratory Data Analysis (EDA)

> **Oasis Infobyte Data Science Internship**

---

## Table of Contents

- [Overview](#overview)
- [Datasets](#datasets)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Data Cleaning Steps](#data-cleaning-steps)
  - [Dataset 1 — Airbnb NYC 2019](#dataset-1--airbnb-nyc-2019)
  - [Dataset 2 — YouTube Category Data](#dataset-2--youtube-category-data)
- [Exploratory Data Analysis & Visualizations](#exploratory-data-analysis--visualizations)
- [Key Findings](#key-findings)
- [Recommendations](#recommendations)
- [Conclusion](#conclusion)
- [How to Run](#how-to-run)
- [Author](#author)

---

## Overview

This project focuses on **Data Cleaning** and **Exploratory Data Analysis (EDA)** as part of Task 2 of the Oasis Infobyte Data Science Internship. The objective is to take raw, real-world datasets, apply systematic data cleaning techniques, and perform EDA to derive meaningful insights and visual patterns from the data.

Two distinct datasets were selected for analysis:

1. **Airbnb NYC 2019** — A comprehensive listing of Airbnb properties across New York City's five boroughs.
2. **YouTube Trending Videos (Category Metadata)** — Category metadata for YouTube trending videos across multiple countries.

---

## Datasets

| # | Dataset | Source File | Records | Features |
|---|---------|-------------|---------|----------|
| 1 | Airbnb NYC 2019 | `required_csv/AB_NYC_2019.csv` | 48,895 | 16 |
| 2 | YouTube Categories (CA) | `required_csv/CA_category_id.json` | 31 | 3 |

### Dataset 1 — Airbnb NYC 2019 (`AB_NYC_2019.csv`)

| Column | Description |
|--------|-------------|
| `id` | Unique listing ID |
| `name` | Name/title of the listing |
| `host_id` | Unique host identifier |
| `host_name` | Name of the host |
| `neighbourhood_group` | Borough (Manhattan, Brooklyn, Queens, Bronx, Staten Island) |
| `neighbourhood` | Specific neighbourhood |
| `latitude` / `longitude` | Geolocation coordinates |
| `room_type` | Entire home/apt, Private room, or Shared room |
| `price` | Price per night (USD) |
| `minimum_nights` | Minimum nights required per booking |
| `number_of_reviews` | Total number of reviews |
| `last_review` | Date of the most recent review |
| `reviews_per_month` | Average reviews per month |
| `calculated_host_listings_count` | Number of listings the host has |
| `availability_365` | Number of available days in a year |

### Dataset 2 — YouTube Categories (`CA_category_id.json`)

| Column | Description |
|--------|-------------|
| `id` | Category ID |
| `title` | Category name (e.g., Music, Sports, Gaming) |
| `assignable` | Whether videos can be assigned to this category |

---

## Tech Stack

| Tool / Library | Purpose |
|----------------|---------|
| **Python 3** | Programming language |
| **Pandas** | Data manipulation & cleaning |
| **NumPy** | Numerical operations |
| **Matplotlib** | Data visualization |
| **Seaborn** | Statistical data visualization |
| **Google Colab** | Development environment |

---

## Project Structure

```
project_2/
├── required_csv/                    # Raw datasets
│   ├── AB_NYC_2019.csv             # Airbnb NYC 2019 listings
│   ├── CA_category_id.json         # YouTube category metadata (CA)
│   ├── CAvideos.csv                # YouTube trending videos (Canada)
│   ├── USvideos.csv                # YouTube trending videos (US)
│   ├── INvideos.csv                # YouTube trending videos (India)
│   ├── GBvideos.csv                # YouTube trending videos (UK)
│   └── ...                         # Other country datasets & JSON files
├── visualization/                   # Generated EDA visualizations
│   ├── 01_price_boxplot_outliers.png
│   ├── 02_price_boxplot_cleaned.png
│   ├── 03_assignable_categories.png
│   └── 04_youtube_categories.png
├── task_2(video)/                   # Project demo video
│   └── 2026-06-13 04-42-48.mp4
├── Task_2.ipynb                     # Main Jupyter Notebook
└── README.md                       # Project documentation (this file)
```

---

## Data Cleaning Steps

### Dataset 1 — Airbnb NYC 2019

The following cleaning operations were performed on the Airbnb dataset:

| Step | Operation | Details |
|------|-----------|---------|
| 1 | **Handle Missing Values** | `name` and `host_name` filled with `"Unknown"`; `reviews_per_month` filled with median value |
| 2 | **Remove Duplicates** | Checked for and removed duplicate rows (0 found) |
| 3 | **Standardize Column Names** | Converted to lowercase and replaced spaces with underscores |
| 4 | **Convert Data Types** | `last_review` converted to `datetime` |
| 5 | **Detect Outliers** | Used box plots to visually identify outliers in the `price` column |
| 6 | **Remove Outliers (IQR Method)** | Removed price outliers using the Interquartile Range (IQR) method: values outside `[Q1 - 1.5×IQR, Q3 + 1.5×IQR]` |
| 7 | **Export Cleaned Data** | Saved the cleaned dataset as `cleaned_AB_NYC_2019.csv` |

### Dataset 2 — YouTube Category Data

| Step | Operation | Details |
|------|-----------|---------|
| 1 | **Parse JSON** | Extracted `id`, `title`, and `assignable` fields from the nested JSON structure |
| 2 | **Remove Duplicates** | Checked for and removed duplicate categories |
| 3 | **Handle Missing Values** | Filled any missing values with `"Unknown"` |
| 4 | **Standardize Text** | Stripped whitespace and applied title casing to `title` |
| 5 | **Convert Data Types** | Converted `id` from string to numeric |

---

## Exploratory Data Analysis & Visualizations

All generated visualizations are stored in the [`visualization/`](visualization/) folder.

### 1. Price Distribution — Outlier Detection (Airbnb NYC 2019)

A box plot was used to visualize the spread and identify extreme outliers in the listing prices before cleaning.

![Price Box Plot — Outlier Detection](visualization/01_price_boxplot_outliers.png)

> **Observation:** The price column contains significant outliers, with some listings priced at $10,000/night. The majority of listings are concentrated in the lower price range, making the outliers clearly visible.

---

### 2. Price Distribution — After Outlier Removal

After applying the IQR method, the cleaned price distribution provides a much clearer view of typical Airbnb pricing in NYC.

![Price Box Plot — Cleaned](visualization/02_price_boxplot_cleaned.png)

> **Observation:** Post-cleaning, the price distribution is more compact and representative of the actual market. The median price is well below $200/night.

---

### 3. Assignable vs Non-Assignable YouTube Categories

A count plot comparing YouTube video categories that are assignable versus those that are not.

![Assignable Categories](visualization/03_assignable_categories.png)

> **Observation:** The vast majority of YouTube categories are assignable (`True`), with only a few marked as non-assignable. This indicates that most categories are actively used for video classification.

---

### 4. YouTube Categories Overview

A horizontal bar chart displaying all YouTube categories with their corresponding IDs.

![YouTube Categories](visualization/04_youtube_categories.png)

> **Observation:** Categories span a wide range of content types — from Film & Animation to Science & Technology. Category IDs are not sequential, suggesting that some IDs were deprecated or reserved over time.

---

## Key Findings

### Airbnb NYC 2019

- **48,895 total listings** across 5 NYC boroughs and 221 neighbourhoods.
- **Missing values** were present in `name` (16), `host_name` (21), `last_review` (10,052), and `reviews_per_month` (10,052).
- **No duplicate rows** were found in the dataset.
- **Price outliers** were significant — some listings were priced as high as $10,000/night, skewing the distribution.
- After outlier removal using the IQR method, the dataset better represents typical NYC accommodation pricing.

### YouTube Categories

- **31 categories** were parsed from the CA category JSON file.
- All fields were complete — **no missing values** were found.
- **No duplicate categories** existed.
- Most categories are **assignable**, meaning they are active for video classification.
- Category IDs are non-sequential, indicating evolution of the category system over time.

---

## Recommendations

Based on the analysis performed in this project, the following recommendations are offered:

### For Data Cleaning Best Practices

1. **Always inspect data before analysis** — Use `.info()`, `.describe()`, `.isnull().sum()`, and `.duplicated().sum()` as the first step to understand the data's structure and quality.

2. **Handle missing values contextually** — For categorical columns (like `name`, `host_name`), filling with a placeholder such as `"Unknown"` is appropriate. For numerical columns (like `reviews_per_month`), using the **median** is preferred over the mean as it is more robust to outliers.

3. **Use the IQR method for outlier detection** — The Interquartile Range (IQR) approach provides a statistically sound and reproducible method for identifying and removing extreme values without being overly aggressive.

4. **Standardize column names early** — Converting all column names to lowercase with underscores ensures consistency and reduces errors in downstream analysis.

5. **Convert data types upfront** — Ensuring dates are stored as `datetime` and IDs as numeric types enables correct sorting, filtering, and time-series analysis.

### For Future Analysis

6. **Geospatial analysis** — The Airbnb dataset contains latitude and longitude coordinates. A map-based visualization (using Folium or Plotly) would reveal spatial pricing patterns across NYC boroughs.

7. **Price prediction modeling** — With the cleaned dataset, building a regression model to predict listing prices based on features like `neighbourhood_group`, `room_type`, `minimum_nights`, and `number_of_reviews` could provide valuable insights.

8. **YouTube trend analysis** — The trending video datasets (`CAvideos.csv`, `USvideos.csv`, etc.) can be merged with category metadata to analyse which categories trend most frequently across different countries.

9. **Time-series analysis** — Using the `last_review` column in the Airbnb dataset, seasonal trends in guest reviews and booking activity could be explored.

10. **Cross-country comparison** — With YouTube data available for 10 countries (CA, US, GB, IN, DE, FR, JP, KR, MX, RU), a comparative analysis of trending content categories across regions would reveal cultural content consumption patterns.

---

## Conclusion

This project successfully demonstrated the essential steps of **Data Cleaning** and **Exploratory Data Analysis (EDA)** on two real-world datasets:

- **The Airbnb NYC 2019 dataset** required substantial cleaning — handling missing values in 4 columns, standardizing column names, converting data types, and removing price outliers using the IQR method. The cleaned dataset is significantly more reliable for downstream analysis and modeling. The EDA revealed that NYC Airbnb pricing is heavily right-skewed, with the vast majority of listings being affordable, while a small number of extreme outliers can distort analytical results if not properly handled.

- **The YouTube Category dataset** was relatively clean but still benefited from systematic processing — parsing nested JSON, standardizing text formatting, and ensuring correct data types. The analysis showed that YouTube maintains a broad but non-uniform category system, with most categories being actively assignable.

### Key Takeaways

> - **Data cleaning is not optional** — it is a critical prerequisite for any meaningful analysis. Raw data almost always contains inconsistencies, missing values, and outliers that can lead to incorrect conclusions.
> - **Visualization is essential** — Box plots, count plots, and bar charts provided immediate and intuitive insights that would be difficult to extract from summary statistics alone.
> - **The IQR method** proved effective for outlier removal, preserving the core distribution while eliminating extreme values.
> - **Consistent preprocessing standards** (lowercase column names, correct data types, handled nulls) make the dataset ready for machine learning, reporting, and further analysis.

This task reinforced the importance of treating data cleaning as a structured, reproducible process — a foundation upon which all reliable data science work is built.

---

## How to Run

1. **Clone the repository** or download the project folder.

2. **Install the required libraries** (if not already installed):
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

3. **Open the Jupyter Notebook**:
   ```bash
   jupyter notebook Task_2.ipynb
   ```
   Or open it in **Google Colab**.

4. **Run all cells** sequentially to reproduce the analysis and visualizations.

---

## Author

**Oasis Infobyte — Data Science Internship**
Task 2: Data Cleaning & EDA
