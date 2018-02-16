
|Argument|Description|
|---|---|
|`f`|A user-defined function (see [[here\|https://github.com/jakobschoepe/bouncR/wiki/Create-your-own-function]]; default: `NULL`).|
|`data`|A data frame containing the variables in the model (default: `NULL`).|
|`size`|A positive integer giving the number of realizations to draw (default: `NULL`).|
|`replace`|A logical constant indicating if sampling should be with replacement (default: `TRUE`).|
|`k`|A positive integer giving the number of resampling replicates (default: `NULL`).|
|`seed`|A positive integer giving the random seed to initialize Pierre L'Ecuyer's multiple streams of pseudo-random numbers (default: `NULL`).|
|`ncpus`|A positive integer giving the number of cores to be used with parallel processing (`ncpus = 1` for serial processing is not recommended).|
|`pkgs`|A character vector giving the names of the required packages (optional; default: `NULL`).|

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