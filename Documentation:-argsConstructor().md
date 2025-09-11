`argsConstructor()` is a helper function defined in `utils.py` file. It takes two arguments and has two return values, each of which can be directly fed to the `kernel_types` and `kernel_arguments` parameters of GPRInstance(), respectively. The name of parameters, each with supported type and default value, is specified in the table below.
<br>
<div align="center">

|Parameter|Type|Default Values|
|:-------:|:--:|:------------:|
|kernel_type_list|`list[Union[int, str]]`|`[0,6,8]`|
|kernel_arguments_list|`list[list]`|`[[1.0], [1.0], [0.05]]`|

</div>

* `kernel_type_list`

  A list storing types of kernel objects to be combined. The i-th element of `kernel_type_list` determines the type of the i-th  
  kernel in the kernel equation.  

  There are 9 types of individual kernels, each of which is associated with an integer index, from 0 to 8. The kernel types 
  corresponding to each index are provided below. The official type names of the kernel objects (implemented by scikit-learn) are 
  written in parentheses. `kernel_type_list` can interpret both the official names and the associated indices.

  * `ConstantKernel` (Index 0) : The constant value kernel.
  * `DotProduct` (Index 1) : The dot-product kernel.
  * `ExpSineSquared` (Index 2) : The exp-sine-squared kernel, aka periodic kernel.
  * `Exponentiation` (Index 3) : The exponentiation kernel.
  * `Matern` (Index 4) : The Matern kernel.
  * `PairwiseKernel` (Index 5): The pairwise kernel.
  * `RBF` (Index 6) : The radial basis function kernel.
  * `RationalQuadratic` (Index 7) : The rational quadratic kernel.
  * `WhiteKernel` (Index 8) : The white kernel.

  Among those 9 types, `PairwiseKernel` type is substantially different from others; it is a wrapper for pairwise metric functions, 
  which are predefined in the `sklearn.metrics.pairwise` class. In other words, `PairwiseKernel` creates a kernel object based on 
  the exploited pairwise metric function. To create a `PairwiseKernel` object, we need to pass appropriate argument values to the 
  pairwise metric function. The type of those functions can be determined by the ‘metric’ parameter of `PairwiseKernel`. For more 
  information, please refer to Table 3 and its references.

<br>

