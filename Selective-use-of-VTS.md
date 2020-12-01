While there are some legitimate uses for using a VTS in the way we have just seen, today we are only interested in two feature groups - Water and Buildings.

Unlike a WFS which allows us to filter the returned results by sending the filter query to the server, a VTS will return all of the features contained in the requested tiles and then rely on the client to style and filter. This approach allows us greater flexibility in dynamically styling features without needing extra requests to the service.

For our use case we are going to restrict the rendering of our features to only Local/District Buildings and Water Courses.

1. Replace the previous 
	```javascript
	style.layers.forEach(layer => {
		// ol-mapbox-style doesn't like the 0 opacity for the icon colours, so we replace them here
		if(layer.paint && layer.paint['icon-color']) {
			layer.paint['icon-color'] = layer.paint['icon-color'].replace(',0)', ',1)');
		};
	)};
	```
	with:
	```javascript
	style.layers.forEach(layer => {
		// ol-mapbox-style doesn't like the 0 opacity for the icon colours, so we replace them here
		if(layer.paint && layer.paint['icon-color']) {
			layer.paint['icon-color'] = layer.paint['icon-color'].replace(',0)', ',1)');
		};
		var l = layer['id'];
		if (l != 'OS/District_buildings/1' &&
		l != 'OS/Local_buildings/1' &&
		l != 'OS/TopographicArea_2/Building/1' &&
		l != 'OS/TopographicArea_1/Building/1' &&
		l != 'OS/Surfacewater/Local' &&
		l != 'OS/Surfacewater/National/1' &&
		l != 'OS/Surfacewater/Regional/1' &&
		l != 'OS/TopographicArea_1/Tidal Water' &&
		l != 'OS/TopographicArea_1/Inland Water' &&
		l != 'OS/TopographicArea_1/Foreshore' &&
		l != 'OS/Foreshore/1' &&
		l != 'OS/Waterlines/District' &&
		l != 'OS/Waterlines/Local' &&
		l != 'OS/Waterlines/Local_1' &&
		l != 'OS/Waterlines/National' &&
		l != 'OS/Waterlines/Regional' &&
		l != 'OS/Waterlines/Regional_1' &&
		l != 'OS/Waterlines/MHW_1' &&
		l != 'OS/Waterlines/MLW' &&
		l != 'OS/Waterlines/MLW_1' &&
		l != 'OS/TopographicLine/Mean High Water' &&
		l != 'OS/TopographicLine/Mean Low Water' &&
		l != 'OS/TopographicLine/Inland water Line' &&
		l != 'OS/Waterlines/MLW_1' &&
		l != 'OS/Waterlines/MHW') {
			delete style.layers[style.layers.indexOf(layer)];
		} else {
			if(l == 'OS/District_buildings/1' ||
			l == 'OS/Local_buildings/1' ||
			l == 'OS/TopographicArea_2/Building/1' ||
			l == 'OS/TopographicArea_1/Building/1') {
				if(layer.paint && layer.paint['fill-color']) {
					layer.paint['fill-color'] = '#000000';
				}
			}
			if(l == 'OS/Surfacewater/Local' ||
			l == 'OS/Surfacewater/National/1' ||
			l == 'OS/Surfacewater/Regional/1' ||
			l == 'OS/TopographicArea_1/Tidal Water' ||
			l == 'OS/TopographicArea_1/Inland Water' ||
			l == 'OS/TopographicArea_1/Foreshore') {
				if(layer.paint && layer.paint['fill-color']) {
					layer.paint['fill-color'] = '#00FFFF';
				}
			}
		}
	});
	style.layers = style.layers.filter(function (el) {
		return el != null;
	});
	```
	This code will first remove all styles for layers we don't want (any of those not listed in the `if` clauses) and then replace the existing styles with a bright blue for water and black for buildings.

	So:
	* if the layer name in question is not one of the listed ones, then
		* delete the layer style definition.
	* otherwise
		* if the layer is a building layer, then
			* paint it black
		* if the layer is a water layer, then
			* paint it blue

2. Save your working file and reload it in your browser.

	You should now only see bright blue water courses and bright green buildings showing from the VTS.

	In essence you have highlighted specific features to stand out in relation to the underlying basemap and the environmental data.
	
	*If the colour scheme is not to your taste you can change it by adjusting the two `layer.paint['fill-color']` values in the code.*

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
      var l = layer['id'];
      if (l != 'OS/District_buildings/1' &&
      l != 'OS/Local_buildings/1' &&
      l != 'OS/TopographicArea_2/Building/1' &&
      l != 'OS/TopographicArea_1/Building/1' &&
      l != 'OS/Surfacewater/Local' &&
      l != 'OS/Surfacewater/National/1' &&
      l != 'OS/Surfacewater/Regional/1' &&
      l != 'OS/TopographicArea_1/Tidal Water' &&
      l != 'OS/TopographicArea_1/Inland Water' &&
      l != 'OS/TopographicArea_1/Foreshore' &&
      l != 'OS/Foreshore/1' &&
      l != 'OS/Waterlines/District' &&
      l != 'OS/Waterlines/Local' &&
      l != 'OS/Waterlines/Local_1' &&
      l != 'OS/Waterlines/National' &&
      l != 'OS/Waterlines/Regional' &&
      l != 'OS/Waterlines/Regional_1' &&
      l != 'OS/Waterlines/MHW_1' &&
      l != 'OS/Waterlines/MLW' &&
      l != 'OS/Waterlines/MLW_1' &&
      l != 'OS/TopographicLine/Mean High Water' &&
      l != 'OS/TopographicLine/Mean Low Water' &&
      l != 'OS/TopographicLine/Inland water Line' &&
      l != 'OS/Waterlines/MLW_1' &&
      l != 'OS/Waterlines/MHW') {
        delete style.layers[style.layers.indexOf(layer)];
      } else {
        if(l == 'OS/District_buildings/1' ||
          l == 'OS/Local_buildings/1' ||
          l == 'OS/TopographicArea_2/Building/1' ||
          l == 'OS/TopographicArea_1/Building/1') {
          if(layer.paint && layer.paint['fill-color']) {
            layer.paint['fill-color'] = '#000000';
          }
        }
        if(l == 'OS/Surfacewater/Local' ||
          l == 'OS/Surfacewater/National/1' ||
          l == 'OS/Surfacewater/Regional/1' ||
          l == 'OS/TopographicArea_1/Tidal Water' ||
          l == 'OS/TopographicArea_1/Inland Water' ||
          l == 'OS/TopographicArea_1/Foreshore') {
          if(layer.paint && layer.paint['fill-color']) {
            layer.paint['fill-color'] = '#00FFFF';
          }
        }
      }
		});
		style.layers = style.layers.filter(function (el) {
			return el != null;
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
< [[Viewing the VTS]] | [[Displaying the WFS]] >
</p>