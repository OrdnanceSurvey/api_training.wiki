Vector Tile Services are relatively new to the market compared to the more traditional OGC Web Services (e.g. WMS, WFS, WMTS).

In short:
* VTS typically renders quicker than WFS due to optimised data delivery methods and lack of server side processing/filtering/querying
* VTS in terms of usability is very similar to client-side rendered and queried WFS
* VTS will always load all of the features at the requested resolution/zoom level
* VTS does not support server-side filtering, all filtering is achieved by the client
* VTS can be styled quite easily to user needs

1. Before we can use the VTS we need to add another library to the list of loaded libraries.
	
	Support for Vector Tiles varies across different mapping libraries. OpenLayers support is currently workable but not particularly good. It is good enough for our use case here, though if we wanted to build a service running primarily with VTS data, other libraries would be better suited. Take a look at the [OS API Examples](https://labs.os.uk/public/os-data-hub-examples/os-vector-tile-api/vts-3857-basic-map) for more examples on how to use the VTS.
	
	Between the following two libraries
	```
	<script type="text/javascript" src="common/lib/proj4.js"></script>
	<script type="text/javascript" src="common/main.js"></script>
	```
	add on a separate line:
	```
	<script type="text/javascript" src="common/lib/ol-mapbox-style/olms.js"></script>
	```
	This script is vital to allow us to render the VTS tiles in our application using OpenLayers.

2. Next we need to define a few variables that are crucial to the VTS service.

	Add the following to the end of the list containing `var wmtsMatrixIds`:
	```javascript
	var vtsResolutions = [3584,1792,896,448,224,112,56,28,14,7,3.5,1.75,0.875,0.4375,0.21875,0.109375];
	var vtsMatrixIds = [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15];
	var vtsOrigin = [-238375,1376256];
	var vtsTiles =  config.urls.vts+'/tile/{z}/{y}/{x}.pbf';
	var vtsExtent = [-238375,0,900000,1376256];
	```
	All of the variables we are setting are contained in the Service Capabilities statement and could be loaded directly from it, but for ease of overview we define them explicitly. More information on this can be found in the Technical Service Documentation, including a link to the capabilities statement. For now this boils down to 20 zoom levels (0-19) with defined resolutions (each half of the previous), a defined origin and extent as well as the tile url required to obtain the tiles.

3. Vector Tiles rely on a style being present and applied on the client.
	
	Think of Vector Tile styling a bit like "painting by numbers". Although we receive tiles, we still have to style the vector content of these tiles according to our wishes.
	
	Insert the following after `var vtsExtent`:
	```javascript
	xmlhttp=new XMLHttpRequest();
	xmlhttp.open("GET", config.urls.vts+'/resources/styles?key='+config.keys.datahub, false);
	xmlhttp.send();
	var style = JSON.parse(xmlhttp.responseText);
	```
	For most Vector Tile Services, standard stylesheets are supplied by the service provider. This code loads the stylesheet using your API key provided in the common/main.js file and parses the result (aka the style sheet) into the `style` variable ready for us to use.

	*Please note: We are using an inefficient and outdated loading method here. However, it works for our purpose and is one of the easiest to understand if you are not familiar with loading of external resources in javascript.*

4. Now that we have the style we have to add the VTS source. OpenLayers readily supports Vector Tiles as a source and thanks to the script we added earlier it also allows us to style them fairly well.

	Copy and paste the following after the previous section (on a new line after `var style`):
	```javascript
	var vtsSource = new ol.source.VectorTile({
		format: new ol.format.MVT(),
		url: vtsTiles + '?key=' + config.keys.datahub,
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
	
	You should also see the `tileSize` being defined as `[512,512]`. This information is obtained from the Capabilities response, technical documentation or can be loaded automatically.

5. For the layer definition we copy and paste the following after the `var vtssource` we have just inserted:
	```javascript
	var vts = new ol.layer.VectorTile({
		maxResolution: 448,
		minResolution: 1.75,
		source: vtsSource
	});
	```
	Note we are restricting the viewing resolution for the layer. This ensures that while we are zoomed out we are not loading unnecessary amounts of information and while we zoom in we don't get information at the Premium levels which, although included in the VTS, will be handled by our WFS in this case. The resolution values relate to the source. Have a play with the values if you like and see how your map behaves.

6. Add the VTS layer to your map by making sure the `layers` section in the `var map` definition looks like this (again, watch the commas):
	```javascript
	 layers: [
		basemap,
		defra,
		vts
	],
	```
7. Save your working file and reload.

	You will see the data styled according to your browser's default style definition for the types of features found. In our testing this showed as blue outlines with an (almost invisible) white fill, but this may be different for you.

<details><summary>intermediate template.html</summary>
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
	<script type="text/javascript" src="common/lib/ol-mapbox-style/olms.js"></script>
	<script type="text/javascript" src="common/main.js"></script>
  
	<!-- Begin of Main Map creation scripts -->
	<script type="text/javascript">
		var projection = bng;
		var extent = projection.getExtent();
		var map;
		var wmtsResolutions = [896,448,224,112,56,28,14,7,3.5,1.75,0.875,0.4375,0.21875,0.109375];
		var wmtsMatrixIds = [0,1,2,3,4,5,6,7,8,9,10,11,12,13];
		var vtsResolutions = [3584,1792,896,448,224,112,56,28,14,7,3.5,1.75,0.875,0.4375,0.21875,0.109375];
		var vtsMatrixIds = [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15];
		var vtsOrigin = [-238375,1376256];
		var vtsTiles =  config.urls.vts+'/tile/{z}/{y}/{x}.pbf';
		var vtsExtent = [-238375,0,900000,1376256];
    
		xmlhttp=new XMLHttpRequest();
		xmlhttp.open("GET", config.urls.vts+'/resources/styles?key='+config.keys.datahub, false);
		xmlhttp.send();
		var style = JSON.parse(xmlhttp.responseText);
    
    var vtsSource = new ol.source.VectorTile({
			format: new ol.format.MVT(),
			url: vtsTiles + '?key=' + config.keys.datahub,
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
			maxResolution: 3584,
			minResolution: 1.75,
			source: vtsSource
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
		
		map = new ol.Map({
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

8. To make sure the styling is applied to the VTS we need to add a little "helper" line calling the styling function.

	Add the following after the VTS layer definition `var vts`:
	```javascript
	var styleFn = olms.stylefunction(vts, style, 'esri', vtsResolutions);
	```

9. Save the working file and reload the browser.

	You will now see the VTS loading similar to the WMTS on top of the existing layers. The difference here is that the VTS data is vector data and not a flat image. As a result we can manipulate the style to suit our needs and even remove elements that we don't want or need.
	
	If you play around with the layer ordering in our `layers` section, you will notice that the order is important and the layers are drawn in sequence. So the first layer in the list ends up being the "lowest" layer on the map.

10. We have one small item of housekeeping to carry out.

	Insert the following after the layer definition of the VTS you inserted earlier, before `var styleFn`:
	```javascript
	style.layers.forEach(layer => {
		// ol-mapbox-style doesn't like the 0 opacity for the icon colours, so we replace them here
		if(layer.paint && layer.paint['icon-color']) {
			layer.paint['icon-color'] = layer.paint['icon-color'].replace(',0)', ',1)');
		};
	});
	```
	This will loop through all of our layer styles and replace some offending colour definitions. If you don't do this the VTS will still display fine, you may get some odd colour artefacts though.
	
11. Save the working file and reload the page again to see the difference in styling.

One of the main benefits of the VTS is the ability to create your own unique style for the data. You can use the stylesheet our client downloads using the "inefficient loader script" from earlier as a basis for your own styles. To use them simply ensure the styles are loaded into the style variable and are in the correct format. We will do this next.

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
	<script type="text/javascript" src="common/lib/ol-mapbox-style/olms.js"></script>
	<script type="text/javascript" src="common/main.js"></script>
  
	<!-- Begin of Main Map creation scripts -->
	<script type="text/javascript">
		var projection = bng;
		var extent = projection.getExtent();
		var map;
		var wmtsResolutions = [896,448,224,112,56,28,14,7,3.5,1.75,0.875,0.4375,0.21875,0.109375];
		var wmtsMatrixIds = [0,1,2,3,4,5,6,7,8,9,10,11,12,13];
		var vtsResolutions = [3584,1792,896,448,224,112,56,28,14,7,3.5,1.75,0.875,0.4375,0.21875,0.109375];
		var vtsMatrixIds = [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15];
		var vtsOrigin = [-238375,1376256];
		var vtsTiles =  config.urls.vts+'/tile/{z}/{y}/{x}.pbf';
		var vtsExtent = [-238375,0,900000,1376256];
    
		xmlhttp=new XMLHttpRequest();
		xmlhttp.open("GET", config.urls.vts+'/resources/styles?key='+config.keys.datahub, false);
		xmlhttp.send();
		var style = JSON.parse(xmlhttp.responseText);
    
    var vtsSource = new ol.source.VectorTile({
			format: new ol.format.MVT(),
			url: vtsTiles + '?key=' + config.keys.datahub,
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
			maxResolution: 3584,
			minResolution: 1.75,
			source: vtsSource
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
		
		map = new ol.Map({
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