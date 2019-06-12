First you will need and account on the [OS Data Hub](https://osdatahub.os.uk) and create a project, adding all 3 available APIs (WMTS, WFS, VTS) to this.

Copy the key for your project and open `common\main.js` in a text editor. If your file extensions are not visible this is the javascript file in the folder `common`.

Replace the word PLACEHOLDER in the following section in the file with your API Key:
```
	"keys": {
		"datahub": "PLACEHOLDER",
```

<p align="center">
< [[Introduction]] | [[Your first WMTS map]] >
</p>