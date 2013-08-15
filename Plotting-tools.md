Every model and result class has a number of functions for visualization. Thus for PCA the function list includes scores and loadings plots, explained variance and cumulative explained variance plots, T^2 vs. Q^2 residuals and many others.

A function that does the same for different models and results have always the same name. For example `plotPredictions` will show predicted vs. measured plot for PLS model and PLS result, MLR model and MLR result, PCR model and PCR result and so on. The first argument must always be a model or a result object.

The major difference between plots for model and plots for result is following. A plot for  result always shows one set of data objects — one set of points, lines or bars. For example predicted vs. measured values for calibration set or scores values for test set and so on. And  a plot for a model in most cases shows several sets of data object, e.g. predicted values for calibration and validation. 

Let's call first type of plot as *normal plot* and the secod type as *group plot*. If plot needs a legend — it is a group plot and it is a normal plot otherwise. Both normal and group plot can be scatter, line or bar.

The plots have set of properties and parameters, described in the following sections. The same PCA example will be used to show how they work.

### Plotting parameters for result objects

The resul object in most cases uses plots of the normal type. Besides general things, e.g. marker type, line type and size, etc., similar to standard R function `plot`, the normal plot  allows to show vertical and horisontal lines with automatical asjustments of axes limits, show labels for data objects (points or bars) and do color grouping with color bar legend. For more details, please, see `?mdaplot`.

Most of the parameters from standard R `plot` function, such as `pch`, `lty`, `lwd`, `xlab`, `ylab`, `main`, `xlim`, `ylim`, and many others can be used. By default all plots have default values for all parameters, including limits, labels and plot title, however if user specifies any of those the default values will be ovewritten.

	data(People)
	model = pca(people, scale = T)
	res = model$calres
		
	par(mfrow = c(1, 2))
	plotScores(res, xlab = 'PC1', ylab = 'PC2', main = 'Scores plot')
	plotScores(res, pch = 18, col = 'red')

![Overwriting default parameters for normal plot](wiki/images/fig3_1.png)

The following additional parameters can be used (we assume that object `res` is already available).

#### Labels

Parameters `show.labels` and `labels` can be used for showing data object labels on the plot. The first is a logical parameter that turns the labels on and off. Parameter `labels` is a vector of labels for the data objects, if it is not specified row or column names will be used instead. Here is an example with scores plot of People data:

	# make manual labels for scores 
	slabels = paste('Obj', 1:nrow(people))
	
	par(mfrow = c(1, 2))
	plotScores(res, show.labels = T)
	plotScores(res, show.labels = T, labels = slabels)

![Scores plot with labels](wiki/images/fig3_2.png)

#### Color groups

`show.labels`, `labels` — the first is a logical parameter that turns on and off labels for  data points. Parameter `labels` is a vector of labels for the points, if it is not specified row or column names will be used instead. Here is an example with scores plot of People data:

	# make manual labels for scores 
	slabels = paste('Obj', 1:nrow(people))
	
	par(mfrow = c(1, 2))
	plotScores(res, show.labels = T)
	plotScores(res, show.labels = T, labels = slabels)

### Plotting parameters for model objects


### Common parameters for both types of plots

