Every model and result class has a number of functions for visualization. Thus for PCA the function list includes scores and loadings plots, explained variance and cumulative explained variance plots, T<sup>2</sup> vs. Q<sup>2</sup> residuals and many others.

A function that does the same for different models and results has always the same name. For example `plotPredictions` will show predicted vs. measured plot for PLS model and PLS result, MLR model and MLR result, PCR model and PCR result and so on. The first argument must always be a model or a result object.

The major difference between plots for model and plots for result is following. A plot for  result always shows one set of data objects — one set of points, lines or bars. For example predicted vs. measured values for calibration set or scores values for test set and so on. And  a plot for a model in most cases shows several sets of data object, e.g. predicted values for calibration and validation. 

Let's call first type of plot as a *normal plot* and the second type as a *group plot*. If a plot needs a legend — it is a group plot and it is a normal plot otherwise. Both normal and group plots can be scatter, line or bar. 

In this package functionality of the *normal plots* is implemented in function `mdaplot` and the group plots are made with function `mdaplotg`. It means every time you make a plot for a model or a result, e.g. with `plotScores` or `plotPredictions`, either `mdaplot` or `mdaplotg` is used. It is not necessary to use the functions directly (however they give extra tools in comparison with standard R plotting functions, so it may be a good idea as well), but it will be useful to look at help text for the functions and learn their parameters.

Some of the properties and parameters, described in the following subsections. The same PCA example will be used to show how they work.

### Plotting options for result objects (normal plots)

The result object in most cases uses plots of the normal type. Besides general things, e.g. marker type, line type and size, etc., similar to standard R function `plot`, the normal plot  allows to show vertical and horizontal lines with automatic adjustment of axes limits, to show labels for data objects (points or bars) and to do color grouping with color bar legend. For more details, please, see `?mdaplot`.

Most of the parameters from standard R `plot` function, such as `pch`, `lty`, `lwd`, `xlab`, `ylab`, `main`, `xlim`, `ylim`, and many others can be used. All plots have default values for all parameters, including limits, labels and a plot title, however if user specifies any of those the default values will be overwritten.

```splus
data(People)
model = pca(people, scale = T)
res = model$calres
		
par(mfrow = c(1, 2))
plotScores(res, xlab = 'PC1', ylab = 'PC2', main = 'Scores plot')
plotScores(res, pch = 18, col = 'red')
```

The following additional parameters can be used (we assume that object `res` is already available).

#### Labels

Parameters `show.labels` and `labels` can be used for showing data object labels on the plot. The first is a logical parameter that turns the labels on and off. Parameter `labels` is a vector of labels for the data objects, if it is not specified, row or column names will be used instead. Here is an example with scores plot of People data:

```splus
# make manual labels for scores 
slabels = paste('Obj', 1:nrow(people))
	
par(mfrow = c(1, 2))
plotScores(res, show.labels = T)
plotScores(res, show.labels = T, labels = slabels)
```

![Scores plot with labels.](images/fig3_2.png)

#### Color groups

It is possible to make color groups of points or lines using vector with values, corresponding to a number of data objects. The values should be specified using parameter `cgroup`. Up to eight groups will be made, if there are more than eight unique values in the vector, the whole range will be divided into eight equal pieces. A color bar legend can be shown to see which color correspond to a particular range, using logical parameter `show.colorbar`. Here is an example with coloring scores plots by height of people:

```splus
par(mfrow = c(1, 2))
plotScores(res, cgroup = people[, 'Height'])
plotScores(res, cgroup = people[, 'Height'], show.colorbar = F)
```

![Scores plot with color groups.](images/fig3_3.png)
	
