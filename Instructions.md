### The following steps will recreate the demonstration model.

1. git clone this repo.  For discussion purposes, we will assume this will result in the following directory structure: **/home/userid/model-stacking-workbench**.  Your specific location will differ.  In the workbench documentation this is referred to as ROOT_DIR.  We will use \<ROOT_DIR\> in the remainder of the instructions

1. Not all directories required to use the workbench is present in the git repo.  The user must create the following directories:  **\<ROOT_DIR\>/data** to hold training and test data feature sets and **\<ROOT_DIR\>/results** for model performance tracking.

1. Create the following directory **\<ROOT_DIR\>/data/raw**.  Download [training and test data sets for the PNB Paribas Cardif](https://www.kaggle.com/c/bnp-paribas-cardif-claims-management/data) and place the unzipped train.csv and test.csv into **\<ROOT_DIR\>/data/raw**.

1. Set current working directory to top level directory, i.e., **\<ROOT_DIR\>**.  

1. Edit **\<ROOT_DIR\>/config.yml**.  Ensure parameter `ROOT_DIR` is set to **\<ROOT_DIR\>**, i.e., 
`ROOT_DIR: <ROOT_DIR>`  The remaining parameters are set for the PNB Paribas Cardif competition.

1. Run Python script **\<ROOT_DIR\>/build_model_stack.py**

1. Examine model performance data in **\<ROOT_DIR\>/results/model_performance_data.csv**

### Adapt the workbench to another Kaggle competition.

1. git clone this repo.  For discussion purposes, we will assume this will result in the following directory structure: **/home/userid/model-stacking-workbench**.  Your specific location will differ.  In the workbench documentation this is referred to as ROOT_DIR.  We will use \<ROOT_DIR\> in the remainder of the instructions.

1. Edit **\<ROOT_DIR\>/config.yml**.  Ensure parameter `ROOT_DIR` is set to **\<ROOT_DIR\>**, i.e., 
`ROOT_DIR: <ROOT_DIR>`  Adjust the other parameters as needed.

1. Not all directories required to use the workbench is present in the git repo.  The user must create the following directories:  **\<ROOT_DIR\>/data** to hold training and test data feature sets and **\<ROOT_DIR\>/results** for model performance tracking.

1. Create the following directory **\<ROOT_DIR\>/data/raw**.  Download training and test data sets for Kaggle competition.  Create, as needed, train.csv and test.csv that conform to the [design assumptions for _Feature Sets_](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Workbench-Design-Assumptions) and place them into **\<ROOT_DIR\>/data/raw**.

1. Once train.csv and test.csv are **\<ROOT_DIR\>/data/raw**, run the script **\<ROOT_DIR\>/munge/createCVFolds.py** to generate the k-fold specifications for this competition's train.csv.

1. Modify code in **\<ROOT_DIR\>/framework/model_stacking.py** as follows:
    * See [instructions](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Usage:-Kaggle-Competition-Code-Customization) for locating sections of code that must be adapted for a Kaggle competition.
    * Modify body of function `def calculateKaggleMetric(y=None,y_hat=None):` to calculate competition metric for the competition.
    * Modify body of  method `def createKaggleSubmission(self):` in the `ModelTrainer` class to create a competition submission data set.

1. Code as required Python scripts that create desired _Feature Sets_.  Starter scripts can be found in **\<ROOT_DIR\>/munge**, e.g., **createLevel0Features.py**.  Keep in mind [design constraints for Feature Sets](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Workbench-Design-Assumptions). See [instructions](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Usage:-Kaggle-Competition-Code-Customization) for locating sections of code that must be adapted for a Kaggle competition. Things that can be performed when creating feature sets:
    * Missing value imputation
    * Transforming values, such as one-hot encoding categorical values, binning or standardizing values.
    * Eliminating non-informative columns
    * Creating columns that are derived from other columns or data sources

1. Code as required Python scripts to perform model training for Level 0 in the model stack.  Sample scripts can be found in  **\<ROOT_DIR\>/models**.  The scripts are called **train_model.py** and are found sub-directories that start with the string **L0**.  Specify as needed the modeling algorithm and Kaggle Feature Sets as required.  Run **train_model.py**.

1. Code as required Python scripts that create desired _Feature Sets_ for Level 1.  Starter scripts can be found in **\<ROOT_DIR\>/munge**, e.g., **createLevel1Features.py**.  Keep in mind [design constraints for Feature Sets](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Workbench-Design-Assumptions). See [instructions](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Usage:-Kaggle-Competition-Code-Customization) for locating sections of code that must be adapted for a Kaggle competition. Things that can be performed when creating feature sets:
    * Missing value imputation
    * Transforming values, such as one-hot encoding categorical values, binning or standardizing values.
    * Eliminating non-informative columns
    * Creating columns that are derived from other columns or data sources

1. Code as required Python scripts to perform model training for Level 1 in the model stack.  Sample scripts can be found in  **\<ROOT_DIR\>/models**.  The scripts are called **train_model.py** and are found sub-directories that start with the string **L1**.  Specify as needed the modeling algorithm and Kaggle Feature Sets as required.  Run **train_model.py**.

1. Repeat the steps to create Feature Sets and models for as many other levels as desired for the stack.

1. To make a submission to Kaggle, go to appropriate model sub-directory. The submission data set will be named **\<model_id\>_submission.csv**.

1. If desired, you can keep track of your Kaggle Public Leaderboard score by manually editing the **\<ROOT_DIR\>/results/model_performance_data.csv** file.  There is a placeholder column located before the column containing the model hyper-parameters where you can manually enter the Public Leaderboard score.  See [Design Assumptions](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Workbench-Design-Assumptions) page for more details.

1. If desired, recode **\<ROOT_DIR\>/build_model_stack.py** to reflect model stack for this competition.