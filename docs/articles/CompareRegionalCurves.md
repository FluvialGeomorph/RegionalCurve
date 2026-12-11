# Compare Regional Curves

``` r

library(RegionalCurve)
library(patchwork)
```

    ## Warning: package 'patchwork' was built under R version 4.6.1

``` r

regions = c("Minnesota Eastern", "Minnesota Western")
MN_width <- region_dimension_graph(regions, "width")
MN_depth <- region_dimension_graph(regions, "depth")
MN_area <- region_dimension_graph(regions, "area")
```

``` r

MN_width / MN_depth / MN_area
```

![](CompareRegionalCurves_files/figure-html/unnamed-chunk-3-1.png)

``` r

regions_4 = c("Minnesota Eastern", "Minnesota Western",
              "Southern Driftless", "Lower Southern Driftless")
dimension_types_4 = c("width", "depth", "area")
p <- region_graph(regions_4, dimension_types_4)
p
```

![](CompareRegionalCurves_files/figure-html/unnamed-chunk-4-1.png)
