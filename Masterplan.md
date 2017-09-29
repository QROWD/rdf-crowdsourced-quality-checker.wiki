Use case: Bike racks data quality checking:

* Extend LinkedGeoData mappings for bike racks information
  * https://github.com/GeoKnow/LinkedGeoData/blob/develop/linkedgeodata-core/src/main/resources/org/aksw/linkedgeodata/sql/Mappings.sql
  * http://wiki.openstreetmap.org/wiki/Tag:amenity%3Dbicycle_parking

(Actually LGD should get an auto mapper for non-mapped tags)

* Convert OSM data to RDF using LinkedGeoData docker tools + Geofabrik 

http://download.geofabrik.de/europe/italy/nord-est.html

* From the QROWD non-public dataset collection, pick out all bicycle datasets and perform RDF conversion - Datasets WP2.xls

* Interlink with Limes

* Create crowdsourcing tasks for validation

* Upload to pybossa instance

* Perform templating and add widgets for dynamic exploration
  * https://github.com/GeoKnow/Jassa-UI-Angular/tree/master/jassa-ui-angular-core

* Profit