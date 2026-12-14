<div align="center">

# IMDb Top 250 Movies Dashboard

**An interactive Power BI exploration of movie ratings, release decades, and ranked titles.**

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=111111)
![DAX](https://img.shields.io/badge/DAX-Measures-6C63FF?style=for-the-badge)
![License](https://img.shields.io/github/license/Sohila-Khaled-Abbas/IMDB-Top250-Movies-Dashboard?style=for-the-badge)

[Open the PBIX](src/IMDB_Top250.pbix) · [Dashboard screenshots](images/) · [Source chart](https://www.imdb.com/chart/top/)

</div>

---

## Overview

This project uses Power BI to explore the IMDb Top 250 chart. It focuses on how highly rated films are distributed across release decades and rating bands, while providing a compact ranked view of the titles included in the report.

The dashboard is a snapshot-based analytical project. The IMDb chart can change over time, so results depend on the dataset version used when the report was prepared.

## What the report explores

| View | Purpose |
| --- | --- |
| Average rating by decade | Compare the average IMDb rating across release periods |
| Decade and rating bands | Examine how titles are distributed across rating ranges |
| Top-rated titles | Highlight highly rated films in the report dataset |
| Detail view | Explore movie-level information and supporting context |

## Measures and modeling

The report includes DAX calculations for average rating, movie counts, decade grouping, rating bands, and conditional formatting. These measures support comparisons and visual emphasis inside the report.

## Repository contents

| Path | Description |
| --- | --- |
| src/IMDB_Top250.pbix | Power BI report |
| images/ | Dashboard screenshots and visual assets |
| docs/ | Supporting project material |
| LICENSE | License information |

The source dataset is not committed as a separate CSV in the repository. The report should therefore be treated as a prepared project snapshot rather than a live connection to IMDb.

## Open the dashboard

1. Clone the repository from GitHub.
2. Open the Power BI report in Power BI Desktop.
3. Review the report pages and inspect the DAX measures in the model.

## Data source

The project references the IMDb Top 250 chart. IMDb rankings and ratings are subject to change. This repository does not claim to provide a continuously refreshed or official IMDb dataset.

## License

See the LICENSE file for the repository's license terms.
