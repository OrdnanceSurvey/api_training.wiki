While a WFS can be used to display data in a web map it is not designed to provide large amounts of Vector data for display purposes. This part of the demo will show you how to display the WFS data and integrate it further by allowing you to query layers.

1. First we need to create a loading function for the WFS, since we limit ours to 100 features per call and the loading function needs to know that we want to carry on loading more features until none are left to load.
	
	**CAUTION**: This function will continue making requests to the WFS until all features are loaded. This effectively removes the "sanity check" limit of 100 features per request.
	
	Add the following code below the definitions at the top after `var vtsExtent`:
	```javascript
	var loader = function(url, features, index, count, rcount) {
		var xhr = new XMLHttpRequest();
		 xhr.open('GET', url + '&count=' + count + '&startIndex=' + index);
		 var onError = function() {
			features.removeLoadedExtent(extent);
		 }
		 xhr.onerror = onError;
		 xhr.onload = function() {
		   if (xhr.status == 200) {
				rcount = JSON.parse(xhr.responseText).features.length;
				features.addFeatures(features.getFormat().readFeatures(xhr.responseText));
				if (rcount == count) {
					loader(url, features, index+count, count, rcount);
				}
		   } else {
			 onError();
		   }
		 }
		 xhr.send();
	};
	```
	The loader takes into account the limits stated in our WFS documentation. This states that a maximum of 100 features are returned with each request (`rcount`) and that we can ask for a maximum of 100 features as well (`count`). Further, we can define a `startIndex` parameter on our request to give the position of the first feature of our batch of returned features (`index`).

	The loader therefore keeps making another call, incrementing the `index` by the `count` (i.e. 100) and only stops once the returned number of rows is less than the requested number of rows - i.e. we hit the end of our list of features.

	This loader is a very basic way of looping the loading and there are more efficient end effective methods available. Once again, these methods go beyond the scope of an introductory workshop though and will depend on the specific use case of an application.

2. Next we need to set up the WFS source to display the data in our map.

	Copy and paste the following directly above the `var basemap` section and we will explain the individual parts afterwards:

	```javascript
	var wfsSource = new ol.source.Vector({
		format: new ol.format.GeoJSON({
			dataProjection: 'EPSG:27700'
		}),
		loader: function(extent, resolution, projection) {
			var url = config.urls.wfs +
			'?key='+ config.keys.datahub +
			'&service=WFS' +
			'&request=GetFeature' +
			'&typeNames=TopographicArea' +
			'&outputFormat=GEOJSON' +
			'&srsname=EPSG:27700' +
			'&filter=' + encodeURI('<Filter xmlns="http://www.opengis.net/fes/2.0" xmlns:gml="http://www.opengis.net/gml/3.2">\
				<And>\
					<PropertyIsEqualTo>\
						<PropertyName>DescriptiveGroup</PropertyName>\
						<Literal>Building</Literal>\
					</PropertyIsEqualTo>\
					<BBOX>\
						<ValueReference>Shape</ValueReference>\
						<gml:Envelope>\
							<gml:lowerCorner>'+extent[1]+' '+extent[0]+'</gml:lowerCorner>\
							<gml:upperCorner>'+extent[3]+' '+extent[2]+'</gml:upperCorner>\
						</gml:Envelope>\
					</BBOX>\
				</And>\
			</Filter>');
			var features = wfsSource;
			wfsSource.clear();
			var index = 0;
			var count = 100;
			var rcount = 0;
			loader(url, wfsSource, index, count, rcount);
		},
		strategy: ol.loadingstrategy.bbox,
		updateWhileInteracting: true
	});
	```

#### Here are the explanations( - don't copy these again...):
```javascript
	format: new ol.format.GeoJSON({
		dataProjection: 'EPSG:27700'
	}),
```
We use the format of GeoJSON as opposed to the native WFS. The WFS format defaults to GML and our service currently returns GML in `YX` coordinate order as opposed to `XY`. While OpenLayers can deal with this through a custom projection, for ease of use and cleanliness of the code in this demo we decided to simply use GeoJSON as output format.

