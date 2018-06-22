## Legacy enhancement tracking-content migrated to Issues tracking

## Priority
- [ ] Add blending function, methods: simple_average, simple_geometric_mean
- [ ] Add test cases for regression testing of workbench software
- [ ] Remove restriction for hardcoded file name for config.yml file

## Other
- [ ] Add Boruta feature importance analysis to eda.
- [ ] Refactor code to join train and test data frames using config ID_VARS instead of dataframe index values.
- [ ] Add support for non-sklearn model: tensorflow
- [ ] Add support for non-sklearn model: ligthgbm
- [ ] Add support for time series data in k-fold cv processing
- [ ] Add feature for hyper-parameter tuning of models
- [ ] Add support for sparse matrix data structures
- [ ] Add blending function, methods: weighted_average, weighted_geometric_mean
- [ ] Add support for one-hot encoded target variable
- [ ] Add capability to specify parallel execution for k-fold processing
- [ ] Add option to save prior model results when training new model.  This includes ability to restore saved results if needed
- [ ] Research feasibility of generating k-fold indices on the fly and custom to each model.
- [ ] Add support to define and maintain multiple stack definitions.

## Completed
- [x] Add Level 2 sample model
- [x] Implement model feature generation for test data set by averaging models used during K-fold CV processing.  Term this "Type2".  "Type1" is current approach of retraining single model on all training.
- [x] Implement revised directory naming convention for data and models directories. 
- [x] Create baseline feature generation (KFSBSLN) from raw Kaggle data sets.  1) include all numerics, 2) for categorical variables one-hot encode top ten frequent levels, create "Other" for those with more than 10 values, 3) numeric missing values use median, 4) specify "missing" for missing categorical, 5) provide list of variables to exclude subset of variables.
- [x] Refactor createKaggleSubmission to create separate method createTestPredictions() and modify createKaggleSubmission to use output of createTestPredictions.
- [x] Change valid values of test_prediction_method from Type1, Type2 to 'all_data_model', 'k-fold_averaging_model', respectively.
- [x] add test_prediction_method to CONFIG, allow for override for specific model training. (dependent on valid value change to test_prediction_method
- [x] Add test_prediction_method value to ModelTrainer start processing message.
- [x] Add sample logistic regression at Level 0
- [x] Recreate KFS03 to match KFSBSLN Feature Set
- [x] Add run_all script to rebuild entire model stack
- [x] Add support for non-sklearn model: xgboost
- [x] Add support to compress Feature Sets (train.csv and test.csv)
- [x] Add ability to save comments with Feature Set
- [x] Add directories specification in config.yml: directories: data, models, results, munge
- [x] Externalize user specified code to create Kaggle submission and calculate kaggle contest metric
- [x] Provide Regression example (dependent on directories specification in config.yml)

## On Hold
- [ ] Feature to capture user specified comments when instantiating ModelTrainer object.  This will impact Model performance tracker data set.  Add test_data_method to performance tracker data set.