## Understanding your files

This tutorial assumes a very basic understanding of HTML, CSS, JavaScript and how they link together to create a dynamic web experience. If you are reasonably comfortable with all three, just skip to the header below and dive right in. If you want a little refresher, take a couple of minutes to understand our basic file structure and layout.

<details><summary>What's in the files?</summary>
<p>

### Your working file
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
	
	<!-- End of main page content -->

	<script type="text/javascript" src="common/lib/ol.js"></script> <!-- OL 5.3.0 -->
	<script type="text/javascript" src="common/lib/proj4.js"></script>
	<script type="text/javascript" src="common/main.js"></script>
  
	<!-- Begin of Main Map creation scripts -->
	<script type="text/javascript">
	
	</script>
	<!-- End of Main Map creation scripts -->
  
</body>
</html>
```
The **working file** contains the basic html framework for the project. Notably, we have already added a few required external dependencies (e.g. `<script type="text/javascript" src="common/lib/ol.js"></script>`). These could all be loaded from a content delivery network (CDN) meaning fewer files are required on your local machine. However, CDNs are not in our control, so for production applications it is often preferable to "lock in" a specific version of dependencies by making them available locally like we have here. Generally anything within the `common/lib` and `common/styles` folders is static content that does not need to be touched.

Other than that the framework has clearly laid out sections for editing and almost all of our editing will happen between the `<!-- Begin of Main Map creation scripts -->` and `<!-- End of Main Map creation scripts -->` markers.

### The common/main.js file
```js
var config = {
/** Edit this as appropriate, adding your own keys for the services.**/
	"keys": {
		"datahub": "PLACEHOLDER",
		"places": "PLACEHOLDER"
	},
	"urls" : {
		"wmts" : "https://api.os.uk/maps/raster/v1/wmts",
		"zxy" : "https://api.os.uk/maps/raster/v1/zxy",
		"wfs" : "https://api.os.uk/features/v1/wfs",
		"vts" : "https://api.os.uk/maps/vector/v1/vts/",
		"linked": "https://api.os.uk/search/links/v1/",
		"names" : "https://api.os.uk/search/names/v1/",
		"places" : "https://api.ordnancesurvey.co.uk/places/v1/addresses/"
	},
/** End of Key and URL configuration **/
/** DO NOT EDIT THIS SECTION UNLESS YOU ARE 100% SURE OF WHAT YOU'RE DOING! **/
	"projections" : {
		"EPSG:27700" : {
			"proj4js" : "+proj=tmerc +lat_0=49 +lon_0=-2 +k=0.999601 +x_0=400000 +y_0=-100000 +ellps=airy +towgs84=446.448,-125.157,542.060,0.1502,0.2470,0.8421,-20.4894 +datum=OSGB36 +units=m +no_defs",
			"extent" : [-238375.0,0,700000,1376256],
			"origin" : [-238375,1376256]
		}
	}
/** DO NOT EDIT ABOVE THIS LINE UNLESS YOU ARE 100% SURE OF WHAT YOU'RE DOING! **/
}

/** DO NOT EDIT THIS SECTION UNLESS YOU ARE 100% SURE OF WHAT YOU'RE DOING! **/

proj4.defs("EPSG:27700", config.projections["EPSG:27700"].proj4js);
ol.proj.proj4.register(proj4);
//ol.proj.setProj4(proj4);
var bng = new ol.proj.get('EPSG:27700');
bng.setExtent(config.projections["EPSG:27700"].extent);


