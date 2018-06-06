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


