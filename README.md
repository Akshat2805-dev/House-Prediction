# NYC Housing Sales — Exploratory Data Analysis

An exploratory data analysis and cleaning notebook looking at New York City property sales (`nyc_housing_base.csv`). The goal of this project is to clean up the raw sales records, handle missing data, and explore how property sizes, building ages, and locations relate to sale prices.

## Dataset

The raw dataset (`nyc_housing_base.csv`) contains **34,439 rows and 19 columns**, including:
- **Location:** `borough_x`, `borough_y`, `block`, `lot`, `zip_code`, `latitude`, `longitude`
- **Property & Building Specs:** `yearbuilt`, `building_age`, `lotarea`, `bldgarea`, `resarea`, `comarea`, `unitsres`, `unitstotal`, `numfloors`, `landuse`, `bldgclass`
- **Target:** `sale_price`

## What's in the Notebook

- **Data Cleaning:** Checked data types and null counts, removed 1,003 exact duplicate rows, and dropped rows with missing values across the area, floor count, coordinate, and land-use columns. This brought the dataset down to **33,204 clean records**.
- **Feature Filtering:** Filtered the DataFrame to keep only the 17 numeric columns (`np.number`), dropping `borough_y` and `bldgclass` so the table is ready for correlation analysis and modeling.
- **EDA & Visualizations:** Ran summary statistics (`df.describe()`), plotted a 60-bin histogram to inspect the `sale_price` distribution, and created plots comparing key building and lot features.

## Key Observations

- **Heavy right skew in prices and sizes:** The median sale price is **$825,000**, while the average is pulled up to **$1.16M** (with sales ranging from ~$11.9k to ~$10M) by large commercial and multi-unit properties. Building area and lot area show the same skew—medians are 2,446 sq ft and 3,000 sq ft, whereas the averages exceed 46,000 sq ft.
- **Older building stock:** The dataset leans heavily toward older, low-rise properties, with a median construction year of **1935** (median building age of 90 years) and a median height of **2 floors**.

## Setup & Usage

1. Install the required Python libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
