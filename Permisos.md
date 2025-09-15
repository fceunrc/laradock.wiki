##  Opción .ENV
Configurar sus permisos de su usuario en .env
(carlos = 1000:1000)

PHP_FPM_PUID=1000
PHP_FPM_PGID=1000
WORKSPACE_PUID=1000
WORKSPACE_PGID=1000


Eso hace que el contenedor ejecute procesos PHP/Workspace con el mismo UID/GID que tu usuario (carlos = 1000:1000).

Limitación:
Esto no reescribe permisos de archivos que ya existen en el host.
Si tu proyecto (mdl, proyecto1, proyecto2) fue creado con root o www-data, los permisos incorrectos persisten y el contenedor no puede escribir.


Un script en el host que siempre dejás ejecutable y corrés después de clonar o hacer git pull:

```
#!/usr/bin/env bash
set -euo pipefail

PROYECTO=$1   # Ruta al proyecto
USUARIO=$(id -un)
GRUPO=$(id -gn)
UID=$(id -u)
GID=$(id -g)

echo ">> Arreglando permisos en $PROYECTO con UID=$UID GID=$GID"

# Ownership
sudo chown -R $USUARIO:$GRUPO "$PROYECTO"

# Dirs requeridos (Laravel o Moodle)
mkdir -p "$PROYECTO/storage/logs" "$PROYECTO/bootstrap/cache" "$PROYECTO/moodledata" || true

# Permisos básicos
chmod -R ug+rwX "$PROYECTO/storage" "$PROYECTO/bootstrap/cache" "$PROYECTO/moodledata" 2>/dev/null || true

# ACLs (para heredar permisos correctos)
sudo setfacl -R  -m u:$UID:rwx,g:$GID:rwx "$PROYECTO/storage" "$PROYECTO/bootstrap/cache" "$PROYECTO/moodledata" 2>/dev/null || true
sudo setfacl -dR -m u:$UID:rwx,g:$GID:rwx "$PROYECTO/storage" "$PROYECTO/bootstrap/cache" "$PROYECTO/moodledata" 2>/dev/null || true

echo ">> Permisos corregidos."
```

Lo usás así:

`./fix-perms.sh ~/work/proyecto1`
`./fix-perms.sh ~/work/proyecto2`


## Hook en docker-compose.override.yml

Podés crear un override para ejecutar un script de inicialización cada vez que levantes el contenedor. Ejemplo:

```
services:
  workspace:
    volumes:
      - ../proyecto1:/var/www
      - ../fix-perms.sh:/docker-entrypoint-init.d/fix-perms.sh
```

El script corre al inicio y ajusta permisos. Pero ojo:

Corre dentro del contenedor, y como es un bind mount, puede que no siempre logre cambiar permisos del host (depende de FS y ACLs).

Más frágil que hacerlo directamente en el host.


## Usar ACLs permanentes

Si tu FS lo soporta, podés aplicar ACLs heredadas una sola vez:

```
sudo setfacl -R -m d:u:1000:rwx,d:g:1000:rwx ~/work/proyecto1
sudo setfacl -R -m d:u:1000:rwx,d:g:1000:rwx ~/work/proyecto2
```

Así, todo lo que se cree nuevo bajo esas rutas ya sale con permisos correctos.
No tenés que volver a correr fix-perms, salvo que hayas ensuciado con sudo o root.


## Recomendación

consejo práctico: ENV + ACLs.
Dejá el script y, si alguna vez algo se rompe, lo corrés. Y con ACLs ya casi nunca vas a necesitarlo.

## docker-compose.override.yml
se supone la siguiente estructura

Supongo esta estructura (la tuya):
/home/carlos/work/
├─ laradock/ (aquí va el override)
├─ proyecto1/ (Laravel)
└─ proyecto2/
    ├─ moodle/ (código)
    └─ moodledata/ (datos, escribible)

#### docker-compose.override.yml (en work/laradock/)

Este servicio fixperms corre una vez, desde Alpine, como root, instala acl y ejecuta el script de permisos montado desde el host. Lo activás con un profile para no correrlo siempre.

