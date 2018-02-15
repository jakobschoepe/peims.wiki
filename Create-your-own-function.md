# Create your own function

All functions share the same arguments (`i`, `data`, `size`, `replace`) and structure. The first and the last call should remain unchanged. Derived model parameters should be stored in `FIT`.  

**Example for stepwise regression**

```r
f <- function(i, data, size, replace) {
       DATA <- data[base::sample(x = 1:base::nrow(data), size = size, replace = replace),]

       # STEPWISE REGRESSION
       null <- stats::glm(formula = mpg ~ 1, family = gaussian, data = DATA)
       full <- stats::glm(formula = mpg ~ ., family = gaussian, data = DATA)
       FIT <- stats::coef(stats::step(object = null, scope = list(upper = full), direction = "both", trace = 0, k = 2))

       return(list(DATA$id, FIT))
     }
```

**Example for least absolute shrinkage and selection operator (LASSO)**

```r
f <- function(i, data, size, replace) {
       DATA <- data[base::sample(x = 1:base::nrow(data), size = size, replace = replace),]

       # LEAST ABSOLUTE SHRINKAGE AND SELECTION OPERATOR
       FIT <- stats::coef(glmnet::cv.glmnet(x = stats::model.matrix(mpg ~ ., data = DATA)[,-1], y = DATA[,"mpg"], family = gaussian, alpha = 1), s = "lambda.min")

       return(list(DATA$id, FIT))
     }
```

**Example for multivariable fractional polynomials**

```r
f <- function(i, data, size, replace) {
       DATA <- data[base::sample(x = 1:base::nrow(data), size = size, replace = replace),]

       # MULTIVARIABLE FRACTIONAL POLYNOMIALS
       FIT <- stats::coef(mfp::mfp(formula = mpg ~ ., family = gaussian, data = DATA))

       return(list(DATA$id, FIT))
     }
```
