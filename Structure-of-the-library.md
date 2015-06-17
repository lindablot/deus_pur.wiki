The basis of the library is in read_files.py, where functions that scan the folder-tree to read specific files are. If you are using a different set of simulations this is the part you probably have to modify, together with the function sim_iterator in utilities.py.

power_types.py contains functions that modify the raw power spectrum measured from simulations to account for different issues. In particular, each simulation would write the output at slightly different redshifts. This can be corrected by reading the exact redshift of the snapshot and evolving the spectrum to the desired (very close) redshift with the D+ of the given cosmology. The spectrum can also be cut at half the Nyquist frequency to avoid numerical artefacts.

power_stats.py contains functions that compute the mean, variance, skewness and kurtosis of the spectra and their PDF. It also contain a function to correct the spectrum of lower resolution simulations using the statistical properties of higher resolution simulations. This correction gives the correct mean and variance. Lastly, it contains a wrapper function called power_spectrum that calls the right function given the chosen type of spectrum.

power_covariance.py contains functions to compute covariance matrices and correlation coefficient matrices. It also contains functions to compute the signal-to-noise.

The rest of the library is work in progress and its readability needs much improvement.

Many of the functions have an optional argument okprint that if set to True print some messages to screen. This functionality needs much improvement too.