```javascript
	loader: function(extent, resolution, projection) {
		var url = config.urls.wfs +
		'?key='+ config.keys.datahub +
		'&service=WFS' +
		'&request=GetFeature' +
		'&typeNames=TopographicArea' +
		'&outputFormat=GEOJSON' +
		'&srsname=EPSG:27700' +
		'&filter=' + encodeURI('<Filter xmlns="http://www.opengis.net/fes/2.0" xmlns:gml="http://www.opengis.net/gml/3.2">\
			<And>\
				<PropertyIsEqualTo>\
					<PropertyName>DescriptiveGroup</PropertyName>\
					<Literal>Building</Literal>\
				</PropertyIsEqualTo>\
				<BBOX>\
					<ValueReference>Shape</ValueReference>\
					<gml:Envelope>\
						<gml:lowerCorner>'+extent[1]+' '+extent[0]+'</gml:lowerCorner>\
						<gml:upperCorner>'+extent[3]+' '+extent[2]+'</gml:upperCorner>\
					</gml:Envelope>\
				</BBOX>\
			</And>\
		</Filter>');
		var features = wfsSource;
		wfsSource.clear();
		var index = 0;
		var count = 100;
		var rcount = 0;
		loader(url, wfsSource, index, count, rcount);
	},
```
Most of this section defines the URL we want our loader to use. As before, these parameters can also be loaded by processing the service information. An example of this can be found in our [OS Data Hub Demo](https://github.com/OrdnanceSurvey/OS-Data-Hub-API-Demos) GitHub repository.

The loader is also instructed to clear the layer on each redraw, as otherwise we would load the same features over and over with each request.

Notably for us we have to define `outputFormat=GEOJSON` due to the format our source is expecting and `typeNames=TopographicArea`, since this defines the returned features.

We also define a `filter`, based on an XML format. This filter ensures we only request data fitting into the bounding box of our map window and only features that have a `DescriptiveGroup` of `Building`. You can add more filters, but the more filtering is required, especially spatial filters, the slower the response will be and the higher the chance of requests timing out.

```javascript
	strategy: ol.loadingstrategy.bbox,
	updateWhileInteracting: true
```
Both of these statements ensure we only try to load the Bounding Box (view extent) and the layer refreshes as the map moves. Otherwise, by default, WFS layers only refresh after a certain amount of change in resolution or position in OpenLayers.

#### You will need to start copying again from here

3. Next we define the WFS layer (not the source as this was done above)

	Add the following below the `var wfsSource` section:
	```javascript
	var wfs = new ol.layer.Vector({
		source: wfsSource,
		style: new ol.style.Style({
			stroke: new ol.style.Stroke({
				color: 'rgba(255, 0, 0, 1.0)',
				width: 2
			}),
			fill: new ol.style.Fill({
				color: 'rgba(0,255,255,0.2)'
			})
		}),
		maxResolution: 0.875,
		minResolution: 0.109375
	});
	```
	The layer definition includes three vital parameters while also setting the source of the layer to the previously defined.

	`style` defines the style for all features in the layer. While we can use more intelligent styling, since we have requested a particular feature (`Buildings`) we only need to define a simple style for these. In this case we are opting for a blue translucent background (`rgba(0,255,255,0.2)` - 0.2 defines the opacity of the colour) and a solid red outline.

	`minResolution` and `maxResolution` ensure we don't ask for the layer to be loaded at inefficient scales. Since the layer resolution (of the underlying WMTS) finishes at 0.109375 we define this as the minimum (inclusive) and since OS MasterMap Topography Layer data doesn't appear until a resolution of 0.4375 we define the maximum as 0.875 (exclusive). This is a perfect example why defining resolutions explicitly during development is a good idea for reference purposes.

	Defining the minimum and maximum resolutions also acts as a safeguard against us loading thousands of features at a time and running through our premium data allowance on the service as a result. Remember - we have removed the 100 features limit and will be making calls until all features in our view extent are loaded. If this view extent happens to be all of GB, we would hit our hard service limit at `100 features x 50,000 requests = 5,000,000` features. The layer we are utilising for this demo holds nearly 120 million features.

4. Finally we need to make sure our `var map` section now looks like this:

	```javascript
	var map = new ol.Map({
		layers: [
			basemap,
			defra,
			vts,
			wfs
		],
		target: 'map',
		view: new ol.View({
			projection: projection,
			center: [437290,115547],
			resolutions: wmtsResolutions,
			zoom: 10
		})
	});
	```
	Note the addition of `wfs` to the layers list.

5. Save your working document and reload the file in the browser.

You will now see the VTS layers appear for all reasonable OpenData zoom levels and the WFS layer appear for the three most detailed zoom levels representing OS MasterMap Topography Layer data. Note the speed difference in rendering and until all buildings are displayed - you may need to wait a few seconds after zooming to the detailed levels before you see any WFS features rendering.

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
		var wmtsResolutions = [896,448,224,112,56,28,14,7,3.5,1.75,0.875,0.4375,0.21875,0.109375];
		var wmtsMatrixIds = [0,1,2,3,4,5,6,7,8,9,10,11,12,13];
		var vtsResolutions = [39051.31776841338,19525.65888420669,9762.829442103344,4881.414721051672,2440.707360525836,1220.353680262918,610.176840131459,305.0884200657295,152.54421003286475,76.27210501643238,38.13605250821619,19.068026254108094,9.534013127054047,4.767006563527024,2.383503281763512,1.191751640881756,0.595875820440878,0.297937910220439,0.1489689551102195,0.07448447755510974];
		var vtsMatrixIds = [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19];
		var vtsOrigin = [-9597137.348713825,4470073.533885086];
		var tiles =  config.urls.vts+'/tile/{z}/{y}/{x}.pbf';
		var vtsExtent = [5517.69000000041,5177.230000000447,655672.1661999999,1220308.960000001];
		
		var loader = function(url, features, index, count, rcount) {
			var xhr = new XMLHttpRequest();
			 xhr.open('GET', url + '&count=' + count + '&startIndex=' + index);
			 var onError = function() {
				features.removeLoadedExtent(extent);
			 }
			 xhr.onerror = onError;
			 xhr.onload = function() {
			   if (xhr.status == 200) {
					rcount = JSON.parse(xhr.responseText).features.length;
					features.addFeatures(features.getFormat().readFeatures(xhr.responseText));
					if (rcount == count) {
						loader(url, features, index+count, count, rcount);
					}
			   } else {
				 onError();
			   }
			 }
			 xhr.send();
		};
		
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
			if (layer['source-layer'] != 'district_buildings' &&
			layer['source-layer'] != 'local_buildings' &&
			layer['source-layer'] != 'surfacewater (National)' &&
			layer['source-layer'] != 'surfacewater (Regional)' &&
			layer['source-layer'] != 'surfacewater (Local)' &&
			layer['source-layer'] != 'foreshore' &&
			layer['source-layer'] != 'waterlines (National)' &&
			layer['source-layer'] != 'waterlines (Regional)' &&
			layer['source-layer'] != 'waterlines (District)' &&
			layer['source-layer'] != 'waterlines (Local)') {
				delete style.layers[style.layers.indexOf(layer)];
			} else {
				if(layer['source-layer'] == 'district_buildings' ||
				layer['source-layer'] == 'local_buildings') {
					if(layer.paint && layer.paint['fill-color']) {
						layer.paint['fill-color'] = '#00FF00';
					}
				}
				if(layer['source-layer'] == 'surfacewater (National)' ||
				layer['source-layer'] == 'surfacewater (Regional)' ||
				layer['source-layer'] == 'surfacewater (Local)') {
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
		
		var wfsSource = new ol.source.Vector({
			format: new ol.format.GeoJSON({
				dataProjection: 'EPSG:27700'
			}),
			loader: function(extent, resolution, projection) {
				var url = config.urls.wfs +
				'?key='+ config.keys.datahub +
				'&service=WFS' +
				'&request=GetFeature' +
				'&typeNames=TopographicArea' +
				'&outputFormat=GEOJSON' +
				'&srsname=EPSG:27700' +
				'&filter=' + encodeURI('<Filter xmlns="http://www.opengis.net/fes/2.0" xmlns:gml="http://www.opengis.net/gml/3.2">\
					<And>\
						<PropertyIsEqualTo>\
							<PropertyName>DescriptiveGroup</PropertyName>\
							<Literal>Building</Literal>\
						</PropertyIsEqualTo>\
						<BBOX>\
							<ValueReference>Shape</ValueReference>\
							<gml:Envelope>\
								<gml:lowerCorner>'+extent[1]+' '+extent[0]+'</gml:lowerCorner>\
								<gml:upperCorner>'+extent[3]+' '+extent[2]+'</gml:upperCorner>\
							</gml:Envelope>\
						</BBOX>\
					</And>\
				</Filter>');
				var features = wfsSource;
				wfsSource.clear();
				var index = 0;
				var count = 100;
				var rcount = 0;
				loader(url, wfsSource, index, count, rcount);
			},
			strategy: ol.loadingstrategy.bbox,
			updateWhileInteracting: true
		});
		
		var wfs = new ol.layer.Vector({
			source: wfsSource,
			style: new ol.style.Style({
				stroke: new ol.style.Stroke({
					color: 'rgba(255, 0, 0, 1.0)',
					width: 2
				}),
				fill: new ol.style.Fill({
					color: 'rgba(0,255,255,0.2)'
				})
			}),
			maxResolution: 0.875,
			minResolution: 0.109375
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
				vts,
				wfs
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
< [[Selective use of VTS]] | [[Querying the WFS]] >
</p>