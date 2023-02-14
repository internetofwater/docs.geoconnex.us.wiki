Some JSON-LD below, based on https://data.usbr.gov/location/351

***



## Basic spec
First, a basic spec that includes:

* Basic descriptives like name, description, provider, identifier, general `@type` and HY_features type.
* an `schema:about` link to a reference feature
* geosparql and `schema:geo` coordinates.

```json
   "@context": [
      {
         "schema": "https://schema.org/",
         "id": "@id",
         "type": "@type",
         "gsp": "http://www.opengis.net/ont/geosparql#",
         "sosa": "http://www.w3.org/ns/sosa/",
         "ssn": "http://www.w3.org/ns/ssn/",
         "data": "sosa:isFeatureOfInterestOf",
         "provider": "schema:provider",
         "hyf": "https://www.opengis.net/def/schema/hy_features/hyf/"
      }
   ],
   "type": [
      "schema:Place",
      "sosa:FeatureOfInterest",
      "hyf:HY_HydrometricFeature",
      "hyf:HY_HydroLocation"
   ],
   "hyf:HY_HydroLocationType": "dam",
   "id": "https://geoconnex.us/usbr/rise/locations/351",
   "schema:provider": "https://rise.usbr.gov",
   "schema:name": "Lake Granby and Dam",
   "schema:description": "Lake Granby and Dam",
   "schema:about": {
      "@id": "https://geoconnex.us/ref/dams/1075196"
   },
"geosparql:hasGeometry": {
      "@type": "http://www.opengis.net/ont/sf#Point",
      "geosparql:asWKT": {
         "@type": "http://www.opengis.net/ont/geosparql#wktLiteral",
         "@value": "POINT Z (-105.8711 40.182 8290)"
      }
   },
   "schema:geo": {
      "@type": "schema:GeoCoordinates",
      "schema:longitude": -105.8711,
      "schema:latitude": 40.182,
      "schema:elevation": "8290 ft"
   }
}
```

## More detailed spec
It has:

* Basic descriptives like name, description, provider, identifier, general `@type` and HY_features type.
* an `schema:about` link to a reference feature
* `sosa:isFeatureOfInterestOf` relations to blank nodes for observation collections, which have `schema:url` links to API calls and various sosa/ssn markup describing observedproperty,  period of record, sensor, units.
* HY_Features-based hydro addresses
* geosparql and `schema:geo` coordinates.

```json
   "@context": [
      {
         "schema": "https://schema.org/",
         "id": "@id",
         "type": "@type",
         "geosparql": "http://www.opengis.net/ont/geosparql#"
      },
      {
         "sosa": "http://www.w3.org/ns/sosa/",
         "ssn": "http://www.w3.org/ns/ssn/",
         "data": "sosa:isFeatureOfInterestOf",
         "provider": "schema:provider",
         "hyf": "https://www.opengis.net/def/schema/hy_features/hyf/"
      }
   ],
   "type": [
      "schema:Place",
      "sosa:FeatureOfInterest",
      "hyf:HY_HydrometricFeature",
      "hyf:HY_HydroLocation"
   ],
   "hyf:HY_HydroLocationType": "dam",
   "id": "https://geoconnex.us/usbr/rise/locations/351",
   "schema:provider": "https://rise.usbr.gov",
   "schema:name": "Lake Granby and Dam",
   "schema:description": "Lake Granby and Dam",
   "schema:about": {
      "@id": "https://geoconnex.us/ref/dams/1075196"
   },
   "data": [
      {
         "@type": "sosa:ObservationCollection",
         "schema:name": "Lake Granby and Dam Daily Lake/Reservoir Storage-af Time Series Data",
         "sosa:observedProperty": {
            "@id": "http://vocabulary.odm2.org/variablename/reservoirStorage/",
            "name": "Lake/Reservoir Storage"
         },
         "sosa:madeBySensor": {
            "@type": "reservoir storage tower",
            "name": "Lake Granby and Dam"
         },
         "schema:url": "https://data.usbr.gov/catalog/2321/item/383",
         "phenomenonTime": "1953-10-01T14:00:00-05:00/2023-02-01T15:00:00-05:00",
         "timeStep": "daily",
         "unitOfMeasurement": "http://qudt.org/vocab/unit/AC-FT"
      },
      {
         "@type": "sosa:ObservationCollection",
         "schema:name": "Lake Granby and Dam Daily Lake/Reservoir Release - Total-cfs Time Series Dat",
         "sosa:observedProperty": {
            "@id": "http://vocabulary.odm2.org/variablename/streamflow/",
            "name": "Lake/Reservoir Outflow"
         },
         "sosa:madeBySensor": {
            "@type": "reservoir storage tower",
            "name": "Lake Granby and Dam"
         },
         "schema:url": "https://data.usbr.gov/catalog/2321/item/386",
         "phenomenonTime": "1985-10-01T15:00:00-05:00/2022-10-03T15:00:00-05:00",
         "timeStep": "daily",
         "unitOfMeasurement": "https://qudt.org/vocab/unit/FT3-PER-SEC"
      }
   ],
   "hyf:referencedPosition": [
      {
         "hyf:HY_IndirectPosition": {
            "hyf:distanceExpression": {
               "hyf:HY_DistanceFromReferent": {
                  "hyf:interpolative": 31.7648
               }
            },
            "hyf:distanceDescription": {
               "hyf:HY_DistanceDescription": "upstream"
            },
            "hyf:linearElement": "https://geoconnex.us/nhdplusv2/reachcode/10190004000014"
         }
      },
      {
         "hyf:HY_IndirectPosition": {
            "hyf:linearElement": "https://geoconnex.us/ref/mainstems/461532"
         }
      }
   ],
   "geosparql:hasGeometry": {
      "@type": "http://www.opengis.net/ont/sf#Point",
      "geosparql:asWKT": {
         "@type": "http://www.opengis.net/ont/geosparql#wktLiteral",
         "@value": "POINT Z (-105.8711 40.182 8290)"
      }
   },
   "schema:geo": {
      "@type": "schema:GeoCoordinates",
      "schema:longitude": -105.8711,
      "schema:latitude": 40.182,
      "schema:elevation": "8290 ft"
   }
}
```