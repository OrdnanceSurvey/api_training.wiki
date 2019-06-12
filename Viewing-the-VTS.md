Vector Tile Services are relatively new "kids on the block" compared to the more traditional OGC W*S services. As a result the technology is still not fully understood by some providers and the benefits are not completely clear to end users.

In short:
* VTS typically renders more quickly than WFS due to optimised data delivery methods and lack of server side processing
* VTS in terms of useability is very similar to client-side rendered and queried WFS
* VTS will always load all of the features at the requested resolution/zoom level
* VTS does not support server-side filtering, all filtering is achieved by the client
* VTS can be styled quite easily (compared to WFS styling) to user needs

1. Before we can use the VTS we need to add another library to the list of loaded libraries. In the list we described earlier add the following line between the proj4js and the main.js entries:

	```
	<script type="text/javascript" src="common/lib/ol-mapbox-style/olms.js"></script>
	```
	This script is vital to allow us to render the VTS tiles in our client.

2. Next we need to define a few variables that are crucial to the VTS service. These (same as the WMTS parameters) could be loaded from the Service Capabilities document, but for ease of overview we define them explicitely. Add the following to the end of the list containing `var wmtsMatrixIds`:

	```javascript
	var vtsResolutions = [39051.31776841338,19525.65888420669,9762.829442103344,4881.414721051672,2440.707360525836,1220.353680262918,610.176840131459,305.0884200657295,152.54421003286475,76.27210501643238,38.13605250821619,19.068026254108094,9.534013127054047,4.767006563527024,2.383503281763512,1.191751640881756,0.595875820440878,0.297937910220439,0.1489689551102195,0.07448447755510974];
	var vtsMatrixIds = [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19];
	var vtsOrigin = [-9597137.348713825,4470073.533885086];
	var tiles =  config.urls.vts+'/tile/{z}/{y}/{x}.pbf';
	var vtsExtent = [5517.69000000041,5177.230000000447,655672.1661999999,1220308.960000001];
	```
	All of the variables we are setting are contained in the Service Capabilities document. More information on this can be found in the Technical Service Documentation. For now this boils down to 20 zoom levels (0-19) with defined resolutions (each half of previous), a defined origin and extent as well as the tile url required to obtain the tiles.

3. Vector Tiles rely on a stylesheet being present on the client.

	For most Vector Tile Services, standard stylesheets are supplied by the service provider. The following code (inserted after the previous snippet) loads one of the stylesheets into the client ready for use.
	
	*Please note: We are using an inefficient and outdated loading method here, though it works and is one of the easiest to understand if you are not familiar with loading of external resources in javascript.*

	```javascript
	xmlhttp=new XMLHttpRequest();
	xmlhttp.open("GET", config.urls.vts+'/resources/styles?key='+config.keys.datahub, false);
	xmlhttp.send();
	var style = JSON.parse(xmlhttp.responseText);
	```
	This code loads the tilesheet using your API key provided in the common/main.js file and parses the result (aka the style sheet) into the `style` variable ready for us to use.

4. Now that we have the style we have to add the VTS source. OpenLayers natively supports Vector Tiles, simply copy and paste the following after the previous section:
	```javascript	  
	var vtssource = new ol.source.VectorTile({
		format: new ol.format.MVT(),
		url: tiles + '?key=' + config.keys.datahub,
		attributions: '&copy; <a href="http://www.ordnancesurvey.co.uk/">Ordnance Survey</a>',
		projection: projection,
		tileGrid: new ol.tilegrid.TileGrid({
			extent: vtsExtent,
			origin: vtsOrigin,
			resolutions: vtsResolutions,
			tileSize: [512,512]
		})
	});
	```
	Once again we are using the API key you have provided in common/main.js.
	
	You should also see the `tileSize` being defined as `[512,512]`. This information is obtained from the Capabilities response or can be loaded automatically.

5. For the layer definition we copy and paste the following after the `var vtssource` we have just inserted:
	```javascript
	var vts = new ol.layer.VectorTile({
		maxResolution: 2440.707360525836,
		minResolution: 1.191751640881756,
		source: vtssource
	});
	```
	Note we are restricting the viewing resolution for the layer. This ensures that while we are zoomed out we are not loading unecessary amounts of information and while we zoom in we don't get information at the Premium levels which currently don't exist in the VTS. The resolution values relate to the source.

6. Add the VTS layer to your map by making sure the `layers` section in the `var map` definition looks like this (again, watch the commas):
	```javascript
	 layers: [
		basemap,
		defra,
		vts
	],
	```
7. Save your working file and reload.

	You will see the data styled according to your browser's default style definition for the types of features found. In our testing this showed as blue linework without fills, but may be different for you.

