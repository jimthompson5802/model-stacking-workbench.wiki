It is possible develop model training or feature generation code in a Jupyter Notebook.  With one exception, the same code structure can be used in the notebook as what is found in the native Python modules.

The one exception involves adding a code cell at the beginning of the notebook.  The first code cell should contain the following code:
```
###
#  THIS IS REQUIRED IN A NOTEBOOK TO RESET THE WORKING DIRECTORY
#  FROM THE DEFAULT WORKING DIRECTORY ESTABLISHED FOR THE NOTEBOOK
#
#  NOTE:  BEFORE RUNNING PYTHON CODE GENERATED FROM THIS NOTEBOOK, 
#         THIS CODE CELL SHOULD BE DELETED.
###
import os
os.chdir('../..')  # change to ROOT_DIR specified in the configuration file
```

A function was added to the model_stacking package to facilitate running Jupyter notebook in batch mode.  Here is code fragment illustrating its use.  Output from the notebook execution will be saved in a notebook saved in the location specified by the `directory` parameter.  The saved notebook's name will start with the string 'executed_' followed by the `notebook_name` parameter value.
```
import nbformat
from nbconvert.preprocessors import ExecutePreprocessor
from framework.model_stacking import getConfigParameters, runJupyterNotebook
import os.path

CONFIG = getConfigParameters()
runJupyterNotebook(directory=os.path.join(CONFIG['ROOT_DIR'],CONFIG['MODEL_DIR'],'L0RF2_NB'),
                   notebook_name='train_model.ipynb')

```