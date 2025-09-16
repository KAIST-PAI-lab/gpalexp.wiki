Users can access directly to the package folder and selectively import several internal functions if necessary. The whole package consists of 9 .py files.   
The overall directory structure of this package is like the following figure.  
<br>

<div align="center">
<img width="340" height="400" alt="image" src="https://github.com/user-attachments/assets/d78a3a85-2426-4d40-9b23-e475ba389ab6" />
</div>  

<br>  

Among those files, `LICENSE`, `pyproject.toml`, and `README.md` is required for releasing a package, and not relevant with the functionalities of GPALexp. Therefore, in this document, we will summarize the roles of each Python file (.py file). **Note that users do not need to explicitly access or modify these files.**  
<br>

* `__init__.py`

This file enables users to directly import functions, without referring to interim files. Users do not have to explicitly access or modify this file.  
<br>

* `gpal_instance.py`

This file contains a `KernelBuilder` class and a `GPRInstance()` function. The user can create a Gaussian process regressor (GPR) object, which will be optimized through the GPAL algorithm. The `KernelBuilder` class instance is internally instantiated and builds an appropriate kernel, which serves as a basis of the GPR object to be created.   
<br>
 
* `gpal_fit_predict.py`

This file contains 3 internal functions, `gpr_fit()`, `gpr_predict()`, and `next_design()`. These functions correspond to fitting the GPR, predicting the posterior distribution, and selecting the optimal query point in the design space, respectively. The users do not need to call these functions explicitly.  
<br>

* `gpal_optimize.py`

This file contains `gpal_optimize()` function, which calls the functions defined in `gpal_fit_predict.py`. Users can obtain an optimal design by simply calling `gpal_optimize()` after creating a GPR object. This function should be incorporated in the users' own experiment codes.   
<br>

* `gpal_plot.py`

This file includes functions for visualization. Users can import these functions in their own code and analyze GPAL-related results, including the posterior uncertainty plot and the histogram of design selection frequencies. Note that users can directly import functions defined in this file by `from gpalexp import FUNC_NAME`.  
<br>

* `utils.py`

This file contains additional functions for enhancing the utility of the GPAL process, including `argsConstructor()` function for constructing adequate arguments when creating a GPR object. Additionally, `sequence_with_interval()` and `grid_with_sequences()` help constructing a sequence and a grid of stimulus candidates, respectively.  
<br>

* `argparser.py`

This file contains `argparser()` function, which can be utilized to set and modify default values of relevant parameters.  
<br>

* `nlt_example`

  This directory includes two files, `gpal_nlt.py` and `nlt_setup.py`, which provide an example of applying GPAL in the experiment. Here we adopted the 
  1-dimensional number-line task.
  <br>
    
  *  `gpal_nlt.py`

  This file provides a minimal example experiment for applying GPAL design optimization. A simplified version of 1-dimensional   
  number-line task is adopted. The step-by-step guide in the text is written based on this file.  
   
  *  `nlt_setup.py`

  This file contains helper functions utilized in the example experiment. Users do not need to explicitly modify this file.

  * `images/random_noise.png`

  This figure is for the number-line task experiment, implemented with `gpal_nlt.py`. 
