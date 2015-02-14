En Apache 2.4 cargar los módulos:
```
a2enmod proxy

a2enmod proxy_balancer

a2enmod proxy_http

a2enmod status

a2enmod lbmethod_byrequests
```

el archivo de configuración debe quedar como sigue:

```
<VirtualHost *:80>
        ServerName www.example.com
        ServerAlias example.com
        DocumentRoot /var/www/
        ProxyRequests Off

        <Proxy *>
          Order deny,allow
          Allow from all
        </Proxy>

        ProxyPass /balancer-manager !
        ProxyPass / balancer://cluster/ stickysession=SESSIONID nofailover=On
        ProxyPassReverse / http://sever1.example.com:8080/
        ProxyPassReverse / http://server2.example.com:8081/
        <Proxy balancer://cluster>
          BalancerMember http://server1.example.com:8080
          BalancerMember http://server2.example.com:8081
          ProxySet lbmethod=byrequests
        </Proxy>

        <Location /balancer-manager>
          SetHandler balancer-manager
          Order deny,allow
          Allow from all
        </Location>
</VirtualHost>
```

reiniciar el servidor

```
service apache2 restart
```