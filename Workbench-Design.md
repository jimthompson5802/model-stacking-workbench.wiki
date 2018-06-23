## Workbench Model Stacking Approach
* Support 2 or more levels in the model stack architecture
* Allow sharing of feature sets among different models
* Supporting incremental addition of feature sets or models to the stack
* Minimize tedious work required to keep train and test data set structures intact

## Run-time Environment
* Modules assume current working directory is <ROOT_DIRECTORY>.  See below

## Storage Layout
The framework assumes the following directory structure:

    <ROOT DIRECTORY>
        data: directory containing all data
            raw: directory containing raw Kaggle data, assumes train.csv and test.csv
            <feature set 1>:  directory containing feature set 1
            <feature set 2>:  directory containing feature set 2
              . . .
            <feature set n>:  directory containing feature set n
        models: directory containing all models
            <model 1>: directory containing model 1 assets
            <model 2>: directory containing model 2 assets
             . . .
            <model m>: directory containing model m assets
        framework: directory containng core model stacking software
        results: directory containing model performance results


Naming convention used for sub-directories in **data** and **models**

|Directory|Sub-directory purpose and naming convention|
|---------|----------------|
|**data**|KFS\<id\>: sub-directory containing features created from the original Kaggle data set.  \<id\> is a short character string to identify the feature set.  The created feature set is saved as train.csv and test.csv.  Example KFS01|
|   |ML\<level\>\<algo\>\<id\>: sub-directory containing predictions from a model, here \<level\> indicates model stacking level e.g., 0, 1, ...., \<algo\> character string indicating model algorithm, e.g., RF, NN, XGB, LR, and \<id\> character string to uniquely identify the model. This will coincide with a model in the **models** directory.  The predictions are saved as train.csv and test.csv for later levels in the model stack. Examples: ML0RF01, MLNN03|
|    |L\<level\>FS\<id\>:  sub-directory containing features, i.e., train.csv and test.csv) to be used for training a model at stacking level \<level\>, 1,2,....  \<id\> is character string to uniquely identify this feature set. Example: L1FS01|
|**models**|One sub-directory for each model.  Naming convention for the sub-directory is as follows:  L\<level\>\<algo\>\<id\>, where \<level\> indicates stacking level e.g., 0, 1, ...., \<algo\> character string indicating model algorithm, e.g., RF, NN, XGB, LR, and \<id\> character string to uniquely identify the model.  Examples: L0RF01, L1NN03.  |
|    |Note: The combination of L\<level\>\<algo\>\<id\> is called a \<model_id\>.|


## Workbench Feature Sets: training.csv and test.csv

_Feature Set_ refers to the combination of training and test data.  Current implementation has training data and test data housed as csv files, i.e., train.csv and test.csv, respectively.

The following constraints apply to all train.csv and test.csv in all Feature Sets:

* There are one or more columns that uniquely identify a row.  While possible to have a combination of columns, it is recommended that a single column be used as this identifier.  Ideally the values in this column are integer values.  For remainder of this discussion, we will call this column **ID**.
* There is one column in train.csv that is the response variable.  For purposes of this discussion we will call this column **target**.
* The remaining variables in train.csv and test.csv are the explanatory (aka predictor) variables.  For a specific feature set, the number of predictor variables and their order must be identical between train.csv and test.csv.  The number and order of predictors may differ in different feature sets.
* The number of rows and order of rows must be the same in all feature sets.

The following illustrates these concepts
### Feature Set A
#### train.csv
|ID|target|X_1|X_9|X_3|X_4|
|:---:|-----|---|---|---|---|
|1| | | | | |
|2| | | | | |
|...| | | | | |
|n| | | | | |


#### test.csv
|ID|X_1|X_9|X_3|X_4|
|---|---|---|---|---|
|101| | | | |
|201| | | | |
|...| | | | |
|m| | | | |

### Feature Set B
#### train.csv
|ID|target|X_1|X_2|X_9|X_4|X_6|X_7|
|---|-----|---|---|---|---|---|---|
|1| | | | | | | |
|2| | | | | | | |
|...| | | | | | | |
|n| | | | | | | |

