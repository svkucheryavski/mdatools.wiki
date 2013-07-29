Any method for analysis of data, such as PCA, PLS/PCR/MLR regression, SIMCA classification and so on is represented by two objects — model and result. Each object includes a list with some values as well as a possibility to use corresponding functions that give an access to the functionality of the object.

Every time when you build a model you get a model object. Every time when you apply the model to a new dataset you get an object of result class.

Let me show you this using a simple example  — Principal Component Analysis of People data. The data consists 32 objects (persons from Scandinavia and Mediterrenian countries, both male and female) and 12 variables (height, weight, shoesize, annual income, beer and wine consumption and so on.). We will split the data into two datasets as following:


```r
library(mdatools)
data(People)

idx = seq(4, 32, 4)
cset = people[-idx, ]
tset = people[idx, ]
```


Now let's build a PCA model and show the object info:


```r
model = pca(cset, scale = T, info = "People PCA model")
show(model)
```

```
## 
## PCA model (class pca)
## 
## Info:
## People PCA model
## 
## Call:
## pca(data = cset, scale = T, info = "People PCA model")
## 
## Major fields and methods:
## $loadings - matrix with loadings
## $eigenvals - eigenvalues for components
## $ncomp - number of calculated components
## $ncomp.selected - selected number of components
## $center - values for centering data
## $scale - values for scaling data
## $cv - number of segments for cross-validation
## $alpha - significance level for Q2 residuals
## $calres - results (scores, etc) for calibration set
## 
## Try also: show(model$calres), summary(model) and plot(model)
```


First question is where are the scores, variances, residuals and so on? The answer is — they are not parts of the model, they show a result of applying the PCA model to particular 


```r
model = pca(cset, scale = T, info = "People PCA model")
show(model$calres)
```

```
## Error: unused argument (useS4 = FALSE)
```