<details><summary>intermediate template.html</summary>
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
	<script type="text/javascript" src="common/lib/ol-mapbox-style/olms.js"></script>
	<script type="text/javascript" src="common/main.js"></script>
  
	<!-- Begin of Main Map creation scripts -->
	<script type="text/javascript">
		var projection = bng;
		var wmtsResolutions = [896,448,224,112,56,28,14,7,3.5,1.75,0.875,0.4375,0.21875,0.109375];
		var wmtsMatrixIds = [0,1,2,3,4,5,6,7,8,9,10,11,12,13];
		var vtsResolutions = [39051.31776841338,19525.65888420669,9762.829442103344,4881.414721051672,2440.707360525836,1220.353680262918,610.176840131459,305.0884200657295,152.54421003286475,76.27210501643238,38.13605250821619,19.068026254108094,9.534013127054047,4.767006563527024,2.383503281763512,1.191751640881756,0.595875820440878,0.297937910220439,0.1489689551102195,0.07448447755510974];
		var vtsMatrixIds = [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19];
		var vtsOrigin = [-9597137.348713825,4470073.533885086];
		var tiles =  config.urls.vts+'/tile/{z}/{y}/{x}.pbf';
		var vtsExtent = [5517.69000000041,5177.230000000447,655672.1661999999,1220308.960000001];
		
		xmlhttp=new XMLHttpRequest();
		xmlhttp.open("GET", config.urls.vts+'/resources/styles?key='+config.keys.datahub, false);
		xmlhttp.send();
		var style = JSON.parse(xmlhttp.responseText);
		
		var vtssource = new ol.source.VectorTile({
			format: new ol.format.MVT(),
			url: tiles + '?key=' + config.keys.datahub,
			attributions: '&copy; <a href="http://www.ordnancesurvey.co.uk/">Ordnance Survey</a>',
			projection: projection,
			tileGrid: new ol.tilegrid.TileGrid({
				extent: vtsExtent,
				origin: vtsOrigin,
				resolutions: vtsResolutions,
				tileSize: [512,512]
			})
		});
		
		var vts = new ol.layer.VectorTile({
			maxResolution: 2440.707360525836,
			minResolution: 1.191751640881756,
			source: vtssource
		});
		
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
		
		var map = new ol.Map({
			layers: [
				basemap,
				defra,
				vts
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

8. To make sure the styling is applied to the VTS we need to add a little "helper" line calling the styling function. Add the following after the VTS layer definition `var vts`:
	```javascript
	var styleFn = olms.stylefunction(vts, style, 'esri', vtsResolutions);
	```

9. Save the working file and reload the browser and you will now see the VTS loading similar to the WMTS on top of the existing layers. The difference here is that the VTS data is vector data and not a flat image. As a result we can manipulate the style to suit our needs and even remove elements that we don't want or need.

10. We have one small item of housekeeping to carry out to fix a known issue with our styles and the ol-mapbox-style "processor". Insert the following after the layer definition of the VTS you inserted earlier:
	```javascript
	style.layers.forEach(layer => {
		// ol-mapbox-style doesn't like the 0 opacity for the icon colours, so we replace them here
		if(layer.paint && layer.paint['icon-color']) {
			layer.paint['icon-color'] = layer.paint['icon-color'].replace(',0)', ',1)');
		};
	});
	```
	This will loop through all of our layer styles and replace the offending colour definitions.
	
11. Save the working file and reload the page again to see the difference in styling.

One of the main benefits of the VTS is the ability to create your own unique style for the data. You can use the stylesheet our client downloads using the "inefficient loader script" from earlier as a basis for your own styles. To use them simply ensure the styles are loaded into the style variable and are in the correct format.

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
	<script type="text/javascript" src="common/lib/ol-mapbox-style/olms.js"></script>
	<script type="text/javascript" src="common/main.js"></script>
  
	<!-- Begin of Main Map creation scripts -->
	<script type="text/javascript">
		var projection = bng;
		var wmtsResolutions = [896,448,224,112,56,28,14,7,3.5,1.75,0.875,0.4375,0.21875,0.109375];
		var wmtsMatrixIds = [0,1,2,3,4,5,6,7,8,9,10,11,12,13];
		var vtsResolutions = [39051.31776841338,19525.65888420669,9762.829442103344,4881.414721051672,2440.707360525836,1220.353680262918,610.176840131459,305.0884200657295,152.54421003286475,76.27210501643238,38.13605250821619,19.068026254108094,9.534013127054047,4.767006563527024,2.383503281763512,1.191751640881756,0.595875820440878,0.297937910220439,0.1489689551102195,0.07448447755510974];
		var vtsMatrixIds = [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19];
		var vtsOrigin = [-9597137.348713825,4470073.533885086];
		var tiles =  config.urls.vts+'/tile/{z}/{y}/{x}.pbf';
		var vtsExtent = [5517.69000000041,5177.230000000447,655672.1661999999,1220308.960000001];
		
		xmlhttp=new XMLHttpRequest();
		xmlhttp.open("GET", config.urls.vts+'/resources/styles?key='+config.keys.datahub, false);
		xmlhttp.send();
		var style = JSON.parse(xmlhttp.responseText);
		
		var vtssource = new ol.source.VectorTile({
			format: new ol.format.MVT(),
			url: tiles + '?key=' + config.keys.datahub,
			attributions: '&copy; <a href="http://www.ordnancesurvey.co.uk/">Ordnance Survey</a>',
			projection: projection,
			tileGrid: new ol.tilegrid.TileGrid({
				extent: vtsExtent,
				origin: vtsOrigin,
				resolutions: vtsResolutions,
				tileSize: [512,512]
			})
		});
		
		var vts = new ol.layer.VectorTile({
			maxResolution: 2440.707360525836,
			minResolution: 1.191751640881756,
			source: vtssource
		});
		
		style.layers.forEach(layer => {
			// ol-mapbox-style doesn't like the 0 opacity for the icon colours, so we replace them here
			if(layer.paint && layer.paint['icon-color']) {
				layer.paint['icon-color'] = layer.paint['icon-color'].replace(',0)', ',1)');
			};
		});
		
		var styleFn = olms.stylefunction(vts, style, 'esri', vtsResolutions);
		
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
		
		var map = new ol.Map({
			layers: [
				basemap,
				defra,
				vts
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
< [[Overlaying data]] | [[Selective use of VTS]] >
</p>