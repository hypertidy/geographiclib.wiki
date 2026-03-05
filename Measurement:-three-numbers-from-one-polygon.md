Three numbers, one polygon
================

Here is a small polygon in EPSG:2154 (RGF93 / Lambert-93, France). We
want its perimeter and area. How many different answers can we get?

``` r
options(digits = 9)
sf::sf_use_s2(FALSE)
## Spherical geometry (s2) switched off
xy <- cbind(
  x = c(320102.67, 320111.85, 320131.82, 320134.33, 320138.50,
        320141.93, 320135.33, 320118.58, 320113.45, 320105.18, 320102.67),
  y = c(6845954.56, 6845962.15, 6845971.55, 6845971.90, 6845953.21,
        6845936.12, 6845935.07, 6845931.54, 6845929.91, 6845950.57, 6845954.56)
)
p   <- sf::st_sf(geometry = sf::st_sfc(sf::st_polygon(list(xy)), crs = "EPSG:2154"))
pna <- p; sf::st_crs(pna) <- NA
pll <- sf::st_transform(p, "EPSG:4326")
ll  <- terra::project(xy, from = terra::crs(terra::vect(p)), to = "EPSG:4326")
```

Four scenarios: projected CRS, NA CRS, longlat with s2 off, longlat with
s2 on. geographiclib is the independent Karney reference; it operates on
longlat coordinates so the projected and NA CRS rows are not applicable.

## Scenario 1: projected CRS (EPSG:2154)

``` r
## perimeter
as.numeric(sf::st_perimeter(p))
#> [1] 129.248935
as.numeric(sf::st_length(sf::st_boundary(p)))
#> [1] 129.248935
terra::perim(terra::vect(p))
#> [1] 129.248935

## area
as.numeric(sf::st_area(p))
#> [1] 1049.6505
terra::expanse(terra::vect(p), unit = "m")
#> [1] 1050.2426

## geographiclib reference
geographiclib::polygon_area(ll)
#> $area
#> [1] -1050.2426
#> 
#> $perimeter
#> [1] 129.285384
#> 
#> $n
#> [1] 11
```

sf and terra agree on perimeter (planar). For area, terra reprojects
internally and returns the ellipsoidal answer; sf returns the planar
shoelace result. geographiclib confirms the ellipsoidal value.

## Scenario 2: NA CRS

``` r
## perimeter
as.numeric(sf::st_perimeter(pna))
#> [1] 129.248935
terra::perim(terra::vect(pna))
#> Warning: [perim] unknown CRS. Results can be wrong
#> [1] 129.248935

## area
as.numeric(sf::st_area(pna))
#> [1] 1049.6505
terra::expanse(terra::vect(pna), unit = "m")
#> Warning: [expanse] unknown CRS. Results can be wrong
#> [1] 1049.65051
```

Both return planar results. terra warns (“unknown CRS, results can be
wrong”); sf is silent.

## Scenario 3: longlat, s2 off

``` r
sf::sf_use_s2(FALSE)

## perimeter
as.numeric(sf::st_perimeter(pll))
#> [1] 129.285384
as.numeric(sf::st_length(sf::st_boundary(pll)))
#> [1] 129.285384
terra::perim(terra::vect(pll))
#> [1] 129.285384

## area
as.numeric(sf::st_area(pll))
#> [1] 1050.2426
terra::expanse(terra::vect(pll), unit = "m")
#> [1] 1050.2426

## geographiclib reference
geographiclib::polygon_area(ll)
#> $area
#> [1] -1050.2426
#> 
#> $perimeter
#> [1] 129.285384
#> 
#> $n
#> [1] 11
```

All tools agree on the ellipsoidal (Karney) answer.

## Scenario 4: longlat, s2 on

``` r
sf::sf_use_s2(TRUE)
#> Spherical geometry (s2) switched on

## perimeter
as.numeric(sf::st_perimeter(pll))
#> [1] 129.09815
as.numeric(sf::st_length(sf::st_boundary(pll)))
#> [1] 129.09815
terra::perim(terra::vect(pll))
#> [1] 129.285384

## area
as.numeric(sf::st_area(pll))
#> [1] 1047.02612
terra::expanse(terra::vect(pll), unit = "m")
#> [1] 1050.2426

## geographiclib reference (unaffected by sf_use_s2)
geographiclib::polygon_area(ll)
#> $area
#> [1] -1050.2426
#> 
#> $perimeter
#> [1] 129.285384
#> 
#> $n
#> [1] 11

sf::sf_use_s2(FALSE)  ## restore
#> Spherical geometry (s2) switched off
```

