# Ecosistema para desarrollo de módulos para Odoo

Este ecosistema contiene los ficheros necesarios para instalar en un sistema local odoo, requiere de Docker y Docker Compose para poder usar los contenedores, permitiendo el desarrollo de los módulos en el directorio `./addons` y que se montará en el directorio `/mnt/extra-addons` del contenedor de Odoo.

Es funcional en cualquier sistema operativo que soporte Docker y Docker Compose.

## Requisitos

- Docker
- Docker Compose

## Instalación

Para la instalación inicial del sistema de desarrollo de Odoo, se deben seguir los siguientes pasos que se enumeran a continuación y que se detallarán más abajo:

1. Abrir la carpeta del proyecto con VSCode (Sustituye a clonar el repositorio desde el repositorio remoto del proyecto)
2. Copiar el archivo `.env.example` a `.env`
3. Editar el archivo `.env` y configurar las variables de entorno
4. Generar certificado ssl localhost
5. Ejecutar `docker-compose up`
6. Abrir el navegador en `localhost`
7. Crear una nueva base de datos

### Clonar el repositorio

Para clonar el repositorio desde la terminar usaremos el siguiente comando:

```bash
git clone https://github.com/rutaValida/odoo-dev-ac.git
```

### Copiar el archivo `.env.example` a `.env`
_TODO:_ Instroducir los comandos para windows

Entramos en el directorio del repositorio clonado:

```bash
cd odoo-dev
```


Copiamos el archivo `.env.example` a `.env` desde la terminar usaremos el siguiente comando:

```bash
cp .env.example .env
```

Editamos el fichero desde la aplicación que más nos guste, por ejemplo:

```bash
vi .env
```

Configuraremos las variables de entorno en funcion de nuestras necesidades, teniendo en cuenta que la la variable
`PLUGINS_DIR=./addons` es el directorio donde se encuentran los módulos que queremos desarrollar y que subiremos al repositorio.

Respecto a la versión de Odoo, esta, se puede cambiar, en el env de prueba se usa por defecto la versión 17.0.

Para la variable `ODOO_TAG` se puede usar cualquiera de las versiones que se encuentran en el repositorio de Odoo en Docker Hub:

### Generar certificado ssl localhost

Para generar el certificado ssl localhost, ejecutaremos los siguientes comandos(en linux o mac):

**Para Windows en powershell**

Este comando permite meter los parametros de configuración inciales de la base de datos de Odoo de manera interactiva por la terminal.


    docker run -it --rm -v "/$((Get-Location).Path -replace '\\','/' -replace ':','')/docker/ssl:/data" alpine/openssl:latest req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /data/server.local.key -out /data/server.local.pem

**En bash**

```bash
mkdir -p ./docker/ssl
```

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ./docker/ssl/server.local.key -out ./docker/ssl/server.local.pem
``````

### Ejecutar de los contenedores


Para ejecutar el sistema de desarrollo de Odoo, usaremos el siguiente comando, tanto para bash como para powershell:

```bash
docker-compose up
```


Este comando, la primera vez, descargará las imágenes de Docker y ejecutará los contenedores necesarios para el desarrollo de Odoo.

Como se han indicado en el .env se montará el directorio para el desarrollo de plugins en el directorio que se ha definido en la variable `PLUGINS_DIR`

Para detenerlo basta con ejecutar `Ctrl+C` en la terminal donde se ha ejecutado el comando.

### Abrir el navegador en `localhost`

Para acceder a Odoo, abriremos el navegador en la dirección `localhost`, se nos redireccionará al https y tendremos que aceptar la conexión.

Se mostrará la pantalla siguiente:

![Pantalla de inicio de Odoo 17](./docs/imgs/inicio.png "Pantalla de creación base de datos de Odoo 17")

La primera vez que accedamos a Odoo, nos pedirá que creemos una nueva base de datos, rellenaremos los datos y se deberá guardar la clave que nos proporciona, ya que la necesitaremos para acceder a la base de datos desde el cliente de Odoo si queremos hacer copias restaurar o realizar cualquiera de las operaciones sobre base de datos.

Los datos que rellenemos en Email y Password serán los que usaremos para acceder a Odoo.

## Desarrollo de módulos

Para el desarrollo de los modulos se debe revisar la documentación oficial en:

<https://www.odoo.com/documentation/17.0/>

Para crear la estructura de un módulo, se puede usar el comando `odoo scaffold` que se puede ejecutar desde la terminal con el siguiente comando:

_TODO:_ Instroducir los comandos para windows
```bash
docker-compose exec odoo odoo scaffold <nombre_modulo> /mnt/extra-addons
```

## PgAdmin

Adicionalmente se ha incluido un contenedor con PgAdmin para poder acceder a la base de datos de Odoo, para ello se debe acceder a la dirección <http://localhost:5050>`.

Si se modifica ha cambiado en el .env el valor de DB_USER, se deberá cambiar el valor en el fichero docker/pgadmin/servers.json también.
