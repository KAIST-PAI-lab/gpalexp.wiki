# `gpal_monotonic()`

`gpal_monotonic()` is a function that predicts the mean function and uncertainty region using a GP regressor with a monotonicity constraint. This function is useful when the modeled function assumes a monotonic relationship between stimulus feature values and responses. Since this function is implemented for post-hoc analysis, users should perform experiments in advance and call this function with the observed data.

`gpal_monotonic()` determines whether monotonicity is satisfied by inspecting the probabilities of the GP mean function being increasing (or decreasing) at every observed stimulus feature value. This function imposes the monotonicity constraint through a loop in which virtual data points are iteratively added to the dataset. These virtual data encourage the GP mean function to become monotonic. If monotonicity is satisfied, it exits the loop, performs GP regression with the observed data, and returns the GP mean function and uncertainty, along with the fitted kernel hyperparameters. Otherwise, `gpal_monotonic()` repeatedly adds new virtual data points, optimizes the GP, and checks monotonicity.

Note that calling `gpal_monotonic()` can take a few minutes, and the duration may vary depending on the parameter values. Therefore, it is recommended to adjust the parameter values based on the resulting GP mean function and the function execution time.

## Parameters

`gpal_monotonic()` has eight parameters. The current version only supports one-dimensional GPAL and requires the kernel to include an RBF kernel and a Gaussian-noise kernel.

| Parameter | Type | Default value |
|:----------|:-----|:--------------|
| `gpr` | `GaussianProcessRegressor` | No default value |
| `fit_data_X` | 2D NumPy array | No default value |
| `obs_data_Y` | 2D NumPy array | No default value |
| `pred_cand_X` | 2D NumPy array | No default value |
| `nvd` | `list[int]` | `[1]` |
| `p_threshold` | `float` | `0.80` |
| `max_new_points` | `int` | `50` |
| `batch_size` | `int` | `5` |

- **`gpr`**  
  A Gaussian process regressor object. The GP regressor created with `GPRInstance()` can be passed directly to this parameter.

- **`fit_data_X`**  
  A NumPy array of stimulus feature values collected throughout the experiment. Note that this should be a two-dimensional array; for 1D GPAL, users can modify the shape of the array to `(#, 1)` through NumPy's `reshape()` function or an equivalent.

- **`obs_data_Y`**  
  A NumPy array of responses collected throughout the experiment.

- **`pred_cand_X`**  
  A NumPy array of stimulus candidate values. It is equivalent to `stimulus_candidates` in the `gpal_optimize()` function. Users can pass an equally spaced array generated with the `sequence_with_interval()` function.

- **`nvd`**  
  A list specifying the direction of monotonicity for each stimulus feature. Should be either `[1]` or `[-1]`, representing positive and negative monotonicity, respectively.

- **`p_threshold`**  
  A probability value for determining monotonicity. If the probabilities of the GP mean function being increasing (or decreasing, depending on `nvd`) exceed this value at every stimulus value, `gpal_monotonic()` regards the mean function as monotonic. Increasing this value applies a stricter threshold for monotonicity and may cause the function to run longer.

- **`max_new_points`**  
  The maximum number of virtual data points to be added. If the number of virtual data points reaches this value, `gpal_monotonic()` exits the loop and returns the mean function and uncertainty. Adjusting this value can also affect the function execution time.

- **`batch_size`**  
  The number of virtual observations to be added at each iteration. `gpal_monotonic()` initially adds `len(fit_data_X) // 4` virtual data points. If monotonicity is not satisfied, `batch_size` virtual data points are added at each iteration of the loop. Adjusting this value can also affect the function execution time.

## Return values

`gpal_monotonic()` has four return values. General usage is as follows:

```python
post_mean, post_std, kernel_params, mono_gpr = gpal_monotonic(...)
```

- **`post_mean`**  
  The GP mean function of the monotonic GP fitted with `fit_data_X` and `obs_data_Y`. Note that `post_mean` contains the mean function values inferred at every point included in `pred_cand_X`.

- **`post_std`**  
  The posterior standard deviation of the monotonic GP. Similar to `post_mean`, `post_std` contains the standard deviation inferred at every point included in `pred_cand_X`. Users can plot the uncertainty region using `post_std`.

- **`kernel_params`**  
  A Python dictionary containing the fitted kernel hyperparameter values.

- **`mono_gpr`**  
  A GP regressor object with a monotonicity constraint.