sf gives the spherical answer (s2 uses radius 6,371,010 m, zero
flattening). terra and geographiclib are unaffected by `sf_use_s2()` and
return the ellipsoidal answer throughout.

## Summary tables

### Perimeter (m)

| scenario              |  sf 1.0-21 | sf \>= 1.0-22 |        terra | geographiclib |
|-----------------------|-----------:|--------------:|-------------:|--------------:|
| projected (EPSG:2154) | 129.248935 |    129.248935 | 129.248935 † |             — |
| NA crs                | 129.248935 |    129.248935 | 129.248935 ‡ |             — |
| longlat, s2 off       | 129.285384 |    129.285384 |   129.285384 |    129.285384 |
| longlat, s2 on        | ★129.09815 |    129.285384 |   129.285384 |    129.285384 |

### Area (m²)

| scenario              | sf 1.0-21 | sf \>= 1.0-22 |      terra | geographiclib |
|-----------------------|----------:|--------------:|-----------:|--------------:|
| projected (EPSG:2154) |  1049.651 |      1049.651 | 1050.243 † |             — |
| NA crs                |  1049.651 |      1049.651 | 1049.651 ‡ |             — |
| longlat, s2 off       |  1050.243 |      1050.243 |   1050.243 |      1050.243 |
| longlat, s2 on        |  1047.026 |      1047.026 |   1050.243 |      1050.243 |

† `terra::perim` and `terra::expanse` are inconsistent for projected
CRS: `expanse` reprojects internally and returns the ellipsoidal answer;
`perim` trusts the projected coordinates and returns planar. No warning.

‡ terra warns on NA CRS; sf is silent.

