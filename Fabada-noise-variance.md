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