Levantar un contenedor con mysql

```
docker run --name madison-mysql -e MYSQL_ROOT_PASSWORD=secretpassword -e MYSQL_DATABASE=madison_database -e MYSQL_USER=username -e MYSQL_PASS=password -d -v /data/mysql:/var/lib/mysql -p 3366:3306 mysql
```

Levantar un contenedor con la imagen de madison

```
docker run --name madison-app --link madison-mysql:mysql -d -p 8000:80 participa_web
```

Verificar la IP del contenedor de mysql

```
docker inspect mysqlcontainerid | python -c 'import json,sys;obj=json.load(sys.stdin);print obj[0]["NetworkSettings"]["IPAddress"]'
```

Configurar madison-app con la IP de la base de datos en app/config/database.php y reiniciar Apache

```
docker exec -it containerid /bin/bash/

docker exec -it containerid /usr/sbin/apachectl restart
```