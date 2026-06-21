# Titanic Dataset - Exploratory Data Analysis (EDA)

## Overview

This project performs **Exploratory Data Analysis (EDA)** on the famous Titanic dataset. The objective is to clean the data, explore patterns, and visualize important insights related to passenger survival.

The project uses **Pandas** for data manipulation and **Matplotlib** for data visualization.

---

## Project Structure

```text
task2/
│
├── train.csv
├── titanic_eda.py
├── chart1_survival.png
├── chart2_gender.png
├── chart3_age.png
├── chart4_survival_by_gender.png
└── chart5_survival_by_class.png
```

---

## Objectives

* Understand the structure of the Titanic dataset.
* Handle missing values.
* Perform basic data cleaning.
* Generate meaningful visualizations.
* Identify factors affecting passenger survival.

---

## Technologies Used

* Python 3.x
* Pandas
* Matplotlib

---

## Dataset

The project uses the Titanic passenger dataset containing information such as:

* Passenger ID
* Passenger Class (Pclass)
* Name
* Gender
* Age
* Ticket Information
* Fare
* Embarkation Port
* Survival Status

Dataset Source:

[Titanic Dataset (Kaggle)](https://www.kaggle.com/competitions/titanic/data?utm_source=chatgpt.com)

---

## Data Cleaning Steps

### Missing Values Handling

* Missing values in **Age** are replaced with the average age.
* Missing values in **Embarked** are replaced with the most frequent value.
* **Cabin** column is removed because it contains too many missing values.

---

## Visualizations Generated

### 1. Survival Count

**File:** `chart1_survival.png`

Shows the number of passengers who:

* Survived
* Did Not Survive

---

### 2. Gender Distribution

**File:** `chart2_gender.png`

Displays the count of:

* Male passengers
* Female passengers

---

### 3. Age Distribution

**File:** `chart3_age.png`

Histogram showing passenger age distribution.

---

### 4. Survival Rate by Gender

**File:** `chart4_survival_by_gender.png`

Compares survival percentages between:

* Male passengers
* Female passengers

---

### 5. Survival Rate by Passenger Class

**File:** `chart5_survival_by_class.png`

Compares survival percentages among:

* First Class
* Second Class
* Third Class

---

## Installation

Install the required libraries:

```bash
pip install pandas matplotlib
```

---

## Running the Project

Execute the script:

```bash
python titanic_eda.py
```

The script will:

1. Load the dataset.
2. Clean missing values.
3. Generate visualizations.
4. Save charts as PNG files.
5. Display key findings in the console.

---

## Key Insights

The analysis helps identify:

* Overall survival rate of passengers.
* Gender-based survival trends.
* Impact of passenger class on survival chances.
* Age distribution of passengers onboard.

---

## Learning Outcomes

Through this project, you will learn:

* Data cleaning techniques.
* Handling missing values.
* Exploratory Data Analysis (EDA).
* Creating bar charts and histograms.
* Extracting meaningful insights from datasets.
* Basic data visualization using Matplotlib.

---

## Author

**Vedant Mule**
Bachelor of Computer Application Student
Aspiring Data Science Enthusiast

---

## Future Improvements

* Add Seaborn visualizations.
* Perform correlation analysis.
* Build a machine learning model to predict survival.
* Create an interactive dashboard using Power BI or Tableau.
