### Adapt the workbench to another Kaggle competition.

- [ ] Download [latest release of workbench](https://github.com/jimthompson5802/model-stacking-workbench/releases).  For discussion purposes, we will assume this will result in the following directory structure: **/home/userid/model-stacking-workbench**.  Your specific location will differ.  In the workbench documentation this is referred to as ROOT_DIR.  We will use \<ROOT_DIR\> in the remainder of the instructions.

- [ ] Depending on the Kaggle competition objective, perform the following directory set-up.
  * For a _classification_ contest:
    * Delete **\<ROOT_DIR\>/reg_munge** sub-directory
    * Delete **\<ROOT_DIR\>/reg_models** sub-directory
    * Rename **\<ROOT_DIR\>/clf_munge** to **\<ROOT_DIR\>/munge**
    *  Rename **\<ROOT_DIR\>/clf_models** to **\<ROOT_DIR\>/models**
  * For a _regression_ contest:
    * Delete **\<ROOT_DIR\>/clf_munge** sub-directory
    * Delete **\<ROOT_DIR\>/clf_models** sub-directory
    * Rename **\<ROOT_DIR\>/reg_munge** to **\<ROOT_DIR\>/munge**
    *  Rename **\<ROOT_DIR\>/reg_models** to **\<ROOT_DIR\>/models**

- [ ] Not all directories required to use the workbench are present in the git repo.  The user must create the following directories:  
  * **\<ROOT_DIR\>/data** to hold training and test data feature sets and 
  * **\<ROOT_DIR\>/results** for model performance tracking.

- [ ] Adapt the appropriate sample configuration files **config_reg.yml**(regression) or **config_clf.yml**(classification) to the specific Kaggle competition.  Ensure parameter `ROOT_DIR` is set to **\<ROOT_DIR\>**, i.e., 
`ROOT_DIR: <ROOT_DIR>`  Adjust the [other parameters](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Workbench-Design:---Configuration-File) as needed.  Either rename the modified configuration file to **config.yml** or set the environment variable `MSW_CONFIG_FILE` to the modified configuration file.

- [ ] Create the following directory **\<ROOT_DIR\>/data/raw**.  Download training and test data sets for Kaggle competition.  Create, as needed, train.csv and test.csv that conform to the [design assumptions for _Feature Sets_](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Workbench-Design-Assumptions) and place them into **\<ROOT_DIR\>/data/raw**.

- [ ] Once train.csv and test.csv are **\<ROOT_DIR\>/data/raw**, run the script **\<ROOT_DIR\>/munge/createCVFolds.py** to generate the k-fold specifications for this competition's train.csv.

- [ ] Modify code in **\<ROOT_DIR\>/framework/model_stacking.py** as follows:
    * See [instructions](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Usage:-Kaggle-Competition-Code-Customization) for locating sections of code that must be adapted for a Kaggle competition.
    * Modify body of function `def calculateKaggleMetric(y=None,y_hat=None):` to calculate competition metric for the competition.
    * Modify body of  method `def createKaggleSubmission(self):` in the `ModelTrainer` class to create a competition submission data set.

- [ ] Code as required Python scripts that create desired _Feature Sets_.  Starter scripts can be found in **\<ROOT_DIR\>/munge**, e.g., **createLevel0Features.py**.  Keep in mind [design constraints for Feature Sets](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Workbench-Design-Assumptions). See [instructions](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Usage:-Kaggle-Competition-Code-Customization) for locating sections of code that must be adapted for a Kaggle competition. Things that can be performed when creating feature sets:
    * Missing value imputation
    * Transforming values, such as one-hot encoding categorical values, binning or standardizing values.
    * Eliminating non-informative columns
    * Creating columns that are derived from other columns or data sources

- [ ] Code as required Python scripts to perform model training for Level 0 in the model stack.  Sample scripts can be found in  **\<ROOT_DIR\>/models**.  The scripts are called **train_model.py** and are found sub-directories that start with the string **L0**.  Specify as needed the modeling algorithm and Kaggle Feature Sets as required.  Run **train_model.py**.

- [ ] Code as required Python scripts that create desired _Feature Sets_ for Level 1.  Starter scripts can be found in **\<ROOT_DIR\>/munge**, e.g., **createLevel1Features.py**.  Keep in mind [design constraints for Feature Sets](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Workbench-Design-Assumptions). See [instructions](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Usage:-Kaggle-Competition-Code-Customization) for locating sections of code that must be adapted for a Kaggle competition. Things that can be performed when creating feature sets:
    * Missing value imputation
    * Transforming values, such as one-hot encoding categorical values, binning or standardizing values.
    * Eliminating non-informative columns
    * Creating columns that are derived from other columns or data sources

- [ ] Code as required Python scripts to perform model training for Level 1 in the model stack.  Sample scripts can be found in  **\<ROOT_DIR\>/models**.  The scripts are called **train_model.py** and are found sub-directories that start with the string **L1**.  Specify as needed the modeling algorithm and Kaggle Feature Sets as required.  Run **train_model.py**.

- [ ] Repeat the steps to create Feature Sets and models for as many other levels as desired for the stack.

- [ ] To make a submission to Kaggle, go to appropriate model sub-directory. The submission data set will be named **\<model_id\>_submission.csv**.

- [ ] If desired, you can keep track of your Kaggle Public Leaderboard score by manually editing the **\<ROOT_DIR\>/results/model_performance_data.csv** file.  There is a placeholder column located before the column containing the model hyper-parameters where you can manually enter the Public Leaderboard score.  See [Design Assumptions](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Workbench-Design-Assumptions) page for more details.

- [ ] If desired, recode **\<ROOT_DIR\>/build_model_stack.py** to reflect model stack for this competition.