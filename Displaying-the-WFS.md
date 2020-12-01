While a WFS can be used to display data in a web map it is not designed to provide large amounts of Vector data for display purposes. This part of the demo will show you how to display the WFS data selectively and integrate it further by allowing you to query layers dynamically.

1. First we need to create a loading function for the WFS, since we limit ours to 100 features per call and the loading function therefore needs to know that we want to carry on loading more features until none are left to load.
	
	**CAUTION**: This function will continue making requests to the WFS until all features are loaded. This effectively removes the "sanity check" limit of 100 features per request. If run at national scale this will attempt to download a national view. We limit this later on.
	
	Add the following code below the definitions at the top after `var vtsExtent`:
	```javascript
	var requests = new Array();
		
	function fetchWFS(url,features) {
		var http = new XMLHttpRequest();
		http.open("GET", url, true);
		http.onreadystatechange = function() {
			if (http.readyState == 4 && http.status == 200) {
				var tmp_feature=features.getFormat().readFeatures(http.responseText);
				var length=tmp_feature.length;
				for(var cntr=0; cntr<length; cntr++) {
					tmp_feature[cntr].id_=tmp_feature[cntr].get('TOID');
				}
				features.addFeatures(tmp_feature); 
			}
		};
		http.send(null);
	}
    
	var wfsLoader = function(url, features) {
		var count = 100;
		var xhr = new XMLHttpRequest();
		xhr.open('GET', url + '&resultType=hits');
		var onError = function() {
			features.removeLoadedExtent(extent);
		}
		xhr.onerror = onError;
		xhr.onload = function() {
			if (xhr.readyState == 4 && xhr.status == 200) {
				var hits = JSON.parse(xhr.responseText).numberMatched;
				var index = 0;
				while (index < hits) {
					requests.push(new fetchWFS(url + '&count=' + count + '&startIndex=' + index,features));
					index = index + count
				}
			} else {
				onError();
			}
		}
	xhr.send();
	};
	```
	There is quite a lot to unpack in this code, so let's go through it. `var requests = new Array();` becomes a sort of magic wand to enable us to make multiple requests to the WFS and ensure the features are loaded as intended in the process. It's a trick that works in this particular instance, though the loading mechanisms used have been superseded by much more efficient ones, albeit harder to understand for inexperienced programmers.
	
	The `var wfsLoader` function initially queries the WFS for the number of features expected for the bounding box and filters we provide (more on this later), using the `&resultType=hits` parameter. Once the response is received we create batched requests of up to 100 features (the server enforced return limit of our WFS) and "push" them onto the array we defined previously. Because an actual request instead of a value is pushed onto the array, the request is immediately actioned by our code and completed.
	
	Once a request from the array is returned (within the `fetchWFS` function), the results are processed. Here we process the `TOID` as a unique identifier to our feature at the actual feature level, meaning OpenLayers will automatically deduplicate our `wfsSource` as features are passed to it.

	This loader is a fairly basic way of looping the loading and there are more efficient end effective methods available. The loader is missing effective error handling, more efficient queuing of requests and clearing outstanding request if the map moves in the meantime, among other things. Once again, these methods go beyond the scope of an introductory workshop though and will depend on the specific use case of an application.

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
			'&version=2.0.0' +
			'&request=GetFeature' +
			'&typeNames=Topography_TopographicArea' +
			'&outputFormat=GEOJSON' +
			'&srsname=EPSG:27700' +
			'&filter=' + encodeURI('<Filter xmlns="http://www.opengis.net/fes/2.0" xmlns:gml="http://www.opengis.net/gml/3.2">\
				<And>\
					<BBOX>\
						<PropertyName>SHAPE</PropertyName>\
						<gml:Box xmlns:gml="http://www.opengis.net/gml" srsName="EPSG:27700">\
							<gml:coordinates decimal="." cs="," ts=",">\
								'+extent[0]+','+extent[1]+' '+extent[2]+','+extent[3]+'\
							</gml:coordinates>\
						</gml:Box>\
					</BBOX>\
					<PropertyIsEqualTo>\
						<PropertyName>DescriptiveGroup</PropertyName>\
						<Literal>Building</Literal>\
					</PropertyIsEqualTo>\
				</And>\
			</Filter>');
			var features = wfsSource;
			wfsLoader(url, wfsSource);
		},
		strategy: ol.loadingstrategy.bbox,
		updateWhileInteracting: true
	})
	```

#### Here are the explanations( - don't copy these again...):
```javascript
	format: new ol.format.GeoJSON({
		dataProjection: 'EPSG:27700'
	}),
