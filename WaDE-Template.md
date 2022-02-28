```
{
	"@context": [{
		"schema": "http://schema.org/",
		"skos": "https://www.w3.org/TR/skos-reference/",
		"sosa": "http://www.w3.org/ns/sosa/",
		"hyf": "https://www.opengis.net/def/schema/hy_features/hyf/",
		"gsp": "http://www.opengeospatial.org/standards/geosparql/",
		"name": "schema:name",
		"sameAs": "schema:sameAs",
		"related": "skos:related",
		"description": "schema:description",
		"geo": "schema:geo",
		"image": {
			"@id": "schema:image",
			"@type": "@id"
		}
	}],
	"@id": "{{geoconnex uri}}",
	"@type": [
		"https://www.opengis.net/def/schema/hy_features/hyf/HY_HydrometricFeature",
		"https://www.opengis.net/def/schema/hy_features/hyf/HY_HydroLocation"
	],
	"name": "{{name string}}",
	"description": "{{description string}}",
	"sameAs": "{{reference_uri} if available}",
	"schema:about": [{
			"schema:url": "https://edits.nationalmap.gov/apps/gaz-domestic/public/summary/{{GNIS id}}"
		},
		{
			"schema:url": "{{url of source individual POD if it exists}}",
			"schema:provider": "{{URL of source if it exists}}"
		}
	],
	"hyf:referencedPosition": [{
			"hyf:HY_IndirectPosition": {
				"hyf:distanceExpression": {
					"hyf:HY_DistanceFromReferent": {
						"hyf:interpolative": "{{measure}}"
					}
				},
				"hyf:distanceDescription": {
					"hyf:HY_DistanceDescription": "{{direction}}"
				},
				"hyf:linearElement": "{{flowpath_uri}}"
			}
		},
		{
			"hyf:HY_IndirectPosition": {
				"hyf:linearElement": "{{mainstem_uri}}"
			}
		}
	],
	"sosa:isFeatureOfInterestOf": {
		"@id": "url of time series data call if exists",
		"@type": "sosa:ObservationCollection",
		"schema:format": [
			"{{application/json or whatever format}}",
			"{{any other format}}"
		],
		"schema:provider": "{{wade website}}"
	},
        "schema:geoWithin": ["https://geoconnex.us/counties/{{county FIPS}}",
                             "https://geoconnex.us/nhdplusv2/huc12/{{huc12}}", "https://geoconnex.us/ref/hu08/{{huc8}}"]
	"hyf:HY_HydroLocationType": ["hydrometricStation", "diversion", "etc"],
	"geo": {
		"@type": "schema:GeoCoordinates",
		"schema:latitude": "{{latitude}}",
		"schema:longitude": "{{longitude}}"
	},
	"gsp:hasGeometry": {
		"@type": "gsp:Geometry",
		"gsp:asWKT": "POINT ({{longitude}} {{latitude}})"
	}
}