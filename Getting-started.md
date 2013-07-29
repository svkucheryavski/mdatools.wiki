Getting started
===============

This is a very short introduction to the mdatools ideology based on PCA example. It is assumed that you are acquianted with the method itself.

Models and results
------------------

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

```{r}
model = pca(cset, scale = T, info = 'People PCA model')
show(model)
```

First question is where are the scores, variances, residuals and so on? The answer is — they are not parts of the model, they show a result of applying the PCA model to particular 

```{r}
model = pca(cset, scale = T, info = 'People PCA model')
show(model$calres)
```

This is an R Markdown document. Markdown is a simple formatting syntax for authoring web pages (click the **MD** toolbar button for help on Markdown).

When you click the **Knit HTML** button a web page will be generated that includes both content as well as the output of any embedded R code chunks within the document. You can embed an R code chunk like this:

```{r}
summary(cars)
```

You can also embed plots, for example:

```{r fig.width=7, fig.height=6}
plot(cars)
```
