# Netflix Dataset – Data Cleaning & Validation

## Project Overview

This project focuses on cleaning, checking, and validating the Netflix Titles dataset using Python and Pandas. The objective is to prepare a consistent and reliable dataset for further Exploratory Data Analysis (EDA).

## Dataset Information

- **Dataset:** `netflix_titles.csv`
- **Initial Records:** 8,807 rows
- **Columns:** 12
- **Tools:** Python, Pandas, NumPy, Jupyter Notebook

### Columns

The dataset contains information about Netflix movies and TV shows, including:

- `show_id` – Unique content identifier
- `type` – Movie or TV Show
- `title` – Content title
- `director` – Director name
- `cast` – Cast members
- `country` – Country of production
- `date_added` – Date added to Netflix
- `release_year` – Original release year
- `rating` – Content maturity rating
- `duration` – Movie duration or number of seasons
- `listed_in` – Content genres and categories
- `description` – Content description

## Data Cleaning Process

### 1. Initial Data Inspection
- Checked dataset dimensions using `shape`.
- Examined column names and data types.
- Inspected sample records using `head()`, `tail()`, and `sample()`.
- Reviewed statistical summaries using `describe()` and `info()`.

### 2. Missing Value Analysis
- Identified missing values using `isnull()` and `isna()`.
- Calculated missing value counts and percentages.
- Examined missing values column-wise.
- Retained missing descriptive information rather than filling values without reliable evidence.

### 3. Duplicate Checks
- Checked exact duplicate records using `duplicated()`.
- Checked duplicate identifiers using `show_id`.
- Examined duplicate titles separately.
- No exact duplicate rows or duplicate identifiers were found.

### 4. Text Standardization
- Removed leading and trailing whitespace using `str.strip()`.
- Replaced non-breaking spaces with regular spaces.
- Preserved original capitalization of titles and descriptions.

### 5. Date Conversion
- Converted `date_added` from object to datetime using `pd.to_datetime()`.
- Used `errors='coerce'` to handle invalid date values.
- Verified the converted data type.
- Checked the earliest and latest dates.

### 6. Column Name Standardization
- Ensured column names followed a consistent lowercase naming convention.
- Used underscores instead of spaces.

### 7. Data Type Validation
- Checked data types of all columns.
- Ensured `date_added` was stored as datetime.
- Verified that `release_year` was numeric.
- Investigated columns containing mixed or unexpected values.

### 8. Categorical Value Validation
- Examined unique values in categorical columns such as `type` and `rating`.
- Checked for unexpected content types.
- Identified duration values incorrectly stored in the `rating` column.
- Corrected the misplaced duration values where the corresponding duration field was missing.

### 9. Numerical and Duration Validation
- Examined release year distributions and possible invalid values.
- Checked duration formats against content types.
- Distinguished movie durations (minutes) from TV show durations (seasons).
- Extracted numerical duration values and created a separate duration unit column for analysis.

## Data Validation

The following checks were performed after cleaning:

- Verified dataset dimensions.
- Rechecked missing values.
- Confirmed uniqueness of `show_id`.
- Rechecked exact duplicate rows.
- Validated content type values.
- Checked date conversion and date ranges.
- Validated duration formats against content types.
- Used assertions to verify important data conditions.

## Tools & Libraries

- **Python:** Data processing and validation
- **Pandas:** Data manipulation and cleaning
- **NumPy:** Numerical operations and missing value handling
- **Jupyter Notebook:** Interactive analysis

## Output

The cleaned dataset was exported as:

`netflix_titles_cleaned.csv`

The original dataset was preserved separately to maintain data integrity.

## Next Step

The cleaned dataset can be used for Exploratory Data Analysis (EDA) to investigate:

- Distribution of Movies and TV Shows.
- Content added to Netflix over time.
- Country-wise content distribution.
- Popular genres and categories.
- Movie duration and TV show season distributions.
- Content ratings and release year trends.

---

**Project Objective:** To develop a structured data-cleaning workflow that improves dataset consistency, identifies data quality issues, and prepares reliable data for further analysis.