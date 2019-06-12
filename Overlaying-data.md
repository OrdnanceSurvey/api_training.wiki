We are now going to add an external data source to our Map. For our example we will be using an Environment Agency Flood Risk Layer. This Layer is intended as a visual representation only and EA have advised that this layer is not suitable for flood risk planning. For us, the layer merely represents a reasonable data source with little configuration required.

The data layer in question is a WMS (Web Mapping Service), as opposed to our own WMTS (Web Map Tile Service). So first we need to define a new source in our mapping code.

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

2. Immediately following the source information add:
	```javascript
	var defra = new ol.layer.Tile({
		source: defraSource,
		opacity: 0.75
	})
	```
	This sets the source of the layer to the WMS we have defined and sets the whole layer transparent so we can see the underlying basemap. Have a play with the opacity value (range from 0 - 1) if you fancy.

3. Finally go to the `layers` section in the `map` definition and make sure it reads (watch the commas):
	```javascript
	layers: [
		basemap,
		defra
	],
	```

4. Save your working file again and refresh it in the browser. You should see a red tinted layer overlaying our basemap.

	Due to the nature of the WMS service standards we can't style this data any further. Unfortunately this means the buildings are now not particularly clear as the colour scheme clashes with ours.
	
	Thankfully our new VTS (Vector Tile Service) will be able to save the day - and do so efficiently.

<p align="center">
< [[Your first WMTS map]] | [[Viewing the VTS]] >
</p>