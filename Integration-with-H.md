How it’s currently being done ( development ):

1.  Build extension front-end code and copy files to Madison assets directory
2.  Include embed.js on the bill pages
3.  Run H locally at localhost:5000 and ensure Elasticsearch running
  * All annotations are stored in Elasticsearch as JSON objects
  * You can take a look at the API description at localhost:5000/api ( or api.hypothes.is )

- Embed.js loads js/css assets including Angular app and guest.js
	- guest.js builds annotator-frame and adds iframe’d app

Next steps:

1.  How exactly is annotator-frame built?  Is this an annotator call or is this HTML built and injected?

2.  Assuming I load the necessary assets, can I change the `<body ng-app=”h”>` tag at localhost:5000 to a `<div ng-app=”h”>` tag and copy the HTML into a local template?

3.  Is there a way to restrict H to only a particular element on the page?  I only want the user being able to annotate the bill presented, not the whole page.

4.  Integrate Madison user system with H app.


Notes:
What cross-domain calls should I be removing?
