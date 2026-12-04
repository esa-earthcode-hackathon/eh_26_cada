# CADA - Cross-domain Anntarctic Data Analysis

Combining the EarthCODE Polar datacubes with auxiliary data to conduct cross-domain data analysis in Antarctica. 

## Collaborators

| Name                | Role                |
|---------------------|---------------------|
| Karla Boxall        | Project Lead |
| Jacob Connolly      | Data cube generation|
| Frank Donachie      | Data sourcing and analysis|
| John Palmer         | Data sourcing and analysis|
| Ross Slater         | Data sourcing and analysis|
| Krasen Samardzhiev  | Helper |
| Justus Magin        | Helper |


## Planning
* Initial idea: "Create new Antarctic datacubes to compare relevant cross-domain variables such as basal melt rate and ocean temperature."
* Ideation Slide: [project_pitch](https://docs.google.com/presentation/d/1YY_xgImTKLvuyaqI8rzRuZGNLsR4glvML9RRwLpvFmk/edit?slide=id.h5997efffa88e0c33_5_10#slide=id.h5997efffa88e0c33_5_10)
* Slack channel: [eh26-cada](https://openscapes.slack.com/archives/C0CNHQ48THA)
* Final presentation: [project_presentation](https://docs.google.com/presentation/d/1VtM_ZNgDJUQZqzLbP0IQw1SAPzO3ZB-_9h8IOxrVkMQ/edit?slide=id.h53120034669e1b8a_0_732#slide=id.h53120034669e1b8a_0_732)

## Background
Floating ice fringes the majority of the Antarctic Ice Sheet and exerts a critical control on discharge into the ocean. Specifically, as these floating ice shelves thin and retreat, upstream land ice accelerates, which increases ice discharge into the ocean and contributes to sea level. Ice/ocean interactions are therefore essential for understanding the Antarctic Ice Sheet's contribution to sea level.

This project aims to investigate relationships among relevant cross-domain variables from the ice sheet/shelves and the ocean, such as basal melt rates and ocean temperature, to gain further insights into ice sheet change. 

As case study examples, we investigate a winter speed-up event on George VI Ice Shelf in 2016 (Boxall et al., 2024) and an increased basal melt rate event on Thwaites Ice Shelf in 2013 (Gourmelen et al., 2025) to investigate the role of cross-domain drivers in instigating/sustaining these events. 

## Goals
 1) Consolidate Antarctic data from the Polar/Ocean cubes and relevant auxiliary data into a single data cube.
 2) Explore cross-domain spatio-temporal patterns between relevant variables in specific regions of interest.

## Datasets
Antarctic Land Ice data cube  
Antarctic Sea Ice data cube  
Auxiliary data: 
* Snow wetness
* CareHEAT ocean temperature [data](https://sextant.ifremer.fr/geonetwork/srv/api/records/87a33c31-5930-4379-8cfa-0b29ceee9756/formatters/xsl-view)

## Results/Output
Analysis-ready data cubes, including land ice data, sea ice concentration, snow wetness and ocean temperature produced for George VI Ice Shelf and Thwaites Ice Shelf, and their surrounding ocean. 

Notebook for data cube generation for chosen area of interest provided in repository. 

## Lessons Learned
* Data access through existing data cubes is a streamlined process BUT limits analysis to a single domain (e.g. land ice or sea ice or localised (Med) ocean)
* Challenges with new data cube creation include: identification of suitable datasets, spatial and/or temporal coverage of available datasets
* Defining vector geometries for data extraction can be time consuming; potential for standard basin/ice shelf outlines to be provided alongside data cubes?

## References
Boxall, K., Christie, F.D., Willis, I.C., Wuite, J., Nagler, T. and Scheiblauer, S. (2024) Drivers of seasonal land‐ice‐flow variability in the Antarctic Peninsula. Journal of Geophysical Research: Earth Surface, 129(6), p.e2023JF007378.

Gourmelen, N., Jakob, L., Holland, P. R., Dutrieux, P., Goldberg, D., Bevan, S., ... & Malczyk, G. (2025). The influence of subglacial lake discharge on Thwaites Glacier ice-shelf melting and grounding-line retreat. Nature Communications, 16(1), 2272.
