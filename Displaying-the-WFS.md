While a WFS can be used to display data in a web map it is rather slow and inefficient at doing so, hence the emergence of Vector Tiles.

Nevertheless, we are going to show you how it can be achieved and integrate it further by allowing you to query the layer.

1. First we need to create a loading function for the WFS, since we limit ours to 100 features per call and the loading function needs to know that we want to carry on loading more features until none are left to load.

	**CAUTION**: This function will loop until all features are loaded. The function effectively removes the "sanity check" limit of features loaded and can cause you to burn through your premium data allowance in a matter of seconds.

	Add the following code below the definitions at the top which include the `var wmtsResolutions` etc:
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
	}
	```
	The loader takes into account the limits stated in our WFS documentation. This states that a maximum of 100 features are returned with each request (`rcount`) and that we can ask for a maximum of 100 features as well (`count`). Further, we can define a `startIndex` parameter on our request to give the position of the first feature of our batch of returned features (`index`).

	The loader therefore keeps making another call, incrementing the `index` and only stops once the returned number of rows is less than the requested number of rows - i.e. we hit the end of our list of features.

	This loader is a very basic way of looping the loading and there are more efficient end effective methods available. Once again, these methods go beyond the scope of an introductory workshop though and will depend on the specific use case of an application.

2. Next we need to set up the WFS source to display the data in our map.

	Copy and paste the following above the `var basemap` section and we will explain the individual parts afterwards:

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
	})
	```

#### Here are the explanations( - don't copy these again...):
```javascript
	format: new ol.format.GeoJSON({
		dataProjection: 'EPSG:27700'
	}),
```
We use the format of GeoJSON as opposed to the native WFS. The WFS format defaults to GML and our service currently returns GML in YX coordinate order as opposed to XY. While OpenLayers can deal with this through a custom projection, for ease of use and cleanliness of the code in this demo we decided to simply use GeoJSON as output format.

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
Most of this section merely defines the URL we want our loader to use. This could be built more efficiently and most of the parameters could again come from an automated Capabilities reader.

The loader is also instructed to clear the layer on each redraw, as otherwise we would load the same features over and over with each request. This can also be mitigated with a more complex loader function.

Notably for us we have to define `outputFormat=GEOJSON` due to the format our source is expecting and `typeNames=TopographicArea`, since this defines the returned features.

We also define a `filter`, based on an XML format. This filter ensures we only request data fitting into the bounding box of our map window and only features that have a `DescriptiveGroup` of `Building`. You can add more filters, but the more filtering is required, especially spatial filters, the slower the response will be and the higher the chance of requests timing out.

```javascript
	strategy: ol.loadingstrategy.bbox,
	updateWhileInteracting: true
```
Both of these statements ensure we only try to load the Bounding Box (view extent) and the layer refreshes as the map moves. Otherwise, by default, WFS layers only refresh after a certain amount of change in resolution or position in OpenLayers.

#### You will need to start copying again from here

3. We define the WFS layer (not the source as this was done above) by adding the following below the `var wfsSource` section:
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

	`minResolution` and `maxResolution` ensure we don't ask for the layer to be loaded at "stupid" scales. Since the layer resolution (of the underlying WMTS) finishes at 0.109375 we define this as the minimum (inclusive) and since OSMM Topography Layer data doesn't appear until a resolution of 0.4375 we define the maximum as 0.875 (exclusive). This is a perfect example why defining resolutions explicitely during development is a good idea for reference purposes.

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

You will now see the VTS layers appear for all reasonable OpenData zoom levels and the WFS layer appear for the three most detailed zoom levels representing OSMM Topography Layer data. Note the speed difference in rendering and until all buildings are displayed - you may need to wait a few seconds after zooming to the detailed levels before you see any WFS features rendering.

<p align="center">
< [[Selective use of VTS]] | [[Querying the WFS]] >
</p>