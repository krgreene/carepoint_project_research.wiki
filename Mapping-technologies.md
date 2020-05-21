## Differences between using Mapbox, Leaflet and Google Maps APIs.

Both Mapbox and Leaflet are open source mapping solutions while Google Maps is proprietary. Both Leaflet and Mapbox are compatible with the free OpenStreetMap data sets. 

GoogleMaps features higher quality and more up-to-date satellite imagery for more of the earth's surface.

Mapbox is a less expensive alternative to Google maps, uses multiple data sources for imagery and supports custom tiles. Mapbox's location data is also frequently updated. Mapbox is built on Leaflet and features free API access.

Clustering is an essential feature when rendering a large number of points, reducing the amount rendered when zoomed out. Clustering provides performance and usability benefits. `Leaflet.markercluster` and several other libraries can be used to add clustering to Leaflet. Google Maps and Mapbox both feature built-in clustering.

Offline caching is only available in Mapbox as well as augmented reality maps.

Unlike Mapbox and Google Maps which are SaaS platforms, Leaflet is a free JavaScript library for mapping. It is performant and easy to use partly due to its lightweight design. All data, including tile layers, must be provided. There are hundreds of plugins available to offer extensibility such as routing, geocoding, data visualization and many others.

### Implementations in React Native
* Leaflet: `react-native-webview-leaflet` is not a well maintained library.
* Mapbox: `@react-native-mapbox-gl/maps` very good performance and offline caching but is maintained less than `react-native-maps`.
* GoogleMaps: `react-native-maps` is frequently updated and serves quality imagery but does not feature built-in clustering.

Sources: 

https://www.fieldin.com/react-native-a-quick-comparison-between-different-map-libraries/

https://yalantis.com/blog/mapbox-maps-ready-mobile-apps/

https://docs.mapbox.com/

https://maptimeboston.github.io/leaflet-intro/

https://github.com/Leaflet/Leaflet.markercluster

https://leafletjs.com/

https://developers.google.com/maps/documentation/


## How to deploy custom data sources on Leaflet

All data in Leaflet must be supplied from third-party or custom sources. Tile layers can be added from sources such as OpenStreetMaps and geographic datasets can be displayed by adding vector layers. Leaflet accepts the GeoJSON format for describing vector data such as Geometry(Point, LineString, Polygon, MultiPoint, MultiLineString, MultiPolygon and GeometryCollection), Feature (contains a Geometry object) and FeatureCollection (contain a list of Features). GeoJSON objects also contain meta-data. A FeatureCollection can contain multiple geometries.

A GeoJSON point FeatureCollection can be defined as follows:
```JavaScript
const geojsonFeatureCollection = {
    "type": "FeatureCollection",
    "features": [
        {
            "type": "Feature",
            "properties": {
                "name": "Playing field",
                "popupContent": "3Ws Cricket Ground"
            },
            "geometry": {
              "type": "Point",
              "coordinates": [-59.630754, 13.135710]
            }
        }
    ]
}
``` 
Multiple objects can be added to the features array. The collection can be added to the map with the code below. The `L.geoJSON()` function also has options that can be applied to the features in the collection, such as `filter`, `onEachFeature` and `pointToLayer`.
```JavaScript
L.geoJSON(geojsonFeatureCollection).addTo(map); 
```

Sources:

https://leafletjs.com/examples/geojson/

https://maptimeboston.github.io/leaflet-intro/

## The importance of open source mapping technologies for GIS

Open source software allows collaboration from a global body of developers, leading to innovation and better quality software. Support is also provided through communities formed around open source which include professionals and enthusiasts. The open source licensing allows supporting software packages to be built without the inhibitions of proprietary software. The number of tools available for the storage, processing and presentation of GIS data is largely a result of the open source community. Map layers also benefit from mashup data contributed by users. Open source GIS also allows students to learn GIS and experiment with the software without the high cost and trial periods associated with the major brands.

Sources:

https://www.researchgate.net/publication/282858368_Open_Source_GIS_A_Review

https://blog.maxar.com/earth-intelligence/2017/how-and-why-open-source-software-has-become-mainstream-for-gis

