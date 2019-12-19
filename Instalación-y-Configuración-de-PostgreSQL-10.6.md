##### [Preparación del servidor Ubuntu](https://github.com/concytec-pe/DSpace/wiki/Preparaci%C3%B3n-del-servidor-Ubuntu) \ Instalación y Configuración de PostgreSQL 10.6
<br>

### Índice

1. [Instalación](https://github.com/concytec-pe/DSpace/wiki/Instalaci%C3%B3n-y-Configuraci%C3%B3n-de-PostgreSQL-10.6#instalaci%C3%B3n)
2. [Configuración](https://github.com/concytec-pe/DSpace/wiki/Instalaci%C3%B3n-y-Configuraci%C3%B3n-de-PostgreSQL-10.6#configuraci%C3%B3n)
3. [Creación del usuario de base de datos "dspace"](https://github.com/concytec-pe/DSpace/wiki/Instalaci%C3%B3n-y-Configuraci%C3%B3n-de-PostgreSQL-10.6#creaci%C3%B3n-del-usuario-de-base-de-datos-dspace)
4. [Creación de la base de datos "dspace"](https://github.com/concytec-pe/DSpace/wiki/Instalaci%C3%B3n-y-Configuraci%C3%B3n-de-PostgreSQL-10.6#creaci%C3%B3n-de-la-base-de-datos-dspace)

***

### Instalación
* Descargar e Instalar PostgreSQL

```console
ubuntu_user@ubuntu:~$ sudo apt-get --assume-yes install postgresql postgresql-contrib
```

* Ingresar al usuario Posgres

```console
ubuntu_user@ubuntu:~$ sudo su postgres
```

* Verificar Instalación

```console
postgres@ubuntu:~$ psql -V
```

* Se muestra en consola lo siguiente:

```console
psql (PostgreSQL) 10.6 (Ubuntu 10.6-0ubuntu.18.04.1)
```

* Salir del usuario PostgreSQL

```console
postgres@ubuntu:~$ exit
```

***
_**Nota**: Cabe destacar que apartir de este punto la guía de **Instalación y Configuración de PostgreSQL 10.6** también aplica para la Versión **9.5** de PostgreSQL_
<br>
### Configuración:


```console
ubuntu_user@ubuntu:~$ sudo sed -i 's/ident/trust/' /etc/postgresql/10/main/pg_hba.conf
ubuntu_user@ubuntu:~$ sudo sed -i 's/md5/trust/' /etc/postgresql/10/main/pg_hba.conf
ubuntu_user@ubuntu:~$ sudo sed -i 's/peer/trust/' /etc/postgresql/10/main/pg_hba.conf
```
_**Nota**: La dirección del directorio varía según la versión de PostgreSQL, en esta caso se esta trabajando
con la versión **10**_
<br><br>
* Abrir el editor para validar las modificaciones:

```console
ubuntu_user@ubuntu:~$ sudo nano  /etc/postgresql/10/main/pg_hba.conf
```

* El archivo debe tener las siguientes caracteristicas

```sh
# DO NOT DISABLE!
# If you change this first entry you will need to make sure that the
# database superuser can access the database using some other method.
# Noninteractive access to all databases is required during automatic
# maintenance (custom daily cronjobs, replication, and similar tasks).
#
# Database administrative login by Unix domain socket
local   all             postgres                                trust

# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     trust
# IPv4 local connections:
host    all             all             127.0.0.1/32            trust
# IPv6 local connections:
host    all             all             ::1/128                 trust
# Allow replication connections from localhost, by a user with the
# replication privilege.
#local   replication     all                                     trust
#host    replication     all             127.0.0.1/32            trust
#host    replication     all             ::1/128                 trust
```

* Ingresar temporalmente con el usuario **postgres** :

```console
ubuntu_user@ubuntu:~$ sudo su postgres
```

* Agregar al final del archivo **pg_hba.conf** :

```console
postgres@ubuntu:~$ echo "local dspace dspace md5" >> /etc/postgresql/10/main/pg_hba.conf
```
_**Nota**: La dirección del directorio varía según la versión de PostgreSQL, en esta caso se esta trabajando_
_con la versión 10_
<br><br>
* Editar el archivo **postgresql.conf**, ubicar la variable _max_connections_ y cambiar su valor a _300_ conexiones:

```console
postgres@ubuntu:~$ nano /etc/postgresql/10/main/postgresql.conf
```
_**Nota**: La dirección del directorio varía según la versión de PostgreSQL, en esta caso se esta trabajando
con la versión **10**_
<br><br>
* El archivo debe tener las siguientes caracteristicas:

```sh
#------------------------------------------------------------------------------
# CONNECTIONS AND AUTHENTICATION
#------------------------------------------------------------------------------
# - Connection Settings -
#listen_addresses = 'localhost'         # what IP address(es) to listen on;
                                        # comma-separated list of addresses;
                                        # defaults to 'localhost'; use '*' for$
                                        # (change requires restart)
port = 5432                             # (change requires restart)
max_connections = 300                   # (change requires restart)
#superuser_reserved_connections = 3     # (change requires restart)
unix_socket_directories = '/var/run/postgresql' # comma-separated list of dire$
                                        # (change requires restart)
#unix_socket_group = ''                 # (change requires restart)
#unix_socket_permissions = 0777         # begin with 0 to use octal notation
                                        # (change requires restart)
#bonjour = off                          # advertise server via Bonjour
                                        # (change requires restart)
#bonjour_name = ''                      # defaults to the computer name
                                        # (change requires restart)
```

* Salir del usuario **postgres**
```console
postgres@ubuntu:~$ exit
```

* Reiniciar el servicio de PostgreSQL 10
```console
ubuntu_user@ubuntu:~$ sudo service postgresql restart
```

***

### Creación del usuario de base de datos "dspace"

* Iniciar sesión con usuario **postgres** :
```console
ubuntu_user@ubuntu:~$ sudo su postgres
```

* Crear un nuevo rol postgreSQL con nombre *dspace*:
```console
postgres@ubuntu:~$ createuser --username=postgres --no-superuser --pwprompt dspace
```

Se mostrará lo siguiente y se deberá agregar la contraseña del nuevo:
```console
Enter password for new role: dspace
```

* Confirmar contraseña:
```console
Enter it again: dspace
```
_**Nota:**Las credenciales pueden variar según a criterio del implementador_

***

### Creación de la base de datos "dspace":

* Crear nueva base de datos con el nombre **dspace**:
```console
postgres@ubuntu:~$ createdb --username=postgres --owner=dspace --encoding=UNICODE dspace
```

* Agregar extensión pgcrypto a la base de datos **dspace**:
```console
postgres@ubuntu:~$ psql -U postgres dspace -c "CREATE EXTENSION pgcrypto;"
```

* Se mostrará lo siguiente:
```console
CREATE EXTENSION
```

* Salir del usuario **postgres**:
```console
postgres@ubuntu:~$ exit
```
***