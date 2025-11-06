# Notebooks Development Workflow

This directory contains partial notebooks with complete setup code and TODO sections for teams to implement. Follow this guide to understand the workflow and execution order.

## Notebook Execution Order

Execute notebooks in the following order:

1. **`data_preprocessing.ipynb`** - Clean and prepare data
2. **`target_creation.ipynb`** - Create target variables and split data
3. **Model notebooks** (parallel work by teams):
   - `lstm_model.ipynb` - LSTM team
   - `random_forest_model.ipynb` - Random Forest team
   - `xgboost_adaboost_model.ipynb` - XGBoost/AdaBoost team
4. **`ensemble.ipynb`** - Combine all models (after all teams complete their models)
5. **`accuracy.ipynb`** - Final evaluation and comparison

## Dependencies Between Notebooks

```
data_preprocessing.ipynb
    ↓ (outputs: cleaned_data.csv)
target_creation.ipynb
    ↓ (outputs: train_data.csv, validation_data.csv, test_data.csv)
    ├──→ lstm_model.ipynb
    ├──→ random_forest_model.ipynb
    └──→ xgboost_adaboost_model.ipynb
            ↓ (outputs: trained models, predictions)
ensemble.ipynb
    ↓ (outputs: ensemble predictions)
accuracy.ipynb
```

## Expected Outputs from Each Notebook

### data_preprocessing.ipynb
- **Output**: `data/processed/cleaned_data.csv`
- **Contains**: Cleaned data with features engineered

### target_creation.ipynb
- **Outputs**:
  - `data/processed/train_data.csv` (70% of data)
  - `data/processed/validation_data.csv` (15% of data)
  - `data/processed/test_data.csv` (15% of data)
- **Contains**: Data splits with target variables (heat_risk, heat_index_next_day)

### lstm_model.ipynb
- **Outputs**:
  - `teams/lstm/lstm_regression.h5` - Trained regression model
  - `teams/lstm/lstm_classification.h5` - Trained classification model
  - `teams/lstm/predictions_val.csv` - Validation predictions
  - `teams/lstm/predictions_test.csv` - Test predictions

### random_forest_model.ipynb
- **Outputs**:
  - `teams/random_forest/rf_regression.pkl` - Trained regression model
  - `teams/random_forest/rf_classification.pkl` - Trained classification model
  - `teams/random_forest/predictions_val.csv` - Validation predictions
  - `teams/random_forest/predictions_test.csv` - Test predictions
  - `teams/random_forest/feature_importance.png` - Feature importance plots

### xgboost_adaboost_model.ipynb
- **Outputs**:
  - `teams/xgboost_adaboost/xgb_regression.pkl` - XGBoost regression model
  - `teams/xgboost_adaboost/xgb_classification.pkl` - XGBoost classification model
  - `teams/xgboost_adaboost/adaboost_regression.pkl` - AdaBoost regression model
  - `teams/xgboost_adaboost/adaboost_classification.pkl` - AdaBoost classification model
  - `teams/xgboost_adaboost/predictions_val.csv` - Validation predictions
  - `teams/xgboost_adaboost/predictions_test.csv` - Test predictions
  - `teams/xgboost_adaboost/model_comparison.txt` - Comparison results

### ensemble.ipynb
- **Outputs**:
  - `teams/ensemble/ensemble_predictions_val.csv` - Ensemble validation predictions
  - `teams/ensemble/ensemble_predictions_test.csv` - Ensemble test predictions
  - `teams/ensemble/ensemble_model.pkl` (if using stacking) - Trained ensemble model

### accuracy.ipynb
- **Outputs**:
  - `notebooks/model_comparison_report.csv` - Comprehensive comparison table
  - `notebooks/model_comparison_plots.png` - Visualization of all model comparisons
  - Final performance report (printed or saved)

## Common Issues and Troubleshooting

### Issue: "File not found" errors

**Solutions**:
- Make sure you've run previous notebooks in order
- Check that you've mounted Google Drive correctly
- Verify file paths match expected locations
- Use `os.path.exists()` to check file existence before loading

### Issue: "CUDA out of memory" (LSTM)

**Solutions**:
- Reduce batch size (e.g., from 32 to 16 or 8)
- Reduce sequence length (lookback window)
- Reduce model complexity (fewer LSTM units)
- Use CPU runtime if GPU memory is insufficient

### Issue: "ValueError: Input shape mismatch"

**Solutions**:
- Check input data shape matches model expectations
- Verify feature scaling/preprocessing is consistent
- Ensure categorical variables are properly encoded
- Check that train/validation/test data have same number of features

### Issue: "Memory errors" or "Kernel died"

**Solutions**:
- Restart runtime: Runtime → Restart runtime
- Clear variables: `del variable_name` when done using
- Process data in batches
- Use appropriate data types (float32 vs float64)

### Issue: "ModuleNotFoundError"

**Solutions**:
- Install missing packages: `!pip install package_name`
- Check that you're in the correct runtime environment
- Restart runtime after installing packages

### Issue: "Data split issues"

**Solutions**:
- Ensure data is sorted by date before splitting
- Use temporal splits (don't shuffle time-series data)
- Verify split percentages sum to 100%
- Check that target variables are created before splitting

## How to Submit Completed Work

### For Individual Teams

1. **Complete all TODO sections** in your model notebook
2. **Save trained models** to `teams/[your_team]/` directory
3. **Generate predictions** on validation and test sets
4. **Save predictions** as CSV files in your team directory
5. **Create required deliverables** (see team-specific README files):
   - `teams/lstm/README.md` for LSTM team
   - `teams/random_forest/README.md` for Random Forest team
   - `teams/xgboost_adaboost/README.md` for XGBoost/AdaBoost team

### Submission Checklist

- [ ] All TODO sections completed
- [ ] Models trained and saved
- [ ] Predictions generated and saved
- [ ] Required deliverables created
- [ ] Code is clean and commented
- [ ] Models can be loaded successfully
- [ ] Predictions file format is correct

## Development Tips

1. **Start Early**: Model training can take time, especially with hyperparameter tuning
2. **Use GPU**: Switch to GPU runtime for LSTM training (Runtime → Change runtime type)
3. **Save Progress**: Save models and checkpoints periodically
4. **Test Loading**: Verify models can be loaded before submitting
5. **Document Decisions**: Comment your code explaining why you made certain choices
6. **Version Control**: Consider keeping multiple versions of models with different hyperparameters

## Getting Help

- **Learning Resources**: See `learning/` directory for tutorials
- **Team READMEs**: Check `teams/[your_team]/README.md` for specific guidelines
- **Data Documentation**: See `data/raw/README.md` and `data/processed/README.md`
- **Common Patterns**: Refer to `learning/all_models_demo.ipynb` for implementation patterns

## Workflow Summary

```
1. Setup → data_preprocessing.ipynb
2. Target Creation → target_creation.ipynb
3. Model Development → [your_team]_model.ipynb
4. Ensemble → ensemble.ipynb (after all teams finish)
5. Evaluation → accuracy.ipynb
```

Good luck with your implementation!




