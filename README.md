# Uber Fare Prediction — Task 1: Exploratory Data Analysis

Cellula Technologies ML Internship Program — Task 1 submission.

## Overview

This task explores a real-world Uber ride dataset from NYC to understand what drives `Fare_Amount` before any modeling happens. It covers data inspection, cleaning, and EDA answering 8 required questions plus 2 bonus questions, each paired with the plot type best suited to it.

## Repo Contents

| File | Description |
|---|---|
| `Task1_Uber_EDA.ipynb` | Main notebook: data inspection, cleaning, and EDA (Q1–Q8 + 2 bonus questions) |
| `Uber_EDA_Presentation.pptx` | Slide deck summarizing the cleaning steps, each question, its visualization, and insight |
| `task1.pdf` | Original task brief provided by Cellula Technologies |

**Note:** The raw dataset (`final_internship_data.csv`) and cleaned output (`uber_clean.csv`) are not included in this repo (too large for GitHub). See below for how to get the data.

## Getting the Data

1. Download `final_internship_data.csv` from the link in `task1.pdf`.
2. Place it in the repo root.
3. Run the notebook top to bottom — it will regenerate `uber_clean.csv` locally.

## Notebook Structure

1. **Imports & Load Data**
2. **Initial Inspection** — nulls, dtypes, summary stats
3. **Cleaning**
   - Drop identifier columns (`User ID`, `User Name`, `Driver Name`)
   - Remove duplicate trips
   - Handle missing values (dropped rows missing dropoff coordinates)
   - Fix invalid `Fare_Amount` (IQR-based outlier removal)
   - Fix invalid `passenger_count` (remove 0-passenger rides)
   - Fix invalid `distance` (remove 0 km and >100 km rides)
   - Standardize categorical text
4. **Exploratory Data Analysis (Q1–Q8)** — one plot + insight per question
5. **Bonus Questions (Q9–Q10)** — additional questions explored beyond the brief
6. **Summary of Key Findings**

## Key Findings

- `Distance` is the strongest single predictor of `Fare_Amount`.
- `Passenger_Count` and `Car_Condition` have little to no effect on fare.
- Average fare and ride demand peak at different times of day.
- `Traffic_Conditions` has only a modest effect on fare, and shows no real relationship with hour of day (possible data-quality artifact).
- `Weather` has a weak effect on trip distance.
- Proximity to JFK alone does not predict fare — only actual airport trips carry a premium.

## Requirements

```
pandas
numpy
matplotlib
seaborn
```

Install with:
```
pip install pandas numpy matplotlib seaborn
```
