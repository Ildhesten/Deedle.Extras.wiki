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
TODO

## Perform autocorrelation analysis?
TODO