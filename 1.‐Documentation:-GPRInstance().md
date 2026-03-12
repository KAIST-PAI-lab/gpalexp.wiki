`GPRInstance()` can take at most 7 parameters, and 6 of them (excluding the last one, `random_state`) should be fed to function properly. It creates and returns the kernel object and the GP regressor object defined with the kernel. The name of parameters, each with supported type and default value, is specified in the table below.

<div align="center">

|Parameter|Type|Defaults|
|:-------:|:--:|:------:|
|kernel_types|list[str]|no defaults|
|kernel_arguments|list[dict]|no defaults|
|combine_format|str|"k1*k2+k3"|
|alpha|float <br> numpy array|1e-10|
|normalize_y|bool|True|
|n_restarts_optimizer|int|50|
|random_state|int <br> Randomstate object|None|  

</div>

<br>

- `kernel_types`  
A list storing types of individual kernel objects to be combined.
<br>

- `kernel_arguments`  
A list of dictionaries holding appropriate arguments for each individual kernel object. We can create list objects directly assignable to kernel_types and kernel_arguments with the `argsConstructor()` function. Full documentation on `argsConstructor()` is provided in
<br>

- `combine_format`  
  A string indicating how the individual kernel objects should be combined to form a compound kernel.

  The combine_format indicates how the kernels should be combined. The first rule on combine_format is that the kernels are represented with symbols,         
  starting from `k1`, `k2`, and so on. For example, the 4th kernel operand in the entire kernel equation corresponds to `k4`. The second thing to consider  
  is that only adding and multiplying the kernel objects are supported. The `+` and `*` operator overrides explicitly constructing a “Sum” and “Product” 
  type kernel, respectively. Therefore we can add the kernel objects with the `+` operator and multiply them with the `*` operator.   

  To sum up, if we have the following kernel equation,  
  
  $$
  k(x_{1},x_{2})=\text{ConstantKernel}(1.0) \cdot \text{RBF}(1.0) + \text{WhiteKernel}(0.05)
  $$
  
  we can set combine_format as follows.  
  <div align="center">

  ``combine_format="k1*k2+k3"``

  </div>
<br>

- `alpha`  
  A value to be added to the diagonal entries of the kernel matrix during fitting, in order to avoid potential numerical issues. Typically set to a very   
  small number. If a numpy array is provided, it must be a 1-dimensional array whose length is equal to the number of individual data provided for 
  fitting.

  We do not recommend modifying it explicitly. The role of alpha parameter is specifying the variance of the additional Gaussian noise term, which can be 
  replaced by adding a WhiteKernel object (though not exactly equivalent). The role of random_state can be substituted with setting the random seed during 
  execution. Since the default values (which are 1e-10 and None, respectively) will be fed when initializing a GP regressor, we again do not recommend 
  modifying them.
<br>

- `normalize_y`  
  A binary mask indicating whether to normalize the target values. When assuming prior distribution of zero mean and unit variance, it is recommended to 
  set this parameter to True. 

  We recommend setting it based on the prior distribution being assumed. If there exists some strong assumptions on the target function 
  (i.e. it does not fall below 20), setting `normalize_y = False` is recommended, because otherwise the regressor can be distracted. In contrast, if there 
  aren’t any explicit assumptions, or a distribution close to the standard normal distribution is assumed, setting `normalize_y=True` is recommended.
<br>

- `n_restarts_optimizer`  
  A parameter determining the number of restarts of the optimizer during fitting. When optimizing the kernel’s parameters to fit the regressor, we can 
  manually set the optimizer to restart multiple times to obtain more accurate values. Setting it to 0 ensures the optimizer to run only once, with the 
  initial kernel parameters. Should be a non-negative integer.

  We recommend setting it larger than 10. Small values around 3 - 5 tend to underfit the regressor, therefore resulting in suboptimal posterior 
  statistics. We’ve set n_restarts_optimizer to 100 in the experiment covered in the main text, but there weren't any significant time delays or 
  significant computational burdens, even though we did not use any GPUs.  
<br>

- `random_state`
  A parameter determining random number generation during regressor initialization. We can pass an integer value or a `numpy.random.RandomState` object to 
  ensure reproducibility. We do not recommend assigning it explicitly, since the random number generation can be readily controlled via specifying the 
  random seed using the NumPy package.
<br>


`GPRInstance()` has two returns. The first one corresponds to the kernel object created with `kernel_types`, `kernel_arguments` and `combine_format`. This kernel object automatically inherits the `Kernel` class in `sklearn.gaussian_process.kernels`, which is a base class for all valid kernel objects. Therefore, we can call predefined methods of class `Kernel`. For example, we can retrieve the kernel object’s internal parameters using the `.get_params()` method, or examine the (log-transformed) non-fixed hyperparameter values using the `theta` property.


The second return value is a Gaussian process regressor object defined with the kernel object described above. We will fit this regressor object, predict posterior statistics of each design candidate, and finally identify the optimal experimental design. 




