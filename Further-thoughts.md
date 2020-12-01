If you hold an OS Places API key, you could try to get the address of a selected building. The service configuration details are in the main.js file. Take a look at [OS API Docs](https://apidocs.os.uk) for details on the OS Places API.
There are a number of possible ways to achieve this. You could try using a "nearest to coordinate" approach. Or try supplying the building polygon to the OS Places API to find all addresses contained within it. Another option presents itself by using the TOID of the building polygon and through the Open Linked Identifiers API returning the BLPU UPRN, which in turn can be used to query OS Places API very efficiently.

You can also integrate the OS Names API. Using this you could create a gazetteer search for users to center the map on their location of choice, or use it to find postcodes, transport hubs or many other things in the vicinity of a given location.

Take a look at the `places_integration.html` example for some ideas on how this could be done. How about combining the workshop output with the lookups in `places_integration.html`?

**Happy experimenting and exploring**

Finally - The code style we have used for this workshop is very basic for ease of understanding. A much more robust and modern approach can be found in our [OS API Examples](https://labs.os.uk/public/os-data-hub-examples/) and our [OS Data Hub API Demos GitHub Repo](https://github.com/OrdnanceSurvey/OS-Data-Hub-API-Demos/). These include examples of how to use other mapping libraries as well.

<p align="center">
< [[Querying the WFS]]
</p>