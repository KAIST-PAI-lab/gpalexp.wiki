Here we will apply 2D GPAL to the 2D number-line task. In this task, we will select the optimal combination of 2 stimulus features, namely `given_number` (the number of dots in the central box in Figure 1b) and `upper_bound` (the number of dots in the bottom-right box in Figure 1b). The range of `given_number` is equal to that in the main text; an equally-spaced sequence, beginning from 5 to 500 with an interval of 5. For `upper_bound`, the minimum and maximum possible value is 50 and 500. The interval is set to 50; therefore 10 candidate values exist for `upper_bound`. We will assume that the experimental settings are the same with the main text; we have 20 trials and we record a participant’s response in `data_record`.  
<br>

For the GP kernel and its associated GP regressor, we will use the same kernel with the main text. This kernel can be expressed as the following equation. 

<div align="center">

$$k(x_{1}, x_{2}) = \text{ConstantKernel}(1.0) \cdot \text{RBF}(1.0) + \text{WhiteKernel}(0.05)$$

</div>

We can re-use the code Line 50, 76-77 in `gpal_nlt.py` file. We will assume that we’ve already created a GP regressor object named `gpr`.  
<div> 