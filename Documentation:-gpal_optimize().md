`gpal_optimize()` is a function for GPAL design optimization, which aims to find the optimal design based on so-far collected experiment data. This function takes 7 parameters and returns 4 values, with none of them being optional. Descriptions on the parameters are provided in the table below.

<div align="center">

|Parameter|Type|Default Value|
|:-------:|:--:|:-----------:|
|gpr|`GaussianProcessRegressor`|no defaults|
|num_DVs|`int`|no defaults|
|data_record|2D numpy array|no defaults|
|design_candidates|2D numpy array|no defaults|
|design_masking_function|`callable`|`None`|
|return_stdev|`bool`|`True`|
|return_covar|`bool`|`False`|

</div>