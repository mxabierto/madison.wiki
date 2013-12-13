__EDIT:__
Per Randall's advice, we're going to start with annotator and port the H code over into annotator plugins.

## How it’s currently being done ( development ):

1.  Build extension front-end code and copy files to Madison assets directory
1.  Include embed.js on the bill pages
1.  Run H locally at localhost:5000 and ensure Elasticsearch running
  * All annotations are stored in Elasticsearch as JSON objects
  * You can take a look at the API description at localhost:5000/api ( or api.hypothes.is )

- Embed.js loads js/css assets including Angular app and guest.js
	- Embed.js checks for window.annotator and loads the assets if not found
	- guest.js builds annotator-frame and adds iframe’d app

* * *

## Next steps:

1.  Load [Annotator](http://okfnlabs.org/annotator/) on document pages (only if a user is signed in) with its Markdown, Store, Permissions, Tags, and Unsupported plugins.
1.  Create JSON CRUD API for annotator to pass annotations to Elasticsearch via Laravel.
1.  Ensure Elasticsearch is running when loading Madison ( can this be done via a Laravel task? )
1.  Randall is going to start porting the front-end H code into Annotator plugins so that we can use it as such.
