\# 📊 Netflix Data Cleaning Project



\## 📌 Overview



This project focuses on cleaning and preprocessing the Netflix dataset using Python and Pandas. The objective is to transform raw, unstructured data into a clean and analysis-ready format.



\---



\## 🗂️ Dataset



\* Source: Kaggle Netflix Dataset

\* Contains information about movies and TV shows including title, cast, director, country, rating, duration, and release details



\---



\## ⚙️ Data Cleaning Steps



\### 🔍 Data Inspection



\* Explored dataset using `.head()`, `.info()`, and `.describe()`

\* Identified missing values, mixed data types, and inconsistencies



\---



\### ⚠️ Missing Value Handling



\* Filled categorical columns (`director`, `cast`, `country`) with \*\*"Unknown"\*\*

\* Imputed `rating` using \*\*mode\*\*

\* Removed rows with missing `date\_added` due to negligible impact (\~0.1%)



\---



\### 🔁 Duplicate Removal



\* Removed duplicate rows to ensure data integrity and consistency



\---



\### 🔧 Mixed-Type Column Transformation



\* The `duration` column contained mixed formats (e.g., "90 min", "2 Seasons")

\* Extracted:



&#x20; \* `duration\_int` → numeric value

&#x20; \* `duration\_type` → unit (Minutes/Seasons)

\* Missing values in derived features were handled using mode and placeholder values



\---



\### 📅 Date Parsing \& Feature Engineering



\* Converted `date\_added` to datetime format using `pd.to\_datetime()`

\* Extracted:



&#x20; \* `year\_added`

&#x20; \* `month\_added`

\* Enabled time-based analysis of content trends



\---



\### 📤 Data Export



\* Final cleaned dataset exported as:



&#x20; ```

&#x20; netflix\_cleaned.csv

&#x20; ```



\---



\## 🛠️ Tools \& Technologies



\* Python 🐍

\* Pandas 📊



\---



\## 📁 Project Structure



```id="cdpd1e"

Netflix-Data-Cleaning/

│

├── analysis.ipynb

├── netflix\_cleaned.csv

└── README.md

```



\---



\## 🎯 Key Outcomes



\* ✔ Cleaned and structured dataset

\* ✔ Handled missing and inconsistent values

\* ✔ Transformed mixed-type columns into usable features

\* ✔ Prepared dataset for analysis and visualization



\---



\## 🚀 Future Work



\* Perform Exploratory Data Analysis (EDA)

\* Build visualizations for insights (trends, distributions)

\* Apply machine learning models



\---



\## 💡 Conclusion



This project highlights the importance of data cleaning in real-world datasets and demonstrates a structured approach to preprocessing for analytical tasks.



\---



