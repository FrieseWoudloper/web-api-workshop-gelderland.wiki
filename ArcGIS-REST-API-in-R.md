Met de ArcGIS REST API is het eenvoudig om gegevens in te lezen in R voor verdere analyse en visualisatie.
De gegevens over grote daken in de Zonnewijzer service lees je bijvoorbeeld op de volgende manier in:

```
# install.packages("httr")
# install.packages("sf")
# install.packages("tmap")

library(httr)
library(sf)
library(tmap)

url <- parse_url("https://geoservices.zuid-holland.nl/arcgis/rest/services")
url$path <- paste(url$path, "Ruimte/Zonnewijzer/FeatureServer/3/query", sep = "/")
url$query <- list(where = "1=1",
                  outFields = "*",
                  returnGeometry = "true",
                  f = "geojson")
request <- build_url(url)

data <- st_read(request)
qtm(data)
```
Een uitgebreide beschrijving van hoe je de ArcGIS REST API gebruikt in R vind je in hoofdstuk 5 van [Spatial Analysis in R with Open Geodata](https://github.com/TWIAV/Spatial_Analysis_in_R_with_Open_Geodata)

