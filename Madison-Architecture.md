## Core Stack
* PHP 5.5 ( required by Markdown package )
* MySQL
* Linux
* Apache

## PHP Framework

Madison is build with [Laravel v.4.1](http://laravel.com) as the base framework.  It utilizes many of Laravel's utilities, but especiallt it's [Blade templating engine](http://laravel.com/docs/templates) and [Eloquent ORM](http://laravel.com/docs/eloquent).  

Included with Laravel is [Composer](http://getcomposer.org/) that makes it very easy to add new packages.  Here is the list of external packages that Madison uses:

```
"roumen/sitemap": "*", // Used to create Madison's sitemap
"loic-sharma/profiler": "1.1.*", // Application profiler ported from Laravel v.3 for debugging
"symfony/yaml": "*", // YAML support used with application credentials
"elasticsearch/elasticsearch": "~0.4", // Elasticsearch necessary for storing annotations
"illuminate/remote": "4.1.*@dev", // Remote package for deployments
"anahkiasen/rocketeer": "dev-master" // Rocketeer package for deployments ( similar to Capistrano )
```

## Front-end Tools

Madison also uses a few front-end frameworks and tools.  We use [Compass](http://compass-style.org/) to handle our web assets, and also rely heavily on [Bootstrap](http://getbootstrap.com/) and [jQuery](http://jquery.com/). 

The front-end is moving toward an entire AngularJS app.  Right now, only the sidebar annotations are handled with Angular.

## 3rd-Party Integrations

Madison is being integrated with [Annotator](http://annotateit.org) to use it's annotation system.

## Project Layout
```
* public/ // The web root and public files directory
  * img/ //images
  * css/ //stylesheets
  * sass/ //SCSS files ( compiled to css/ directory )
  * js/ // Javascript files
    * angular/ //Angular App
  * packages/ // ( What is this? )
  * vendor/ //3rd party libraries
    * bootstrap/ // Bootstrap from Twitter
    * jquery/ // jQuery libraries
    * annotator/ // Annotator libraries
    * angular/ // AngularJS libraries
  * index.php //Laravel's index file
  * config.rb // Compass configuration file
  
* bootstrap/ // Laravel bootstrap files ( Do not edit )

* app/ // Madison application files
  * storage/ // Caching storage directory ( must be writable by apache / webserver )
    * cache/ //Laravel cache
    * docs/ //Madison document files
      * md/ //Document markdown files
      * html/ //Document html converted files
    * meta/ //Cache files for deployments / services
    * views/ //Cached Laravel views
    * logs/ //Laravel logs
    * sessions/ //Laravel session storage
  * tests/ // Tests directory
  * start/ // Laravel start directory - not used explicitly
  * lang/ // Laravel language helpers - not used explicitly
  * database/ // Database migrations, seeds, and - sqlite files ( not currently used )
  * commands/ // Laravel commands - not currently used
  * models/  // Models directory
  * views/ // Views directory
  * controllers/  // Controllers directory
  * config/ // Application configs
  * routes.php // Routes
  * filters.php // Application & Route filters
  
  
* vendor/ // 3rd-party libraries loaded via Composer

* server.php // Laravel server file ( Do not edit )

* phpunit.xml // PHPUnit testing configuration ( not currently used )

* composer.json // Composer packages configuration

* artisan // Laravel's command line utility
```

You can view the outstanding project issues [here](https://github.com/opengovfoundation/madison/issues)