★ fixed in sf 1.0-22 (#2541): `st_perimeter()` now uses ellipsoidal
computation when `sf_use_s2()` is FALSE.

## The inconsistencies

**1. terra::expanse vs terra::perim (projected CRS)** `expanse`
reprojects to longlat internally and applies Karney for any known CRS.
`perim` does not — it returns planar distance for projected inputs and
only switches to Karney for longlat. This asymmetry presents a cryptic
potential gotch for users; `expanse` has the more defensible design as
terra does generally.

**2. sf projected CRS: no ellipsoidal awareness for area**
`sf::st_area()` on a projected polygon returns the planar shoelace
result with no warning. It does not reproject. The answer is “correct in
the map” but not on the Earth. `terra::expanse` does the extra work
silently.

**3. sf NA CRS: silent vs terra’s warning** Both return planar results
with no CRS. terra warns; sf does not.

**4. sf \< 1.0-22: st_perimeter ignored sf_use_s2()** With longlat input
and `sf_use_s2(FALSE)`, `st_perimeter()` still dispatched through s2
giving the spherical answer, while `st_length(st_boundary())` correctly
gave Karney. Fixed in sf 1.0-22 (#2541).

## What to use

For consistent ellipsoidal results across all CRS inputs:
`terra::expanse()` for area,
`geodist::geodist(..., measure = "geodesic")` or `geographiclib` for
perimeter/length. Note that `terra::perim()` requires longlat input to
give the ellipsoidal answer.

If you use sf: transform to longlat and set `sf_use_s2(FALSE)`. Both
`st_area()` and `st_length(st_boundary())` then give Karney results.
Keep in mind this is a global option — set it deliberately and restore
it.

There are other functions in the families of sf and terra for distance
calculations (i.e. see package {lwgeom} and {geosphere}) but this
article is motivated by the problematic framing users face around
expectations and results with very widely used functions.

If you want truly xy-in-map only calculations the only really reliable
way is to set crs to NA, this was established by sf early in its history
as “good practice” and unfortunately is a clear conclusion from the
behaviour we see here. Having functions that do clearly what they seem
named to do would be preferable, but as it is users have to navigate
these vagaries to be sure of what they are getting. These same
principles appy to buffering and nearest-calcuations but we will not
explore those implications here besides to point out one example:

``` r
Warning message:
In st_voronoi.sfc(st_geometry(x), st_sfc(envelope), dTolerance,  :
  st_voronoi does not correctly triangulate longitude/latitude data
```

When seeing warnings like this you can wonder “what does correctly” mean
here? As we’ve seen there is more than one version of “correct” because
that depends on what you intend to do and purpose of your task. A
function should simply do what it advertises and (ideally) be consistent
within its own context. Declarations of what is correct without
significantly more context are specious, at best.

## Session info

``` r
sessioninfo::session_info()
#> ─ Session info ────────────────────────────────────────────────────────────────────────────────
#>  setting  value
#>  version  R version 4.5.2 (2025-10-31)
#>  os       Ubuntu 22.04.5 LTS
#>  system   x86_64, linux-gnu
#>  ui       RStudio
#>  language (EN)
#>  collate  en_AU.UTF-8
#>  ctype    en_AU.UTF-8
#>  tz       Etc/UTC
#>  date     2026-03-05
#>  rstudio  2025.05.0+496 Mariposa Orchid (server)
#>  pandoc   3.4 @ /usr/lib/rstudio-server/bin/quarto/bin/tools/x86_64/ (via rmarkdown)
#> 
#> ─ Packages ────────────────────────────────────────────────────────────────────────────────────
#>  package       * version    date (UTC) lib source
#>  bslib           0.9.0      2025-01-30 [2] CRAN (R 4.5.0)
#>  cachem          1.1.0      2024-05-16 [2] CRAN (R 4.4.0)
#>  callr           3.7.6      2024-03-25 [2] CRAN (R 4.3.3)
#>  class           7.3-23     2025-01-01 [4] CRAN (R 4.4.2)
#>  classInt        0.4-11     2025-01-08 [2] CRAN (R 4.5.0)
#>  cli             3.6.5      2025-04-23 [1] CRAN (R 4.5.2)
#>  codetools       0.2-19     2023-02-01 [4] CRAN (R 4.2.2)
#>  crayon          1.5.3      2024-06-20 [2] CRAN (R 4.4.1)
#>  curl            7.0.0      2025-08-19 [2] CRAN (R 4.5.1)
#>  DBI             1.2.3      2024-06-02 [2] CRAN (R 4.4.1)
#>  desc            1.4.3      2023-12-10 [2] CRAN (R 4.3.2)
#>  devtools        2.4.5      2022-10-11 [2] CRAN (R 4.3.2)
#>  digest          0.6.39     2025-11-19 [2] CRAN (R 4.5.1)
#>  downlit         0.4.3      2023-06-29 [2] CRAN (R 4.3.2)
#>  e1071           1.7-17     2025-12-18 [2] CRAN (R 4.5.1)
#>  ellipsis        0.3.2      2021-04-29 [2] CRAN (R 4.3.2)
#>  evaluate        1.0.5      2025-08-27 [2] CRAN (R 4.5.1)
#>  fansi           1.0.6      2023-12-08 [2] CRAN (R 4.3.2)
#>  fastmap         1.2.0      2024-05-15 [2] CRAN (R 4.4.0)
#>  fs              1.6.6      2025-04-12 [2] CRAN (R 4.5.0)
#>  geographiclib * 0.4.9001   2026-02-27 [1] local
#>  gh              1.4.0      2023-02-22 [2] CRAN (R 4.3.2)
#>  gitcreds        0.1.2      2022-09-08 [2] CRAN (R 4.3.2)
#>  glue            1.8.0      2024-09-30 [1] CRAN (R 4.5.2)
#>  htmltools       0.5.9      2025-12-04 [1] CRAN (R 4.5.1)
#>  htmlwidgets     1.6.4      2023-12-06 [2] CRAN (R 4.3.2)
#>  httpuv          1.6.16     2025-04-16 [2] CRAN (R 4.5.1)
#>  httr            1.4.7      2023-08-15 [2] CRAN (R 4.3.2)
#>  httr2           1.2.2      2025-12-08 [2] CRAN (R 4.5.1)
#>  jquerylib       0.1.4      2021-04-26 [2] CRAN (R 4.3.2)
#>  jsonlite        2.0.0      2025-03-27 [2] CRAN (R 4.5.0)
#>  KernSmooth      2.23-26    2025-01-01 [4] CRAN (R 4.4.2)
#>  knitr           1.51       2025-12-20 [1] CRAN (R 4.5.1)
#>  later           1.4.4      2025-08-27 [2] CRAN (R 4.5.1)
#>  lifecycle       1.0.5      2026-01-08 [1] CRAN (R 4.5.1)
#>  lwgeom          0.2-14     2024-02-21 [2] CRAN (R 4.5.1)
#>  magrittr        2.0.4      2025-09-12 [2] CRAN (R 4.5.1)
#>  maps            3.4.1.1    2023-11-03 [2] CRAN (R 4.3.2)
#>  memoise         2.0.1      2021-11-26 [2] CRAN (R 4.3.2)
#>  mime            0.13       2025-03-17 [2] CRAN (R 4.5.0)
#>  miniUI          0.1.1.1    2018-05-18 [2] CRAN (R 4.3.2)
#>  otel            0.2.0      2025-08-29 [2] CRAN (R 4.5.1)
#>  pillar          1.11.1     2025-09-17 [2] CRAN (R 4.5.1)
#>  pkgbuild        1.4.8      2025-05-26 [2] CRAN (R 4.5.0)
#>  pkgconfig       2.0.3      2019-09-22 [2] CRAN (R 4.3.2)
#>  pkgdown         2.0.7      2022-12-14 [2] CRAN (R 4.3.2)
#>  pkgload         1.4.0      2024-06-28 [2] CRAN (R 4.5.0)
#>  processx        3.8.6      2025-02-21 [2] CRAN (R 4.5.0)
#>  profvis         0.3.8      2023-05-02 [2] CRAN (R 4.3.2)
#>  promises        1.5.0      2025-11-01 [2] CRAN (R 4.5.1)
#>  proxy           0.4-29     2025-12-29 [2] CRAN (R 4.5.1)
#>  ps              1.9.1      2025-04-12 [2] CRAN (R 4.5.0)
#>  purrr           1.2.1      2026-01-09 [2] CRAN (R 4.5.1)
#>  R6              2.6.1      2025-02-15 [2] CRAN (R 4.4.2)
#>  ragg            1.4.0      2025-04-10 [2] CRAN (R 4.5.1)
#>  rappdirs        0.3.4      2026-01-17 [2] CRAN (R 4.5.1)
#>  Rcpp            1.1.1      2026-01-10 [2] CRAN (R 4.5.1)
#>  remotes         2.5.0      2024-03-17 [2] CRAN (R 4.4.2)
#>  rlang           1.1.7      2026-01-09 [2] CRAN (R 4.5.1)
#>  rmarkdown       2.30       2025-09-28 [1] CRAN (R 4.5.1)
#>  rprojroot       2.1.1      2025-08-26 [2] CRAN (R 4.5.1)
#>  rstudioapi      0.18.0     2026-01-16 [1] CRAN (R 4.5.2)
#>  s2              1.1.9      2025-05-23 [2] CRAN (R 4.5.0)
#>  sass            0.4.10     2025-04-11 [2] CRAN (R 4.5.0)
#>  sessioninfo     1.2.2      2021-12-06 [2] CRAN (R 4.3.2)
#>  sf            * 1.0-25     2026-02-12 [1] local
#>  shiny           1.11.1     2025-07-03 [2] CRAN (R 4.5.1)
#>  stringi         1.8.7      2025-03-27 [2] CRAN (R 4.5.1)
#>  stringr         1.6.0      2025-11-04 [2] CRAN (R 4.5.1)
#>  systemfonts     1.2.3      2025-04-30 [2] CRAN (R 4.5.1)
#>  terra         * 1.8-97     2026-02-12 [1] local
#>  textshaping     0.3.7      2023-10-09 [2] CRAN (R 4.3.2)
#>  tibble          3.3.1      2026-01-11 [2] CRAN (R 4.5.1)
#>  units           1.0-0      2025-10-09 [2] CRAN (R 4.5.2)
#>  urlchecker      1.0.1      2021-11-30 [2] CRAN (R 4.3.2)
#>  usethis         2.2.2      2023-07-06 [2] CRAN (R 4.3.2)
#>  vctrs           0.7.1      2026-01-23 [2] CRAN (R 4.5.2)
#>  whisker         0.4.1      2022-12-05 [2] CRAN (R 4.3.2)
#>  withr           3.0.2      2024-10-28 [1] CRAN (R 4.5.2)
#>  wk              0.9.4.9000 2026-01-06 [2] Github (paleolimbot/wk@c4c68b1)
#>  xfun            0.55       2025-12-16 [1] CRAN (R 4.5.1)
#>  xml2            1.5.2      2026-01-17 [2] CRAN (R 4.5.1)
#>  xtable          1.8-4      2019-04-21 [2] CRAN (R 4.3.2)
#>  yaml            2.3.12     2025-12-10 [1] CRAN (R 4.5.1)
#> 
#>  [1] /perm_storage/home/mdsumner/R/x86_64-pc-linux-gnu-library/4.5
#>  [2] /usr/local/lib/R/site-library
#>  [3] /usr/lib/R/site-library
#>  [4] /usr/lib/R/library
#> 
#> ───────────────────────────────────────────────────────────────────────────────────────────────
```

------------------------------------------------------------------------

*Code from these gists:*

- [correct_area.md](https://gist.github.com/mdsumner/6caeefaeb5200ddf5e77d2aeced3bebd)
  — area comparison across projections and engines (2023)
- [area_and_crs.md](https://gist.github.com/mdsumner/5c52e770d822bc4ac183e7460cb2b4fc)
  — area with Mercator distortion (2024)
- [real_dist.md](https://gist.github.com/mdsumner/5daedfcbee851ca31a7aa9006dbf74cf)
  — perimeter, three numbers, R-sig-geo May 2025
