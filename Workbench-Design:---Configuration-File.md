Configuration file provides information to the workbench software on the following:
* Location of Kaggle training and test data
* Type of predictive model to generate
* Instructions for building the model stack, i.e., feature sets and models

### Configuration File Overview
The configuration file is a yaml formatted file, containing these tags:
* **PROBLEM_TYPE**: specifies the type of model to generate.  Valid values are 'classification' or 'regression'.

* **ROOT_DIR**: location of the <ROOT_DIRECTORY>

* **MODEL_DIR**: sub-directory of **ROOT_DIR** containing python modules that invoke methods of the `ModelTrainer()` class to build models.

* **DATA_DIR**: sub-directory of **ROOT_DIR** containing the raw Kaggle training and test data sets and generated Feature Sets.

* **MUNGE_DIR**: sub-directory of **ROOT_DIR** containing python modules to build Feature Sets.

* **RESULTS_DIR**: sub-directory of **ROOT_DIR** containing model performance tracking data

* **KAGGLE_CONTEST_FUNCTIONS**: name of user supplied Python module containing functions `calculateKaggleMetric()` and `formatKaggleSubmission()`

* **ID_VAR**: array containing column name(s) in the Kaggle training and test data that is(are) used to identify an observation, e.g., ['ID'] or ['Id']

* **TARGET_VAR**: column name for the target or response variable, e.g., 'target', 'SalePrice'

* **KAGGLE_SUBMISSION_HEADERS**:  array containing column headers to create for the Kaggle submission data set, e.g.  ['ID','PredictedProb']

* **TEST_PREDICTION_METHOD**: method to generate predictions for the test data set.  Valid values are
    * 'all_data_model' test predictions are created from a model created with all training data.  This method requires doing on extra model build after the k-fold CV processing.  This will extend model training phase.
    * 'k-fold_average_model' test predictions are created from the models created in the k-fold CV processing by averaging the k-fold model predictions on the test data set.

### Example configuration file for a classification model
```
#
# Problem type
#
#  Valid values: 'classification' or 'regression'
PROBLEM_TYPE: 'classification'

#
# base directory for model building
#
ROOT_DIR: '.'

#
# Directory Structures
#

# location of model files
MODEL_DIR: 'clf_models'

# directory for data feature sets
DATA_DIR: 'clf_data'

# location of model results tracker file
RESULTS_DIR: 'clf_results'

# location for python scripts to create feature sets
MUNGE_DIR: 'clf_munge'


#
# user supplied Kaggle contest specific functions:
#   calculateKaggleMetric
#   formatKaggleSubmission
#
KAGGLE_CONTEST_FUNCTIONS:  'clf_kaggle_user_functions.py'


#
# variablses that serve as identifiers
#
ID_VAR: ['ID']

#
# response variable
#
TARGET_VAR: 'target'


#
# Kaggle Submission Heaaders
#
KAGGLE_SUBMISSION_HEADERS: ['ID','PredictedProb']

#
# Method for generating test data set predictions
#  Valid values:
#     all_data_model
#     k-fold_average_model
#
TEST_PREDICTION_METHOD: k-fold_average_model
```


### Example configuration file for regression model
```
#
# Problem type
#
#  Valid values: 'classification' or 'regression'
PROBLEM_TYPE: 'regression'

#
# base directory for model building
#
ROOT_DIR: '.'

#
# Directory Structures
#

# location of model files
MODEL_DIR: 'reg_models'

# directory for data feature sets
DATA_DIR: 'reg_data'

# location of model results tracker file
RESULTS_DIR: 'reg_results'

# location for python scripts to create feature sets
MUNGE_DIR: 'reg_munge'


#
# user supplied Kaggle contest specific functions:
#   calculateKaggleMetric
#   formatKaggleSubmission
#
KAGGLE_CONTEST_FUNCTIONS:  'reg_kaggle_user_functions.py'


#
# variablses that serve as identifiers
#
ID_VAR: ['Id']

#
# response variable
#
TARGET_VAR: 'SalePrice'


#
# Kaggle Submission Heaaders
#
KAGGLE_SUBMISSION_HEADERS: ['Id','SalePrice']

#
# Method for generating test data set predictions
#  Valid values:
#     all_data_model
#     k-fold_average_model
#
TEST_PREDICTION_METHOD: k-fold_average_model
```