By default a built in color palette, based on a diverging scheme from [colorbrewer2.org](http://colorbrewer2.org) is used. Alternatively a gray or user defined palette can be applied using parameter `colmap`. In case if user specifies its own colors the palette will be generated as a gradient among them (from two to eight colors can be specified):

```splus
par(mfrow = c(1, 2))
plotScores(res, cgroup = people[, 'Height'], colmap = 'gray')
plotScores(res, cgroup = people[, 'Height'], colmap = c('red', 'green', 'blue'))
```

![Using different color schemes.](images/fig3_4.png)

The color grouping option is not available for the group (model) plots.

### Plotting options for model objects

The model object in most cases uses plots of the group type. The general settings, such as  marker type, line type and size, color, etc., similar to standard R function `matplot` — it means each can be either one value (same for all groups) or vector of values (one for each group). The group plot  allows to show legend and most of the things the normal plot can except color grouping. For more details, please, see `?mdaplotg`.

Like in standard R `matplot` function, the following parameters: `pch`, `lty`, `lwd`, `xlab`, `ylab`, `main`, `xlim`, `ylim`, and many others can be used. All plots have default values for all parameters, including limits, labels and a plot title, however if user specifies any of those the default values will be overwritten.

```splus
data(People)
model = pca(people, scale = T, cv = 1)
model = selectCompNum(model, 5)
		
par(mfrow = c(1, 2))
plotResiduals(model, main = 'Residuals plot', pch = 15)
plotResiduals(model, pch = c(18, 15), col = c('red', 'green'))
```

![Overwriting default parameters for group plot](images/fig3_5.png)

The following additional parameters can be used (we assume that object `model` is already available).

#### Labels

The same parameters, like in case of normal plot, — `show.labels` and `labels` can be used for showing data object labels on the plot. However here parameter `labels` should be a matrix of values — one column for each group. Normally the labels are generated automatically, based on names of objects and variables:

```splus
par(mfrow = c(1, 2))
plotResiduals(model)
plotResiduals(model, show.labels = T)
```

![Showing labels for group plot](images/fig3_6.png)

#### Legend

The legend is generated automatically, but user can change its position. Logical parameter `show.legend` turns the legend on (default) and off:

```splus
par(mfrow = c(1, 2))
plotResiduals(model, pch = c(15, 17))
plotResiduals(model, pch = c(15, 17), show.legend = F)
```

![Turning a legend for a group plot off](images/fig3_7.png)

Parameter `legend.position` allows to change the position of the legend (the possible values are: `topright`, `top`, `topleft`, `bottomright`, `bottom`, `bottomleft`): 

```splus
par(mfrow = c(1, 2))
plotResiduals(model, legend.position = 'bottomright')
plotResiduals(model, legend.position = 'top')
```

![Changing position of a legend on a group plot](images/fig3_8.png)

#### Color maps

Like in normal plots, there are two built in color maps — default, based on [colorbrewer2.org](http://colorbrewer2.org) (`colmap = "default"`),  and grayscale (`colmap = "gray"`). And similarly a user can define its own color map, e.g. `colmap = c("red", "green")`.

Colors from the map are used for visual separation of groups of points, lines and bars. It is not possible to colorize the plot elements using values, like in the case of normal plots (`cgroup`).  


### Common options for both types of plots

#### Axes and other lines

Logical parameter `show.axes` shows axis lines that cross the origin (0, 0). The parameter is available for scores and loadings scatter plots. There are also some plot specific parameters allowing turn on and off lines on plots, e.g. `show.limits` for significance limits on a residuals plot or `show.line` for target line on a predicted vs. measured plot. If a function shows some specific lines on a plot, look at the help text to find how to turn this option off. 

```splus
par(mfrow = c(1, 2))
plotScores(model)
plotScores(model, show.axes = F)
plotResiduals(model)
plotResiduals(model, show.limits = F)
```
	
![Turning lines off on a scores and residuals plot](images/fig3_9.png)

#### Grid

By default grid is on on most of the plots, if you want to get rid of it use logical parameter `show.grid`.

#### Plot type

Many plots allow to use different representation depending on a type of plot. For example, `plotLoadings` by default shows a scatter plot with loadings for first and second principal components. But if one changes plot type to bar or line, it shows the loading values vs. variable number:

```splus
par(mfrow = c(2, 2))
plotLoadings(model)
plotLoadings(model, type = "h")
```

![Changing type of a plot](images/fig3_10.png)

 