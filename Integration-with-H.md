How it’s currently being done ( development ):

1.  Build extension front-end code and copy files to Madison assets directory
1.  Include embed.js on the bill pages
1.  Run H locally at localhost:5000 and ensure Elasticsearch running
  * All annotations are stored in Elasticsearch as JSON objects
  * You can take a look at the API description at localhost:5000/api ( or api.hypothes.is )

- Embed.js loads js/css assets including Angular app and guest.js
	- Embed.js checks for window.annotator and loads the assets if not found
	- guest.js builds annotator-frame and adds iframe’d app

Next steps:

1.  Host embed.js assets locally ( Assets included at bottom of page ).
1.  Host iframe'd assets locally ( Assets included at bottom of page ).

Questions: 

1.  How exactly is annotator-frame built?  Is this an annotator call or is this HTML built and injected?

1.  Assuming I load the necessary assets, can I change the `<body ng-app=”h”>` tag at localhost:5000 to a `<div ng-app=”h”>` tag and copy the HTML into a local template?

1.  Is there a way to restrict H to only a particular element on the page?  I only want the user being able to annotate the bill presented, not the whole page.

1.  What is the difference between guest.js and host.js?

Notes:
What cross-domain calls should I be removing?


Embed Assets:
```
http://localhost:5000/assets/lib/d3.js
http://localhost:5000/assets/lib/jquery-1.10.2.js
http://localhost:5000/assets/lib/jquery.scrollintoview.js
http://localhost:5000/assets/lib/jquery.ui.widget.js
http://localhost:5000/assets/lib/jquery.ui.autocomplete.js
http://localhost:5000/assets/lib/jquery.ui.core.js
http://localhost:5000/assets/lib/jquery.ui.widget.js
http://localhost:5000/assets/lib/jquery.ui.menu.js
http://localhost:5000/assets/lib/jquery.ui.position.js
http://localhost:5000/assets/lib/jquery-ui-smoothness.css
http://localhost:5000/assets/lib/jquery.ui.effect.js
http://localhost:5000/assets/lib/jquery.ui.effect-blind.js
http://localhost:5000/assets/lib/jquery.ui.effect-highlight.js
http://localhost:5000/assets/lib/jquery.ui.effect-forecolor-highlight.js
http://localhost:5000/assets/lib/jschannel.js
http://localhost:5000/assets/lib/gettext.js
http://localhost:5000/assets/locale/data.js // What role does this play?
http://localhost:5000/assets/lib/annotator.js
http://localhost:5000/assets/js/plugin/bridge.js
http://localhost:5000/assets/lib/annotator.document.js
http://localhost:5000/assets/js/plugin/heatmap.js
http://localhost:5000/assets/lib/annotator.texthighlights.js
http://localhost:5000/assets/js/dom_text_mapper.js
http://localhost:5000/assets/lib/annotator.domtextmapper.js
http://localhost:5000/assets/lib/annotator.textanchors.js
http://localhost:5000/assets/lib/diff_match_patch_uncompressed.js
http://localhost:5000/assets/js/text_match_engines.js
http://localhost:5000/assets/js/dom_text_matcher.js
http://localhost:5000/assets/lib/annotator.fuzzytextanchors.js
http://localhost:5000/assets/js/page_text_mapper_core.js
http://localhost:5000/assets/lib/annotator.pdf.js
http://localhost:5000/assets/js/plugin/toolbar.js
http://localhost:5000/assets/js/guest.js
http://localhost:5000/assets/js/host.js
http://localhost:5000/assets/css/inject.css
```

Iframe'd Assets:
```
```