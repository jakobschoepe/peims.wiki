
|Argument|Description|
|---|---|
|`f`|User-defined function (see [[here\|https://github.com/jakobschoepe/bouncR/wiki/Create-your-own-function]]).|
|`data`|A data frame containing the variables in the model.|
|`size`||
|`replace`||
|`k`||
|`seed`||
|`ncpus`||
|`pkgs`||

```r
fit <- fitModel(f = f, data = mtcars, size = 32, replace = TRUE, k = 1000, seed = 123, ncpus = 4)
```

```r
summary(fit, show = "unqMod")
```

```r
summary(fit, show = "frqVar")
```