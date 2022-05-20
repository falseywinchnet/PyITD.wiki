Modified Maximal Ensemble Intrinsic Time-Scale Decomposition:

This method relies on the modified ITD method that uses the cubic spline interpolation method,
along with the ITD baseline knots algorithm and the MATLAB-equivalent peak finding method.

Process 1: 
First, noise vector a is added to signal vector t, in a polarity inversed form to a second copy of t,
to form x1 and x2. This noise vector must not have a sigma exceeding a certain percentage,
to be estimated based off of the MEITD paper, comprised of Gaussian random noise.

Then, x1 and x2 are processed by a dual-decomposition approach in parallel. ITD is used to extract rotations, 
one from each of x1 and x2. they are then combined together and divided by two to eliminate the added noise.
if the product has a suitably high WPE it is stored and extracted from t. 
This WPE must be below the estimated sigma of t.

Any successful products from this process if produced directly from t, 
are appended to an output table marked MF.

Then the process is repeated until it fails, and at that point, process 2 is run.

Process 2:

if the WPE factor for the first rotations are not suitable, the product is discarded,
and the first rotation of t is extracted, and then t(r)1 is taken as t and the process
of seeking a suitable first rotation using noise is repeated(run process 1 on t(r)1)

If this succeeds, extract the rotation. any output products of this
by process 1 are placed into a table marked HF. Whether this process succeeds or fails, 
run process 3.

process 3: 

 t is decomposed to baseline t(b)1, the baseline has the ITD process applied to it, and the rotation product of t(b)1 is treated as t and process 1 is repeated(run process 1 on t(br)x

if this succeeds, go back to the top. If process 1 run on the product of process 3 fails, decompose the baseline product of process 3 and repeat process 3 recursively until we either succeed or reach the end.

Any successful products retrieved this way are appended to a table marked LF.

If process 3 recursively fails, attempt process 1 and 3 again.
if all three fail in a row, and at least one succeeded at extracting a proper rotation,
return the tables, otherwise return the original signal vector t.

process 4: If any products have a WPE above ?? 0.6?, attempt to decompose them using processes 1-3, and then, if successful in producing 1 or more proper rotations(the returned output has more rows than the input), remove the original rotation from the table, append the products respectively to their table.

process 5: sort the HF table last to first. leave the LF table first to last.
Sort the middle table by WPE.  Test the floating point summation of all tables against the original input
vector X. if they add up to X, return the table. If they do not, warn, and return the table.

Process 6: if the method is called with "noise_extraction = 1", don't return the table.
Instead, run dFFT on each rotation. Count the number of peaks in the FFT decomposition that exceed
the median value and get the first and last peak exceeding the median value. prepend 0 and append
the end of the FFT output to this table, where this method is being run as part of a modified 
EFD (Empirical Fourier Decomposition) process.

Extract three components using EFD.
Subtract the middle(dominant frequency) component from the rotation and set it aside into another table.
repeat this process for each rotation.

add together all of the middle components.
Subtract this from (x) and set the extracted components aside as Y and set aside the residue as Z

Return Z and the array of Y.

Repeat steps 1-5 on Z, which will extract rotations and a residual.
Return EFD components sorted by the rotation they were extracted from, followed by all MMEITD products, followed by the final trend.

At this point, Y contain all rotations.  Y contains all of the stationary signal components, followed by nonstationary trends, followed by noise.
I say contains but what i mean is I think it will contain and frankly i am not a scientist, i am a village idiot tinkering with algorithms
