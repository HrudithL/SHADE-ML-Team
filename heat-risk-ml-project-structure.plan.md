<!-- 182b8a72-d852-4d4c-96bd-d0e208475718 1fb97411-61e1-44bf-9fd0-bb8012b10550 -->
# Heat Risk Prediction Project Structure Setup

## Project Overview

Build a comprehensive project structure for an ensemble machine learning model that predicts heat risk. The project separates complete learning resources from partial working notebooks that teams will complete. Heat risk is defined as: (Daily Heat Index >= 105°F) OR (Daily High Temperature >= 95th percentile) for at least 2 consecutive days.

## Detailed File Structure

```
1012tasks/
├── data/
│   ├── raw/
│   │   └── README.md                    # Instructions for raw data location and format
│   └── processed/
│       └── README.md                     # Instructions for processed data location and format
│
├── notebooks/                            # Partial notebooks with TODOs for teams
│   ├── data_preprocessing.ipynb          # Data cleaning and feature engineering
│   ├── target_creation.ipynb             # Heat risk label creation and data splits
│   ├── lstm_model.ipynb                  # LSTM regression and classification model
│   ├── random_forest_model.ipynb        # Random Forest regression and classification model
│   ├── xgboost_adaboost_model.ipynb     # XGBoost/AdaBoost regression and classification model
│   ├── ensemble.ipynb                    # Ensemble model combining all three models
│   ├── accuracy.ipynb                    # Model evaluation, comparison, and metrics
│   └── README.md                         # Development workflow and process documentation
│
├── teams/                                # Final model storage location
│   ├── lstm/
│   │   └── README.md                     # LSTM team submission guidelines
│   ├── random_forest/
│   │   └── README.md                     # Random Forest team submission guidelines
│   └── xgboost_adaboost/
│       └── README.md                     # XGBoost/AdaBoost team submission guidelines
│
└── learning/                             # Complete tutorials and resources
    ├── all_models_demo.ipynb             # Complete working examples for all three models
    ├── colab_intro.ipynb                 # Complete Google Colab setup tutorial
    ├── simple_modeling.ipynb             # Complete basic ML modeling examples
    ├── intro_setup_README.md             # Walkthrough guide for project setup
    └── other_resources_README.md         # Additional learning resources and references
```

## Detailed File Specifications

### Data Directory (`data/`)

**Purpose**: Document data storage locations and expected formats

**`data/raw/README.md`**:

- Instructions to place `Austin_Weather_99_23.csv` here (or reference existing location)
- Expected data format and column descriptions
- Data source information and citation requirements

**`data/processed/README.md`**:

- Instructions for where processed/cleaned data will be saved
- Expected output files from preprocessing (e.g., `cleaned_data.csv`, `features.csv`)
- Data schema documentation for processed datasets

### Notebooks Directory (`notebooks/`)

**Purpose**: Partial notebooks with setup code complete, modeling sections with TODOs

**`notebooks/data_preprocessing.ipynb`**:

- **Complete sections**:
  - Google Colab drive mounting code
  - All import statements (pandas, numpy, matplotlib, seaborn, etc.)
  - Data loading from `data/raw/`
  - Basic data inspection (head, info, describe)
- **TODO sections**:
  - Handle missing values (strategy to be determined)
  - Remove duplicates
  - Handle outliers
  - Feature engineering (time-based features: year, month, day, season, day_of_year)
  - Calculate heat index if not present
  - Calculate percentiles for daily high temperature
  - Data validation checks
  - Save cleaned data to `data/processed/`
- **Structure**: Markdown cells explaining each step, code cells with comments guiding implementation

**`notebooks/target_creation.ipynb`**:

- **Complete sections**:
  - Load processed data from `data/processed/`
  - Import statements
  - Setup for target variable creation
