# Processed Data Directory

## Purpose

This directory contains cleaned, processed, and transformed datasets ready for machine learning model training and evaluation.

## Expected Output Files

The following files will be created during the preprocessing and target creation stages:

### From `notebooks/data_preprocessing.ipynb`

1. **`cleaned_data.csv`**
   - Cleaned version of the raw weather data
   - Missing values handled
   - Duplicates removed
   - Outliers addressed
   - Data types corrected
   - Time-based features added (year, month, day, season, day_of_year)
   - Heat index calculated (if not present)
   - Percentiles calculated for daily high temperature

2. **`features.csv`** (Optional)
   - Feature-engineered dataset
   - May include additional derived features
   - Ready for model input

### From `notebooks/target_creation.ipynb`

3. **`train_data.csv`**
   - Training dataset (70% of data)
   - Contains all features and target variables
   - Maintains temporal order

4. **`validation_data.csv`**
   - Validation dataset (15% of data)
   - Used for hyperparameter tuning and model selection
   - Maintains temporal order

5. **`test_data.csv`**
   - Test dataset (15% of data)
   - Used only for final model evaluation
   - Maintains temporal order

## Data Schema Documentation

### Target Variables

The processed datasets will include the following target variables:

#### Classification Target
- **`heat_risk`** (Binary: 0 or 1)
  - **Definition**: Heat risk occurs when (Daily Heat Index >= 105°F) OR (Daily High Temperature >= 95th percentile) for at least 2 consecutive days
  - **Values**: 
    - `1` = Heat risk day (meets criteria)
    - `0` = No heat risk day

#### Intermediate Flags
- **`heat_index_high`** (Binary: 0 or 1)
  - `1` if Daily Heat Index >= 105°F, else `0`
  
- **`temp_percentile_high`** (Binary: 0 or 1)
  - `1` if Daily High Temperature >= 95th percentile, else `0`
  
- **`heat_risk_day`** (Binary: 0 or 1)
  - `1` if day meets either condition (heat_index_high OR temp_percentile_high), else `0`

#### Regression Target
- **`heat_index_next_day`** (Numeric)
  - Forecast apparent temperature (heat index) for the next day
  - Used for regression tasks

### Feature Columns

The processed datasets will include:

#### Original Columns (Cleaned)
- `Date` (datetime)
- `TempHighF` (numeric)
- `TempLowF` (numeric)
- `TempAvgF` (numeric)
- `DewPointAvgF` (numeric, converted)
- `HumidityAvgPercent` (numeric, converted)
- `sealevelpressure` (numeric, converted)
- `VisibilityAvgMiles` (numeric, converted)
- `PrecipitationSumInches` (numeric)
- `Events` (categorical, possibly encoded)

#### Engineered Features
- `year` (numeric)
- `month` (numeric, 1-12)
- `day` (numeric, 1-31)
- `day_of_year` (numeric, 1-365)
- `season` (categorical: Spring, Summer, Fall, Winter)
- `heat_index` (numeric, calculated if not present)
- `temp_95th_percentile` (numeric, calculated threshold)

### Data Split Information

- **Training Set**: 70% of data (chronologically first)
- **Validation Set**: 15% of data (chronologically middle)
- **Test Set**: 15% of data (chronologically last)

**Important**: Temporal order is maintained. Data is not shuffled to preserve time-series characteristics.

## File Naming Conventions

- All processed files use lowercase with underscores
- File format: CSV
- Include date range in filename if creating multiple versions (e.g., `cleaned_data_1999_2023.csv`)

## Usage in Model Notebooks

When loading processed data in your model notebooks:

```python
import pandas as pd

# Load train/validation/test splits
train_data = pd.read_csv('data/processed/train_data.csv')
val_data = pd.read_csv('data/processed/validation_data.csv')
test_data = pd.read_csv('data/processed/test_data.csv')

# Or load cleaned data if splits not yet created
cleaned_data = pd.read_csv('data/processed/cleaned_data.csv')
```

## Data Quality Checks

Before using processed data, verify:

1. ✅ No missing values (or appropriately handled)
2. ✅ No duplicates
3. ✅ Date column is datetime type
4. ✅ Target variables are present
5. ✅ Features are numeric (or properly encoded)
6. ✅ Data is sorted chronologically
7. ✅ Train/validation/test splits don't overlap

## Model Team Deliverables

Model teams should save their predictions to CSV files:

- `teams/lstm/predictions_val.csv`
- `teams/lstm/predictions_test.csv`
- `teams/random_forest/predictions_val.csv`
- `teams/random_forest/predictions_test.csv`
- `teams/xgboost_adaboost/predictions_val.csv`
- `teams/xgboost_adaboost/predictions_test.csv`

Prediction files should include:
- Date column
- True values (heat_risk, heat_index_next_day)
- Predicted values (regression and classification predictions)
- Model name/identifier




