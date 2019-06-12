While there are some legitimate uses for using a VTS in the way we have just seen, today we are only interested in two feature groups - Water and Buildings.

Unlike a WFS which allows us to filter the returned results by sending the filter query to the server, a VTS will return all of the features contained in the requested tiles and then rely on the client to style and filter. This approach has advantages and disadvantages, but crucially allows us great flexibility in dynamically styling features without needed extra requests to the service.

For our use case we are going to restrict the rendering of our features to only District Buildings and Water Courses.

1. Before the final `});` of our previous code snippet insert the following
	```javascript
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
	```
	This code will first remove all styles for layers we don't want (any of those not listed in the `if` clauses) and then replace the existing styles for those we do want.

	Strictly speaking this is a simple replacing of elements in the `style` JSON Object and not specific to creating the mapping, but to somebody not experienced in working with JSON this can look rather chaotic.

	The logic boils down to:
	* if the layer name in question is not one of the listed ones, then
		* delete the layer style definition.
	* otherwise
		* if the layer is a building layer, then
			* paint it green
		* if the layer is a water layer, then
			* paint it blue

2. Save your working file and reload it in your browser. You should now only see bright blue water courses and bright green buildings showing from the VTS.

	In essence you have highlighted specific features to stand out in relation to the underlying basemap and the environmental data.
	
	*If the colour scheme is not to your taste you can change it by adjusting the two `layer.paint['fill-color']` values in the code.

<p align="center">
< [[Viewing the VTS]] | [[Displaying the WFS]] >
</p>