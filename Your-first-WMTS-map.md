Let's start by setting up a basic web map using the OS Data Hub WMTS service.

1. Open your working file (`template.html` or the copy you have made of it) in a text editor.

	The file is currently a basic html frame with some pre-loaded javascript libraries.

	While we don't use it actively in this workshop we have included jQuery and jQueryUI to enable basic interactions for those familiar with the library or style of coding.

	OpenLayers (version 5.3.0) and the proj4js library provide the crucial mapping capabilities. The former will be our main mapping library, the latter is necessary to handle the British National Grid projection (EPSG:27700). You could also use Leaflet.js or other mapping libraries, but for this workshop we will focus on OpenLayers.

	Our `main.js` file with some basic configurations and settings ensures all html files in the folder can share recurring configuration. The information contained within it could be placed directly into your html file instead. Take a look at this if you have the time, otherwise we will refer to it where we use elements out of it to make things clearer.

2. Where you can see the main page content markers
	```
	<!-- Add main page content here -->
	
	<!-- End of main page content -->
	```
	we first need to add our map container. To do this add the following in the blank line between the markers:
	```
	<div id="map" class="map"></div>
	```	
	This on its own will do nothing visible to our map as we have not told OpenLayers to create a map yet.

3. To initiate OpenLayers we need to add a few things in between the `<script>` tags marked as `<!-- Begin/End of Main Map creation scripts -->`.

	The following code snippets have to be added one after another, but we will explain them along the way.

	First copy and paste this directly after the `<script>` tag towards the bottom of the working file.
	```javascript
	var projection = bng;
	var wmtsResolutions = [896,448,224,112,56,28,14,7,3.5,1.75,0.875,0.4375,0.21875,0.109375];
	var wmtsMatrixIds = [0,1,2,3,4,5,6,7,8,9,10,11,12,13];
	```
	This sets up a few crucial pieces of information for OpenLayers.
	
	The `bng` variable is taken from our `common/main.js` file and includes the definition for the EPSG:27700 projection. This projection is not included by default in OpenLayers and therefore has to be manually defined.

	The resolutions and matrixIds (read: Zoom Levels) can be loaded automatically from the GetCapabilities document of the service, but for ease of use and understanding we have defined them explicitly in this tutorial. We define them specifically as `wmtsResolutions` and `wmtsMatrixIds` for clarity reasons - more on that later.

4. Next add the following below the previous code:
	```javascript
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
	```
	This section defines the WMTS layer. The layer is straight forward in our case as the Layer Source contains most of the configuration and due to the nature of a WMTS the data is already styled and configured ready for us to use.

	`url: config.urls.wmts+'?key='+config.keys.datahub,` relates to the common/main.js file where we have previously included our OS Data Hub API key and the url for the wmts is also defined.

	The remaining parameters can be obtained from the technical documentation for the service or via the GetCapabilities response.

5. Finally add this section below the previous to "paint" the map:
	```javascript
	var map = new ol.Map({
		layers: [
			basemap
		],
		target: 'map',
		view: new ol.View({
		projection: projection,
		center: [437290,115547],
		resolutions: wmtsResolutions,
		zoom: 9
		})
	});
	```
	We will be using the `layers` section a few times throughout this workshop to add further data layers to our map.

	The center coordinates currently place the map over OS HQ in Southampton. While the zoom level shows the most amount of detail using non-Premium data sets. Simply zoom in on your map to see premium data.

6. Speaking of zooming in, save your working file and then open this in a browser. You should now see a map of Southampton loading.

Remember, if you need to see the full **working file** up until now, just click on `template.html` below.

<details><summary>template.html</summary>
<p>

```html
<!doctype html>

<html>
<head>
	<meta charset="utf-8">

	<title>Template Title</title>
	<meta name="description" content="Template Description">
	<meta name="author" content="Template Author">

	<link rel="stylesheet" href="common/styles/ol.css" />
	<link rel="stylesheet" href="common/main.css">
	
	<style type="text/css">
		
	</style>

	<script type="text/javascript">
		
	</script>
  
</head>

<body>

	<!-- Add main page content here -->
	<div id="map" class="map"></div>
	<!-- End of main page content -->

	<script type="text/javascript" src="common/lib/jquery-3.4.1.min.js"></script>
	<script type="text/javascript" src="common/lib/jquery-ui.min.js"></script>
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
				basemap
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

### Some troubleshooting
* No application loading (completely blank screen)
	* Check that your working file is in the original folder (where you found template.html)
* Map tiles not displaying
	* API Key incorrect or not copied into the right place
	* main.js file not saved after adding the key
	* Data Hub Project does not contain the WMTS API
* Hit F12 and take a look at the developer console for more information if you get stuck

<p align="center">
< [[Data Hub registration]] | [[Overlaying data]] >
</p>