```
services:
  # Auxiliar para corregir permisos en el host antes de levantar el stack
  fixperms:
    image: alpine:3.20
    user: "0:0"
    entrypoint: ["/bin/sh","-lc"]
    command: >
      apk add --no-cache acl &&
      /host/fix-perms.sh ${TARGET_UID:-1000} ${TARGET_GID:-1000}
      /code/proyecto1
      /code/proyecto1/storage
      /code/proyecto1/bootstrap/cache
      /code/proyecto2/moodledata
    volumes:
      - ../:/code:rw
      - ../fix-perms.sh:/host/fix-perms.sh:ro
    profiles: ["fixperms"]

  # (Opcional) Montaje explícito de moodledata en los servicios que usen PHP
  php-fpm:
    volumes:
      - ../proyecto1:/var/www:cached
      - ../proyecto2/moodledata:/var/www/moodledata:rw

  workspace:
    volumes:
      - ../proyecto1:/var/www:cached
      - ../proyecto2/moodledata:/var/www/moodledata:rw

  nginx:
    volumes:
      - ../proyecto1:/var/www:cached
      - ../proyecto2/moodledata:/var/www/moodledata:ro
```

#### Archivo: fix-perms.sh (en work/)

Script idempotente. Acepta: UID GID <rutas...>. Ajusta propiedad, permisos y ACLs heredables en las rutas dadas. Sirve para Laravel (storage/, bootstrap/cache) y para Moodle (moodledata/).

```
#!/usr/bin/env bash
set -euo pipefail

if [ $# -lt 3 ]; then
  echo "Uso: $0 <UID> <GID> <RUTA> [RUTA ...]" >&2
  exit 1
fi

TARGET_UID="$1"; shift
TARGET_GID="$1"; shift
PATHS=("$@")

echo ">> FixPerms: UID=$TARGET_UID GID=$TARGET_GID"
command -v setfacl >/dev/null 2>&1 || { echo ">> Advertencia: setfacl no disponible; se aplicarán chown/chmod básicos."; }

for P in "${PATHS[@]}"; do
  [ -e "$P" ] || { echo ">> Creando $P"; mkdir -p "$P"; }
  echo ">> Procesando $P"

  # Propiedad
  chown -R "$TARGET_UID":"$TARGET_GID" "$P"

  # Permisos razonables: dueño/grupo con RWX donde aplique
  chmod -R ug+rwX "$P"

  # ACLs (si están disponibles) para que todo lo nuevo herede permisos correctos
  if command -v setfacl >/dev/null 2>&1; then
    setfacl -R  -m u:"$TARGET_UID":rwx,g:"$TARGET_GID":rwx "$P" || true
    setfacl -dR -m u:"$TARGET_UID":rwx,g:"$TARGET_GID":rwx "$P" || true
  fi
done

echo ">> Listo."
```

#### Uso recomendado

Paso A — corregir permisos (una vez o cuando haga falta):

```
cd ~/work/laradock
docker compose --profile fixperms up --no-deps fixperms
```

Paso B — levantar servicios normalmente:

```
docker compose up -d orkspace php-fpm nginx mysql phpmyadmin redis
```

Checks rápidos (dentro de workspace):

```
docker compose exec workspace php -r 'echo is_writable("/var/www/storage/logs")?"logs OK\n":"logs NO\n";'
docker compose exec workspace php -r 'echo is_writable("/var/www/bootstrap/cache")?"cache OK\n":"cache NO\n";'
docker compose exec workspace php -r 'echo is_writable("/var/www/moodledata")?"moodledata OK\n":"moodledata NO\n";'
```
Por qué esto arregla el problema (y por qué fallaba)

Los bind mounts respetan permisos del host. Si storage/, bootstrap/cache o moodledata/ no son escribibles por el UID que corre PHP en el contenedor (en Laradock, PUID=1000), verás “Permission denied”.

El override + script:

Alinean UID/GID (usando TARGET_UID/GID, por defecto 1000).

Ajustan owner y permisos.

Configuran ACLs heredables para que los archivos nuevos ya nazcan correctos (menos “retrabajo”).

Variantes y consejos

Si tenés múltiples proyectos activos a la vez, considerá duplicar laradock por proyecto, o usar distintos profiles/APP_CODE_PATH_HOST para intercambiar el código montado.

Evitá usar sudo dentro del árbol del proyecto; si algo quedó como root o www-data, corré fixperms otra vez.

Si tu FS no soporta acl, el script igual funcionará con chown/chmod; solo perderás herencia automática (pequeño costo operativo).

