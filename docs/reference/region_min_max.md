# Calculate Region Minimum and Maximum Dimensions

Calculates regional hydraulic dimensions for the minimum and maximum
drainage area values provided for a region.

## Usage

``` r
region_min_max(regions)
```

## Arguments

- regions:

  character; A vector of region names that will be displayed on the
  graph. For a complete list of regions, see
  levels(regional_curve\$region_name)
  RegionalCurve::regional_curve\$region_name.

## Value

A data frame.

## See also

Other data:
[`RHG_graph()`](https://fluvialgeomorph.github.io/RegionalCurve/reference/RHG_graph.md),
[`RHG_graph_coefficients()`](https://fluvialgeomorph.github.io/RegionalCurve/reference/RHG_graph_coefficients.md),
[`regional_curve`](https://fluvialgeomorph.github.io/RegionalCurve/reference/regional_curve.md),
[`regional_curves()`](https://fluvialgeomorph.github.io/RegionalCurve/reference/regional_curves.md)

## Examples

``` r
regions = c("Minnesota Eastern", "Minnesota Western")
df <- region_min_max(regions)
```
