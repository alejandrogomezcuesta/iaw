# Apache y PHP-FPM para probar proyectos web

En esta guía instalaremos Apache y PHP en Debian o Ubuntu. Apache recibirá las
peticiones del navegador y PHP-FPM ejecutará los ficheros PHP. La comunicación
entre ambos se realiza mediante FastCGI, normalmente a través de un *socket*
local.

## 1. Instalar Apache y PHP-FPM

Actualiza la lista de paquetes e instala Apache, PHP-FPM y PHP-CLI. PHP-CLI nos
servirá para comprobar la sintaxis desde la terminal:

```bash
sudo apt update
sudo apt install apache2 php-fpm php-cli
```

Si también vas a conectar PHP con MariaDB o MySQL, instala su extensión:

```bash
sudo apt install php-mysql
```

Comprueba que los servicios están activos:

```bash
sudo systemctl status apache2
```

PHP-FPM tiene un nombre de servicio con versión, por ejemplo `php8.4-fpm`.
Consulta qué versión está instalada y sustituye `X.Y` por ella:

```bash
php -v
sudo systemctl status phpX.Y-fpm
```

## 2. Conectar Apache con PHP-FPM

Apache necesita los módulos `proxy` y `proxy_fcgi` para enviar a PHP-FPM las
peticiones de ficheros PHP. Habilítalos y consulta qué configuración FPM está
disponible:

```bash
sudo a2enmod proxy_fcgi setenvif
ls /etc/apache2/conf-available/php*-fpm.conf
```

El nombre del fichero incluye la versión de PHP. Por ejemplo, si el listado
muestra `php8.4-fpm.conf`, habilita esa configuración así:

```bash
sudo a2enconf php8.4-fpm
sudo apache2ctl configtest
sudo systemctl reload apache2
```

Usa el nombre que corresponda a tu instalación, que puede no ser `php8.4-fpm`.
Si `configtest` termina con `Syntax OK`, Apache puede aplicar los cambios. La
configuración habilitada indica a Apache cómo comunicarse con el socket de
PHP-FPM.

## 3. Directorios y ficheros importantes

| Ruta | Función |
| --- | --- |
| `/etc/apache2/` | Configuración general de Apache. |
| `/etc/apache2/sites-available/` | Definiciones de sitios web disponibles. |
| `/etc/apache2/sites-enabled/` | Sitios que Apache tiene habilitados. |
| `/etc/apache2/sites-available/000-default.conf` | Sitio HTTP predeterminado; suele contener `DocumentRoot /var/www/html`. |
| `/var/www/html/` | Directorio raíz de documentos predeterminado. Apache busca aquí las páginas del sitio por defecto. |
| `/etc/apache2/conf-available/phpX.Y-fpm.conf` | Configuración que conecta Apache con PHP-FPM. |
| `/etc/php/X.Y/fpm/php.ini` | Opciones de PHP-FPM. Los cambios en este fichero no tienen por qué afectar a PHP-CLI. |
| `/run/php/phpX.Y-fpm.sock` | Socket local que suele utilizar Apache para comunicarse con PHP-FPM. Se crea al arrancar FPM. |
| `/var/log/apache2/access.log` y `/var/log/apache2/error.log` | Registros de peticiones y errores de Apache. |

`X.Y` representa la versión instalada, por ejemplo `8.4`. El valor de
`DocumentRoot` es especialmente importante: indica desde qué carpeta se sirven
los ficheros del sitio. Puedes consultarlo en la configuración activa:

```bash
grep -R "DocumentRoot" /etc/apache2/sites-available/
```

## 4. Crear un proyecto y probar PHP

La opción más directa para empezar es crear una subcarpeta dentro del
`DocumentRoot` existente. Así no hace falta cambiar la configuración de Apache
ni crear un sitio virtual nuevo.

Creamos un proyecto de prueba y damos a Apache permiso para leer sus ficheros:

```bash
sudo mkdir -p /var/www/html/prueba-php
sudo chown -R "$USER":www-data /var/www/html/prueba-php
sudo find /var/www/html/prueba-php -type d -exec chmod 2750 {} \;
sudo find /var/www/html/prueba-php -type f -exec chmod 0640 {} \;
```

El propietario sigue siendo tu usuario para que puedas editar el proyecto; el
grupo `www-data` permite que Apache lea los ficheros. En Visual Studio Code,
crea `/var/www/html/prueba-php/index.php` con este contenido:

```php linenums="1"
<?php
echo "<h1>PHP funciona</h1>";
echo "<p>Versión de PHP: " . PHP_VERSION . "</p>";
```

