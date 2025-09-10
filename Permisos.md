#Error de escritura en laravel.log

`The stream or file "/var/www/storage/logs/laravel.log" could not be opened in append mode: Permission denied`

**Causa**:
El contenedor de PHP (o Nginx/FPM) no tiene permisos para escribir en el directorio storage/logs.

**Solución**:

Dentro del contenedor o desde tu host, ejecutá:

Entrar al contenedor de workspace o php-fpm

`docker-compose exec workspace bash`

Dar permisos al directorio storage

`chmod -R 775 storage bootstrap/cache`

Asegurarse que el usuario www-data sea dueño

`chown -R www-data:www-data storage bootstrap/cache`

#Error con bootstrap/cache

Error: The /var/www/bootstrap/cache directory must be present and writable.
**Causa**:

El directorio bootstrap/cache no existe o no tiene permisos de escritura.

**Solución**:

`mkdir -p bootstrap/cache && chmod -R 775 bootstrap/cache && chown -R www-data:www-data bootstrap/cache`

3. Recomendaciones adicionales

Si estás en Laradock, recordá que el usuario de ejecución de PHP-FPM suele ser www-data.

Podés cambiar el USER en el .env de Laradock:

`WORKSPACE_PUID=1000`

`WORKSPACE_PGID=1000`

`PHP_FPM_PUID=1000`

`PHP_FPM_PGID=1000`

(ajustar 1000 si tu UID/GID en el host es distinto).

Luego reconstruir los contenedores para que tome los cambios:

`docker compose build workspace php-fpm`

`docker compose up -d`
