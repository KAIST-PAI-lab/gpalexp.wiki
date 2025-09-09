The GPALexp package can conduct GPAL by importing and calling internally implemented functions. **To successfully incorporate the built-in functions, experimental design should meet the conditions below.**   

- The experiments must have design variable(s) to be optimized, and each variable  must take one of the discrete candidate values defined in an evenly spaced sequence. The number of design variables is the dimensionality of the GPAL. For the 1-dimensional case, the GPAL will be run on a 1D sequence of candidate values. For N-dimensional cases (where N > 1), the GPAL will be run on a N-dimensional discrete grid, which consists of N-dimensional design coordinates.   


- The experiments must consist of multiple trials. If the experiments are composed of multiple blocks of trials, all trials belonging to a single block should share the same experimental design, except for the design variable(s) subject to GPAL optimization.   


- There must exist a single dependent variable to be measured, and it must be quantifiable. One such example would be the numeric responses from the participants. Note that our target of optimization is the design variable(s), not the dependent variable itself.     


- It must be possible to enumerate through whole design candidates. Each candidate should be uniquely identified as a N-dimensional coordinate. The number of candidates should be finite.    
<br>


Also, the experiments should be conducted using Python programming language and external packages (e.g. PsychoPy) stemming from Python. **The experimental code should meet the following criteria.**

- The code should be compatible with Python==3.10.18. Other package requirements will automatically be installed when installing the GPALexp package.


- There must exist a function conducting an individual trial. This function should take a value indicating the index of the current trial within the whole experiment (or a block).  


- There must exist a two-dimensional numpy array for recording the results. The number of rows should be equal to the number of experiment trials, and that of columns should be equal to the dimensionality of the GPAL incremented by one. The last column records the experimental result (i.e. responses of the participants) for each trial, and the others record the selected experimental design for that trial.


- If reproducibility should be ensured, the code must support random seed selection. This can be done with a ‘seed()’ function in Python's ‘random’ module.

<br>
We will assume that the users have already implemented codes for their own experiments, and we aim to incorporate GPAL in those experiments with the GPALexp package.
