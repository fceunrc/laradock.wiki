Para que Laravel se conecte al MySQL de Laradock con los valores que mostraste, poné esto en el .env de tu proyecto Laravel (/var/www/mdl/.env):

`DB_CONNECTION=mysql`

`DB_HOST=mysql          # nombre del servicio en docker-compose`

`DB_PORT=3306`

`DB_DATABASE=default`

`DB_USERNAME=default`

`DB_PASSWORD=secret`

### Notas importantes

DB_HOST debe ser mysql (el nombre del servicio del contenedor), no localhost. Esto aplica cuando tu app corre dentro de los contenedores (php-fpm/workspace).

Si te conectás desde tu máquina con un cliente (DBeaver, TablePlus, etc.), usá:

```
HOST: 127.0.0.1
PORT: 3306   # o el que tengas mapeado como MYSQL_PORT en Laradock
USER: default
PASS: secret
DB:   default

```

Probar conexión (opcional)

Dentro del contenedor workspace:

```
docker-compose exec workspace bash
mysql -hmysql -udefault -psecret -e "SHOW DATABASES;"
```

Problema común con MySQL 8.x

Si vieras un error del tipo Authentication plugin 'caching_sha2_password', es por el plugin de autenticación de MySQL 8. Soluciones típicas:

Actualizar PHP/cliente (las imágenes recientes de Laradock suelen ya soportarlo), o

Cambiar el plugin del usuario:

```
ALTER USER 'default'@'%' IDENTIFIED WITH mysql_native_password BY 'secret';
FLUSH PRIVILEGES;
```

Con eso, php artisan migrate debería funcionar desde el contenedor (workspace o php-fpm).


