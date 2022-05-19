the correct estimation of sigma is of crucial importance to the performance and estimations of fabada,
however, it can only be estimated for novel inputs, it cannot be known in advance, and thusly,
fabada is unable to adapt dynamically to novel inputs.

**The problem of characterizing signal from noise is not easy.**

https://sci-hub.hkvisa.net/10.1109/icassp.2014.6854399

"the goal of principle component analysis is to estimate the M × k loading matrix F and the noise
variance σ^2. "

For FABADA, we are primarily interested in ways of obtaining σ^2 and so PCA, nPCA, is of relevant interest.
any method which provides for the use of bayesian analysis and sample-to sample correlation for signals where
our frame of reference is limited is a useful input for training this method's ability to estimate noise variance.

we have two ways to establish noise variance : we can establish it as a variable to apply to all samples equally. 
this is the method fabada currently uses, which smooths the signal relatively well.

however, we also have the option to adapt the method to an array which can be used to estimate the variance per-sample.
In this regards, we have the possibility of constructing envelopes around signal features and establishing variance estimations that allow
for signal shaping that protects desirable features or adjusts the variance to compensate for the presence of identified signals.