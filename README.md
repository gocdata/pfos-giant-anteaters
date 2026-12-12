# pfos-giant-anteaters

Data and R code for:

> Oliveira-Carvalho, G.; Fujii, Y.; Barizon, R. R. M.; Torres, F. B. M.; Rosa, A. H.; Yogui, D. R.; Soresini, G.; Harada, K. H.; Kajiwara, N.; Kato, Y.; Perry, I.; Noonan, M. J.; Desbiez, A. L. J.; Kasper, D.; Torres, J. P. M.; Guida, Y. Isomer-Resolved Perfluorooctanesulfonate in Serum of Wild Giant Anteaters from a Major Sulfluramid-Use Region of Brazil. *Environ. Sci. Technol. Lett.* https://doi.org/10.1021/acs.estlett.6c01141

Corresponding author: Yago Guida (guidays@biof.ufrj.br).

Methods, variable definitions and the interpretation of every result are in the article and its Supporting Information.

## Contents

```
pfos_anteaters_analysis.Rmd   reproduces every number, table and figure of the article and SI
data/                         per-sample dataset (56 samples, 44 animals) and auxiliary tables;
                              column descriptions in data/data_dictionary.csv
output/tables/                Table 1 and SI tables (CSV)
output/figures/               Figures 1, S2, S4 and S5 (PNG and PDF)
output/pfos_anteaters_analysis.html   knitted report
package_citations.md          references for R and the packages
```

## How to run

R ≥ 4.3 (outputs produced with R 4.3.3). From the repository folder:

```r
install.packages(c("tidyverse", "patchwork", "glmmTMB", "lmerTest", "broom.mixed",
                   "vegan", "mgcv", "statmod", "geepack", "here", "rmarkdown"))
rmarkdown::render("pfos_anteaters_analysis.Rmd", output_dir = "output")
```

Or open the folder in RStudio and click *Knit*. The run takes about one minute. Package versions used: glmmTMB 1.1.8, lme4 1.1-35.1, lmerTest 3.1-3, vegan 2.6-4, mgcv 1.9-1, tidyverse 2.0.0 (full list at the end of the HTML report).

## Notes

- Concentrations are stored as ng g⁻¹ dry weight and converted to ng mL⁻¹ in the code (factor 0.1566; SI Section S4).
- Capture coordinates and the names of the properties (Property 1–13) are withheld at the request of the landholders.

## License and citation

Code: MIT (`LICENSE`). Data: CC BY 4.0 (`data/LICENSE`). Please cite the article when using either (`CITATION.cff`).
