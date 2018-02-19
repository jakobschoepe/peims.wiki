**Arguments**  

||Description|
|---|---|
|`f`|A user-defined function (see [[here\|https://github.com/jakobschoepe/bouncR/wiki/Create-your-own-function]]).|
|`data`|A data frame containing the variables in the model.|
|`size`|A positive integer giving the number of observations to choose.|
|`replace`|A logical constant indicating if sampling should be with replacement.|
|`k`|A positive integer giving the number of resampling replicates.|
|`seed`|An integer giving the random seed to initialize Pierre L'Ecuyer's multiple streams of pseudo-random numbers.|
|`ncpus`|A positive integer giving the number of cores to be used during processing (`ncpus = 1` for serial processing is not recommended).|
|`pkgs`|An optional character vector giving the names of the required packages.|

N.B.: An integer is indicated with the suffix `L` (see example). 

**Recommendations**  

||`size`|`replace`|`k`|
|---|---|---|---|
|Ordinary bootstrap|N|`TRUE`|?|
|m-out-of-n bootstrap|?|`TRUE`|?|
|Subsampling|?|`FALSE`|?| 

**Value**

||Description|
|---|---|
|`obs`|A matrix containing the number of draws per observation in each resampling replicate.|
|`betas`|A matrix containing the estimated model parameters of each resampling replicate.|

**Example**
```r
fit <- fitModel(f = f, data = mtcars, size = 32L, replace = TRUE, k = 1000L, seed = 123L, ncpus = 4L)
```

```r
summary(fit, show = "unqMod")
```

```r
summary(fit, show = "frqVar")
```