- **TODO sections**:
  - Calculate 95th percentile of daily high temperature (for each location/year as appropriate)
  - Create binary flags: `heat_index_high` (>= 105) and `temp_percentile_high` (>= 95th percentile)
  - Create `heat_risk_day` flag: day meets either condition
  - Implement rolling window logic to identify 2 consecutive days
  - Create final `heat_risk` target variable (binary: 1 if 2+ consecutive risky days, 0 otherwise)
  - Create regression target: forecast apparent temperature (heat index) for next day(s)
  - Split data: train (70%), validation (15%), test (15%) - maintain temporal order
  - Save splits to `data/processed/` with clear naming
- **Structure**: Clear explanations of heat risk definition, step-by-step target creation, data split documentation

**`notebooks/lstm_model.ipynb`**:

- **Complete sections**:
  - Load train/validation/test splits
  - Import statements (tensorflow/keras, sklearn, etc.)
  - Colab drive mounting
  - GPU setup instructions
- **TODO sections**:
  - Prepare sequential data (create time windows/sequences for LSTM input)
  - Feature selection and scaling (StandardScaler/MinMaxScaler)
  - Build LSTM architecture for regression (forecast heat index)
    - Input layer, LSTM layers, Dense layers, output layer
    - Activation functions, dropout, batch normalization
  - Compile model (optimizer, loss function, metrics)
  - Train model with validation data
  - Hyperparameter tuning (learning rate, batch size, epochs, LSTM units, layers)
  - Save trained model
  - Make predictions on validation and test sets
  - Build classification head (convert regression predictions to heat risk labels)
  - Evaluate regression performance (RMSE, MAE, R²)
  - Evaluate classification performance (accuracy, precision, recall, F1, confusion matrix)
- **Structure**: Clear architecture explanation, code structure provided, hyperparameters to tune documented

**`notebooks/random_forest_model.ipynb`**:

- **Complete sections**:
  - Load train/validation/test splits
  - Import statements (sklearn, pandas, numpy)
  - Colab drive mounting
- **TODO sections**:
  - Feature selection and preparation
  - Handle categorical variables (encoding)
  - Create time-based features if needed for Random Forest
  - Build Random Forest regressor (forecast heat index)
    - Hyperparameters: n_estimators, max_depth, min_samples_split, min_samples_leaf, max_features
  - Train regression model
  - Hyperparameter tuning (GridSearchCV or RandomSearchCV)
  - Save trained model
  - Make regression predictions
  - Build Random Forest classifier (predict heat risk directly)
  - Train classification model
  - Hyperparameter tuning for classifier
  - Evaluate regression performance (RMSE, MAE, R²)
  - Evaluate classification performance (accuracy, precision, recall, F1, confusion matrix)
  - Feature importance analysis and visualization
- **Structure**: Explanation of Random Forest concepts, parameter tuning guidance, feature importance documentation

**`notebooks/xgboost_adaboost_model.ipynb`**:

- **Complete sections**:
  - Load train/validation/test splits
  - Import statements (xgboost, sklearn, pandas, numpy)
  - Colab drive mounting
- **TODO sections**:
  - Feature selection and preparation
  - Handle categorical variables
  - Build XGBoost regressor (forecast heat index)
    - Hyperparameters: n_estimators, max_depth, learning_rate, subsample, colsample_bytree
  - Train XGBoost regression model
  - Hyperparameter tuning
  - Build AdaBoost regressor (alternative/comparison)
  - Train AdaBoost regression model
  - Save trained models
  - Make regression predictions
  - Build XGBoost classifier (predict heat risk)
  - Build AdaBoost classifier
  - Train classification models
  - Hyperparameter tuning
  - Evaluate regression performance for both models
  - Evaluate classification performance for both models
  - Feature importance analysis
  - Compare XGBoost vs AdaBoost performance
- **Structure**: Explanation of boosting concepts, XGBoost vs AdaBoost comparison, tuning strategies

**`notebooks/ensemble.ipynb`**:

- **Complete sections**:
  - Load all three trained models (from teams/)
  - Load test data
  - Import statements