* `kernel_arguments_list`

  A list containing list elements, each of which having appropriate argument values for its associated kernel object. The 
  parameters required for each kernel type and their specifications are summarized in the table below.

  The i-th list element of `kernel_arguments_list` should contain the arguments for parameters of the i-th kernel. For example, if 
  the 2-th element of `kernel_type_list` is 4 (the Matern kernel), the 2-th list element of `kernel_arguments_list` should contain 
  3 elements. The 1-th element corresponds to the 1-th parameter, `length_scale_bounds`, and therefore it should be a pair of non-
  negative float values (namely a tuple) or `“fixed”`. If an incoming argument deviates from the predefined type, GPALexp will 
  terminate the execution and raise an error. 

  <div align="center">

    <table style="text-align:center;">
      <tr>
        <th>Kernel Type <br> (Index)</th>
        <th>Parameter</th>
        <th>Parameter Type</th>
        <th>Default Value</th>
      </tr>
      <tr>
        <td rowspan="2" align="center"> <code>ConstantKernel</code> <br>(0)</td>
        <td align="center"><code>constant_value</code></td>
        <td align="center">float</td>
        <td align="center">1.0</td>
      </tr>
      <tr>
        <td align="center"> <code>constant_value_bounds</code></td>
        <td align="center">Non-negative <code>Tuple[float, float]</code><br>str: <code>"fixed"</code></td>
        <td align="center">(1e-5, 1e5)</td>
      </tr>
      <tr>
        <td rowspan="2" align="center"> <code>DotProduct</code> <br>(1)</td>
        <td align="center"><code>sigma_0</code></td>
        <td align="center">non-negative float</td>
        <td align="center">1.0</td>
      </tr>
      <tr>
        <td align="center"> <code>sigma_0_bounds</code></td>
        <td align="center">Non-negative <code>Tuple[float, float]</code><br>str: <code>"fixed"</code></td>
        <td align="center">(1e-5, 1e5)</td>
      </tr>
      <tr>
        <td rowspan="4" align="center"> <code>ExpSineSquared</code> <br>(2)</td>
        <td align="center"><code>length_scale</code></td>
        <td align="center">positive float</td>
        <td align="center">1.0</td>
      </tr>
      <tr>
        <td align="center"><code>periodicity</code></td>
        <td align="center">positive float</td>
        <td align="center">1.0</td>
      </tr>
      <tr>
        <td align="center"> <code>length_scale_bounds</code></td>
        <td align="center">Non-negative <code>Tuple[float, float]</code><br>str: <code>"fixed"</code></td>
        <td align="center">(1e-5, 1e5)</td>
      <tr>  
        <td align="center"> <code>periodicity_bounds</code></td>
        <td align="center">Non-negative <code>Tuple[float, float]</code><br>str: <code>"fixed"</code></td>
        <td align="center">(1e-5, 1e5)</td>
      </tr>
      <tr>
        <td rowspan="2" align="center"> <code>Exponentiation</code> <br>(3)</td>
        <td align="center"><code>kernel</code></td>
        <td align="center"><code>Kernel</code><sup><a href="#fn1" id="ref1">1</a></sup></td>
        <td align="center">None</td>
      </tr>
      <tr>
        <td align="center"> <code>exponent</code></td>
        <td align="center">float</td>
        <td align="center">None</td>
      </tr>
      <tr>
        <td rowspan="3" align="center"> <code>Matern</code> <br>(4)</td>
        <td align="center"><code>length_scale</code></td>
        <td align="center">positive float<br>1D positive numpy array<sup><a href="#fn2" id="ref2">2</a></sup></td>
        <td align="center">1.0</td>
      </tr>
      <tr>
        <td align="center"> <code>length_scale_bounds</code></td>
        <td align="center">Non-negative <code>Tuple[float, float]</code><br>str: <code>"fixed"</code></td>
        <td align="center">(1e-5, 1e5)</td>
      </tr>
      <tr>
        <td align="center"> <code>nu</code></td>
        <td align="center"> positive float</td>
        <td align="center"> 1.5</td>
      </tr>
      <tr>
        <td rowspan="4" align="center"> <code>PairwiseKernel</code> <br>(5)</td>
        <td align="center"><code>gamma</code></td>
        <td align="center">positive float</td>
        <td align="center">1.0</td>
      </tr>
      <tr>
        <td align="center"><code>gamma_bounds</code></td>
        <td align="center">Non-negative <code>Tuple[float, float]</code><br>str: <code>"fixed"</code></td>
        <td align="center">(1e-5, 1e5)</td>
      </tr>
      <tr>
        <td align="center"> <code>metric</code><sup><a href="#fn3" id="ref3">3</a></sup></td>
        <td align="center">str<br><code>callable</code><sup><a href="#fn4" id="ref4">4</a></sup></td>
        <td align="center">"linear"</td>
      <tr>  
        <td align="center"> <code>pairwise_kernel_kwargs</code></td>
        <td align="center">dict<sup><a href="#fn5" id="ref5">5</a></sup></td>
        <td align="center">None</td>
      </tr>
      <tr>
        <td rowspan="2" align="center"> <code>RBF</code> <br>(6)</td>
        <td align="center"><code>length_scale</code></td>
        <td align="center">positive float<br> 1D positive numpy array<sup><a href="#fn6" id="ref6">6</a></sup></td>
        <td align="center">1.0</td>
      </tr>
      <tr>
        <td align="center"> <code>length_scale_bounds</code></td>
        <td align="center">Non-negative <code>Tuple[float, float]</code><br>str: <code>"fixed"</code></td>
        <td align="center">(1e-5, 1e5)</td>
      </tr>
      <tr>
        <td rowspan="4" align="center"> <code>RationalQuadratic</code> <br>(7)</td>
        <td align="center"><code>length_scale</code></td>
        <td align="center">positive float</td>
        <td align="center">1.0</td>
      </tr>
      <tr>
        <td align="center"> <code>alpha</code></td>
        <td align="center"> positive float </td>
        <td align="center"> 1.0 </td>
      </tr>  
      <tr>
        <td align="center"><code>length_scale_bounds</code></td>
        <td align="center">Non-negative <code>Tuple[float, float]</code><br>str: <code>"fixed"</code></td>
        <td align="center">(1e-5, 1e5)</td>
      </tr>
      <tr>
        <td align="center"><code>alpha_bounds</code></td>
        <td align="center">Non-negative <code>Tuple[float, float]</code><br>str: <code>"fixed"</code></td>
        <td align="center">(1e-5, 1e5)</td>
      </tr>
      <tr>
        <td rowspan="2" align="center"> <code>WhiteKernel</code> <br>(8)</td>
        <td align="center"><code>noise_level</code></td>
        <td align="center">positive float</td>
        <td align="center">1.0</td>
      </tr>
      <tr>
        <td align="center"> <code>noise_level_bounds</code></td>
        <td align="center">Non-negative <code>Tuple[float, float]</code><br>str: <code>"fixed"</code></td>
        <td align="center">(1e-5, 1e5)</td>
      </tr>
    </table>
    
  </div>

`argsConstructor()` has two return values, each of which can directly be fed to the `kernel_types` and `kernel_arguments` parameter of the `GPRInstance()` function.




  <sup><a name="fn1">1</a> It should be a valid kernel object, which inherits the base <code>Kernel</code> class of  
  <code>sklearn.gaussian_process.kernels</code>. All supported kernel types are inherited from the <code>Kernel</code> 
  class, so any kernel instances of those supported types are valid.</sup>

  <sup><a name="fn2">2</a> Only for anisotropic cases. The length of this numpy array should be equal to the number of 
  columns of <code>data_record</code> decremented by one. Here the <code>data_record</code> is the 3rd input value of 
  <code>gpal_optimize()</code>.</sup>

  <sup><a name="fn3">3</a> The allowed values for ‘metric’ parameter are specified in the following <a href=https://scikit-learn.org/stable/modules/generated/sklearn.gaussian_process.kernels.PairwiseKernel.html#sklearn.gaussian_process.kernels.PairwiseKernel, target="blank">link</a></sup>

  <sup><a name="fn4">4</a> If a callable function is assigned for <code>metric</code>, the function is called on every pair 
  of rows from <code>data_record[:, :-1]</code>. The return value should be a distance between the input pair.</sup>

  <sup><a name="fn5">5</a> This parameter should be fed with a dictionary whose entries are passed as arguments to call the 
  pairwise metric function. If metric is set to <code>"precomputed"</code> or a callable function, this parameter is ignored. 
  </sup>

  <sup><a name="fn6">6</a> Only for anisotropic cases. The length of this numpy array should be equal to the number of 
  columns of <code>data_record</code> decremented by one. Here the <code>data_record</code> is the 3rd input value of 
  <code>gpal_optimize()</code>.</sup>