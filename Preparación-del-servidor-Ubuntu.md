## Contenido:

1. [Configuraciones en el Servidor Ubuntu 16.04.6](https://github.com/concytec-pe/DSpace/wiki/Configuraciones-en-el-Servidor-Ubuntu-16.04.6)
2. [Instalación del OpenJDK 8](https://github.com/concytec-pe/DSpace/wiki/Instalaci%C3%B3n-del-OpenJDK-8)
3. [Instalación de Apache Maven y Apache Ant](https://github.com/concytec-pe/DSpace/wiki/Instalaci%C3%B3n-de-Apache-Maven-y-Apache-Ant)
4. [Instalación y Configuración de Apache Tomca8](https://github.com/concytec-pe/DSpace/wiki/Instalaci%C3%B3n-y-Configuraci%C3%B3n-de-Apache-Tomca-8)
5. [Instalación y Configuración de PostgreSQL 9.5](https://github.com/concytec-pe/DSpace/wiki/Instalaci%C3%B3n-y-Configuraci%C3%B3n-de-PostgreSQL-9.5)
6. [Instalación y Configuración del Servidor de Correos PostFix \[EN DESARROLLO\]](https://github.com/concytec-pe/DSpace/wiki/Instalaci%C3%B3n-y-Configuraci%C3%B3n-del-Servidor-de-Correos-PostFix-%5BEN-DESARROLLO%5D)
7. [Empleamiento de Git](https://github.com/concytec-pe/DSpace/wiki/Empleamiento-de-Git-para-el-control-de-versiones)

## 1. Configuraciones en el Servidor Ubuntu 16.04.6

* Actualización de Ubuntu:

```console

ubuntu_user@ubuntu:~$ sudo apt-get update
ubuntu_user@ubuntu:~$ sudo apt-get --assume-yes upgrade
```
* Crear cuenta Unix dspace:

```console
ubuntu_user@ubuntu:~$ sudo useradd -m dspace
ubuntu_user@ubuntu:~$ sudo passwd dspace 
```
_Contraseña: dspace_
<br>
_Nota: Las credenciales del usuario dspace deben definidas a criterio del implementador_
***

## 2. Instalación del OpenJDK 8

* Descargar e instalar Java 8:

```console
ubuntu_user@ubuntu:~$ sudo apt-get --assume-yes install openjdk-8-jre openjdk-8-jdk
```

* Verificar instalación de Java 8:

```console
ubuntu_user@ubuntu:~$ sudo update-java-alternatives -l
```

Se muestra en consola lo siguiente:

```console
java-1.8.0-openjdk-amd64       1081       /usr/lib/jvm/java-1.8.0-openjdk-amd64
```

***


## 3. Apache Maven

* Descargar e Instalar Apache Maven:

```console
ubuntu_user@ubuntu:~$ sudo apt-get --assume-yes install maven
```

* Verificar instalación:

```console
ubuntu_user@ubuntu:~$ mvn -version
```

Se muestra en consola lo siguiente:

```console
  Apache Maven 3.5.2
  Maven home: /usr/share/maven
  Java version: 1.8.0_191, vendor: Oracle Corporation
  Java home: /usr/lib/jvm/java-8-openjdk-amd64/jre
  Default locale: es_PE, platform encoding: UTF-8
  OS name: "linux", version: "4.15.0-43-generic", arch: "amd64", family: "unix"
```

***

## 4. Apache Ant

* Descargar e Instalar Apache Ant:

```console
ubuntu_user@ubuntu:~$ sudo apt-get --assume-yes install ant
```

* Verificación:

```console
ubuntu_user@ubuntu:~$ ant -version
```

Se muestra en consola lo siguiente:

```console
Apache Ant(TM) version 1.10.3 compiled on July 19 2018
```

***

## 5. Tomcat 8

* Descargar e Instalar Tomcat 8:

```console
ubuntu_user@ubuntu:~$ sudo apt-get --assume-yes install tomcat8
```

#### Configuración del Tomcat8 para que funcione en puerto 80 y 443

* Apagar el Tomcat:

```console
ubuntu_user@ubuntu:~$ sudo service tomcat8 stop
```

* Hacer una copia de respaldo al archivo de configuración /etc/default/__tomcat8__ :

```console
ubuntu_user@ubuntu:~$ sudo cp /etc/default/tomcat8 /etc/default/tomcat8.default
```

* Editar el archivo **/etc/default/tomcat8** :

```console
ubuntu_user@ubuntu:~$ sudo nano /etc/default/tomcat8
```

* Agregar las siguientes variables de entorno:
```sh
JAVA_OPTS="-Dorg.apache.el.parser.SKIP_IDENTIFIER_CHECK=true -Dfile.encoding=UTF-8 -Xmx2048m -Xms1024m -Djava.awt.headless=true -XX:+UseConcMarkSweepGC"

AUTHBIND=yes

umask 0002
```
* La variable `JAVA_OPTS`: 

Los argumentos `-Xmx0000m -Xms0000m` indican cual es el rango, de en terminos de cantidad, que se le asignará a JAVA para ejecutar las aplicaciones, donde:
   `-Xmx0000m` : Indica el rango mayor de RAM ha usar. 
   `-Xms0000m` : Indica el rango menor de RAM ha usar.
<br/>
<br>
     Ejemplo: 
      ```
      -Xmx2048m -Xms1024m
      ```
     Indica que se empleará 1Gib como mínimo, hasta un máximo de 2Gib.<br/>

_Nota: La cantidad asignar varía en función a la cantidad de recursos que posee el ordenador_
<br/><br>

* Variable `AUTHBIND` : 
Permite al usuario **tomcat8** utilizar puertos de red que requieran privilegios de administrator (puertos menores a 1024).
<br><br>
* Comando `umask 0002` : Permite cambiar los permisos de creación de archivos del usuario **tomcat8**. Esto permíte que los archivos creados podrán ser leídos y escritos tanto por el usuario **tomcat8**, como por los usuarios que se encuentren dentro del grupo **tomcat8**.
<br>
<br>
<br>

* El archivo debe quedar se la siguiente forma:

```sh
# Run Tomcat as this user ID. Not setting this or leaving it blank will use the
# default of tomcat8.
TOMCAT8_USER=tomcat8

# Run Tomcat as this group ID. Not setting this or leaving it blank will use
# the default of tomcat8.
TOMCAT8_GROUP=tomcat8

# The home directory of the Java development kit (JDK). You need at least
# JDK version 7. If JAVA_HOME is not set, some common directories for
# OpenJDK and the Oracle JDK are tried.
#JAVA_HOME=/usr/lib/jvm/java-7-openjdk

# You may pass JVM startup parameters to Java here. If unset, the default
# options will be: -Djava.awt.headless=true -Xmx128m -XX:+UseConcMarkSweepGC
#
# Use "-XX:+UseConcMarkSweepGC" to enable the CMS garbage collector (improved
# response time). If you use that option and you run Tomcat on a machine with
# exactly one CPU chip that contains one or two cores, you should also add
# the "-XX:+CMSIncrementalMode" option.
#JAVA_OPTS="-Djava.awt.headless=true -Xmx128m -XX:+UseConcMarkSweepGC"

JAVA_OPTS="-Dorg.apache.el.parser.SKIP_IDENTIFIER_CHECK=true -Dfile.encoding=UTF-8 -Xmx2048m -Xms1024m -Djava.awt.headless=true -XX:+UseConcMarkSweepGC"

# To enable remote debugging uncomment the following line.
# You will then be able to use a java debugger on port 8000.
#JAVA_OPTS="${JAVA_OPTS} -Xdebug -Xrunjdwp:transport=dt_socket,address=8000,server=y,suspend=n"

# Java compiler to use for translating JavaServer Pages (JSPs). You can use all
# compilers that are accepted by Ant's build.compiler property.
#JSP_COMPILER=javac
# Use the Java security manager? (yes/no, default: no)
#TOMCAT8_SECURITY=no

# Number of days to keep logfiles in /var/log/tomcat8. Default is 14 days.
#LOGFILE_DAYS=14
# Whether to compress logfiles older than today's
#LOGFILE_COMPRESS=1

# Location of the JVM temporary directory
# WARNING: This directory will be destroyed and recreated at every startup !
#JVM_TMP=/tmp/tomcat8-temp

# If you run Tomcat on port numbers that are all higher than 1023, then you
# do not need authbind.  It is used for binding Tomcat to lower port numbers.
# (yes/no, default: no)
#AUTHBIND=no

AUTHBIND=yes

umask 0002

```

* Guardar **(CTRL+O)** y salir del editor **(CTRL+X)** .

#### Crear los archivos '80' y '443' en el directorio /etc/default/byport/

* Crear archivos **80** y **443**

```console
ubuntu_user@ubuntu:~$ sudo touch /etc/authbind/byport/80
ubuntu_user@ubuntu:~$ sudo touch /etc/authbind/byport/443
```

* Cambiar permisos: 

```console
ubuntu_user@ubuntu:~$ sudo chmod 0755 /etc/authbind/byport/80
ubuntu_user@ubuntu:~$ sudo chmod 0755 /etc/authbind/byport/443

```
* Cambiar usuario y grupo de asignación:

```console
ubuntu_user@ubuntu:~$ sudo chown tomcat8:tomcat8 /etc/authbind/byport/80
ubuntu_user@ubuntu:~$ sudo chown tomcat8:tomcat8 /etc/authbind/byport/443

```

* Validar resultados:

```console
ubuntu_user@ubuntu:~$ ls -lah /etc/authbind/byport/
```

Se muestra en consola lo siguiente:

```console
  -rwxr-xr-x 1 tomcat8 tomcat8    0 Pet  18 09:33 443
  -rwxr-xr-x 1 tomcat8 tomcat8    0 Pet  18 09:32 80
```

#### Editar el archivo __server.xml__ y ubicar el conector para el puerto 8080 para cambiarlo a puerto 80 debe quedar como el siguiente codigo:

* Hacer copia de respaldo del archivo **server.xml** con nombre **server.xml.default**. Debe tener en cuenta que hay veces en donde el archivo de configuración del servidor de Tomcat8 cambia, por lo que puede estar alojado en **/etc/tomcat8/server.xml** o **/var/lib/tomcat8/conf/server.xml**.

* En caso de que e
```console 
ubuntu_user@ubuntu:~$ sudo cp /etc/tomcat8/server.xml /etc/tomcat8/server.xml.default
ubuntu_user@ubuntu:~$ sudo nano /etc/tomcat8/server.xml
```

```console 
ubuntu_user@ubuntu:~$ sudo cp /var/lib/tomcat8/conf/server.xml /var/lib/tomcat8/conf/server.xml.default
ubuntu_user@ubuntu:~$ sudo nano /var/lib/tomcat8/conf/server.xml
```

* Ubicar el siguiente conector:

```xml
<Connector port="8080" protocol="HTTP/1.1" 
               connectionTimeout="20000" 
               redirectPort="8443">
```

* Agregar las siguientes modificaciones para que quede como el siguiente fragmento:

```xml
<Connector port="80" protocol="HTTP/1.1" 
	       minSpareThreads="25"
	       disableUploadTimeout="true"
               enableLookups="false"
               maxConnections="-1"
               maxThreads="450"
               maxHttpHeaderSize="16384"
               connectionTimeout="20000" 
               URIEncoding="UTF-8"
               redirectPort="443" />
```
* Guardar **(CTRL+O)** y salir del editor **(CTRL+X)** .

#### Política de Seguridad


* Crear archivo **05dspace.policy** dentro del directorio /etc/tomcat8/**policy.d/**:

```console
ubuntu_user@ubuntu:~$ sudo nano /etc/tomcat8/policy.d/05dspace.policy
```

* Agregar el siguiente fragmento de código:

```sh
grant codeBase "file:/dspace/-" {
  permission java.security.AllPermission;
};
grant codeBase "file:/tmp/-" {
  permission java.security.AllPermission;
};
```
Nota: La dirección que se menciona en **file:/dspace** hace referencia a la ubicación del directorio dspace base **(/dspace)**, por lo tanto si tu carpeta base se encuentra en otra dirección se deberá cambiar en la política.

* Guardar **(CTRL+O)** y salir del editor Nano **(CTRL+X)**

***

* Cambiar usuario y grupo propietario del archivo **05dspace.policy** :

```console
ubuntu_user@ubuntu:~$ sudo chown root:tomcat8 /etc/tomcat8/policy.d/05dspace.policy
ubuntu_user@ubuntu:~$ sudo chmod 640 /etc/tomcat8/policy.d/05dspace.policy
```

* Agregar al usuario **dspace** dentro del grupo **tomcat8** :

```console
ubuntu_user@ubuntu:~$ sudo usermod -aG tomcat8 dspace
```
* Validar que el usuario **dspace** se encuentre en el grupo **tomcat8** :

```console
ubuntu_user@ubuntu:~$ groups dspace
```
Se muestra en consola lo siguiente:
```console
dspace : dspace tomcat8
```

* Agregar al usuario **tomcat8** dentro del grupo **dspace**
```console
ubuntu_user@ubuntu:~$ sudo usermod -aG dspace tomcat8
```
* Validar que el usuario **tomcat8** se encuentre en el grupo **dspace**:

```console
ubuntu_user@ubuntu:~$ groups tomcat8
```
Se muestra en consola lo siguiente:

```console
tomcat8 : tomcat8 dspace
```

#### Iniciar el Tomcat8 :

```console
ubuntu_user@ubuntu:~$ sudo service tomcat8 start && sudo tail -f /var/log/tomcat8/catalina.out
```

* Validar Resultados:

```console
20-Jan-2019 13:16:10.593 INFO [localhost-startStop-1] org.apache.catalina.startup.HostConfig.deployDirectory Deployment of web application directory [/var/lib/tomcat8/webapps/ROOT] has finished in [1,905] ms
20-Jan-2019 13:16:10.604 INFO [main] org.apache.coyote.AbstractProtocol.start Starting ProtocolHandler ["http-nio-80"]
20-Jan-2019 13:16:10.619 INFO [main] org.apache.catalina.startup.Catalina.start Server startup in 2037 ms
```

***

## 6. PostgreSQL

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

Se muestra en consola lo siguiente:

```console
psql (PostgreSQL) 10.6 (Ubuntu 10.6-0ubuntu.18.04.1)
```

* Salir del usuario PostgreSQL

```
postgres@ubuntu:~$ exit
```

#### Cambiar permisos de usuarios de base de datos a solo _trust_:

```console
ubuntu_user@ubuntu:~$ sudo sed -i 's/ident/trust/' /etc/postgresql/10/main/pg_hba.conf
ubuntu_user@ubuntu:~$ sudo sed -i 's/md5/trust/' /etc/postgresql/10/main/pg_hba.conf
ubuntu_user@ubuntu:~$ sudo sed -i 's/peer/trust/' /etc/postgresql/10/main/pg_hba.conf
```
Nota: La dirección del directorio varía según la versión de PostgreSQL, en esta caso se esta trabajando
con la versión **10**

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
_Nota: La dirección del directorio varía según la versión de PostgreSQL, en esta caso se esta trabajando_
_con la versión 10_


* Editar el archivo **postgresql.conf**, ubicar la variable _max_connections_ y cambiar su valor a _300_ conexiones:

```console
postgres@ubuntu:~$ nano /etc/postgresql/10/main/postgresql.conf
```
Nota: La dirección del directorio varía según la versión de PostgreSQL, en esta caso se esta trabajando
con la versión **10**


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

* Reiniciar el PostgreSQL
```console
ubuntu_user@ubuntu:~$ sudo service postgresql restart
```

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

Confirmar contraseña:
```console
Enter it again: dspace
```

* Crear nueva base de datos de nombre **dspace**:

```console
postgres@ubuntu:~$ createdb --username=postgres --owner=dspace --encoding=UNICODE dspace
```

* Agregar extensión pgcrypto a la base de datos **dspace**:
```console
postgres@ubuntu:~$ psql -U postgres dspace -c "CREATE EXTENSION pgcrypto;"
```
Se mostrará lo siguiente:
```console
CREATE EXTENSION
```

* Salir del usuario **postgres**:

```console
postgres@ubuntu:~$ exit
```
***

## 7. Servidor de Correos Postfix

* Instalar servidor de correos Postfix:
```console
ubuntu_user@ubuntu:~$ sudo apt-get --assume-yes install postfix
```

* Seleccionar la opción **Internet with Smarthost**:

* Configurar por defecto el nombre del servidor de correos:

```console
ubuntu_user@ubuntu:~$ sudo nano /etc/mailname
```

## 8. Sistema de Control de Versiones GIT

* Instalar Git:
```console
ubuntu_user@ubuntu:~$ sudo apt-get --assume-yes install git
```

* Verificar instalación: 
```console
ubuntu_user@ubuntu:~$ git --version
```

Se muestra en consola lo siguiente:
```console
git version 2.17.1
```




Documentación basada en:
* [SUNScholar DSpace Wiki](http://wiki.lib.sun.ac.za/index.php?title=SUNScholar/Prepare_Ubuntu)
* [Guia de instalação DSpace-CRIS](https://www.researchgate.net/profile/Milton_Shintaku/publication/311572543_Guia_de_instalacao_DSpace-CRIS/links/584dfca408aecb6bd8c9b9b1/Guia-de-instalacao-DSpace-CRIS.pdf)
* [DSpace-CRIS Installation (Official)](https://wiki.duraspace.org/display/DSPACECRIS/Installation)
* [Installing DSpace - DSpace 5.x Documentation](https://wiki.duraspace.org/display/DSDOC5x/Installing+DSpace)

