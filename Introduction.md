## Before you start

You will need to download the [GitHub repository](https://github.com/OrdnanceSurvey/os-data-hub_introduction/) to your computer (or go straight to the downloadable file [here](https://github.com/OrdnanceSurvey/os-data-hub_introduction/archive/master.zip)) and unzip it to a location where you can edit the resulting files.

<details><summary>Click to show the current folder/file structure</summary>
<p>
(**italics** denotes a folder):

* *common*
	* *lib*
		* *ol-mapbox-style*
			* LICENSE
			* olms.js
		* jquery-3.4.1.min.js
		* jquery-ui.min.js
		* ol.js
		* proj4.js
	* *styles*
		* ol.css
		* reset.css
	* main.css
	* main.js
* README.md
* complete.html
* template.html
* vts.html
* wfs_display.html
* wmts.html

The `vts.html`, `wfs_display.html` and `wmts.html` files are intended as samples of how the individual services can be used, with `complete.html` being the final demonstration produced by the workshop.

</p></details>

You will require a **text editor**. We recommend Notepad++ due to its small footprint and ease of use.

The workshop has been developed and tested using **Google Chrome** to view the results. We would recommend you using the same browser. 

## General guidance

This guide will make extensive use of code snippets and the `template.html` file found in the main directory.

While you can edit the `template.html` file directly for the workshop we would recommend making a copy and using this instead, keeping the original template file clean for another run through. Either way we are going to refer to your **working file** throughout the guide.

If at any point you want to start from the beginning simply re-download the GitHub repository again and start from scratch.

Here's a reminder that clicking on `template.html` at the bottom of each section will show you the content of your **working** file at this stage. If you become stuck or your code stops working, simply copy and paste the displayed content into your working file (replacing its contents) and you are good to continue.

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
	
	<!-- End of main page content -->

	<script type="text/javascript" src="common/lib/jquery-3.4.1.min.js"></script>
	<script type="text/javascript" src="common/lib/jquery-ui.min.js"></script>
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

</p>
</details>

<p align="center">
< [[Home]] | [[Data Hub registration]] >
</p>