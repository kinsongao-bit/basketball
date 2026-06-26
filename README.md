# Basketball Quarto site

This Quarto website shows a calendar heatmap of the number of games per day using `Games.csv`.

Prerequisites (R)

- R (4.x) and Quarto installed
- Install required R packages:

```r
install.packages(c('readr','dplyr','lubridate','plotly','viridis', 'viridisLite'))
```

Render locally:

```
quarto render
quarto preview  # optional, serves _site locally
```

Open `_site/index.html` after rendering.
