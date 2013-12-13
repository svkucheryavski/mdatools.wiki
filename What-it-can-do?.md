The package includes classes and functions for analysis, preprocessing and plotting data and results. So far the following methods for analysis are implemented:

* Principal Component Analysis (PCA)
* Soft Independent Modelling of Class Analogy (SIMCA, for one and multiclass)
* Partial Least Squares regression (PLS)
* Partial Least Squares Discriminant Analysis (PLS-DA)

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

The next release (expected in late January, 2014) will be focused on improving functionality, adding unit tests for decrease number of possible bugs and adding more preprocessing methods.

