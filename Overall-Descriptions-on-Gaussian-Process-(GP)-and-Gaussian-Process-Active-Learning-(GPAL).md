### 1. Gaussian Process & Gaussian Process Regression

Gaussian process (GP) is a stochastic process in Bayesian statistics. In definition, a GP is a collection of random variables having joint Gaussian distributions. Here, a joint Gaussian distribution (in other words, a ‘multivariate’ Gaussian distribution) refers to a Gaussian distribution that can explain probabilities that are simultaneously associated with multiple random variables (RVs). A joint Gaussian distribution can be specified with its mean vector and covariance matrix. The $$i$$-th element of the mean vector determines the mean of the $$i$$-th RV. The covariance matrix explains the degree of linear relation between two RVs. The $$(i,j)$$-th element of the covariance matrix represents the degree of variation of the $$j$$-th RV when the $$i$$-th RV varies.  

One point to notice is that a GP is not a “fixed” joint Gaussian distribution; it does not have a constant mean vector and covariance matrix. Rather, a GP can be identified with its mean function $$m(x)$$ and kernel (covariance) function $$k(x,x')$$. This implies that a certain input vector can be fed to a GP, and it can have various mean vectors and covariance matrices depending on the input vector.  

Assume that we have a completely unknown vector-valued function $$f(\textbf{x}): \mathbb{R}^{N} \rightarrow \mathbb{R}^{1}$$. When an unknown input vector $$\textbf{x}'=(x_{1}', \cdots, x_{n}')$$ is provided to the function, a resulting function value (vector) $$f(\textbf{x}') = (f(x_{1}'), f(x_{2}'), \cdots f(x_{n}'))$$ becomes a $$N$$-dimensional RV. One important property of this RV $$f(\textbf{x}')$$ is that it follows a joint Gaussian distribution defined with the following mean vector $$\boldsymbol{\mu}$$ and covariance matrix $$\boldsymbol{\Sigma}$$. 

<div align="center">

$$
\boldsymbol{\mu}=(\mu_{1}, \cdots, \mu_{n}), \hspace{1em} \mu_{i}=m(x_{i}') 
$$
$$
\boldsymbol{\Sigma}=\begin{bmatrix} 
\Sigma_{11} & \ldots & \Sigma_{1n} \\
\vdots & \ddots & \vdots \\
\Sigma_{n1} & \ldots & \Sigma_{nn} 
\end{bmatrix}, \hspace{1em} \Sigma_{ij}=k(x_{i}', x_{j}')
$$

</div>

Then we can plot this joint Gaussian distribution and identify some regions where the probability that $$f(\textbf{x}')$$ will exist within that region is relatively high (i.e. it is substantially likely for the function value to locate somewhere around here), or almost zero-like (it is almost impossible for it to lie around there). Note that, although the properties of $$f(\textbf{x})$$ were totally obscure, we can now at least say that the function value vector $$f(\textbf{x}')$$ is more likely to lie in a certain area, by virtue of the input vector $$\textbf{x}'$$.  

But how can we define that ‘area’ or ‘region’? Recall the notion of vector space. A vector space is a hypothetical space consisting of numerous vectors. Each vector can be defined with the values that it has with respect to each axis, and we can identify the location of a certain vector in the vector space with the elements corresponding to each axis. Similarly, we can adopt a ‘function space’, which is a hypothetical space of a myriad of functions. The key feature of the function space is that the function parameters serve the role of the axes. Each function in the function space can be defined with the function parameter values it has, and we can identify where a certain function lies in the function space based on the function parameter values. Then we can define a ‘region’ in the function space by specifying the coordinates, consisting of function parameter values, within that region.   

This can be expanded as the following: A GP is defined over a function space, which spans along the function parameters. Since a GP yields a RV following a joint Gaussian distribution when fed with an input vector, a probability of ‘the function value from the input vector being in a certain location in the function space’ can be computed. Thus, we can approximately identify a probability distribution that $$f(\textbf{x}')$$ is expected to follow in the function space. This can be summarized as an inference on the unknown function; feeding a GP with an input vector, obtaining a random variable representing the function value for the input vector, and approximating the associated probability distribution. Note that the GP is not directly handling function parameters; this contributes to the inherent flexibility of GP regression, when compared to other experiment optimization methods including Adaptive Design Optimization (ADO).   

GP serves as a prior distribution that our target function is expected to follow. This GP prior can be updated based on the training data (the input vectors we already have) and associated observations on the corresponding function values, following mathematically derived rules. These rules enable us to draw a posterior distribution, which reflects the distribution of the function value RVs given the training data. Moreover, assuming that we have an independent set of novel input vectors (a ‘test set’) we can predict the distribution of function values for the test set. To be exact, it can be shown that the function value for the test set can be expressed with a RV as well, and this RV follows another posterior distribution, which can be expressed in terms of the original GP prior.  

To formally define the problem, assume we have a $$d$$-dimensional Gaussian process $$\mathcal{GP}(m(x), k(x,x'))$$. If we have $$M$$ training input vectors $$\textbf{X} \in \mathbb{R}^{M \times d}$$, obtained $$M$$ random variables $$f(\textbf{x}\_{i}), \hspace{0.5em} i=1,2,\cdots,M $$ by feeding $$\textbf{x}_{i}$$ into the Gaussian process. Then we can construct a vector with random variables which represent function values for the training data, like the following.  

$$\textbf{f} \in \mathbb{R}^{M}=[f(\textbf{x}\_{1}), f(\textbf{x}\_{2}), \cdots ,f(\textbf{x}\_{M})]$$  

Moreover, assume that there is a set of $$N$$ novel input vectors $$\textbf{X}^{\*} \in \mathbb{R}^{N \times d}$$, which can serve as the test data. We can feed $$\textbf{x}\_{j}^{\*}$$ into the Gaussian process, deriving a RV $$f(\textbf{x}\_{j}^{*})$$ following a joint Gaussian distribution $$\mathcal{N}(\boldsymbol{\mu}\_{j}^{\*}, \boldsymbol{\Sigma}\_{j}^{\*})$$. We can similarly construct a vector using random variables which denote function values for the test data.  

$$\textbf{f}^{\*} \in \mathbb{R}^{N}=[f(\textbf{x}\_{1}^{\*}), f(\textbf{x}\_{2}^{\*}), \cdots, f(\textbf{x}\_{N}^{\*})]$$  

It is known that a combined vector of random variables $$[\textbf{f} \hspace{0.5em} \textbf{f}^{\*}]$$ follows a joint Gaussian distribution whose mean vector and covariance matrix can be derived mathematically. Subsequently, we can derive a joint Gaussian distribution of $$\textbf{f}^{\*}$$ conditioned on $$\textbf{f}, \textbf{X}, \textbf{X}^{\*}$$, which directly explains the stochastic properties of the function values for the test data. This enables us to sample function values from $$\textbf{f}^{\*}$$ and derive a statistic named log-marginal likelihood. This log-marginal likelihood value is directly subject to minimization using other optimization algorithms (e.g. gradient descent), which can be used to update the mean function and kernel function of the Gaussian process, namely fitting.  

The Gaussian process regression is fundamentally aligned with Bayesian regression. GP regression aims to figure out the target unknown function by predicting function values associated with test input vectors. Since GP serves as a regressor model, it predicts the posterior distributions of the function values for the test data, based on the training data in a stochastic manner. When fitting the GP regressor, the kernel parameters are fitted in order to minimize the uncertainty of the predictions of function values for the test set. This fitting procedure ultimately optimizes the kernel parameters, and these parameters determine the optimal prediction (inference) on the target unknown function.  


### 2. Experiment Stimulus OPtimization & GPAL

Gaussian Process Active Learning (GPAL) is an algorithm learning an unknown function Gaussian process (GP) regression. GPAL can be applied to experimental stimulus optimization, which seeks to optimize the experimental setting (e.g. values of provided stimuli, inter-trial intervals, …) to efficiently collect participants’ responses and obtain maximal information.  


The term ‘stimulus feature’ refers to individual variables specifying certain experiment stimulus. Stimulus features can include several variables, and a combination of stimulus feature values determines a stimulus. As the stimulus features and their possible ranges are determined, we can enumerate all experiment stimuli that can be defined with those all possible combinations.  


To extend the notion of stimulus feature, we can define a conceptual ‘feature space’. Similar to a vector space, a feature space is defined with axes, each of which corresponds to a stimulus feature. So a point in the feature space can be considered as a multi-dimensional coordinate identified with a combination of feature values, which is in itself an experimental stimulus. We will call a point in the feature space a ‘stimulus vector’.   


GPAL is rooted on the Gaussian process regression in the feature space. In Section 1, we’ve discussed how GP is defined over the function space, and how GP regression can derive a vector of random variables using the input data (both the training and the test set), generate samples of function values for the test set, and fit its mean and kernel functions. For GPAL, the unknown function to be learned will be a mapping between the experiment stimulus and the participant’s response to the associated experiment. (since an experiment stimulus defines a single trial of the experiment). Therefore, a response is equivalent to a ‘function value’, and a specific experiment stimulus serves the role of a specific input vector.   


Our training set consists of a sequence of experiment stimuli, and we can collect participant responses where the $$i$$-th response is resulted from the experiment with the $$i$$-th stimulus. As a Gaussian process is defined, this Gaussian process can be fitted with this training set of experiment settings and the sequence of responses. This fitting procedure incorporates constructing random variables, deriving statistical features of the joint Gaussian distribution, and updating the mean and kernel function of the Gaussian process. However, as we’ve discussed before, fitting a Gaussian process requires creating a joint Gaussian distribution based on the novel input vector. Although we’ve assumed that we have a separate test set in Section 1, in GPAL we need to obtain a new test input by ourselves. Therefore, there should exist a mechanism to derive the novel stimulus vector based on the currently fitted Gaussian process.  


GPAL conducts this by predicting posterior distributions for all possible stimulus vectors. Since the number of stimulus vectors are finite (please refer to Appendix S0), we can utilize the set of every stimulus vector as a ‘test set’. Then we can feed a test set to a Gaussian process, predict responses associated with every stimulus vector, and derive the posterior distribution of those responses. It is known that those posterior distributions are also Gaussian, and we can employ the statistics of those Gaussian posteriors. 


The standard deviation of the Gaussian posteriors indicates how uncertain the response from an experiment defined with the provided stimulus vector. Since our aim is to infer the function between the stimulus vectors and the responses having minimal uncertainty, we can select the stimulus vector with the largest posterior standard deviation and consider it as the ‘new input vector’ for the next trial. Then, in the next trial, we can conduct a trial with the selected stimulus vector, obtain a response, incorporate the stimulus vector in the training data and the response in the set of collected responses. By fitting the Gaussian process with the updated data, we can make our prediction more accurate in an adaptive manner. We can repeat these steps; selecting the stimulus vector with the largest posterior standard deviation, conducting an experiment and recording a response, and incorporating it in the training set. By iterating the trials, GPAL can effectively decrease overall uncertainty of the responses and therefore learn our target function.  


The reason for GPAL to be considered as an optimization algorithm is that the selected stimulus vector is the one with the largest uncertainty, and therefore we can obtain the largest amount of information through the experiment with the selected stimulus vector. If the posterior standard deviation of a stimulus vector is relatively low, the amount of potential decrease in the uncertainty of the target function gets smaller. In other words, the magnitude of improvement in our prediction owing to the trial would be relatively limited. Thus, GPAL can be interpreted as an algorithm identifying the most “informative” stimulus among all candidates, which makes it possible to obtain maximal information with minimal number of trials.    




