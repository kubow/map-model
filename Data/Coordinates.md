# Geographic Coordinates



# Geographic Coordinate systems

[Spatial Projection Systems Information](http://spatialreference.org/)
  
[Coordinate systems in EU/CZ](http://help.maptiler.org/coordinates/europe/cz)  

[Convert affine coordinates to lat/lng](https://gis.stackexchange.com/questions/8392/how-do-i-convert-affine-coordinates-to-lat-lng)



# System conversion

[Geographic coordinate conversion - Wikipedia](https://en.wikipedia.org/wiki/Geographic_coordinate_conversion)

## Krovak S-JTSK

S-JTSK is the Czech coordinate system  

Data without a stored CRS (e.g. MIKE+ models): see [Missing or wrong CRS](Process/MissingCRS.md).  



## Geoserver

  
S-JTSK has to be added to geoserver manually (Place the file epsg_override.properties to data geoserver/data/user_projections/ ).  
Then use EPSG 102067 .  
Definition: [https://epsg.io/102067](https://epsg.io/102067)  
  
[http://spatialreference.org/ref/sr-org/czech-s-jtsk-gis-esri102067/geoserver/](http://spatialreference.org/ref/sr-org/czech-s-jtsk-gis-esri102067/geoserver/)  
  
