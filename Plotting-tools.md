Every model and result class has a number of functions for visualization. Thus for PCA the function list includes scores and loadings plots, explained variance and cumulative explained variance plots, T^2 vs. Q^2 residuals and many others.

A function that does the same for different models and results has always the same name. For example `plotPredictions` will show predicted vs. measured plot for PLS model and PLS result, MLR model and MLR result, PCR model and PCR result and so on. The first argument must always be a model or a result object.

The major difference between plots for model and plots for result is following. A plot for  result always shows one set of data objects — one set of points, lines or bars. For example predicted vs. measured values for calibration set or scores values for test set and so on. And  a plot for a model in most cases shows several sets of data object, e.g. predicted values for calibration and validation. 

Let's call first type of plot as a *normal plot* and the secod type as a *group plot*. If a plot needs a legend — it is a group plot and it is a normal plot otherwise. Both normal and group plots can be scatter, line or bar. 

In this package functionality of the *normal plots* is implemented in function `mdaplot` and the group plots are made with function `mdaplotg`. It means every time you make a plot for a model or a result, e.g. with `plotScores` or `plotPredictions`, either `mdaplot` or `mdaplotg` is used. It is not necessary to use the functions directly (however they give extra tools in comparison with standard R plotting functions, so it may be a good idea as well), but it will be useful to look at help text for the functions and learn their parameters.

Some of the properties and parameters, described in the following subsections. The same PCA example will be used to show how they work.

### Plotting options for result objects (normal plots)

The resul object in most cases uses plots of the normal type. Besides general things, e.g. marker type, line type and size, etc., similar to standard R function `plot`, the normal plot  allows to show vertical and horizontal lines with automatic asjustment of axes limits, to show labels for data objects (points or bars) and to do color grouping with color bar legend. For more details, please, see `?mdaplot`.

Most of the parameters from standard R `plot` function, such as `pch`, `lty`, `lwd`, `xlab`, `ylab`, `main`, `xlim`, `ylim`, and many others can be used. All plots have default values for all parameters, including limits, labels and a plot title, however if user specifies any of those the default values will be ovewritten.

	data(People)
	model = pca(people, scale = T)
	res = model$calres
		
	par(mfrow = c(1, 2))
	plotScores(res, xlab = 'PC1', ylab = 'PC2', main = 'Scores plot')
	plotScores(res, pch = 18, col = 'red')

![Overwriting default parameters for normal plot](images/fig3_1.png)

The following additional parameters can be used (we assume that object `res` is already available).

#### Labels

Parameters `show.labels` and `labels` can be used for showing data object labels on the plot. The first is a logical parameter that turns the labels on and off. Parameter `labels` is a vector of labels for the data objects, if it is not specified, row or column names will be used instead. Here is an example with scores plot of People data:

	# make manual labels for scores 
	slabels = paste('Obj', 1:nrow(people))
	
	par(mfrow = c(1, 2))
	plotScores(res, show.labels = T)
	plotScores(res, show.labels = T, labels = slabels)

![Scores plot with labels.](images/fig3_2.png)

#### Color groups

It is possible to make color groups of points or lines using vector with values, corresponding to a number of data objects. The values should be specified using parameter `cgroup`. Up to eight groups will be made, if there are more than eight unique values in the vector, the whole range will be divided into eight equal pieces. A color bar legend can be shown to see which color correspond to a particular range, using logical parameter `show.colorbar`. Here is an example with coloring scores plots by height of people:

	par(mfrow = c(1, 2))
	plotScores(res, cgroup = people[, 'Height'])
	plotScores(res, cgroup = people[, 'Height'], show.colorbar = F)

![Scores plot with color groups.](images/fig3_3.png)
	
By default a built in color pallette, based on a divirging scheme from [colorbrewer2.org]() is used. Alternatively a gray or user defined pallette can be applied using parameter `colmap`. In case if user specifies its own colors the palette will be generated as a gradient among them (from two to eight colors can be specified):

	par(mfrow = c(1, 2))
	plotScores(res, cgroup = people[, 'Height'], colmap = 'gray')
	plotScores(res, cgroup = people[, 'Height'], colmap = c('red', 'green', 'blue'))

![Using different color schemes.](images/fig3_4.png)

The colour grouping option is not available for the group (model) plots.

### Plotting options for model objects

#### Labels

#### Legend

#### Labels

#### Labels


### Common options for both types of plots

#### Axes or other lines

Parameter `show.axes` turns axis lines that cross the origin (0, 0). The parameter is available mostly for scores and loadings scatter plots.  

#### Grid

#### 