Some JSON-LD below, based on https://data.usbr.gov/location/351

***



## Basic spec (eg for USBR RISE)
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
         "hyf": "https://www.opengis.net/def/schema/hy_features/hyf/",
         "ts_spacing": "https://odm2.github.io/ODM2/schemas/ODM2_Current/columns/ODM2Results_TimeSeriesResults_IntendedTimeSpacing"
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
"gsp:hasGeometry": {
      "@type": "http://www.opengis.net/ont/sf#Point",
      "gsp:asWKT": {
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

## More detailed spec (eg for NWIS monitoring location pages)
It has:

* Basic descriptives like name, description, provider, identifier, general `@type` and HY_features type.
* an `schema:about` link to a reference feature
* `sosa:isFeatureOfInterestOf` relations to blank nodes for observation collections, which have `schema:url` links to API calls and various sosa/ssn markup describing observedproperty,  period of record, sensor, units.
* HY_Features-based hydro addresses
* geosparql and `schema:geo` coordinates.

This example is based on https://waterdata.usgs.gov/monitoring-location/09021000 as well as the NOAA AHPS forecast page for the same site.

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
         "hyf": "https://www.opengis.net/def/schema/hy_features/hyf/",
         "sitetype": "http://vocabulary.odm2.org/sitetype/",
         "methodtype": "http://vocabulary.odm2.org/methodtype/",
         "equipmenttype": "http://vocabulary.odm2.org/equipmenttype/",
         "orgtype": "http://vocabulary.odm2.org/organizationtype/",
         "ts_spacing": "https://odm2.github.io/ODM2/schemas/ODM2_Current/columns/ODM2Results_TimeSeriesResults_IntendedTimeSpacing"
      }
   ],
   "type": [
      "schema:Place",
      "sosa:FeatureOfInterest",
      "hyf:HY_HydrometricFeature",
      "hyf:HY_HydroLocation",
      "sitetype:lakeReservoirImpoundment"
   ],
   "hyf:HY_HydroLocationType": "dam",
   "id": "https://geoconnex.us/usgs/monitoring-location/09021000",
   "schema:provider": {
         "@id": "https://waterdata.usgs.gov",
         "name": "U.S. Geological Survey",
         "orgtype": "governmentAgency"},               
   "schema:name": "Willow Creek Below Willow Creek Reservoir, CO",
   "schema:description": "Willow Creek Below Willow Creek Reservoir, CO",
   "schema:about": {
      "@id": "https://geoconnex.us/ref/gages/1019900"
   },
   "data": [
      {
         "@type": "sosa:ObservationCollection",
         "schema:name": "Discharge at USGS-09021000",
         "sosa:observedProperty": {
            "@id": "http://vocabulary.odm2.org/variablename/streamflow/",
            "name": "Discharge"
         },
         "sosa:madeBySensor": {
            "@id": "https://example.com/streamgageSerialNumber"
            "@type": "equipmenttype:sensor",
            "name": "USGS Streamgage 09021000"
         },
         "sosa:usedProcedure": {
            "@id": "https://www.nemi.gov/methods/method_summary/5464",
            "@type": "methodtype:observation",
            "name": "Recording water-level measurement devices"
         },
         "schema:url": "https://waterdata.usgs.gov/monitoring-location/09021000/#parameterCode=00065",
         "phenomenonTime": "2018-03-08T06:00:00-05:00/2023-03-08T12:00:00-05:00",
         "unitOfMeasurement": "https://qudt.org/vocab/unit/FT3-PER-SEC",
         "ts_spacing": "15 min" [inter]
      },
      {
         "@type": "sosa:ObservationCollection",
         "schema:name": "Willow Creek Below Willow Creek Reservoir River Forecast",
         "sosa:observedProperty": {
            "@id": "http://vocabulary.odm2.org/variablename/streamflow/",
            "name": "Discharge"
         },
        "sosa:usedProcedure": {
            "@id": "https://doi.org/10.1175/BAMS-86-3-375",
            "name": "Advanced Hydrologic Prediction Service",
            "@type": "methodtype:simulation"
         },
         "schema:url": "https://water.weather.gov/ahps2/hydrograph.php?gage=WCKC2&wfo=bou",
         "phenomenonTime": "1985-10-01T15:00:00-05:00/2023-03-08T15:00:00-05:00",
         "unitOfMeasurement": "https://qudt.org/vocab/unit/FT3-PER-SEC",
         "ts_spacing": "15 min" {"discrete", "event", "intermittent", "<integer> <UCUM time unit c/s>"}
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