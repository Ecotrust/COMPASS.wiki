# Pulling Data from ArcGIS

## The Problem
Currently OL2 Does not pull non-image (i.e. Vector/JSON ) data from ArcGIS Server. [OL3 can do this](http://openlayers.org/en/v3.5.0/examples/vector-esri.html) but is not supported by Marine Planner.

## The Pieces

### [ArcGIS FeatureService](http://resources.arcgis.com/en/help/arcgis-rest-api/index.html#/Feature_Service/02r3000000z2000000/)

### [OL2 Layers](http://dev.openlayers.org/releases/OpenLayers-2.13.1/doc/apidocs/files/OpenLayers/Layer-js.html)
* [ArcGIS93Rest](http://dev.openlayers.org/releases/OpenLayers-2.13.1/doc/apidocs/files/OpenLayers/Layer/ArcGIS93Rest-js.html)
  * Assumes image type - attempts to copy/hack into an ArcVector layer have thus far been futile
* ArcGISCache.js & ArcIMS
  * Both assume images, and don't sound promising anyway
* [Vector](http://dev.openlayers.org/docs/files/OpenLayers/Layer/Vector-js.html)
  * ??? 

### OL2 Formats
* [GeoJSON](http://dev.openlayers.org/releases/OpenLayers-2.7/doc/apidocs/files/OpenLayers/Format/GeoJSON-js.html)
  * Does not properly handle ESRIGeoJSON
* [EsriGeoJSON](http://trac.osgeo.org/openlayers/raw-attachment/ticket/3661/EsriGeoJSON.js)
  * Not standard, but may do the trick
  * [Found here](http://trac.osgeo.org/openlayers/ticket/3661#no1)

### OL3 Layers
* [Vector](http://openlayers.org/en/v3.5.0/apidoc/ol.layer.Vector.html)

### OL3 Formats
* [EsriJSON](http://openlayers.org/en/v3.5.0/apidoc/ol.format.EsriJSON.html)

### Marine Planner/OL connections
*

## The Decision Options

### 1. Update Marine Planner to use OL3
* Pros:
  * [Working Example](http://openlayers.org/en/v3.5.0/examples/vector-esri.html)
* Cons:
  * Potential for massive amounts of rework
  * Large amount of risk
* Estimate: 3-5 weeks

### 2. Create Custom OL2 Layer Type
* Pros:
  * Fits current model and assumptions
* Cons:
  * More difficult to deploy
* Estimate: 3-5 days

### 3. Query ArcGIS server on click
* Pros:
  * Avoids pulling vector data all together
* Cons:
  * Likely slower performance
  * Likely more difficult to include report definition
* Estimate: 3-5 days

NOTE: All estimates do not count time for defining queries/reports.