## Before you start

1. Download the [GitHub repository](https://github.com/OrdnanceSurvey/api_training/) to your computer (or go straight to the downloadable file [here](https://github.com/OrdnanceSurvey/api_training/archive/master.zip)) 
2. Unzip the downloaded files to a location where you can edit them (anywhere on your local hard drive will be fine, try to avoid a OneDrive folder if you can)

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
* places_integration.html

`vts.html`, `wfs_display.html` and `wmts.html` show examples of how the services can be called in multiple ways. If you want to see this simply uncomment the commented code sections and comment out the existing ones. Use `/* */` to comment out whole blocks of code.

`template.html` is your raw template to work with during this workshop. `complete.html` represents the final workshop output if all steps are followed correctly.

`places_integration.html` shows an example of how to integrate the OS Places API and OS Names API with other services. Head to the last page in this tutorial to see a challenge based around this.

</p></details>

You will require a **text editor**. We recommend Notepad++ due to its small footprint and ease of use. If you are already familiar with the use of Integrated Development Environments (IDEs) or dedicated code editors, then feel free to use them. If you are not, stick with simplicity for now.

The workshop has been developed and tested using **Google Chrome** to view the results. We would recommend you using the same browser. 

## General guidance

This guide will make extensive use of code snippets and the `template.html` file found in the main directory.

While you can edit the `template.html` file directly for the workshop we recommend you make a copy and use this instead, keeping the original template file clean for another run through. Either way we are going to refer to your **working file** throughout the guide.

If at any point you need to start from the beginning, make another copy of the `template.html` file, or if things have gone totally wrong simply re-download the GitHub repository again and start from scratch.

Here's a reminder that clicking on `template.html` at the bottom of each section will show you the content of your **working** file at this stage. If you become stuck or your code stops working, simply copy and paste the displayed content into your working file (replacing its entire contents) and you are back in step with the tutorial.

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

</p>
</details>

<p align="center">
< [[Home]] | [[Data Hub registration]] >
</p>