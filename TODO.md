- [ ] Add Level 2 sample model
* Implement model feature generation for test data set by averaging models used during K-fold CV processing.  Term this "Type2".  "Type1" is current approach of retraining single model on all training.
* Feature to capture user specified comments when instantiating ModelTrainer object.  This will impact Model performance tracker data set.
* Create baseline feature generation (KFSBSLN) from raw Kaggle data sets.  1) include all numerics, 2) for categorical variables one-hot encode top ten frequent levels, create "Other" for those with more than 10 values, 3) numeric missing values use median, 4) specify "missing" for missing categorical, 5) provide list of variables to exclude subset of variables.
* Add Boruta feature importance analysis to eda.
* Add support for non-sklearn models that do not follow sklearn object structure: xgboost, tensorflow, home-grown.
* Add support for time series data in k-fold cv processing