- **TODO sections**:
  - Load predictions from all three models (or load models and generate predictions)
  - Implement ensemble strategies:
    - Simple averaging (mean of regression predictions)
    - Weighted averaging (learn optimal weights)
    - Voting classifier (for classification)
    - Stacking (meta-learner approach)
  - Train ensemble model (if using stacking)
  - Generate final ensemble predictions
  - Evaluate ensemble performance vs individual models
  - Compare different ensemble strategies
  - Visualize ensemble vs individual model performance
  - Save ensemble model
- **Structure**: Explanation of ensemble methods, comparison of strategies, performance analysis

**`notebooks/accuracy.ipynb`**:

- **Complete sections**:
  - Load all model predictions (individual and ensemble)
  - Load test data with true labels
  - Import statements for evaluation metrics
- **TODO sections**:
  - Calculate regression metrics for all models:
    - RMSE, MAE, R², MAPE
  - Calculate classification metrics for all models:
    - Accuracy, Precision, Recall, F1-Score, AUC-ROC
  - Create confusion matrices for all classification models
  - Generate comparison visualizations:
    - Bar charts comparing metrics
    - ROC curves
    - Prediction scatter plots
    - Residual plots for regression
  - Statistical significance tests (if applicable)
  - Error analysis (when do models fail?)
  - Generate final performance report
- **Structure**: Comprehensive evaluation framework, visualization templates, analysis guidance

**`notebooks/README.md`**:

- Project workflow explanation
- Order of notebook execution
- Dependencies between notebooks
- Expected outputs from each notebook
- Common issues and troubleshooting
- How to submit completed work

### Teams Directory (`teams/`)

**Purpose**: Storage location for final trained models and team-specific documentation

**`teams/lstm/README.md`**:

- Instructions for LSTM team
- Where to save trained model files (e.g., `lstm_regression.h5`, `lstm_classification.h5`)
- File naming conventions
- Required deliverables:
  - Trained model weights
  - Predictions on validation and test sets (CSV files)
  - Model architecture summary
  - Training history/curves
- How to load and use the model
- Link to `notebooks/lstm_model.ipynb` for development

**`teams/random_forest/README.md`**:

- Instructions for Random Forest team
- Where to save trained model files (e.g., `rf_regression.pkl`, `rf_classification.pkl`)
- File naming conventions
- Required deliverables:
  - Trained model files
  - Predictions on validation and test sets
  - Feature importance plots
  - Hyperparameter values used
- How to load and use the model
- Link to `notebooks/random_forest_model.ipynb` for development

**`teams/xgboost_adaboost/README.md`**:

- Instructions for XGBoost/AdaBoost team
- Where to save trained model files (e.g., `xgb_regression.pkl`, `adaboost_classification.pkl`)
- File naming conventions
- Required deliverables:
  - Trained model files (XGBoost and/or AdaBoost)
  - Predictions on validation and test sets
  - Feature importance plots
  - Model comparison results
- How to load and use the models
- Link to `notebooks/xgboost_adaboost_model.ipynb` for development

### Learning Directory (`learning/`)

**Purpose**: Complete, executable tutorials for learning prerequisites

**`learning/colab_intro.ipynb`** (Complete):

- Section 1: Creating and opening notebooks in Google Colab
- Section 2: Connecting to Google Drive
  - Mounting drive code
  - Navigating drive structure
  - Saving files to drive
- Section 3: Importing from GitHub
  - Cloning repositories
  - Using GitHub raw URLs
  - Installing packages from GitHub
- Section 4: Changing runtime environments
  - CPU vs GPU vs TPU
  - How to switch runtimes
  - Checking available resources
- Section 5: Importing datasets
  - From Google Drive
  - From local upload
  - From URLs
  - From Kaggle
- Section 6: Installing packages
  - pip install
  - Requirements.txt
  - System packages
- Section 7: Basic notebook operations
  - Running cells
  - Keyboard shortcuts
  - Downloading outputs
- All code complete and executable, with explanations

**`learning/simple_modeling.ipynb`** (Complete):

- Section 1: Basic data manipulation
  - Loading data, cleaning, basic operations
