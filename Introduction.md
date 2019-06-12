## Before you start

You will need to download the GitHub repository to your computer and unzip it to a location where you can edit the resulting files.

<details><summary>Click to show the current folder/file structure</summary>
<p>
(*italics* denotes a folder):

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

You will require a **text editor**. We recommend Notepad++ due to its small footprint and ease of use, though any good raw text editor will suffice.

The workshop has been developed and tested using **Google Chrome** as the displaying browser. If at all possible we would recommend you using the same browser. The material has not been designed to be cross-browser compatible, though most modern browsers should be able to cope with it.

## General guidance

This guide will make extensive use of code snippets and the `template.html` file found in the main directory.

While you can edit the `template.html` file directly for the workshop we would recommend making a copy and using this instead, keeping the original template file clean for another run through. Either way we are going to refer to your "working" file throughout the guide.

If at any point you want to start from the beginning simply re-download the GitHub repository again and start from scratch.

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