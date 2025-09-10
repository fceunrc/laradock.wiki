`composer create-project laravel/laravel`

Este comando instala laravel y crea el composer

Para ejecutar y guardarlo en el directorio actual. Que es lo que pasará normalmente en Laradoc:

`composer create-project laravel/laravel`


## Mensaje 2 — Asistente
Perfecto, te explico paso a paso cómo hacerlo dentro de **Laradock** para tu proyecto `mdl`:

---

### 1. Confirmar la ruta del proyecto
En tu `.env` de **Laradock** ya definiste:

```env
APP_CODE_PATH_HOST=../mdl
```

Eso significa que Laradock montará el directorio `../mdl` (relativo a la carpeta `laradock`) dentro del contenedor.

---

### 2. Ingresar al contenedor `workspace`
Primero levantá los servicios de Laradock (ejemplo: nginx, mysql y workspace):

```bash
docker-compose up -d nginx mysql workspace
```

Luego entrá al contenedor `workspace`:

```bash
docker-compose exec workspace bash
```

---

### 3. Instalar dependencias con Composer
Ya dentro del contenedor, asegurate de estar en la carpeta del proyecto. Normalmente Laradock monta el código en `/var/www`, entonces deberías hacer:

```bash
cd /var/www
```

y ahí deberías ver el directorio de tu proyecto `mdl`.

Entonces corré:

```bash
cd mdl
composer install
```

Esto instalará todas las dependencias de Laravel.

---

### 4. Configuración de Laravel
Después de la instalación, ejecutá los pasos habituales de Laravel:

```bash
cp .env.example .env   # si aún no lo tenés
php artisan key:generate
php artisan migrate    # si necesitás migrar DB
```

---

**En resumen**: el `composer install` lo corrés **dentro del contenedor workspace de Laradock**, estando posicionado en la carpeta del proyecto (`/var/www/mdl`).  

---

¿Querés que te deje un mini script listo para levantar Laradock, entrar al contenedor y correr `composer install` de un tirón, sin tener que hacerlo manualmente cada vez?

---


1) **Verificar el document root activo**
```bash
docker-compose exec nginx sh -lc 'grep -Rn "root " /etc/nginx/conf.d'
```
- Si ves `root /var/www/public;`, entonces poné tus archivos estáticos en `/var/www/public`.

2) **Probar rápido**
Dentro del contenedor `workspace`:
```bash
docker-compose exec workspace bash
cd /var/www/public
echo "<h1>Hola desde public</h1>" > index.html
```
Ahora abrí `http://localhost/` (o el puerto que uses) y deberías verlo.

3) **¿Querés que sirva `/var/www` directamente?**  
Editá el sitio Nginx en `laradock/nginx/sites/*.conf` que esté activo (muchas veces `laravel.conf` o `default.conf`) y cambiá:
```nginx
root /var/www/public;
```
por
```nginx
root /var/www;
```
y asegurate de que tenga:
```nginx
index index.html index.htm index.php;
```
Luego validá y recargá Nginx:
```bash
docker-compose exec nginx nginx -t && docker-compose exec nginx nginx -s reload
```

4) **Confirmar el puerto**
Chequeá qué puerto publica Nginx:
```bash
docker-compose ps
```
Por defecto suele ser `80:80`. Si en tu `.env` de Laradock tenés `NGINX_HOST_HTTP_PORT=8080`, entonces entrá por `http://localhost:8080/`.

## Resumen
- Con `APP_CODE_PATH_HOST=../mdl`, tu proyecto queda en `/var/www`.
- Nginx casi seguro apunta a `/var/www/public` (estándar Laravel).
- Poné `index.html` en `/var/www/public` **o** cambia el `root` del vhost y recargá Nginx.
