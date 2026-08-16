# Smart Crop Advisory System

A multi-module Machine Learning project that brings crop recommendation, crop-yield prediction, and profitability analysis into one advisory workflow.

The project was developed as a Machine Learning capstone with a focus on connecting separate models and datasets rather than treating the problem as a single prediction task.

## Project Overview

A farmer usually needs answers to three related questions:

1. Which crop is suitable for the given soil and weather conditions?
2. What yield can be expected for that crop?
3. Is the crop financially worthwhile based on historical cost and support-price data?

This project handles these questions through three ML modules and an integration layer.

```text
Farm / Environmental Inputs
            |
            v
+-----------------------------+
| Module 1: Crop Recommendation|
| Classification              |
+-------------+---------------+
              |
              | Recommended crop
              v
+-----------------------------+
| Module 2: Yield Prediction  |
| Regression                  |
+-------------+---------------+
              |
              | Predicted yield
              v
+-----------------------------+
| Module 3: Profitability     |
| Cost + Price Analysis       |
+-------------+---------------+
              |
              v
      Smart Crop Advisory
```

## Main Objectives

- Build a multi-class crop recommendation model.
- Predict expected crop yield using regression.
- Estimate crop profitability per hectare.
- Connect the three modules through reusable Python functions.
- Handle differences between independent datasets.
- Handle missing crop/state combinations without inventing results.
- Compare suitable ML models using appropriate evaluation metrics.

## Project Modules

### 1. Crop Recommendation — Classification

**Notebook:** `crop_recommendation.ipynb`

The first module predicts a suitable crop from soil and climate information.

### Input Features

- Nitrogen (`N`)
- Phosphorus (`P`)
- Potassium (`K`)
- Temperature
- Humidity
- Soil pH
- Rainfall

### Dataset

The crop recommendation dataset contains 2,200 samples, 7 input features, and 22 crop classes. Each crop has 100 samples, making the classification dataset balanced.

### Models Compared

- Decision Tree Classifier
- Random Forest Classifier

### Result

| Model | Test Accuracy |
|---|---:|
| Decision Tree | 97.95% |
| Random Forest | 99.55% |

Random Forest was selected as the final crop recommendation model.

The module also extracts Random Forest feature importance to understand which soil/climate variables the model relies on most.

### Reusable Function

```python
recommend_crop(N, P, K, temperature, humidity, ph, rainfall)
```

It returns the predicted crop name.

---

## 2. Crop Yield Prediction — Regression

**Notebook:** `yield_prediction.ipynb`

The second module predicts crop yield from historical production and environmental information.

### Input Features

Categorical:

- State
- District
- Season
- Crop

Numeric:

- Crop Year
- Temperature
- Humidity
- Soil Moisture

### Target

Yield is calculated as:

```text
Yield = Production / Area
```

This makes the target a production-per-unit-area measure instead of raw production.

### Data Preparation

The dataset requires more cleaning than the crop recommendation dataset. The workflow includes:

- Removing unwanted whitespace from text columns.
- Handling missing production values.
- Removing zero-production records.
- Removing zero-area records before calculating yield.
- Creating the `Yield` column.
- Removing extreme yield values using the 95th percentile.
- Encoding State, District, Season, and Crop separately.

### Models Compared

- Linear Regression
- Random Forest Regressor

### Result

| Model | R² | MAE | RMSE |
|---|---:|---:|---:|
| Linear Regression | 0.0801 | 2.1083 | 3.2258 |
| Random Forest Regressor | 0.9181 | 0.4674 | 0.9626 |

Random Forest Regressor was selected because it achieved the highest R² and the lowest MAE and RMSE on the test set.

### Reusable Function

```python
predict_yield(
    state,
    district,
    year,
    season,
    crop,
    temperature,
    humidity,
    soil_moisture
)
```

Unknown categorical values are handled with error checking instead of allowing the notebook to fail.

