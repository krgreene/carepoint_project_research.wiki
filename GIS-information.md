## What are vector tile layers and why are they used?

In Geographic Information Systems (GIS), spatial features are natural and artificial features of the earth.  Geospatial data, which refers to the location and characteristics of spatial features, is represented using vector or raster models. Features which have definite boundaries and position, such as roads and buildings are represented using the vector model which incorporates points, lines and polygons. The shape and location of features are stored as points with x, y coordinates. In contrast, continuous features such as elevation or temperature are better represented using raster models which represent data as cells in a grid. Raster models can also be used to create a satellite imagery layer.

Similar to vector graphics, vector tiles are a mathematical representation of an image, and as such, can be stretched without distortion in image quality. This is important in presenting the map at different zoom levels. Vector tiles are dynamically rendered on the client to display the requested map. Since the files are generally small, maps can be rendered quickly on clients and utilize less bandwidth when transferred over the network. They contain geometry (location and shape) and metadata which convey information on the visible map, such as place names. The tiles also contain style data which allow the map to be rendered with different appearances such as dark or coloured street maps and different font styles by the user. Vector tiles are an open standard used across a variety of open-source and proprietary GIS software packages.

Sources:

Introduction to Geographic Information Systems (Chang), 9th Edition

https://enterprise.arcgis.com/en/portal/10.4/use/vector-tile-layers.htm

https://docs.mapbox.com/vector-tiles/reference/

https://www.maptiler.com/news/2019/02/what-are-vector-tiles-and-why-you-should-care/



## The different GPS coordinate systems and how they refer to each other including WGS83 and EPSG21292.

Coordinate reference systems (CRS), also referred to as spatial reference systems (SRS), are used to specify position on the earth’s surface. Each coordinate system is based on a particular datum which is the mathematical model of the earth. In mapping several coordinate systems are used such as NAD27, NAD83 and WGS84. The latitude-longitude position given from one datum does not represent the same position on the ground because of the shift introduced by each datum. In other words, map layers represented by different datums do not align spatially. Therefore, to incorporate data from different SRS, a transformation must be performed. The Geospatial Data Abstraction Library (GDAL) contains tools for performing such transformations.

NAD27 and NAD83 are the datums used in North America, with NAD83 being the most current version. NAD83 was last updated in 2011. The Global Positioning System (GPS) makes use of WGS84 which is applicable to the whole earth. Several CRS exist, many of which can be referenced through the European Petroleum Survey Group (EPSG) registry along with the necessary transformations. Each CRS/SRS within EPSG is uniquely identified by a numeric value or Spatial Reference Identifier (SRID). EPSG 21292 is the SRID of the current SRS for Barbados which was revised in 1999.

Sources:

https://gisgeography.com/geodetic-datums-nad27-nad83-wgs84/

https://www.maptools.com/tutorials/map_datum

https://www.icsm.gov.au/education/fundamentals-mapping/datums/datums-explained-more-detail

https://spatialreference.org/ref/epsg/21292/

https://datacarpentry.org/organization-geospatial/03-crs/index.html

http://gis.humboldt.edu/OLM/Lessons/GIS/03%20Projections/IntroductionToCoordinateSystems1.html


## Differences between PostGIS and MySQL GIS libraries.

PostgreSQL and MySQL are both open-source database packages with support for spatial data and functions. While MySQL has built-in support, PostgreSQL uses the PostGIS extension to enable spatial functionality, i.e. data types, indexes and functions to manipulate spatial data. PostGIS contains more spatial data types and functions than MySQL.

In PostGIS, the axis order for spatial coordinates is (longitude, latitude). However, coordinates entered as (latitude, longitude) can be flipped. In contrast, MySQL uses the default axis order of the specified SRS. Arguments can also be given to specify the axis order.

PostGIS is compliant with the Open Geospatial Consortium (OGC) Simple Features for SQL Specification - Types and Functions. MySQL partially implements the OGC standard.

MySQL supports the standard WKT and WKB geometry formats along with an Internal Geometry Storage Format. PostGIS adds the EWKT and EWKB formats which include an SRID field. In addition, PostGIS supports several other formats such as GeoJSON and KML.

Sources:

https://postgis.net/2013/08/18/tip_lon_lat/

https://dev.mysql.com/doc/refman/8.0/en/gis-format-conversion-functions.html

https://dev.mysql.com/doc/refman/8.0/en/

http://postgis.net/docs/manual-3.0/reference.html



