# Netflix Movies & TV Shows — Exploratory Data Analysis (EDA)

An end-to-end Exploratory Data Analysis (EDA) on the global **Netflix Movies & TV Shows dataset** (~8,800 records). 

This project explores content production trends, global distribution, genre clustering, and audience ratings using Python, Pandas, Matplotlib, and Seaborn, following standard data analysis workflows from data cleaning to business insights.

---

## 📌 Project Overview
Netflix continues to expand its library dynamically across different markets. This project aims to analyze the dataset to answer key questions regarding content distribution, release trends, leading content-producing countries, and content ratings.

### Key Objectives:
* Inspect data quality, address missing values, and cast proper data types (e.g., datetime, categorical fields).
* Analyze the ratio between Movies and TV Shows across years.
* Identify top content-producing nations and international co-productions.
* Examine release patterns, content age ratings, and genre distributions.
* Deliver clear visual storytelling using structured charts and summary statistics.

---

## 📑 Repository Assets
* 📓 **[Interactive Jupyter Notebook (`Project_Ai_301.ipynb`)](./Project_Ai_301.ipynb):** Complete Python code with step-by-step executions and visualizations.
* 📄 **[Full Project Report (PDF)](./Project_Ai_301.pdf):** Structured documentation detailing findings, analysis steps, and methodology.
* 📊 **[Dataset (`netflix_titles.csv`)](./netflix_titles.csv):** Source dataset containing title metadata, genres, cast, director, and release years.

---

## ⚙️ Analytical Workflow & Key Findings

### 1. Data Cleaning & Validation
* Identified and imputed missing records in key metadata fields (`director`, `cast`, `country`).
* Standardized date fields into consistent datetime formats for longitudinal tracking.
* Split and cleaned delimited values for multi-genre categories and countries.

### 2. Core Exploratory Insights
* **Content Distribution:** Movies constitute the majority of titles (~70%), while TV shows exhibit rapid catalog growth in recent years.
* **Geographical Trends:** The United States leads in total productions, followed by India, the UK, and international co-productions.
* **Rating & Audience:** TV-MA and TV-14 represent the dominant rating categories, indicating a strong focus on mature and teen audiences.
* **Duration & Seasons:** Feature films average around 90–110 minutes, whereas the vast majority of TV shows conclude within 1 to 2 seasons.

---

## 🛠 Tech Stack & Libraries
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook
