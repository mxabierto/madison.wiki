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
Header add Set-Cookie "ROUTEID=.%{BALANCER_WORKER_ROUTE}e; path=/" env=BALANCER_ROUTE_CHANGED
<VirtualHost *:80>
        ServerName www.example.com
        ServerAlias example.com
        ProxyRequests Off

        <Proxy balancer://cluster>
          BalancerMember http://server1.example.com:8080 route=1
          BalancerMember http://server2.example.com:8081 route=2
          ProxySet lbmethod=byrequests
        </Proxy>

        <Proxy *>
          Order deny,allow
          Allow from all
        </Proxy>
        ProxyPass / balancer://cluster/ stickysession=SESSIONID nofailover=On

</VirtualHost>
```

reiniciar el servidor

```
service apache2 restart
```