- Section 2: Simple regression example
  - Linear regression on synthetic data
  - Training, prediction, evaluation
- Section 3: Simple classification example
  - Logistic regression on synthetic data
  - Training, prediction, evaluation metrics
- Section 4: Train/test split and cross-validation
  - Proper data splitting
  - K-fold cross-validation example
- Section 5: Basic evaluation metrics
  - Regression: RMSE, MAE, R²
  - Classification: Accuracy, Precision, Recall, F1
- Section 6: Feature engineering basics
  - Creating features, scaling, encoding
- All examples use simple, synthetic datasets, fully executable

**`learning/all_models_demo.ipynb`** (Complete):

- **Purpose**: Demonstrate how to use LSTM, Random Forest, and XGBoost/AdaBoost with completely unrelated mock data
- **Mock Dataset**: Use synthetic sales/time-series data or stock price data (NOT weather-related)
- **Section 1: LSTM Demo**
  - Create synthetic time-series data (e.g., daily sales over 2 years)
  - Prepare sequences for LSTM input
  - Build LSTM model architecture
  - Train LSTM model
  - Make predictions
  - Visualize results
- **Section 2: Random Forest Demo**
  - Create synthetic tabular data (e.g., customer features and purchase amounts)
  - Prepare features
  - Build Random Forest model
  - Train model
  - Make predictions
  - Show feature importance
- **Section 3: XGBoost/AdaBoost Demo**
  - Use same or different synthetic dataset
  - Build XGBoost model
  - Build AdaBoost model
  - Train both
  - Compare performance
  - Show feature importance
- **Section 4: Common Patterns**
  - Data preprocessing patterns
  - Model saving/loading
  - Prediction patterns
  - Evaluation patterns
- All code complete, executable, serves as reference for model usage patterns

**`learning/intro_setup_README.md`** (Complete):

- **Purpose**: Side-by-side walkthrough linking to notebook content
- Section 1: Project Overview
  - What the project is about
  - Why we're doing it
- Section 2: Getting Started with Colab
  - Link to `colab_intro.ipynb` sections
  - Step-by-step walkthrough
  - Common issues and solutions
- Section 3: Learning Basic ML
  - Link to `simple_modeling.ipynb` sections
  - Concepts explained alongside notebook
- Section 4: Understanding the Models
  - Link to `all_models_demo.ipynb` sections
  - Explains when to use each model
  - Links model concepts to demos
- Section 5: Setting Up Your Environment
  - Required packages
  - Installation instructions
  - Verification steps
- Section 6: Navigating the Project
  - File structure explanation
  - Where to find what
  - Next steps after learning

**`learning/other_resources_README.md`** (Complete):

- **Purpose**: Comprehensive resource guide
- Section 1: Official Documentation Links
  - TensorFlow/Keras for LSTM
  - Scikit-learn for Random Forest
  - XGBoost documentation
  - AdaBoost documentation
- Section 2: Tutorial Resources
  - Recommended YouTube channels
  - Online courses (free and paid)
  - Blog posts and articles
- Section 3: Theory and Concepts
  - LSTM explanation resources
  - Ensemble methods theory
  - Time series forecasting
  - Classification vs regression
- Section 4: Code Examples and Repositories
  - GitHub repos with similar projects
  - Kaggle notebooks
  - Code snippets and patterns
- Section 5: Troubleshooting
  - Common errors and solutions
  - Performance optimization tips
  - Debugging strategies
- Section 6: Project-Specific Resources
  - Heat risk research papers
  - Weather prediction ML papers
  - Public health guidelines

## Implementation Todos

### Phase 1: Data Structure Setup

1. Create `data/raw/README.md` with data location instructions and expected format documentation
2. Create `data/processed/README.md` with processed data format documentation and output file specifications

### Phase 2: Learning Resources (Complete Files)

