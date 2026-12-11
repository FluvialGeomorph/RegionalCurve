# Compute Hydraulic Geometry From Graph

Computes hydraulic dimension (cross sectional area, width, or depth)
from a built-in table of regional hydraulic curve graph coordinates.

**\[stable\]**

## Usage

``` r
RHG_graph(region, drainageArea, dimensionType)
```

## Arguments

- region:

  character; The region that a dimension will be calculated for. See the
  regional_curves\$region field for a complete list.

- drainageArea:

  numeric; The upstream drainage area of the location of the dimension
  (in square miles).

- dimensionType:

  character; The dimension type: "area", "depth", "width"

## Value

The value of the requested hydraulic dimension

## Details

Used internally to convert historic studies that do not report regional
relationships using the "power function" convention.

## See also

Other data:
[`RHG_graph_coefficients()`](https://fluvialgeomorph.github.io/RegionalCurve/reference/RHG_graph_coefficients.md),
[`region_min_max()`](https://fluvialgeomorph.github.io/RegionalCurve/reference/region_min_max.md),
[`regional_curve`](https://fluvialgeomorph.github.io/RegionalCurve/reference/regional_curve.md),
[`regional_curves()`](https://fluvialgeomorph.github.io/RegionalCurve/reference/regional_curves.md)

## Examples

``` r
# Calculate the cross sectional area for a watershed with drainage area = 1
# square mile in the Eastern United States region.
RHG_graph(region = "Eastern United States",
          drainageArea = 1,
          dimensionType = "area")
#> [1] 23
```
