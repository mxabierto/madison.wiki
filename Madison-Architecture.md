## Core Stack
* PHP 5.4
* MySQL
* Linux
* Apache

## PHP Framework

Madison is build with [Laravel](http://laravel.com) as the back-end MVC framework and [AngularJS](http://angularjs.org) as the front-end MVC framework.

Madison uses the following development tools / dependency managers:
* Grunt (Gruntfile.js)
* Composer (composer.json)
* NPM (package.json)
* Bower (bower.json)

## Front-end Tools

Madison also uses a few front-end frameworks and tools.  We use [Compass](http://compass-style.org/) to handle our web assets, and also rely heavily on [Bootstrap](http://getbootstrap.com/) - especially it's fluid grid system. 

## 3rd-Party Integrations

Madison utilizes the [Annotator](http://annotatorjs.org) library for all of its annotations.

## Project Layout
```
* public/ // The web root and public files directory
  * build/ //All of the linted and minified front-end files ( built with `grunt build` )
    * app.js
    * app.css
    * app.map
  * bower_components/ //Any dependencies installed via Bower
  * img/ //images
  * css/ //stylesheets
  * sass/ //SCSS files ( compiled to css/ directory )
  * js/ // Javascript files
    * angular/ //Angular App
  * templates/ //Angularjs templates directory
  * config.rb // Compass configuration file
  
* bootstrap/ // Laravel bootstrap files ( Do not edit )

* app/ // Madison application files
  * storage/ // Caching storage directory ( must be writable by apache / webserver )
  * tests/ // Tests directory
  * database/ // Database migrations, seeds
  * commands/ // Laravel utility commands
  * models/  // Models directory
  * views/ // Views directory
  * controllers/  // Controllers directory
  * config/ // Application configs
  * routes.php // Routes
  * filters.php // Application & Route filters
  
  
* vendor/ // 3rd-party libraries loaded via Composer

* artisan // Laravel's command line utility
```

You can view the outstanding project issues [here](https://github.com/opengovfoundation/madison/issues)