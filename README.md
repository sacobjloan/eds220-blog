# Palisades and Eaton fires analysis using remotely sensed data

## About

In this repository is a .ipynb file used to create a blog post discussing the uses of false color imagery to better visualize the Eaton and Palisades fires burn scars, and an analysis of land use categories found within the Eaton Fire perimeter.

## Repository Structure 

```
eds220-final
│   README.md
│   index.ipynb
│   .gitignore

```

## Data

In order to perform this analysis we need a variety of data types, including:

* A categorical raster describing land use in the US south-west
* Perimeter polygons for Eaton and Palisades 2025 fires
* California state boundary 
* Landsat 8 imagery of the  Los Angeles area with Red, Green, Blue, Near Infrared, and Short-wave Infrared bands. Taken on 2025-02-23

[All data sources, other than the categorical raster describing land use (sourced through Microsoft Planetary Computer STAC), can be found here.](https://drive.google.com/drive/folders/1KHk0H-kFqrbLDuc7bQhMWVCpUxTvmZbh)


## References

[1] Cal Fire, "Top 20 Deadliest California Wildfires" (PDF). October 9, 2025. https://34c031f8-c9fd-4018-8c5a-4159cdff6b0d-cdn-endpoint.azureedge.net/-/media/calfire-website/our-impact/fire-statistics/top-20-deadliest-ca-wildfires.pdf?rev=0d4612ff0cb447fb827fa0ac6c309d3d&hash=34718653A215C315C5E3CB5BB6A4E550

[2] Cal Fire, "Top 20 Most Destructive California Wildfires" (PDF). October 9, 2025. https://34c031f8-c9fd-4018-8c5a-4159cdff6b0d-cdn-endpoint.azureedge.net/-/media/calfire-website/our-impact/fire-statistics/top-20-destructive-ca-wildfires.pdf?rev=737a1073f76947b4a3bfb960b19f44c7&hash=7CA02D30D9BF46A32D5D98BD108BA26A

[3] Neuman, S. (2025, January 8). What are the Santa Ana winds, and how are they impacting the la wildfires?. NPR. https://www.npr.org/2025/01/08/nx-s1-5252535/palisades-fire-california-los-angeles-santa-ana-winds 

[4] Impact Observatory, Microsoft, and Esri, “10m Annual Land Use Land Cover (9-class) V2,” Microsoft Planetary Computer. 2023. Available: https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02. [Accessed: Nov. 21, 2026]

[5] Los Angeles County. (2025). Palisades and Eaton dissolved fire perimeters (2025). Arcgis.Com.[Dataset] https://egis-lacounty.hub.arcgis.com/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about. [Accessed: Nov 20, 2026]

[6] U.S. Census Bureau, “TIGER/Line Shapefiles: States (2016).” U.S. Census Bureau, 2016. Available: https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2016.html. [Accessed: Oct. 21, 2026]

[7] Microsoft planetary computer. (2024). Microsoft.Com.[Dataset] https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2. [Accessed: Nov 20, 2026]

[8] C. Galaz García, EDS 220 - Working with Environmental Datasets, Course Notes. 2024. [Online]. Available: https://meds-eds-220.github.io/MEDS-eds-220-course/book/preface.html