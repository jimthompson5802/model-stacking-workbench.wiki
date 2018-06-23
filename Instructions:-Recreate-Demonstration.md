### The following steps will recreate the demonstration model.

1. Download [latest release of workbench](https://github.com/jimthompson5802/model-stacking-workbench/releases) or git clone this repo.  For discussion purposes, we will assume this will result in the following directory structure: **/home/userid/model-stacking-workbench**.  Your specific location will differ.  In the workbench documentation this is referred to as ROOT_DIR.  We will use \<ROOT_DIR\> in the remainder of the instructions

1. Not all directories required to use the workbench is present in the git repo.  The user must create the following directories:  **\<ROOT_DIR\>/clf_data** to hold training and test data feature sets and **\<ROOT_DIR\>/clf_results** for model performance tracking.

1. Create the following directory **\<ROOT_DIR\>/clf_data/raw**.  Download [training and test data sets for the PNB Paribas Cardif](https://www.kaggle.com/c/bnp-paribas-cardif-claims-management/data) and place the unzipped train.csv and test.csv into **\<ROOT_DIR\>/clf_data/raw**.

1. Set current working directory to top level directory, i.e., **\<ROOT_DIR\>**.  

1. Edit **\<ROOT_DIR\>/config_clf.yml**.  Ensure parameter `ROOT_DIR` is set to **\<ROOT_DIR\>**, i.e., 
`ROOT_DIR: <ROOT_DIR>`  The remaining parameters are set for the PNB Paribas Cardif competition.

1. Set environment variable `MSW_CONFIG_FILE=config_clf.yml`

1. Run Python script **\<ROOT_DIR\>/build_model_stack_clf.py**

1. Examine model performance data in **\<ROOT_DIR\>/results_clf/model_performance_data.csv**
