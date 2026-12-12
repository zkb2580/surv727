# NYC filming permits by borough and month, 2024

Kebo Zhao · SURV727 Final Project

How did the volume and mix of filming permits vary across New York City in 2024? This analysis groups the 60 borough-months by monthly permit count and the shares of television, film, and commercial permits. It uses K-means and compares 2 through 8 clusters by mean silhouette width.

## Reproduce the report

Download the `Final_Project` folder. Keep these two files together.

- `SURV727_Filming_Permits.qmd` contains the report, analysis code, and borough outlines used in Figure 2.
- `NYC_Filming_Permits_Borough_Month_2024.csv` contains the 60 borough-month summaries calculated from 4,966 shooting permits.

The report was tested on macOS (Apple silicon) with R 4.6.1 and Quarto 1.9.38. Quarto renders the PDF with Typst.

1. Install [R](https://cran.r-project.org/) and [Quarto](https://quarto.org/docs/get-started/).
2. In the R console, install the packages once.

   ```r
   install.packages(c(
     "dplyr", "ggplot2", "cluster", "gridExtra", "scales",
     "ragg", "knitr", "rmarkdown", "jsonlite"
   ))
   ```

3. Open a terminal in `Final_Project` and run the following command. In RStudio, you can also open the QMD and click **Render**.

   ```bash
   quarto render SURV727_Filming_Permits.qmd
   ```

The default render runs offline after installation. It reads the included CSV and writes `SURV727_Filming_Permits.pdf` beside the QMD.

## Check the results

The selected solution has two clusters with a mean silhouette width of 0.580. Seven borough-months fall in the film-heavy cluster and 53 in the TV-led cluster. The labels describe group averages.

| Output in `results/` | Contents |
| --- | --- |
| `Borough_Month_Cluster_Labels.csv` | The 60 observations and their cluster assignments |
| `Table_1_Cluster_Profiles.csv` | Cluster sizes, mean permit counts, and mean category shares |
| `Figure_1_Production_Mix.png` | Distributions of permit counts and category shares |
| `Figure_2_Borough_Month.png` | January and July maps and a grid of monthly counts for all five boroughs |

## Data and software

The CSV summarizes [NYC Open Data Film Permits](https://data.cityofnewyork.us/d/tg4x-b46p), retrieved December 8, 2026. Records are grouped by borough and month of scheduled start. Each monthly share uses all shooting permits in that borough-month as its denominator.

The optional `verify-permit-sample` chunk contains the Socrata API query and record checks. To check the live data, set `#| eval: true` in that chunk and render a copy of the QMD with internet access. The city may revise records, so a live query can produce different counts and trigger the checks against the original sample.

Tested package versions were dplyr 1.2.1, ggplot2 4.0.3, cluster 2.1.8.2, gridExtra 2.3.1, scales 1.4.0, ragg 1.5.2, knitr 1.52, rmarkdown 2.32, and jsonlite 2.0.0. The grid package ships with R.
