The package includes classes and functions for analysis, preprocessing and plotting data and results. So far the following methods for analysis are implemented:

* Principal Component Analysis
* Partial Least Squares regression

Preprocessing methods include:

* Mean centering, standardization and autoscaling
* Savitzky-Golay filter for smoothing and derivatives
* Standard Normal Variate for removing scatter effect from spectral data

More methods both for analysis and preprocessing are coming. Besides that, some extensions for the basic R plotting functionality have been also implemented and allow to do the following:

* Color grouping of objects with automatic color legend bar.
* Plot for several groups of objects with automatically calculated axes limits and plot legend.
* Two built-in color schemes — one is based on a diverging scheme from [Colorbrewer](http://colorbrewer2.org/) and the other one is a grayscale scheme.
* Very easy-to-use possibility to apply any user defined color scheme.  
* Possibility to show horizontal and vertical lines on the plot with automatically adjusted axes limits.

See `?mdatools` for more details.

### Future release

The next release (expected in late September, 2013) will add the following features and improvements:

* SIMCA classification
* PLS-DA classification
* PCR regression
* repeated cross-validation
* ability to make sets of preprocessing methods and apply the set at once
* preprocessing set as part of any model
* more preprocessing methods