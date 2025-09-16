The GPALexp package can conduct GPAL by importing and calling internally implemented functions.   
**To successfully incorporate the built-in functions, experimental design should meet the conditions below.**   
<br>

- The experiments must have stimulus feature(s) to be optimized, and each feature must take one of the possible discrete values defined as an evenly 
  spaced sequence. The number of stimulus features is the dimensionality of the GPAL. For the 1-dimensional case, the GPAL will be run on a 1D sequence of 
  stimulus candidates. For $$N$$-dimensional cases (where $$N$$ > 1), the GPAL will be run on a $$N$$-dimensional discrete grid, which consists of 
  candidates expressed as a $$N$$-dimensional vector.  

<br>

- The experiment must consist of multiple trials. If the experiments are composed of multiple blocks of trials, all trials belonging to a single block 
  should share the same experimental setting, except for the stimulus feature(s) subject to GPAL optimization.   
<br>

- The experiment must have a single output to be measured, and it must be quantifiable. One such example would be the numerical responses from the 
  participants. Note that our target of optimization is the stimulus features (i.e. our goal is to identify the optimal stimulus), not the experimental 
  output itself.     
<br>

- It must be possible to enumerate all (valid) stimulus candidates. The number of candidates should be finite. Assuming $$N$$-dimensional GPAL scenario, 
  each candidate should be uniquely identified with a $$N$$-dimensional coordinate (vector) in the feature space. For the users who are not friendly with 
  the notion of 'feature space' and multi-dimensional coordinate, please refer to [this link](https://github.com/KAIST-PAI-lab/GPALexp/wiki/Overall-
  Descriptions-on-Gaussian-Process-(GP)-and-Gaussian-Process-Active-Learning-(GPAL)) in the wiki.  

<br>


Also, the experiments should be conducted using Python programming language and external packages (e.g. PsychoPy) stemming from Python.  
**The experimental code should meet the following criteria.**  
<br>

- The code should be compatible with Python=3.10.  
<br>

- There must exist a function conducting an individual trial and returning the result (output) of that trial. One example would be the 
  `show_and_get_response()` function in `gpal_nlt.py` file.
<br>

- There must exist a two-dimensional numpy array for recording the results. The number of rows should be equal to the number of experiment trials, and tje 
  number of columns should be equal to the dimensionality of the GPAL incremented by one. The last column records the experimental result (i.e. responses 
  of the participants) for each trial, and the others record the selected stimulus for that trial. Namely, the $$i$$-th column records the value of $$i$$-
  th stimulus feature.
<br>

- If reproducibility should be ensured, the code must support random seed selection. This can be done with a `seed()` function in Python `random` module.

<br>
We will assume that the users have already implemented codes for their own experiments. This wiki aims to show how to incorporate GPALexp with the experiment code files.