---

## 3. Profitability Analysis

**Notebook:** `Profitability_Analysis.ipynb`

The third module looks at the economic side of crop selection.

The dataset contains 49 aggregated crop-state records covering 10 crops and 13 states. Because it is a very small dataset, the profitability model is treated as a learning exercise rather than a production-grade predictive model.

### Important Cost Units

- Cost of Cultivation → ₹ per hectare
- Cost of Production → ₹ per quintal
- Yield → quintals per hectare
- Support Price → ₹ per quintal

### Profit Calculation

```text
Revenue per Hectare
= Support Price × Yield

Profit per Hectare
= Revenue per Hectare − Cost of Cultivation (C2)
```

The calculation keeps the units consistent.

### Analysis Performed

- Renamed long dataset columns.
- Calculated revenue per hectare.
- Calculated estimated profit per hectare.
- Ranked crops by average profitability.
- Visualized profitability using a horizontal bar chart.
- Trained a Linear Regression model for cost-of-production estimation.

### Cost-of-Production Model

The model achieved a training R² of approximately:

```text
0.3469
```

This value should not be treated as a true test performance because the dataset has only 49 rows and the model was intentionally trained and evaluated on the same data.

### Reusable Function

```python
get_profit_estimate(crop, state)
```

For a crop-state combination that is not present in the dataset, the function returns no estimate instead of guessing.

---

## 4. Integration — Smart Crop Advisory

**Notebook:** `Intergrate.ipynb`

The integration notebook connects the three modules into one workflow.

### Reusable Functions

```text
recommend_crop()
        ↓
predict_yield()
        ↓
get_profit_estimate()
```

The final function is:

```python
smart_crop_advisory(...)
```

### Integration Flow

1. Soil and climate values are passed to the crop recommendation model.
2. The recommended crop is converted to the naming format required by the yield dataset.
3. The yield model predicts expected yield.
4. The crop name is mapped to the naming convention used by the profitability dataset.
5. Profit information is retrieved for the crop-state combination.
6. The final advisory report displays the available results together.

### Handling Dataset Mismatches

The three datasets do not contain exactly the same crop and state names.

For example, the same crop can appear as:

```text
Module 1 → rice
Module 2 → Rice
Module 3 → PADDY
```

The integration layer handles these naming differences through explicit conversion and a crop mapping dictionary.

If the required information does not exist, the system reports:

```text
Not Available
```

instead of generating a made-up value.

This is an important part of the project because the underlying datasets do not perfectly overlap.

---

## Example: Complete Advisory

A successful integration test produced:

```text
SMART CROP ADVISORY SYSTEM

Recommended Crop : rice
Predicted Yield : 3.07
Support Price : ₹1868
Historical Yield : 56.0
Estimated Profit per Hectare : ₹58157.80
```

Another successful example:

```text
Recommended Crop : maize
Predicted Yield : 4.42
Support Price : ₹1850
Historical Yield : 42.68
Estimated Profit per Hectare : ₹41156.15
```

The project also includes a limitation test where the recommendation is `coffee`, but the required information is not available in the connected datasets:

```text
Recommended Crop : coffee
Predicted Yield : Not Available
Profit Information : Not Available
```

The system continues running instead of crashing.

## Datasets

### Crop Recommendation Dataset

- Approximately 2,200 farm samples
- 7 numerical features
- 22 crop classes
- Balanced classification dataset

Source:

`https://raw.githubusercontent.com/AbhishekKandoi/Crop-Yield-Prediction-based-on-Indian-Agriculture/main/Crop%20Recommendation%20dataset.csv`

### Indian Crop Production Dataset

- Approximately 50,000 production records
- 7 Indian states
- 80 crops
- Historical records from 1997–2014
- Used for yield prediction

Source:

`https://raw.githubusercontent.com/AbhishekKandoi/Crop-Yield-Prediction-based-on-Indian-Agriculture/main/Crop%20Prediction%20dataset.csv`

