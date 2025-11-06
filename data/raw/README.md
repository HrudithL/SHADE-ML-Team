# Raw Data Directory

## Data Location


## Expected Data Format

### File Information
- **File Name**: `Austin_Weather_99_23.csv`
- **Data Period**: 1999 to 2023
- **Approximate Records**: ~10,354 daily observations
- **Format**: CSV (Comma-Separated Values)

### Column Descriptions

The dataset contains the following columns:

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| `Date` | Object/String | Date in format MM/DD/YYYY (e.g., "1/1/1999") |
| `TempHighF` | Numeric | Daily high temperature in Fahrenheit |
| `TempLowF` | Numeric | Daily low temperature in Fahrenheit |
| `TempAvgF` | Numeric | Daily average temperature in Fahrenheit |
| `DewPointAvgF` | Category/String | Average dew point in Fahrenheit (may be stored as string) |
| `HumidityAvgPercent` | Category/String | Average humidity percentage (may be stored as string) |
| `sealevelpressure` | Category/String | Sea level pressure in inches of mercury (may be stored as string) |
| `VisibilityAvgMiles` | Category/String | Average visibility in miles (may be stored as string) |
| `PrecipitationSumInches` | Numeric | Total precipitation in inches for the day |
| `Events` | Category/String | Weather events (e.g., "rain", "Rain, Thunderstorm", "Rain, Snow", etc.) |

### Data Characteristics

- **Date Range**: Covers approximately 25 years (1999-2023)
- **Missing Values**: Some columns may contain missing values (NaN), particularly:
  - `PrecipitationSumInches` may have NaN for days with no precipitation
  - `Events` may have NaN for days with no weather events
- **Data Types**: Some numeric columns may be stored as strings/categories and will need type conversion during preprocessing

### Notes for Preprocessing

1. **Date Parsing**: The `Date` column needs to be converted to datetime format
2. **Type Conversion**: Several columns (`DewPointAvgF`, `HumidityAvgPercent`, `sealevelpressure`, `VisibilityAvgMiles`) may need conversion from string to numeric
3. **Missing Values**: Check for missing values in all columns and develop appropriate handling strategies
4. **Heat Index**: The heat index may need to be calculated from temperature and humidity data if not present in the dataset

## Data Source Information

This dataset contains historical weather data for Austin, Texas. When using this data in your work:

- **Citation**: Please cite the original data source appropriately
- **Usage**: This data is for educational and research purposes as part of the Heat Risk Prediction ML project
- **Processing**: All preprocessing steps should be documented in `notebooks/data_preprocessing.ipynb`

## Usage in Notebooks

When loading this data in your notebooks:

```python
import pandas as pd

data = pd.read_csv('data/raw/Austin_Weather_99_23.csv')

```

## Next Steps

After placing the data file here, proceed to:
1. `notebooks/data_preprocessing.ipynb` - Clean and prepare the data
2. `notebooks/target_creation.ipynb` - Create heat risk target variables