3. Create `learning/colab_intro.ipynb` with complete, executable Colab tutorial covering drive mounting, GitHub imports, runtime changes, and dataset imports
4. Create `learning/simple_modeling.ipynb` with complete ML basics using synthetic data (regression, classification, evaluation metrics)
5. Create `learning/all_models_demo.ipynb` with complete working examples for LSTM, Random Forest, and XGBoost/AdaBoost using non-weather mock data (e.g., sales or stock data)
6. Create `learning/intro_setup_README.md` with comprehensive walkthrough guide linking to all learning notebooks
7. Create `learning/other_resources_README.md` with curated list of documentation, tutorials, theory resources, and troubleshooting guides

### Phase 3: Team Folders

8. Create `teams/lstm/README.md` with LSTM team submission guidelines, file naming conventions, and required deliverables
9. Create `teams/random_forest/README.md` with Random Forest team submission guidelines and requirements
10. Create `teams/xgboost_adaboost/README.md` with XGBoost/AdaBoost team submission guidelines and requirements

### Phase 4: Partial Notebooks (Setup Complete, TODOs for Teams)

11. Create `notebooks/data_preprocessing.ipynb` with complete setup code (imports, drive mounting, data loading) and TODO sections for data cleaning, feature engineering, and validation
12. Create `notebooks/target_creation.ipynb` with complete setup code and TODO sections for calculating percentiles, creating heat risk flags, implementing 2-day consecutive logic, and data splitting
13. Create `notebooks/lstm_model.ipynb` with complete setup code and TODO sections for sequence preparation, LSTM architecture, training, hyperparameter tuning, and evaluation
14. Create `notebooks/random_forest_model.ipynb` with complete setup code and TODO sections for feature preparation, model building, training, tuning, and evaluation
15. Create `notebooks/xgboost_adaboost_model.ipynb` with complete setup code and TODO sections for both XGBoost and AdaBoost models, training, and comparison
16. Create `notebooks/ensemble.ipynb` with complete setup code and TODO sections for implementing ensemble strategies (averaging, voting, stacking) and evaluation
17. Create `notebooks/accuracy.ipynb` with complete setup code and TODO sections for comprehensive model evaluation, metric calculation, visualization, and error analysis
18. Create `notebooks/README.md` with development workflow documentation, notebook execution order, dependencies, and troubleshooting guide

## Key Design Principles

1. **Separation of Concerns**: Learning resources are complete and executable; working notebooks are partial with clear TODOs
2. **Guided Independence**: Teams get structure and setup code but must implement core modeling logic
3. **Clear Workflow**: README files explain the process and dependencies between notebooks
4. **Comprehensive Learning**: Learning directory covers all prerequisites from Colab basics to model-specific patterns
5. **Model Agnostic Demos**: `all_models_demo.ipynb` uses completely unrelated data to focus on model usage patterns, not domain knowledge
6. **Heat Risk Definition**: Consistent implementation of (Heat Index >= 105) OR (Daily High >= 95th percentile) for 2 consecutive days
7. **Two-Stage Approach**: All model notebooks support both regression (forecast heat index) and classification (predict heat risk) tasks

### To-dos

- [ ] Complete Phase 1: build file structure and directory organization
- [ ] Phase 2: Build colab_intro.ipynb
- [ ] Phase 2: Build simple_modeling.ipynb
- [ ] Phase 2: Build all_models_demo.ipynb
- [ ] Phase 3: Build LSTM readme
- [ ] Phase 3: Build Random Forrest readme
- [ ] Phase 3: Build XGBoost/AdaBoost readme
- [ ] Phase 4: Create complete data_preprocessing.ipynb
- [ ] Phase 4: Create target_creation.ipynb
- [ ] Phase 4: Build Partial lstm_model.ipynb with starter code and code to expo4t model
- [ ] Phase 4: Build random_forest_model.ipynb with starter code and code to expo4t model
- [ ] Phase 4: Build xgboost_adaboost_model.ipynb with starter code and code to 4xport model
- [ ] Phase 4: Build ensemble.ipynb with partial integration and starter code4
- [ ] Phase 4: Build complete accuracy.ipynb to evaluate the model 