Primero comprueba la sintaxis del fichero desde la terminal:

```bash
php -l /var/www/html/prueba-php/index.php
```

El resultado esperado es `No syntax errors detected`. Después, solicita la
página a Apache:

```bash
curl -i http://127.0.0.1/prueba-php/
```

También puedes abrir `http://<IP_DEL_SERVIDOR>/prueba-php/` en el navegador.
Deberías ver el mensaje y la versión de PHP, no el código fuente del fichero.
Si aparece el código PHP como texto o se descarga el fichero, PHP-FPM no está
conectado correctamente con Apache. Revisa la configuración habilitada, el
estado del servicio FPM y `/var/log/apache2/error.log`.

## 5. ¿Hay que cambiar `DocumentRoot` para cada proyecto?

No. Para prácticas pequeñas, guarda cada proyecto en una subcarpeta del
`DocumentRoot` actual:

```text
/var/www/html/
├── prueba-php/
│   └── index.php
└── mi-proyecto/
    └── index.php
```

Se accede a cada carpeta con una ruta distinta, por ejemplo
`http://<IP_DEL_SERVIDOR>/mi-proyecto/`. Esta es la alternativa más sencilla:
no se modifica `DocumentRoot` ni se crean configuraciones nuevas.

Si quieres que el proyecto se abra directamente en la raíz del sitio o utilizar
un nombre como `mi-proyecto.test`, configura un sitio virtual propio en
`/etc/apache2/sites-available/`. Allí se define su `DocumentRoot` y, si el
proyecto está fuera de las carpetas web habituales, los permisos de acceso
`<Directory>`. Esto permite mantener los proyectos separados, pero requiere
más configuración. No es necesario para las primeras pruebas.

## 6. Editar proyectos con Visual Studio Code

Visual Studio Code es el editor; Apache y PHP-FPM se ejecutan en el servidor.
Si Apache está en una máquina virtual o en otro equipo, una forma cómoda de
editar allí los ficheros es instalar en VS Code la extensión **Remote - SSH**,
conectarse al servidor y abrir la carpeta del proyecto, por ejemplo
`/var/www/html/prueba-php`. Así editas los mismos ficheros que Apache sirve.

Si no utilizas Remote - SSH, puedes editar una copia local y transferirla al
servidor, aunque tendrás que mantener sincronizados ambos directorios. En
cualquier caso, Apache necesita permiso de lectura y acceso a los directorios
del proyecto.

## 7. Trabajar con VS Code y Apache/PHP en Docker

En Docker, lo habitual es que el código del proyecto esté en una carpeta del
equipo y se comparta con el contenedor mediante un *bind mount*. VS Code abre
esa carpeta local para editarla; al guardar, el cambio queda disponible
inmediatamente dentro del contenedor. No hace falta editar los ficheros del
contenedor a mano.

Si Apache y PHP-FPM están en contenedores distintos, monta el proyecto en ambos
con la misma ruta de destino. Apache necesita leer los ficheros y PHP-FPM debe
poder encontrar el fichero solicitado:

```yaml
services:
  apache:
    ports:
      - "8080:80"
    volumes:
      - ./mi-proyecto:/var/www/html
  php:
    volumes:
      - ./mi-proyecto:/var/www/html
```

Este fragmento se añade a la configuración de servicios que ya tengas; no
sustituye la configuración FastCGI que conecta Apache con el servicio `php`.
El `DocumentRoot` configurado en Apache debe coincidir con la ruta montada
(`/var/www/html` en el ejemplo), y PHP-FPM debe tener acceso al mismo proyecto.
Inicia los servicios con `docker compose up -d` y abre
`http://localhost:8080/` en el navegador.

En VS Code, selecciona **Archivo > Abrir carpeta...** y abre la carpeta que
contiene el proyecto y su `compose.yaml` o `docker-compose.yml`. La extensión
**Docker** ayuda a consultar y administrar los contenedores. También se puede
usar **Dev Containers** para abrir VS Code dentro de un contenedor preparado
para desarrollo; para una primera práctica, editar la carpeta local compartida
con un *bind mount* suele ser más sencillo.

> **Atención:** la imagen oficial `php:8.4-apache` combina Apache y PHP en un
> contenedor, pero normalmente integra PHP con el módulo de Apache, no con
> PHP-FPM. Para practicar con esta configuración más moderna que separa Apache y PHP,
> utiliza una configuración con Apache y un servicio PHP-FPM conectados por FastCGI,
> como en el ejemplo de dos servicios.