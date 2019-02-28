# How do I?

## Perform Principal Component Analysis (PCA) on a data frame?

First you create a data frame where the each column corresponds to a time series, that you want to perform PCA on.
If you want to, you can then choose to normalize the time series using a z-score, with normalize function

```fsharp 
    let pcaResults = 
      df
      |> PCA.normalizeColumns // Leave this line out if you do not want normalization.   
      |> PCA.pca
```
You can then extract a series of eigen values, where each eigen value has its corresponding principal component as key. The keys are ordered such as PC1 explains most of the variance, and PCn explains the least of the variance. 

You can also extract a data frame containing the eigen vectors for each principal component. The data frame is structured such that the row keys matches with the column keys of the original data frame, and the column keys matches the identifiers for each principal component.

```fsharp
    let eigenVals = PCA.eigenValues pcaResults
    let eigenVecs = PCA.eigenVectors pcaResults
```
To get a visual representation of the principal components you can use functions from the Charting package to visualize them.

```fsharp
    open Deedle.Extras.Charting

    let plotlyChartOfPCAResult =
      pcaResults
      |> PCA.eigenVectors
      |> Frame.Line
```

This will render a line plot of each of the principal components.

## Perform linear regression?
You have several options depending on whether or not you want to do simple linear regression or multiple linear regression.

### Simple Linear Regression
Assuming you have a data frame with columns "X" and "Y", and you wish to model "Y ~ X", you can use the function shown below. The function supports fitting an intercept, but it needs to know what to call it. You should choose a key for it that will not clash with any column key in your data frame.

```fsharp
    let linearRegressionWithoutIntercept = 
      df
      |> LinearRegression.simple "X" "Y" None
    
    let linearRegressionWithIntercept =
      df
      |> LinearRegression.simple "X" "Y" (Some "Intercept")
```

### Multiple Linear Regression
Doing multiple linear regression is much like doing simple linear regression. If we extend the example from above, so we now have a dataframe containing columns "X1", "X2", "Y", and you want to model "Y ~ X1 + X2". You can call

```fsharp
    let multiRegressionWithoutIntercept =
      df
      |> LinearRegression.multiDim ["X1"; "X2"] "Y" None
```

### Working with regression results
The linear regression functions returns a value of the type Fit.t, that allows you do several things.

```fsharp
    let regressionFit =
      df
      |> LinearRegression.multiDim ["X1"; "X2"] "Y" None

    // print an R-like summary
    regressionFit
    |> LinearRegression.Fit.summary
    |> printfn "%O"

    // Get the fitted coefficients:
    let coeffs : Series<string,float> =
      regressionFit
      |> LinearRegression.Fit.coefficients

    // Fitted values (where 'a is the type of the row keys from the original data frame)
    let fittedVals : Series<'a,float> =
      regressionFit
      |> LinearRegression.Fit.fittedValues

    // Residuals (where 'a is the type of the row keys from the original data frame)
    let residuals : Series<'a,float> =
      regressionFit
      |> LinearRegression.Fit.residuals
```
### Plotting the regression results:
You can plot what I call a slice of a linear regression, for a simple linear regression this is simply the fitted line through a scatter plot of the data points. For a multiple linear regression this e.g., X1 * a1, where a1 was estimated using multiple regression, against the scatter plot of X1 and Y.

```fsharp
    open Deedle.Extras.Charting

    let plotlyChart =
      regressionFit
      |> fun fit -> LinearRegression.Fit.Plot ("X1", fit)
```

## Perform autocorrelation analysis?
You can use the functions inside the the ACF module.

```fsharp
    let myAcf = 
      myDataSeries
      |> ACF.acf

    let myAcfWithMaxOf10Lags =
      ACF.acfN 10 myDataSeries
```
This returns a value of type ACF.t, you can the call accessor functions to get the auto correlations and the significance bound.

```fsharp
    ACF.autoCorrelations myAcf // This will give you the auto correlation as series, where the key is the associated lag.
    
    ACF.bound myAcf // This will give you the minimum level of significans that the absolute value of your autocorrelations should be greater than or equal to.
```

However most often what you want to see first is a visual representation of how the autocorrelations look. The charting package has this builtin

```fsharp
  open Deedle.Extras.Charting
  
  ACF.Plot myAcf
```
This will render a chart that looks much like the one from the corresponding function in R.