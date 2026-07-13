

# 🎬 Netflix Data Cleaning with Python

## 📌 Project Overview

This project focuses on cleaning and preparing the Netflix Titles dataset using Python and Pandas. The goal was to transform raw, inconsistent data into a clean, analysis ready dataset that can be used for visualization, reporting, and business intelligence.

The project demonstrates practical data cleaning techniques commonly used by data analysts before moving into exploratory data analysis or dashboard creation.

---

## 📂 Dataset

The dataset contains information about Netflix movies and TV shows, including:

* Title
* Director
* Cast
* Country
* Date Added
* Release Year
* Rating
* Duration
* Genre
* Description

---

## 🛠 Tools Used

* Python
* Pandas
* NumPy
* Jupyter Notebook

---

## 📋 Data Cleaning Process

The following cleaning steps were performed:

### 1. Imported Required Libraries

Loaded the necessary libraries for data manipulation.

* Pandas
* NumPy

---

### 2. Loaded the Dataset

Imported the Netflix dataset into a Pandas DataFrame.

---

### 3. Initial Data Inspection

Performed an initial assessment using:

* `head()`
* `info()`
* Missing value analysis

This helped identify:

* Null values
* Data types
* Overall dataset structure

---

### 4. Missing Value Analysis

Calculated both:

* Total missing values
* Percentage of missing values

This informed the best strategy for handling incomplete records.

---

### 5. Handled Missing Directors

Instead of dropping thousands of records, missing directors were replaced with:

`Unknown Director`

This preserves valuable information contained in the remaining columns.

---

### 6. Imputed Missing Countries

For missing country values, a mapping was created using each director's most frequently occurring country.

This approach preserves data consistency better than assigning a generic placeholder.

---

### 7. Removed Invalid Dates

Rows containing invalid or missing `date_added` values were removed to maintain data quality.

---

### 8. Filled Missing Ratings

Missing ratings were replaced with the most frequent (mode) value.

---

### 9. Filled Missing Duration

Missing durations were also replaced using the mode of the column.

---

### 10. Filled Missing Cast Information

Missing cast entries were replaced with:

`Unknown Cast`

---

### 11. Removed Duplicates

Duplicate records were identified and removed.

---

### 12. Converted Dates

Converted the `date_added` column into a proper datetime format using:

```python
pd.to_datetime()
```

---

### 13. Feature Engineering

Created additional columns including:

* Year Added
* Month Added

These features simplify time based analysis.

---

### 14. Extracted Duration Information

Separated the numeric duration from the text.

Example:

| Original  | New Value |
| --------- | --------- |
| 90 min    | 90        |
| 3 Seasons | 3         |

A new column named:

`duration_value`

was created for numerical analysis.

---

### 15. Exported the Clean Dataset

Saved the cleaned dataset as a new CSV file for further analysis and visualization.

---

## 📊 Skills Demonstrated

* Data Cleaning
* Data Wrangling
* Missing Value Treatment
* Feature Engineering
* Datetime Manipulation
* String Processing
* Duplicate Removal
* Data Validation
* Pandas Operations

---

## 📈 Possible Next Steps

The cleaned dataset can be used for:

* Exploratory Data Analysis (EDA)
* Power BI Dashboard
* Tableau Dashboard
* SQL Analysis
* Machine Learning
* Recommendation Systems

---

## 📁 Project Structure

```
Netflix Data Cleaning/
│
├── Netflix Cleaned.ipynb
├── netflix_titles.csv
├── cleaned_netflix_titles.csv
└── README.md
```

---

## 🚀 Key Takeaways

Cleaning data is often the most important stage of any analytics project. Through this project, raw Netflix data was transformed into a structured, reliable dataset ready for meaningful analysis and visualization.

---

### ⭐ If you found this project useful, consider starring the repository!
