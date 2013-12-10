## Core Stack
* PHP ( _what is minimum version?_ )
* MySQL
* Linux
* Apache ( _could we run right now with another web server like nginx?_ )

## PHP Framework

Madison is build with [Laravel v.4](http://laravel.com) as the base framework.  It utilizes many of Laravel's utilities, but especiallt it's [Blade templating engine](http://laravel.com/docs/templates) and [Eloquent ORM](http://laravel.com/docs/eloquent).  

Included with Laravel is [Composer](http://getcomposer.org/) that makes it very easy to add new packages.  Here is the list of external packages that Madison uses:

```
"roumen/sitemap": "*", // Used to create Madison's sitemap
"loic-sharma/profiler": "1.1.*", // Application profiler ported from Laravel v.3 for debugging
"symfony/yaml": "*", // YAML support used with application credentials
"elasticsearch/elasticsearch": "~0.4", // Elasticsearch necessary for storing annotations
"illuminate/remote": "4.1.*@dev", // Remote package for deployments
"anahkiasen/rocketeer": "dev-master" // Rocketeer package for deployments ( similar to Capistrano )
```