#### test.csv
|ID|X_1|X_2|X_9|X_4|X_6|X_7|
|---|---|---|---|---|---|---|
|101| | | | | | | 
|201| | | | | | |
|...| | | | | | | 
|m| | | | | | | 


## Model Stacking Workbench Classes

### FeatureGenerator
This class provides a method to read in a feature set and return the feature set's training predictors (X_train), target variable (y_train) and test predictors (X_test) as pandas data frames. These can then be transformed into new feature set: X_train_new, y_train_new and X_test_new. 

### ModelTrainer
This class provides methods to retrieve a feature set, perform k-fold cross validation to ass model performance and generate predictions that can be used as predictors for models in the next level of the stack and generate the Kaggle submission data set.  This class will produce the following output:
* **\<ROOT_DIR\>/data/M\<model_id\>** contain predictions from the model.
    * **train.csv** contains predictions generated from the input training data
    * **test.csv** contains predictions generated from the input test data
* **\<ROOT_DIR\>/data/models/\<model_id\>** contain these modeling artifacts
    * **\<model_id\>_model.pkl**: pickled model
    * **\<model_id\>_submission.csv**: correctly formatted Kaggle submission data set

Level 0 models training data are derived directly from the raw Kaggle training data.  Training data for Level 1 models are the predictions from Level 0 models.  Level 2 training data are derived from Level 1 predictions.  In general Level N training data are derived from Level N-1 predictions.  Training data from Level N models can also be augmented with attributes from the raw Kaggle training data.

For a Kaggle competition the user must provide a Python module that contain these functions:
* `calculateKaggleMetric()`: Used in K-fold CV processing to provide model performance data
* `formatKaggleSubmission()`: Creates a correctly formatted Kaggle submission from a model's predicted output

This user provided Python module is identified in the configuration file parameter `KAGGLE_CONTEST_FUNCTIONS:`

For classification problems, training data for next level models are the predicted class probabilities.  If the Kaggle competition requires a class label, the label should be determined in the `formatKaggleSubmission()` function based on the predicted probabilities, i.e., select class label with the highest probability.  `formatKaggleSubmission()` is located in the user provided Python module specific to that Kaggle competition.

For regression problems, training data for next level models are the predicted target variable.  If for modeling purposes, the predicted variable is a transformation, i.e., log(target), then the value used for submission can be computed in the `formatKaggleSubmission()` found in the user provided Python module for that contest.  Here is an example illustrating this concept:
```
def formatKaggleSubmission(predictions,model_id):
    # predictions is dataframe containing test data set predictions created
    # by the ModelTrainer()
    # returns submission dataframe with correctly formatted submission data set
    #
    
    # get parameters 
    CONFIG = getConfigParameters()
    
    # generate Kaggle submission.  Since models were built to predict y_hat=log(target+1), 
    # need to convert y_hat back into the desired value, i.e., exp(y_hat) - 1
    submission = predictions[CONFIG['ID_VAR']]\
        .join(predictions[model_id+'_0'].apply(lambda x: np.exp(x)-1))
    submission.columns = CONFIG['KAGGLE_SUBMISSION_HEADERS']
        
    return submission
```

### ModelPerformanceTracker
This will record performance metrics from model training and store the data in a csv file **\<ROOT_DIR\>/results/model_performance_data.csv**.  This data set can be used for analyzing results of the modeling work. Data fields in model_performance_data.csv:

|Field|Description|
|-----|------|
|date_time|Date/time of the model training run. |
|model_id|model identifier, value of the model_id parameter in the ModelTrainer object |
|feature_set|identifier for the feature set used for training and generating Kaggle submissions, value of feature_set parameter in the ModelTrainer object | 
|number_of_rows|number of rows in train.csv for the feature set|
|number_of_columns|number of predictor columns in train.csv for the feature set|
|training_time|run-time for trainModel() method in seconds|
|cv_min_metric|minimum value of CV metric measured in K-fold processing|
|cv_max_metric|maximum value of CV metric measured in K-fold processing |
|cv_avg_metric|average value of the CV metrics over all folds |
|public_leaderboard| Place holder column where user can manually enter Public Leaderboard score if desired|
|model_params|value of model_params argument for ModelTrainer object |