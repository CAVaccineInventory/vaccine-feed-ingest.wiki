# Adding a new ArcGIS runner

1. Copy the [Alabama ArcGIS runner](https://github.com/CAVaccineInventory/vaccine-feed-ingest/tree/main/vaccine_feed_ingest/runners/al/arcgis) to a create a runner for a new state. The directory should be named `runners/<state>/arcgis`.

1. Open developer console in your web browser, then open the Network panel

1. Open the ArcGIS dashboard for your state. [Here is Alabama's dashboard](https://alpublichealth.maps.arcgis.com/apps/opsdashboard/index.html#/2b4627aa70c5450791a7cf439ed047ec), as an example.

1. In the Network developer panel, filter for urls with the string "query" in them.

1. For each tab in the dashboard, you should see urls that looks like:

    `https://services7.arcgis.com/4RQmZZ0yaZkGR1zy/arcgis/rest/services/ApptOnly2_Public/FeatureServer/0/query?f=pbf&cacheHint=true&maxRecordCountFactor=4&resultOffset=0&resultRecordCount=4000&where=1%3D1&orderByFields=objectId%20ASC&outFields=*&outSR=102100&spatialRel=esriSpatialRelIntersects`

1. Remove all query args from the urls found above, so they look like:

    `https://services7.arcgis.com/4RQmZZ0yaZkGR1zy/arcgis/rest/services/ApptOnly2_Public/FeatureServer/0/query`

1. Opening this url will open the query interface for this layer. In this example, the layer is named ApptOnly2, with ID: 0. We actually want to open the service url, so remove the layer number from the url. It should look like this:

    `https://services7.arcgis.com/4RQmZZ0yaZkGR1zy/arcgis/rest/services/ApptOnly2_Public/FeatureServer`

1. Open this url in a web browser. You will see a `Service ItemId` listed. Copy this value. In this example, the Service ItemId is:

    `d1a799c7f98e41fb8c6b4386ca6fe014`

1. Add this line to your `runners/<state>/arcgis/fetch.py file:

    `arcgis.fetch_geojson("<service_item_id>", output_dir, ["<layer_name>"])`

    You may have more than one layer that you want to fetch. In our case, this line will look like:

    `arcgis.fetch_geojson("d1a799c7f98e41fb8c6b4386ca6fe014", output_dir, ["ApptOnly2"])`

1. Test your runner by running:

    `poetry run vaccine-feed-ingest fetch <state>/arcgis`

    In our case, this command will look like:

    `poetry run vaccine-feed-ingest fetch al/arcgis`

1. That's it! The arcgis python module (`ingestors/arcgis.py`) will download the locations from each layer. Behind the scenes, it will grab a url like:

    `https://opendata.arcgis.com/datasets/<service_item_id>_<layer_id>.geojson`
    
    In our case, it will look like:

    `https://opendata.arcgis.com/datasets/51d4c310f1fe4d83a63e2b47acb77898_0.geojson`









