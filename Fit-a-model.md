
|Argument|Description|
|---|---|
|`f`|A user-defined function (see [[here\|https://github.com/jakobschoepe/bouncR/wiki/Create-your-own-function]]).|
|`data`|A data frame containing the variables in the model.|
|`size`|A positive integer giving the number of observations to choose.|
|`replace`|A logical constant indicating if sampling should be with replacement.|
|`k`|A positive integer giving the number of resampling replicates.|
|`seed`|An integer giving the random seed to initialize Pierre L'Ecuyer's multiple streams of pseudo-random numbers.|
|`ncpus`|A positive integer giving the number of cores to be used during processing (`ncpus = 1` for serial processing is not recommended).|
|`pkgs`|A character vector giving the names of the required packages (optional).|

**Example**
```r
fit <- fitModel(f = f, data = mtcars, size = 32, replace = TRUE, k = 1000, seed = 123, ncpus = 4)
```

```r
summary(fit, show = "unqMod")
```

```r
summary(fit, show = "frqVar")
```