Here we will apply 2D GPAL to the 2D number-line task. In this task, we will select the optimal combination of 2 stimulus features, namely `given_number` (the number of dots in the central box in Figure 1b) and `upper_bound` (the number of dots in the bottom-right box in Figure 1b). The range of `given_number` is equal to that in the main text; an equally-spaced sequence, beginning from 5 to 500 with an interval of 5. For `upper_bound`, the minimum and maximum possible value is 50 and 500. The interval is set to 50; therefore 10 candidate values exist for `upper_bound`. We will assume that the experimental settings are the same with the main text; we have 20 trials and we record a participant’s response in `data_record`.  
<br>

For the GP kernel and its associated GP regressor, we will use the same kernel with the main text. This kernel can be expressed as the following equation. 

<div align="center">

$$k(x_{1}, x_{2}) = \text{ConstantKernel}(1.0) \cdot \text{RBF}(1.0) + \text{WhiteKernel}(0.05)$$

</div>

We can re-use the code Line 50, 76-77 in `gpal_nlt.py` file. We will assume that we’ve already created a GP regressor object named `gpr`.  
<br>

Since there are two stimulus features to optimize, `data_record` should include 20 rows and 3 columns. The first column will record `given_number`, and the second will record `upper_bound`. This is because we will presume that there is an imaginary 2D grid in the feature space and the x-axis corresponds to `given_number` and the y-axis corresponds to `upper_bound`. The last column will record the participant’s response. Note that it is perfectly allowed to record `given_number` in the second column and `upper_bound` in the first; then all stimulus records will be of format `(upper_bound, given_number)`. Conceptually, this is equivalent to applying reflection on 2D feature space, with respect to the line y=x. In Line 100 of gpal_nlt.py, `data_record` is defined. We can create appropriate `data_record` by simply setting the number of columns to 3, as the following code.

<div align="center">

<code>data_record = np.zeros((20, 3))</code>

</div>

Note that the above implementation can be expanded to support GPAL of arbitrary dimensions. For $$N$$-dimensional GPAL, the number of columns should be $$N+1$$. 
