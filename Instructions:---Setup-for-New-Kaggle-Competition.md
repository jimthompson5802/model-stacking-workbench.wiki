### Install model stacking workbench package
```
pip install https://github.com/jimthompson5802/model-stacking-workbench/raw/master/dist/msw-0.3.0.tar.gz
```

### Adapt the workbench to another Kaggle competition.

- [ ] Download [latest release of workbench](https://github.com/jimthompson5802/model-stacking-workbench/releases).  For discussion purposes, we will assume this will result in the following directory structure: **/home/userid/model-stacking-workbench**.  Your specific location will differ.  In the workbench documentation this is referred to as ROOT_DIR.  We will use \<ROOT_DIR\> in the remainder of the instructions.

- [ ] Depending on the Kaggle competition objective, perform the following directory set-up.
  * For a _classification_ contest:  Navigate to **\<ROOTDIR\>/samples/classification**
  * For a _regression_ contest:  Navigate to **\<ROOTDIR\>/samples/regression**

- [ ] Within the directory selected above, do the following:  
  * create directory **data** to hold training and test data feature sets and 
  * create **results** for model performance tracking.

- [ ] Modify code in **kaggle_user_functions.py**(regression) follows:
    * Modify body of function `def calculateKaggleMetric(y=None,y_hat=None):` to calculate competition metric for the competition.
    * Modify body of function `def formatKaggleSubmission(self):` to create a competition submission data set.

- [ ] Adapt the appropriate sample configuration files **config.yml** to the specific Kaggle competition.  Adjust [parameters](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Workbench-Design:---Configuration-File) as needed.  

- [ ] Create the following directory **data/raw**.  Download training and test data sets for Kaggle competition.  Create, as needed, train.csv and test.csv that conform to the [design assumptions for _Feature Sets_](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Workbench-Design-Assumptions) and place them into **\<ROOT_DIR\>/data/raw**.


- [ ] Code as required Python scripts that create desired _Feature Sets_.  Starter scripts can be found in **munge** directory, e.g., **createLevel0Features.py**.  Keep in mind [design constraints for Feature Sets](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Workbench-Design-Assumptions). See [instructions](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Usage:-Kaggle-Competition-Code-Customization) for locating sections of code that must be adapted for a Kaggle competition. Things that can be performed when creating feature sets:
    * Missing value imputation
    * Transforming values, such as one-hot encoding categorical values, binning or standardizing values.
    * Eliminating non-informative columns
    * Creating columns that are derived from other columns or data sources

- [ ] Code as required Python scripts to perform model training for Level 0 in the model stack.  Sample scripts can be found in  **models**.  The scripts are called **train_model.py** and are found sub-directories that start with the string **L0**.  Specify as needed the modeling algorithm and Kaggle Feature Sets as required.  Run **train_model.py**.

- [ ] Code as required Python scripts that create desired _Feature Sets_ for Level 1.  Starter scripts can be found in **munge**, e.g., **createLevel1Features.py**.  Keep in mind [design constraints for Feature Sets](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Workbench-Design-Assumptions). See [instructions](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Usage:-Kaggle-Competition-Code-Customization) for locating sections of code that must be adapted for a Kaggle competition. Things that can be performed when creating feature sets:
    * Missing value imputation
    * Transforming values, such as one-hot encoding categorical values, binning or standardizing values.
    * Eliminating non-informative columns
    * Creating columns that are derived from other columns or data sources

- [ ] Code as required Python scripts to perform model training for Level 1 in the model stack.  Sample scripts can be found in  **models**.  The scripts are called **train_model.py** and are found sub-directories that start with the string **L1**.  Specify as needed the modeling algorithm and Kaggle Feature Sets as required.  Run **train_model.py**.

- [ ] Repeat the steps to create Feature Sets and models for as many other levels as desired for the stack.

- [ ] To make a submission to Kaggle, go to appropriate model sub-directory. The submission data set will be named **\<model_id\>_submission.csv**.

- [ ] If desired, you can keep track of your Kaggle Public Leaderboard score by manually editing the **results/model_performance_data.csv** file.  There is a placeholder column located before the column containing the model hyper-parameters where you can manually enter the Public Leaderboard score.  See [Design Assumptions](https://github.com/jimthompson5802/model-stacking-workbench/wiki/Workbench-Design-Assumptions) page for more details.

- [ ] If desired, recode **\<ROOT_DIR\>/build_model_stack.py** to reflect model stack for this competition.