/** DO NOT EDIT ABOVE THIS LINE UNLESS YOU ARE 100% SURE OF WHAT YOU'RE DOING! **/
```
This file comes with a host of warnings for a reason. We have it because the information within it is used across all of the `.html` files in this project. You could just as easily add this information into the actual individual files, it's just slightly easier to edit it in one place and to have it changed everywhere.

The only things you should ever need to edit in this file are the `"keys"`, by adding your own where the file says `"PLACEHOLDER"` and possibly some of the service URLs if they change over time. *(We know the OS Places API URL will likely change once the service is migrated to the OS Data Hub, though possibly not immediately.)*

One critical aspect of working in EPSG:27700 British National Grid (BNG) is that many mapping packages require the projection to be defined and set up. The latter half of this file does exactly that. This ensures we can use our data in BNG across all services we will be calling. There are multiple reputable sources for the proj4 definitions used to define the BNG, a quick google search should bring up a good variety.

If you have common JavaScript functions you would like to utilise across all of your `.html` files in the project, you can add them to the bottom of this file. This is purely a convenience for more experienced programmers.

### The common/main.css file
```css
@import url("styles/reset.css");
```
If you want to apply common styling across all of your `.html` files, this is the place to keep it.

At the moment all we do is reset the browser defined CSS rules to a blank canvas. This means all browsers **should** show the project in the same way. To be sure, just use Chrome like we did when we built the tutorial.

</p>
</details>

## Your first WMTS map

Let's start by setting up a basic web map using the OS Data Hub WMTS service.

1. Open your working file (`template.html` or the copy you have made of it) in a text editor.

	The file is currently a basic html frame with some pre-loaded javascript libraries.

	While we don't use it actively in this workshop we have included jQuery and jQueryUI in our libraries folder to enable basic interactions for those familiar with the library or style of coding. To add this simply include `common/lib/jquery-3.4.1.min.js` and `common/lib/jquery-ui.min.js`. If you don't know how, you will definitely not need it.

	OpenLayers (version 5.3.0) and the proj4js library provide the crucial mapping capabilities. The former will be our main mapping library, the latter is necessary to handle the British National Grid projection (EPSG:27700). You could also use Leaflet.js or other mapping libraries, but for this workshop we will focus on OpenLayers. OpenLayers is in active development and enhancements are constantly made. We wrote this workshop for 5.3.0 originally and have not experienced any major problems. Using a newer version may bring subtle changes to the code structure required.

	Our `main.js` file with some basic configurations and settings ensures all html files in the folder can share recurring configuration. The information contained within it could be placed directly into your html file instead. Take a look at this if you have the time, otherwise we will refer to it where we use elements out of it to make things clearer.

2. Where you can see the main page content markers in your **working file**
	```
	<!-- Add main page content here -->
	
	<!-- End of main page content -->
	```
	we first need to add our map container. To do this add the following in the blank line between the markers:
	```
	<div id="map" class="map"></div>
	```	
	This on its own will do nothing visible to our map, as we have not told OpenLayers to create a map yet.

3. To initiate OpenLayers we need to add a few things in between the `<script>   </script>` tags marked by `<!-- Begin/End of Main Map creation scripts -->`.

	The following code snippets have to be added one after another, but we will explain them along the way.

	First copy and paste this directly between the `<script>   </script>` tags towards the bottom of the working file.
	```javascript
	var projection = bng;
	var extent = projection.getExtent();
	var map;
	var wmtsResolutions = [896,448,224,112,56,28,14,7,3.5,1.75,0.875,0.4375,0.21875,0.109375];
	var wmtsMatrixIds = [0,1,2,3,4,5,6,7,8,9,10,11,12,13];
	```
	This sets up a few crucial pieces of information for OpenLayers.
	
	The `bng` variable is taken from our `common/main.js` file and includes the definition for the EPSG:27700 projection. This projection is not included by default in OpenLayers (and most other mapping libraries) and therefore has to be manually defined.

	The resolutions and matrixIds (read: Zoom Levels) can be loaded automatically from the GetCapabilities document of the service (see the `wmts.html` file for an example of this), but for ease of use and understanding we have defined them explicitly in this tutorial. We define them specifically as `wmtsResolutions` and `wmtsMatrixIds` for clarity reasons - more on that later.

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
	
	We could use the ZXY layer instead, the two are different only in the way they are called from within the mapping library. See the [OS API Examples](https://labs.os.uk/public/os-data-hub-examples/) pages for examples showing the differences between the two as well as implementations using other mapping libraries.

	`url: config.urls.wmts+'?key='+config.keys.datahub,` relates to the common/main.js file where we have previously included our OS Data Hub API key and the url for the wmts is also defined.

	The remaining parameters can be obtained from the technical documentation for the service or via the GetCapabilities response of the service.

5. Finally add this section below the previous to "paint" the map:
	```javascript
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

Whenever you run into problems during this workshop there are a few things you can try and check

* No application loading (completely blank screen)
	* Check that your working file is in the original folder (where you found template.html)
* Map tiles not displaying
	* API Key incorrect or not copied into the right place
	* main.js file not saved after adding the key
	* Data Hub Project does not contain the relevant API
* Hit F12 and take a look at the developer console for more information if you get stuck
	* After you press F12 you will see a developer console. The "Network" and "Console" tab are a developer's best friend when working within the browser. Anything in red in the console view will show errors (these are likely causing problems), yellow will be warnings (these can probably be safely ignored).
* Google it
	* Googling the problem, the specific error or a generic question including "OpenLayers" in your search term should provide you with a decent set of results. Anything on StackOverflow or StackGIS is usually a good starting point.

<p align="center">
< [[Data Hub registration]] | [[Overlaying data]] >
</p>