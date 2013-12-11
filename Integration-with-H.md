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

1.  Host embed.js assets locally ( Assets included at bottom of page ).
1.  Host iframe'd assets locally ( Assets included at bottom of page ).
1.  Copy body HTML from localhost:5000/app into local template
  * Convert the body tag to a div tag
1.  Create annotator-frame ( ?? )
1.  Set the API location using `<link rel="service" type="application/annotatorsvc+json" href="http://localhost:5000/api//">`
  * Is that how the app finds the API?
1.  Create API endpoints in Madison
1.  Integrate User system ( ?? )
  * Users must be logged in to load H in the first place
1.  Restrict users to only editing the bill content

* * *

## Questions: 

1.  How exactly is annotator-frame built?  Is this an annotator call or is this HTML built and injected?
1.  Assuming I load the necessary assets, can I change the `<body ng-app=”h”>` tag at localhost:5000 to a `<div ng-app=”h”>` tag and copy the HTML into a local template?
1.  Is there a way to restrict H to only a particular element on the page?  I only want the user being able to annotate the bill presented, not the whole page.
1.  What is the difference between guest.js and host.js?
1.  What cross-domain calls should I be removing?

###Embed Assets:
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
<link rel="stylesheet" href="http://localhost:5000/assets/lib/jquery-ui-smoothness.css?c93cb50e">
    <link rel="stylesheet" href="http://localhost:5000/assets/lib/visualsearch.css?ac228da8">
    <link rel="stylesheet" href="http://localhost:5000/assets/css/sidebar.min.css?08dcc3c6">
    <script src="https://ajax.googleapis.com/ajax/libs/webfont/1/webfont.js" type="text/javascript" async=""></script><script type="text/javascript" src="http://localhost:5000/assets/lib/jquery-1.10.2.js?91515770"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/jquery.mousewheel.js?214ee334"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/angular.js?bbc5627b"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/angular-bootstrap.js?b2f21609"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/angular-resource.js?e846e62c"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/angular-route.js?42e1df98"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/angular-sanitize.js?241d8f4e"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/gettext.js?946e49b9"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/locale/data.js?8b715a6c"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/annotator.js?10d1fd53"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/annotator.auth.js?9e03d36c"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/js/plugin/bridge.js?58aeb101"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/js/plugin/discovery.js?57cc9d25"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/annotator.permissions.js?25298172"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/annotator.store.js?91e2e24f"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/js/plugin/threading.js?68538a1b"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/annotator.document.js?a138e9f7"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/jschannel.js?2f510985"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/jwz.js?778a18da"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/Markdown.Converter.js?d9fc9b1b"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/polyfills/raf.js?e9cfa896"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/sockjs-0.3.4.js?1ba7b31b"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/jquery.ui.widget.js?bddbabe4"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/jquery.ui.autocomplete.js?9979e47b"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/jquery.ui.core.js?67e9965f"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/jquery.ui.menu.js?d5c1cd9f"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/jquery.ui.position.js?fe73e7c3"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/jquery.ui.effect.js?77ee3f3a"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/jquery.ui.effect-blind.js?607efd93"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/jquery.ui.effect-highlight.js?0da42fff"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/jquery.ui.effect-forecolor-highlight.js?7f3011ef"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/tag-it.js?d75aabd1"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/underscore-1.4.3.js?26df1983"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/backbone-0.9.10.js?091e34d6"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/visualsearch.js?ccead602"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/lib/uuid.js?e832a7d2"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/js/app.js?b5d96514"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/js/controllers.js?89e5d5ea"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/js/filters.js?089bd367"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/js/flash.js?d2eb17f2"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/js/directives.js?909816af"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/js/app_directives.js?6a99e3f5"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/js/displayer.js?5cca8579"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/js/services.js?abaa8ee8"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/js/streamfilter.js?d5d894cc"></script>
    <script type="text/javascript" src="http://localhost:5000/assets/js/streamsearch.js?d38a98bb"></script>
    <script type="text/javascript" defer="defer">WebFontConfig = {
  google: {
    families: [
      'Merriweather',
      'Source+Sans+Pro:400,600:latin,latin-ext'
    ]
  }
};
(function() {
  var wf = document.createElement('script');
  wf.src = 'https://ajax.googleapis.com/ajax/libs/webfont/1/webfont.js';
  wf.type = 'text/javascript';
  wf.async = 'true';
  var s = document.getElementsByTagName('script')[0];
  s.parentNode.insertBefore(wf, s);
})();
</script>
```