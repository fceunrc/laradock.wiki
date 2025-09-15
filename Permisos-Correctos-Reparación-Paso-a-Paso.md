# Guía de permisos para proyectos con Laradock (Laravel + Moodle)

Este documento resume los pasos para solucionar errores de permisos en proyectos montados en contenedores con **Laradock**, aplicable a:

- `proyecto1`: aplicación Laravel
- `laradock`: entorno de contenedores
- `proyecto2`: aplicación Moodle, con carpetas `moodle/` y `moodledata/`

---

## 1. Pasos para corregir errores en Laravel (`proyecto1`)

**Objetivo:** que el proceso PHP-FPM (UID/GID=1000) pueda escribir en `storage/` y `bootstrap/cache`.

```bash
# 0) (opcional) detener contenedores
docker compose down

# 1) Dar propiedad del árbol del proyecto a tu usuario
sudo chown -R carlos:carlos ~/work/proyecto1

# 2) Crear carpetas requeridas
mkdir -p ~/work/proyecto1/storage/logs ~/work/proyecto1/bootstrap/cache

# 3) Permisos adecuados
chmod -R ug+rwX ~/work/proyecto1/storage ~/work/proyecto1/bootstrap/cache

# 4) (opcional, recomendado) ACLs para heredar permisos correctos
sudo setfacl -R  -m u:1000:rwx,g:1000:rwx ~/work/proyecto1/storage ~/work/proyecto1/bootstrap/cache
sudo setfacl -dR -m u:1000:rwx,g:1000:rwx ~/work/proyecto1/storage ~/work/proyecto1/bootstrap/cache

# 5) Levantar contenedores
docker compose up -d
```

**Checks dentro del contenedor:**

```bash
php -r 'echo is_writable("/var/www/storage/logs") ? "logs OK\n" : "logs NO\n";'
php -r 'echo is_writable("/var/www/bootstrap/cache") ? "cache OK\n" : "cache NO\n";'
```

---

## 2. Pasos para Moodle (`proyecto2`)

- `moodle/` (código): solo lectura en general.  
- `moodledata/`: **debe ser escribible** por PHP (archivos, cache, sesiones).

```bash
# Ownership del proyecto
sudo chown -R carlos:carlos ~/work/proyecto2

# Crear y preparar moodledata
mkdir -p ~/work/proyecto2/moodledata
chmod -R ug+rwX ~/work/proyecto2/moodledata

# (opcional) ACLs permanentes
sudo setfacl -R  -m u:1000:rwx,g:1000:rwx ~/work/proyecto2/moodledata
sudo setfacl -dR -m u:1000:rwx,g:1000:rwx ~/work/proyecto2/moodledata
```

En `config.php` de Moodle:

```php
$CFG->dataroot = '/var/www/moodledata';
```

Y montar `moodledata` en esa ruta dentro del contenedor.

**Check dentro del contenedor:**

```bash
php -r 'echo is_writable("/var/www/moodledata") ? "moodledata OK\n" : "moodledata NO\n";'
```

---

## 3. Estructura recomendada de carpetas

```
/ruta/de/trabajo/
├─ laradock/
├─ proyecto1/         # Laravel
│  ├─ bootstrap/cache/
│  └─ storage/
└─ proyecto2/         # Moodle
   ├─ moodle/
   └─ moodledata/
```

---

## 4. ¿Por qué falla?

1. **Bind mounts respetan permisos del host.**  
   El contenedor no puede escribir si en el host el UID que usa (1000 en este caso) no tiene permisos.

2. **Desalineación de usuarios.**  
   - Laradock corre PHP-FPM como UID/GID=1000.  
   - Si los archivos fueron creados como `root` o `www-data`, UID 1000 no tiene acceso.

3. **Solución:**  
   - Propietario = tu usuario del host (`carlos`).  
   - Permisos de escritura en `storage/`, `bootstrap/cache` y `moodledata/`.  
   - (Opcional) ACLs para heredar permisos y no repetir `chown/chmod` cada vez.

---

## 5. Scripts útiles

### Laravel – `fix-perms-laravel.sh`
```bash
#!/usr/bin/env bash
set -euo pipefail
PROY=~/work/proyecto1
sudo chown -R carlos:carlos "$PROY"
mkdir -p "$PROY/storage/logs" "$PROY/bootstrap/cache"
chmod -R ug+rwX "$PROY/storage" "$PROY/bootstrap/cache"
sudo setfacl -R  -m u:1000:rwx,g:1000:rwx "$PROY/storage" "$PROY/bootstrap/cache" || true
sudo setfacl -dR -m u:1000:rwx,g:1000:rwx "$PROY/storage" "$PROY/bootstrap/cache" || true
```

### Moodle – `fix-perms-moodle.sh`
```bash
#!/usr/bin/env bash
set -euo pipefail
BASE=~/work/proyecto2
sudo chown -R carlos:carlos "$BASE"
mkdir -p "$BASE/moodledata"
chmod -R ug+rwX "$BASE/moodledata"
sudo setfacl -R  -m u:1000:rwx,g:1000:rwx "$BASE/moodledata" || true
sudo setfacl -dR -m u:1000:rwx,g:1000:rwx "$BASE/moodledata" || true
```
