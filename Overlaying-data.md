We are now going to add a non-OS data source to our Map. We will be using an Environment Agency Flood Risk Layer. This Layer is intended as a visual representation only and EA have advised that this layer is not suitable for flood risk planning without further consultation. For us, the layer represents a data source with little additional configuration required.

The data layer in question is a WMS (Web Mapping Service), as opposed to our own WMTS (Web Map Tile Service). First we need to define a new source in our mapping code.

1. Before our `var basemap` section copy and paste the following code:

	```javascript
	var defraSource = new ol.source.TileWMS({
		attributions: '&copy; <a href="https://environment.data.gov.uk">DEFRA</a>',
		url: 'https://environment.data.gov.uk/spatialdata/risk-of-flooding-from-multiple-sources-risk-band/wms',
		params: {
			LAYERS: ',Risk_of_Flooding_from_Multiple_Sources_Risk_Band'
		}
	});
	```
	This defines our source as a WMS provided by DEFRA. As you can see the configuration is minimal (hence why we chose it) and requires merely the URL and the Layer(s) we want to view.

2. Immediately following `var defraSource` information add:
	```javascript
	var defra = new ol.layer.Tile({
		source: defraSource,
		opacity: 0.75
	});
	```
	This sets the source of the layer to the WMS we have defined and sets the whole layer transparent so we can see the underlying basemap. Have a play with the opacity value (range from 0 - 1) if you fancy.

3. Finally go to the `layers` section in the `map` definition and make sure it reads (Top Tip: watch the commas):
	```javascript
	layers: [
		basemap,
		defra
	],
	```

4. Save your working file again and refresh it in the browser. You should see a red tinted layer overlaying our basemap.

	Due to the nature of the WMS service standards we can't style this data any further. Unfortunately this means the buildings are now not particularly clear as the colour scheme clashes with our standard one. So either we'll see the buildings clearly and not the flood risk data, or we see the flood risk data without the buildings standing out.
	
	Thankfully our Vector Tile Service (VTS) will be able to save the day - and do so fairly efficiently.

<details><summary>template.html</summary>
<p>

```html
<!doctype html>

<html>
<head>
	<meta charset="utf-8">

	<title>Template Title</title>
	<meta name="description" content="Template Description" />
	<meta name="author" content="Template Author" />

	<link rel="stylesheet" href="common/styles/ol.css" />
	<link rel="stylesheet" href="common/main.css" />
	
	<style type="text/css">
		
	</style>
  
</head>

<body>

	<!-- Add main page content here -->
	<div id="map" class="map"></div>
	<!-- End of main page content -->
	
	<script type="text/javascript" src="common/lib/ol.js"></script> <!-- OL 5.3.0 -->
	<script type="text/javascript" src="common/lib/proj4.js"></script>
	<script type="text/javascript" src="common/main.js"></script>
  
	<!-- Begin of Main Map creation scripts -->
	<script type="text/javascript">
		var projection = bng;
		var extent = projection.getExtent();
		var map;
		var wmtsResolutions = [896,448,224,112,56,28,14,7,3.5,1.75,0.875,0.4375,0.21875,0.109375];
		var wmtsMatrixIds = [0,1,2,3,4,5,6,7,8,9,10,11,12,13];
    
		var defraSource = new ol.source.TileWMS({
			attributions: '&copy; <a href="https://environment.data.gov.uk">DEFRA</a>',
			url: 'https://environment.data.gov.uk/spatialdata/risk-of-flooding-from-multiple-sources-risk-band/wms',
			params: {
				LAYERS: ',Risk_of_Flooding_from_Multiple_Sources_Risk_Band'
			}
		});
		
		var defra = new ol.layer.Tile({
			source: defraSource,
			opacity: 0.75
		});
    
    var basemap = new ol.layer.Tile({
			source: new ol.source.WMTS({
				attributions: '&copy; <a href="http://www.ordnancesurvey.co.uk/">Ordnance Survey</a>',
				url: config.urls.wmts+'?key='+config.keys.datahub,
				layer: 'Road_27700',
				matrixSet: 'EPSG:27700',
				format: 'image/png',
				projection: projection,
				tileGrid: new ol.tilegrid.WMTS({
					extent: projection.getExtent(),
					resolutions: wmtsResolutions,
					matrixIds: wmtsMatrixIds
				}),
				style: 'default'
			})
		});
		
		map = new ol.Map({
			layers: [
				basemap,
				defra
			],
			target: 'map',
			view: new ol.View({
			projection: projection,
			center: [437290,115547],
			resolutions: wmtsResolutions,
			zoom: 9
			})
		});
	</script>
	<!-- End of Main Map creation scripts -->
  
</body>
</html>
```

</p>
</details>

<p align="center">
< [[Your first WMTS map]] | [[Viewing the VTS]] >
</p>