As an additional bonus we are going to query the data now. While our VTS currently doesn't hold much interesting attribution in it, once we add OSMM Topography Layer data, the ability to query the VTS will be a great addition to many workflows.

We are instead going to focus on the external WMS and our own WFS.

1. First, add the following between the `<style type="text/css"></style>` tags at the top of your working document:
	```css
	body {
		margin: 0;
		height: 100vh;
		display: flex;
		flex-direction: column;
	}
	#map {
		flex: 1 0 auto;
	}
	#info {
		border-top: 6px solid #453c90;
		background-color: white;
		position: absolute;
		top: 50%;
		left: 50%;
		transform: translate(-50%, -50%);
		padding: 60px 40px 20px 40px;
	}

	table, tr, th, td {
		text-align: left;
		border-collapse: collapse;
		border: none;
	}

	.hidden{
		display: none;
	}
	.close {
		border: none;
		font-size: 18px;
		position: absolute;
		top: 12px;
		right: 12px;
	}
	.close:hover {
		background-color: #f5f5f5;
	}
	```
	This sets up the necessary styling for our attribution box that we are going to display.

2. Next, immediately below `<div id="map" class="map"></div>` in your working document add:
	```
	<div id="info" class="info hidden">
		<button class="close" onclick="closeModal()">X</button>
		<div id="coords" class="coords"></div>
		<h2>Flood risk details</h2>
		<div id="wmsinfo" class="wmsinfo"></div>
		<h2>Building details</h2>
		<div id="wfsinfo" class="wfsinfo"></div>
	</div>
	```
	This creates the html elements we need to display the information.

3. Next, immediately below the `var map` section of our script add the following snippets one after another. We will again explain them as we go along:

	*
		```javascript
		var details = document.getElementById('info');
		var coords = document.getElementById('coords');
		var wfsinfo = document.getElementById('wfsinfo');
		var wmsinfo = document.getElementById('wmsinfo');
		```
		This merely sets up a few variables to the various html elements. This helps keep the code tidy but serves no actual procedural purpose.

	*
		```javascript
		select = new ol.interaction.Select();
		select.on('select', featureSelected);
		map.addInteraction(select);
		var selection = false;
		```
		OpenLayers supports selecting of rendered features. This means we don't have to make another call to the service to get the feature information, but instead can gather the information from the data received when we requested the features the first time.


	*
		```javascript
		map.on('singleclick', function(event){
			details.classList.remove('hidden');
			coords.innerHTML = '<p>You have selected: <br />Easting: '+event.coordinate[0]+'<br />Northing: '+event.coordinate[1]+'</p><br />';
			wmsSelected(event);
			if (selection == false) {
				if (map.getView().getZoom() >= 11) {
					wfsinfo.innerText = 'No building selected.';
				} else {
					wfsinfo.innerText = 'Building information not available at this zoom level, please zoom in.';
				}
			}
		});
		```
		Since a WMS (the DEFRA layer) doesn't carry feature information, but the information can be requested from the server, we need to register a click on the map layer and collect the coordinates.

		We can use these coordinates for all sorts, see the further thoughts section below. For now we are simply displaying them at the top of our information box.

	*
		```javascript
		function wmsSelected(event) {
			wmsinfo.innerHTML = '';
			var viewResolution = /** @type {number} */ (map.getView().getResolution());
			var url = defraSource.getGetFeatureInfoUrl(
				event.coordinate, viewResolution, 'EPSG:27700',
				{'INFO_FORMAT': 'text/html'}
			);
			if (url) {
				document.getElementById('wmsinfo').innerHTML = '<iframe seamless src="' + url + '"></iframe>';
			}
		}
		```
		The `wmsSelected` function is called by our "click event capture" code we just explained. This sends a request to the WMS service for information about the specific point we clicked.

		Annoyingly from a styling perspective the response is returned as html and the easiest way of including it is as an `<iframe>`. Yes - we shudder at the thought of that, but it is easiest for the demonstration.

	*
		```javascript
		function featureSelected(event) {
			wfsinfo.innerHTML = '';
			if(event.selected.length === 0) {
				selection = false;
				if (map.getView().getZoom() >= 11) {
					wfsinfo.innerText = 'No building selected.';
				} else {
					wfsinfo.innerText = 'Building information not available at this zoom level, please zoom in.';
				}
			} else {
				selection = true;
				wfsinfo.classList.remove('hidden');
				const feature = event.selected[0];
				let table = '<table><tr><th>Property</th><th>Value</th></ht></tr>';
				feature.getKeys().forEach(key => {
					const value = feature.get(key);
					if(typeof value === 'string') {
						table += '<tr><td>' + key + '</td><td>' + value + '</td></tr>';
					}
				});
				table += '</table>';
				wfsinfo.innerHTML = table;
			}
		}
		```
		The feature selection function `featureSelected` seems big, but in reality it only makes sure the feature information we already have is nicely rendered into a table structure. Thankfully we don't need to deal with overlapping features in this particular layer of the WFS, but this could be worked into the function via a loop of all selected features.

	*
		```javascript
		function closeModal() {
			select.getFeatures().clear();
			document.getElementById('info').classList.add('hidden');
		}
		```
		The last function allows us to close the overlay window containing the information by simply hiding it from view, while also clearing the `select` variable of any "residue" information.


4. Save your working document and reload it in the browser. Your working document should now look very similar to `complete.html` in your main folder.

As you click on parts of the map now a window should pop up showing you the layer information of the DEFRA WMS layer. If you zoom in far enough and click on one of the drawn WFS buildings (red outline, blue fill) you will see the DEFRA information for the exact location you clicked and the building information for the building you selected.

### Congratulation - you have reached the end of our workshop tutorial
Feel free to play with the parameters in your working file, fiddle with the styling or try out other wacky ideas. We are giving you some of those in the next section.

<p align="center">
< [[Displaying the WFS]] | [[Further thoughts]] >
</p>