### Crop Cost and Price Dataset

- 49 aggregated records
- 10 crops
- 13 Indian states
- Used for profitability analysis

Source:

`https://raw.githubusercontent.com/shreyzo/Crop-yield-and-profitability-prediction/main/datafile.csv`

## Technology Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Repository Structure

The current project notebooks are organized as:

```text
smart-crop-advisory-system/
│
├── Crop_recommendation.csv
├── crop_recommendation.ipynb
├── yield_prediction.ipynb
├── Profitability_Analysis.ipynb
├── Intergrate.ipynb
└── README.md
```

The integration notebook also expects trained model and encoder files inside a `models/` directory:

```text
models/
├── crop_recommendation_model.pkl
├── yield_prediction_model.pkl
├── label_encoder.pkl
├── state_encoder.pkl
├── district_encoder.pkl
├── season_encoder.pkl
└── crop_encoder.pkl
```

These files are generated by the training notebooks using Joblib.

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Afsar426/smart-crop-advisory-system.git
cd smart-crop-advisory-system
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on macOS/Linux:

```bash
source venv/bin/activate
```

On Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
```

### 4. Run the notebooks

Run the notebooks in this order:

```text
1. crop_recommendation.ipynb
2. yield_prediction.ipynb
3. Profitability_Analysis.ipynb
4. Intergrate.ipynb
```

Run the first two notebooks before the integration notebook so that the required trained models and encoders are available.

## Limitations

This project is intentionally based on multiple real-world datasets, so it has several practical limitations:

1. **Dataset overlap is incomplete.** The three datasets cover different crops and states, so a crop recommended by Module 1 may not have yield or profitability information available in the other modules.

2. **Profitability data is small.** The profitability dataset contains only 49 aggregated records. The cost-of-production regression result is therefore only a rough training estimate.

3. **Historical data is limited.** The yield dataset covers older historical records, so the model does not represent all current farming conditions or market changes.

4. **Yield units can differ by crop.** Some production records can be measured differently across crops, which can create unusually large yield values.

5. **Feature importance is not causation.** A feature being important to a model does not prove that it directly causes higher crop yield or better crop selection.

6. **The system is an advisory prototype.** The outputs should not be treated as guaranteed agricultural or financial advice.

## Possible Improvements

### Module 1

- Add more recent and geographically diverse soil and climate data.
- Compare additional classification models.
- Add probability/confidence scores for recommendations.

### Module 2

- Use more recent production and weather data.
- Test stronger regression approaches and better categorical encoding.
- Add cross-validation and more detailed error analysis.

### Module 3

- Replace the 49-row dataset with a larger and more recent cost, market-price, and regional dataset.
- Build state-specific profitability estimates instead of relying mainly on average profitability.
- Include changing market prices and seasonal production costs.

### Integration

- Add a better fallback strategy when a crop is missing from one dataset.
- Normalize crop and location names through a dedicated data-mapping layer.
- Turn the advisory function into a web API or interactive application.
- Add model/version tracking and automated data validation.

## What This Project Demonstrates

This project goes beyond training three independent models. The main learning is the integration of different ML tasks and datasets into one workflow.

It demonstrates:

- Classification
- Regression
- Exploratory Data Analysis
- Data cleaning
- Categorical encoding
- Train/test evaluation
- Feature importance
- Business-oriented profitability analysis
- Reusable prediction functions
- Model persistence with Joblib
- Dataset integration
- Error handling
- Handling incomplete real-world data

## Project Status

**Status:** Completed ML capstone prototype

The project currently contains the three analytical modules and the integrated advisory workflow, along with successful and limitation test cases.

## Author

**Afsar Azam**

B.Tech — Artificial Intelligence / Machine Learning

GitHub: https://github.com/Afsar426

Project Repository:

https://github.com/Afsar426/smart-crop-advisory-system
