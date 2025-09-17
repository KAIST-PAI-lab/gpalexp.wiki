`gpal_optimize()` is a function for GPAL design optimization, which aims to find the optimal design based on so-far collected experiment data. This function takes 7 parameters and returns 4 values, with none of them being optional. Descriptions on the parameters are provided in the table below.

<div align="center">

|Parameter|Type|Default Value|
|:-------:|:--:|:-----------:|
|gpr|`GaussianProcessRegressor`|no defaults|
|num_features|`int`|no defaults|
|data_record|2D numpy array|no defaults|
|stimulus_candidates|2D numpy array|no defaults|
|stimulus_masking_function|`callable`|`None`|
|return_stdev|`bool`|`True`|
|return_covar|`bool`|`False`|

</div>

* `gpr`  
  A Gaussian Process regressor object. We can simply feed the regressor object returned from `GPRInstance()`.  
  <br>

* `num_features`  
  The number of stimulus features to be optimized, which can be interpreted as (and theoretically corresponds to) the 
  dimensionality of the GPAL algorithm. Must be a positive integer. For example, in the `gpal_nlt.py` example, num_features is set 
  to 1 since there is only one stimulus feature (‘given_number’ of the number-line task). In Appendix S5, `num_features` is set to 
  2, considering that the code optimizes two stimulus features, ‘given_number’ and ‘upper_bound’.  
  <br>

* `data_record`  
  A 2D numpy array recording stimulus feature values and participants’ responses collected so far. The GP regressor will be fitted 
  based on it. `data_record` should have `num_features+1` columns, such that the j-th column contains records of the j-th stimulus 
  feature and the last column saving obtained responses. The number of rows should be equal to the index of the current trial 
  decremented by one, with the i-th row having the design for trial #(i+1). For example, if there are three stimulus features to be 
  optimized and we need to determine the optimal stimulus for the 21st trial, `data_record` should have a shape of `(20, 4)`. The 
  stimulus for the 9th trial can be accessed with `data_record[8]`.  
  <br>

* `stimulus_candidates`  
  A 2D numpy array holding stimulus candidates. Each row should contain a stimulus candidate, and the i-th column represents the i-
  th stimulus feature. Note that `stimulus_candidates` should be a 2D array even for 1-dimensional GPAL.  

  For 1-dimensional GPAL, users can generate an equally-spaced sequence of numbers with `sequence_with_interval()` function. For 
  example, if the sequence to generate starts from 5 and ends at 500 with the space of 15, the following code will do the job. 

  <div align="center">
  
  ```
  candidate_seq = sequence_with_interval(5, 500, 15)
  ```

  </div>

  Note that `sequence_with_interval()` will automatically transform the generated sequence into a 2D array with a single column.

  For arbitrary N-dimensional GPAL, users should generate all possible candidates from `N` number of sequences. This can be retrieved with a helper 
  function `grid_with_sequences()`. This function takes `N` arrays generated with `sequence_with_interval()` as inputs. The return of this function is a 
  2D array, with each row representing a single N-dimensional feature candidate.

  <div align="center">
  
  ```
  seq_1 = sequence_with_interval(...)  
  seq_2 = sequence_with_interval(...)  
  ...  
  seq_N = sequence_with_interval(...)  

  grid = grid_with_sequences(seq_1, seq_2, ..., seq_N)
  ```

  </div>
 
  <br>
* `stimulus_masking_function`
  
  A callable function representing the constraints on the stimulus candidates. `gpal_optimize()` will automatically mask candidates that do not satisfy 
  the constraints specified by this parameter. The constraints may include the lower bound (e.g. the third stimulus feature must be strictly 
  positive), upper bound (e.g. the first stimulus feature must be smaller than 50), or masking out certain values (e.g. the second stimulus feature must 
  be an odd number.). 
  `stimulus_masking_function` will automatically apply the constraints and filter out invalid candidates. Note that the default value is set to None; if 
  there aren’t any explicit constraints to apply, we can just ignore this parameter.  

  One recommended way of generating a `callable` function is the lambda equation. To create a lambda equation, we can use the following form.

  <div align="center">

  ```
  FUNC_NAME = lambda PARAMETERS: CONSTRAINT
  ```

  </div>  

  The constraint code (specified in the right side of the colon) should always be `True` for valid candidates, and `False` otherwise. And the number of 
  parameters (which are specified in the left side of the colon after `lambda`) must match the dimensionality of the GPAL. Note that simple symbols such 
  as `X1`, `X2`, `Y1`, `Y2` are sufficient. The i-th parameter will symbolize the i-th stimulus feature of the candidates. 

  For example, if we want the candidates of 1D GPAL to be even numbers, we can apply the following masking function.
  
  <div align="center">

  ```
  mask_func = lambda X: X%2 == 0
  ... = gpal_optimize(..., mask_func, ...)
  ```

  </div>  

  For multi-dimensional cases, if we want the third feature of the candidates to be non-negative, we can write the following constraint.  

  <div align="center">

  ```
  mask_func = lambda X1, X2, X3: X3 >= 0
  ... = gpal_optimize(..., mask_func, ...)
  ```

  </div>

  Moreover, it is possible to apply constraints associated with multiple dimensions. One example would be a 4-dimensional case, where we should confine 
  the stimulus candidates within a unit hypersphere. This can be implemented with the following code.

  <div align="center">

  ```
  mask_func = lambad X, Y, Z, W: X**2+Y**2+Z**2+W**2 < 1
  ... = gpal_optimize(..., mask_func, ...)
  ```

  </div>

  We can alternatively create a general Python function and put its name as an argument. Note that, the number of parameters should match the 
  dimensionality of GPAL in this case as well.   
  <br>

* `return_stdev`

  A binary mask determining whether to retrieve posterior standard deviation in GP prediction. If set to `True`, the posterior standard deviation value 
  for each element of `stimulus_candidates` will be returned as a numpy array, in addition to the array of posterior mean values.   

  To conduct GPAL, `return_stdev` should be set to `True`. Having `True` as a default value, we do not need to specify it explicitly.  
  <br>

* `return_covar`  

  A binary mask determining whether to retrieve posterior covariance matrix in GP prediction. If set to `True`, the posterior covariance matrices for each 
  element of `stimulus_candidates` will be returned as a numpy array, in addition to the array of posterior mean values. 

  Since it is not permitted to set both `return_stdev` and `return_covar` to `True`, `return_covar` should be `False` in order to conduct GPAL. Since it 
  is set to `False` by default, we do not need to explicitly specify it.  
  <br>
  <br>

`gpal_optimize()` has 4 return values, and none of them are optional. The general usage of `gpal_optimize()` will be similar to the following code.

<div align="center">

```
result, gp_mean, gp_std, lml = gpal_optimize(...)
```

</div>

* `result` 
 
  A 1D list having feature values of the optimal stimulus. Here the optimal stimulus corresponds to the candidate whose associated posterior standard 
  deviation is the largest. Each element of `result` can be directly interpreted as the stimulus feature value for the next experiment trial.  
  <br>

* `gp_mean`  

  The value of the posterior mean function, associated with the optimal stimulus. Having a scalar type (namely, `float` in the Python generic type 
  system), we don’t need to call the numpy `.item()` method or apply indexing.  
  <br>

* `gp_std`  
  The value of the marginal posterior standard deviation associated with the optimal stimulus. Similar to `gp_mean`, it has a scalar type as well.  
  <br>

* `lml`  
  The log-marginal-likelihood value of the fitted kernel object. This is directly subject to minimization during the internal optimization process of the 
  Gaussian process regressor. 
   