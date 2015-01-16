La descripción del error y la solución está en [opengovfoundation#486](https://github.com/opengovfoundation/madison/issues/486)

En lugar del provision se puede hacer

php artisan migrate
php artisan db:seed

-------

Otra falla

Uncaught ReferenceError: angular is not defined 
app.js:7 (anonymous function)

El app.js seguro esta roto. Se arregla con un `grunt build`.

--------

En una máquina nueva me salió

Error: Could not find class apt for precise64.home on node precise64.home
Error: Could not find class apt for precise64.home on node precise64.home

sospecho que tiene que ver con la versión de vagrant y su integración con puppet https://docs.vagrantup.com/v2/provisioning/puppet_apply.html

en esta máquina vieja tengo vagrant viejo
Rod@HackBook ~/mx_a/p/madison/puppet (master) $ vagrant --version
Vagrant 1.4.3

Lo raro es que

Rod@HackBook ~/mx_a/p/madison (master) $ puppet module list
/Users/Rod/.puppet/modules
├── puppetlabs-apt (v1.7.0)
└── puppetlabs-stdlib (v4.5.0)

Hice upgrade y se arregló
$ vagrant --version
Vagrant 1.7.2

-----

cuando angular.js no es detectado, es necesario hacer bower install
cuando el app.js está roto, es necesario hacer grunt build

-----

vagrant@precise64:/vagrant$ php artisan migrate; php artisan db:seed
PHP Warning: require(/vagrant/bootstrap/../vendor/autoload.php): failed to open stream: No such file or directory in /vagrant/bootstrap/autoload.php on line 17
PHP Fatal error: require(): Failed opening required '/vagrant/bootstrap/../vendor/autoload.php' (include_path='.:/usr/local/zend/share/ZendFramework/library:/usr/local/zend/share/pear') in /vagrant/bootstrap/autoload.php on line 17
PHP Warning: require(/vagrant/bootstrap/../vendor/autoload.php): failed to open stream: No such file or directory in /vagrant/bootstrap/autoload.php on line 17
PHP Fatal error: require(): Failed opening required '/vagrant/bootstrap/../vendor/autoload.php' (include_path='.:/usr/local/zend/share/ZendFramework/library:/usr/local/zend/share/pear') in /vagrant/bootstrap/autoload.php on line 17
vagrant@precise64:/vagrant$

FIXES
1. opengovfoundation@2cbbc5c
2. vagrant@precise64:/vagrant$ composer install --no-dev

--------

cuando falla grunt build es necesario:

npm install
gem install compass
bower install
grunt build

-----

Cuando web inspector dice:

app.js:8 Uncaught Error: [$injector:modulerr] http://errors.angularjs.org/1.2.28/$injector/modulerr?p0=madisonApp&p1=Erro…%20%20%20at%20c%20(http%3A%2F%2F192.168.42.70%2Fbuild%2Fapp.js%3A8%3A21334)

hay que hacer `bower install` y `grunt build`
