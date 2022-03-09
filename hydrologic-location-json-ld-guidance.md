Let's figure out how to tell people how to communicate where on the stream network their organizational point locations are

Here's a first cut at a template. I started from ELFIE and went from there.
```json
{
	"@context": [
		{
			"schema": "http://schema.org/",
			"skos": "https://www.w3.org/TR/skos-reference/",
			"hyf": "https://www.opengis.net/def/schema/hy_features/hyf/",
			"gsp": "http://www.opengeospatial.org/standards/geosparql/",
			"sosa": "http://www.w3.org/ns/sosa/",
			"name": "schema:name",
			"sameAs": "schema:sameAs",
			"related": "skos:related",
			"description": "schema:description",
			"geo": "schema:geo",
			"image": {
				"@id": "schema:image",
				"@type": "@id"
			}
		}
	],
	"@id": "https://geoconnex.us/usgs/monitoring-location/08072600",
	"@type": [
		"https://www.opengis.net/def/schema/hy_features/hyf/HY_HydrometricFeature",
		"http://www.w3.org/ns/sosa/Sample"
	],
	"name": "Buffalo Bayou at State Hwy 6 nr Addicks, TX",
	"description": "Monitoring location 08072600 is associated with a STREAM in HARRIS COUNTY, TEXAS. Current conditions of DISCHARGE and GAGE HEIGHT are available. Water data back to 2010 are available online.",
	"sameAs": "https://geoconnex.us/ref/gages/1021862",
	"hyf:flowpath": {
		"@id": "https://geoconnex.us/ref/mainstems/2600464",
		"@type": "hyf:HY_Flowpath",
		"name": "Buffalo Bayou"
	},
	"sosa:isSampleOf": {
		"@id": "https://geoconnex.us/ref/mainstems/2600464",
		"@type": "hyf:HY_Flowpath",
		"name": "Buffalo Bayou"
	},
	"hyf:positionOnRiver": [
		{
			"@type": "https://www.opengis.net/def/schema/hy_features/hyf/HY_HydroLocation",
			"hyf:referencedPosition": [
				{
					"hyf:HY_IndirectPosition": {
						"hyf:distanceExpression": {
							"hyf:HY_DistanceFromReferent": {
								"hyf:interpolative": "84.8194"
							}
						},
						"hyf:distanceDescription": {
							"hyf:HY_DistanceDescription": "upstream"
						},
						"hyf:linearElement": "https://labs.waterdata.usgs.gov/geoserver/wmadata/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=wmadata%3Anhdflowline_network&outputFormat=application%2Fjson&cql_filter=reachcode%20=%20%2712040104000071%27"
					}
				},
				{
					"hyf:HY_IndirectPosition": {
						"hyf:linearElement": {
							"@id": "https://geoconnex.us/ref/mainstems/2600464",
							"@type": "hyf:HY_Flowpath",
							"name": "Buffalo Bayou"
						}
					}
				}
			],
			"hyf:HY_HydroLocationType": "hydrometricStation"
		}
	],
	"geo": {
		"@type": "schema:GeoCoordinates",
		"schema:latitude": 29.7596,
		"schema:longitude": -95.4571
	},
	"gsp:hasGeometry": {
		"@type": "gsp:Geometry",
		"gsp:asWKT": "POINT (-95.45714 29.75964)"
	}
}

```