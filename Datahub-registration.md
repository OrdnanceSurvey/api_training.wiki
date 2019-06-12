First you will need and account on the [OS Datahub](https://osdatahub.os.uk) and create a project, adding all 3 available APIs (WMTS, WFS, VTS) to this.

Copy the key for your project and open `common\main.js` in a text editor. If your file extensions are not visible this is the javascript file in the folder `common`.

Replace the word PLACEHOLDER in the following section in the file with your API Key:
```
	"keys": {
		"datahub": "PLACEHOLDER",
```

< [Home](https://github.com/OrdnanceSurvey/DOMM_workshop_180619/wiki) | [[Datahub registration|Datahub-registration]] >