```
We use the format of GeoJSON as opposed to the native WFS. The WFS format defaults to GML, which many users find less desirable as it is harder to work with in a JavaScript environment.

```javascript
	loader: function(extent, resolution, projection) {
		var url = config.urls.wfs +
		'?key='+ config.keys.datahub +
		'&service=WFS' +
		'&version=2.0.0' +
		'&request=GetFeature' +
		'&typeNames=Topography_TopographicArea' +
		'&outputFormat=GEOJSON' +
		'&srsname=EPSG:27700' +
		'&filter=' + encodeURI('<Filter xmlns="http://www.opengis.net/fes/2.0" xmlns:gml="http://www.opengis.net/gml/3.2">\
			<And>\
				<BBOX>\
					<PropertyName>SHAPE</PropertyName>\
					<gml:Box xmlns:gml="http://www.opengis.net/gml" srsName="EPSG:27700">\
						<gml:coordinates decimal="." cs="," ts=",">\
							'+extent[0]+','+extent[1]+' '+extent[2]+','+extent[3]+'\
						</gml:coordinates>\
					</gml:Box>\
				</BBOX>\
				<PropertyIsEqualTo>\
					<PropertyName>DescriptiveGroup</PropertyName>\
					<Literal>Building</Literal>\
				</PropertyIsEqualTo>\
			</And>\
		</Filter>');
		var features = wfsSource;
		wfsLoader(url, wfsSource);
	},
```
Most of this section defines the URL we want our loader to use. As before, these parameters can also be loaded by processing the service information. An example of this can be found in our [OS Data Hub Demo](https://github.com/OrdnanceSurvey/OS-Data-Hub-API-Demos) GitHub repository.

Notably for us we have to define `outputFormat=GEOJSON` due to the format our source is expecting and `typeNames=Topography_TopographicArea`, since this defines the returned features.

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

	`minResolution` and `maxResolution` ensure we don't ask for the layer to be loaded at inefficient scales. Since the layer resolution (of the underlying WMTS) finishes at 0.109375 we define this as the minimum (inclusive) and since OS MasterMap Topography Layer data doesn't appear until a resolution of 0.4375 we define the maximum as 0.875 (exclusive). This is a perfect example why defining resolutions explicitly during development is a good idea for reference purposes. If we wanted a "cleaner" look and feel we could get the resolution values based on zoom levels instead. Try it if you like, this goes beyond the scope of the basic introduction though.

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
		var extent = projection.getExtent();
		var map;
		var wmtsResolutions = [896,448,224,112,56,28,14,7,3.5,1.75,0.875,0.4375,0.21875,0.109375];
		var wmtsMatrixIds = [0,1,2,3,4,5,6,7,8,9,10,11,12,13];
		var vtsResolutions = [3584,1792,896,448,224,112,56,28,14,7,3.5,1.75,0.875,0.4375,0.21875,0.109375];
		var vtsMatrixIds = [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15];
		var vtsOrigin = [-238375,1376256];
		var vtsTiles =  config.urls.vts+'/tile/{z}/{y}/{x}.pbf';
		var vtsExtent = [-238375,0,900000,1376256];
    var requests = new Array();
		
    function fetchWFS(url,features) {
      var http = new XMLHttpRequest();
      http.open("GET", url, true);
      http.onreadystatechange = function()
      {
        if (http.readyState == 4 && http.status == 200)
        {
          var tmp_feature=features.getFormat().readFeatures(http.responseText);
          var length=tmp_feature.length;
          for(var cntr=0; cntr<length; cntr++) {
             tmp_feature[cntr].id_=tmp_feature[cntr].get('TOID');
          }
          features.addFeatures(tmp_feature); 
        }
      };
      http.send(null);
    }
    
		var wfsLoader = function(url, features) {
        var count = 100;
        var xhr = new XMLHttpRequest();
         xhr.open('GET', url + '&resultType=hits');
         var onError = function() {
          console.log('Not even close')
          features.removeLoadedExtent(extent);
         }
         xhr.onerror = onError;
         xhr.onload = function() {
          if (xhr.readyState == 4 && xhr.status == 200) {
            var hits = JSON.parse(xhr.responseText).numberMatched;
            var index = 0;
            while (index < hits) {
              requests.push(new fetchWFS(url + '&count=' + count + '&startIndex=' + index,features));
              index = index + count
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
    
    var wfsSource = new ol.source.Vector({
			format: new ol.format.GeoJSON({
				dataProjection: 'EPSG:27700'
			}),
			loader: function(extent, resolution, projection) {
				 var url = config.urls.wfs +
				'?key='+ config.keys.datahub +
				'&service=WFS' +
        '&version=2.0.0' +
				'&request=GetFeature' +
				'&typeNames=Topography_TopographicArea' +
				'&outputFormat=GEOJSON' +
				'&srsname=EPSG:27700' +
				'&filter=' + encodeURI('<Filter xmlns="http://www.opengis.net/fes/2.0" xmlns:gml="http://www.opengis.net/gml/3.2">\
					<And>\
						<BBOX>\
							<PropertyName>SHAPE</PropertyName>\
							<gml:Box xmlns:gml="http://www.opengis.net/gml" srsName="EPSG:27700">\
                <gml:coordinates decimal="." cs="," ts=",">\
								'+extent[0]+','+extent[1]+' '+extent[2]+','+extent[3]+'\
                </gml:coordinates>\
							</gml:Box>\
						</BBOX>\
            <PropertyIsEqualTo>\
							<PropertyName>DescriptiveGroup</PropertyName>\
							<Literal>Building</Literal>\
						</PropertyIsEqualTo>\
					</And>\
				</Filter>');
				var features = wfsSource;
				wfsLoader(url, wfsSource);
			},
      strategy: ol.loadingstrategy.bbox,
      updateWhileInteracting: true
    })
		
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
		
		map = new ol.Map({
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