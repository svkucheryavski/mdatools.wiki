The package was created for my introductory PhD course on “Multivariate data analysis” I gave in 2013. Quickly I found out that using R for this course (with all advantages it gives) needs a lot of routine work from students, since most of them were also beginners in R. Of course it is nice when students get to know how to calculate explained variance and residuals manually, make corresponding plots and so on, but for the introductory course these things (as well as numerous typos and small mistakes in a code) take too much time, which can be spent for explaining methods and proper interpretation of results. 

This is actually true for everyday using of these methods, most of the routines can be written ones and simply reused with various options. So it was decided to write a package where most widely used chemometric methods for multivariate data analysis are implemented and which gives also quick and easy-to-use access to results, produced by these methods. First of all numerous plots.

Here how it works. Say, we need to make a PCA model for data matrix `x` with autoscaling. Then make an overview of most important plots and investigate scores and loadings for first three components. The `mdatools` solution will be:

```splus

# make a model and show explained variance plot
m = pca(x, scale = T)
plotVariance(m)

# select optimal number of components (say, 4) for calculation of proper residuals
m = selectCompNum(m, 4)

# show plots for model overview
plot(m)

# show scores plot for PC1 and PC3
plotScores(m, c(1, 3))

# show loadings plot for the same components
plotLoadings(m, c(1, 3))

# show the loadings as a set of bar plots
plotLoadings(m, c(1, 3), type = 'h')
```

Fairly simple, is not it? The other “routine”, which have been taken into account is cross-validation — any model can be cross-validated automatically and the model object will contain the validation results, which will also appear on all model plots, etc. See the next chapters for details.