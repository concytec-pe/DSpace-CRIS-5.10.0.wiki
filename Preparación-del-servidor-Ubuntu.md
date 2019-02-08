### Una véz instalado el Ubuntu 16.04, procederá a reiniciar.

## 1. Actualización de Ubuntu

```
sudo apt-get update
sudo apt-get --assume-yes upgrade
```
## Crear cuenta Unix dspace:
```
sudo useradd -m dspace
sudo passwd dspace #dspace
```

## 2. Instalación de Java

`sudo apt-get --assume-yes install openjdk-8-jre openjdk-8-jdk`

Verificación:

`sudo update-java-alternatives -l`

En Ubuntu 18.04 se debería visualizar lo siguiente:

`java-1.8.0-openjdk-amd64       1081       /usr/lib/jvm/java-1.8.0-openjdk-amd64`

## 3. Instalación de Maven

`sudo apt-get --assume-yes install maven`

Verificación:

`mvn -version`

En Ubuntu 18.04 se debería visualizar lo siguiente:

```
Apache Maven 3.5.2
Maven home: /usr/share/maven
Java version: 1.8.0_191, vendor: Oracle Corporation
Java home: /usr/lib/jvm/java-8-openjdk-amd64/jre
Default locale: es_PE, platform encoding: UTF-8
OS name: "linux", version: "4.15.0-43-generic", arch: "amd64", family: "unix"
```

## 4. Instalación y configuración de Tomcat

`sudo apt-get --assume-yes install tomcat8`

### Probar el Tomcat8 en el Navegador
`127.0.0.1:8080`

### Configuración del Tomcat8 para que funcione en puerto 80 y 443

#### Editar el archivo '/etc/default/tomcat8' cambiando el parametro AUTHBIND:

`sudo nano /etc/default/tomcat8`

```
If you run Tomcat on port numbers that are all higher than 1023, then you
do not need authbind.  It is used for binding Tomcat to lower port numbers.
NOTE: authbind works only with IPv4.  Do not enable it when using IPv6.
(yes/no, default: no)
```

`AUTHBIND=yes`

Nota: Guardar y salir.

#### Crear los archivos '80' y '443' en el directorio /etc/default/byport/

`sudo touch /etc/authbind/byport/80`

`sudo touch /etc/authbind/byport/443`

#### Cambiar permisos: 

```
sudo chmod 0755 /etc/authbind/byport/80
sudo chmod 0755 /etc/authbind/byport/443
```

#### Cambiar usuario y grupo de asignación:
```
sudo chown tomcat8:tomcat8 /etc/authbind/byport/80
sudo chown tomcat8:tomcat8 /etc/authbind/byport/443
```

#### Validar resultados:

`ls -lah /etc/authbind/byport/`

```
-rwxr-xr-x 1 tomcat8 tomcat8    0 Pet  18 09:33 443
-rwxr-xr-x 1 tomcat8 tomcat8    0 Pet  18 09:32 80
```

Editar el archivo 'server.xml' y ubicar el conector para el puerto 8080 para cambiarlo a puerto 80 debe quedar como el siguiente codigo:

`sudo cp /var/lib/tomcat8/conf/server.xml /var/lib/tomcat8/conf/server.xml.default`

`sudo nano /var/lib/tomcat8/conf/server.xml`

#### Antes:
```
<Connector port="8080" protocol="HTTP/1.1" 
               connectionTimeout="20000" 
               redirectPort="8443">
```
#### Como debe quedar:
```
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
Nota: Guardar una vez editado

#### Editar `/etc/tomcat8/tomcat-users.xml` el archivo Configurar usuario administrador para Tomcat8:

`sudo nano /etc/tomcat8/tomcat-users.xml`

Nota: Agregar dentro de la etiqueta '<tomcat-users>` las siguientes lineas:

##### Antes:
```
<tomcat-users xmlns="http://tomcat.apache.org/xml"
              xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
              xsi:schemaLocation="http://tomcat.apache.org/xml tomcat-users.xs$
              version="1.0">
</tomcat-users>
```
##### Como debe quedar:
```
<tomcat-users xmlns="http://tomcat.apache.org/xml"
              xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
              xsi:schemaLocation="http://tomcat.apache.org/xml tomcat-users.xs$
              version="1.0">
  <role rolename="manager-gui"/>
  <role rolename="manager-jmx"/>
  <user username="dspace" password="dspace" roles="manager-gui,manager-jmx"/>
</tomcat-users>
```

Nota: en el atributo "password" de la etiqueta <user> debajo de <role>  se agregará la contraseña que se le asignará.

#### Configurar variables de entornos para el servidor de aplicación Tomcat:

`sudo nano /etc/default/tomcat8`

Nota: Aumentar la cantidad asignada al Tomcat, puede variar en función a las necesidades del Repositorio, pero por defecto esta vendría a ser la cantidad.

```
JAVA_OPTS="-Dorg.apache.el.parser.SKIP_IDENTIFIER_CHECK=true -Dfile.encoding=UTF-8 -Xmx2048m -Xms1024m -Djava.awt.headless=true -XX:+UseConcMarkSweepGC"
```
**Importante:** 
Los argumentos `-Xmx0000m -Xms0000m` indican cual es la cantidad de memoria RAM que se asignará a JAVA para ejecutar las aplicaciones, donde:
*  `-Xmx0000m` 
Indica la mayor cantidad de RAM ha usar. 
* `-Xms0000m` indica la mínima cantidad ha usar 

En aquella oportunidad optamos por emplear un servidor con 4G de RAM, indicandole a JAVA que la cantidad máxima ha usar será de 2Gb y la cantidad mínima será de 1G (`-Xmx2048m -Xms1024m`). Se recomienda que la cantidad de RAM ha asignar a JAVA debe ser la mitad del total.

Nota Configurar los permisos por defecto de los archivos creados por el Tomcat8, esto permite que tanto el usuario tomcat8 como el usuario dspace puedan escribir en los logs del `/dspace/logs UMASK=0007`

#### Habilita el gestor de seguridad de Java.

`TOMCAT8_SECURITY=yes`

### Reiniciar el Tomcat8

`sudo service tomcat8 restart`

**Opcional:**
Para iniciar o reiniciar el tomcat8 y ver los logs:

`sudo service tomcat8 restart && sudo tail -f /var/log/tomcat8/catalina.out`

#### Política de Seguridad

#### Crear política de seguridad para DSpace:

`sudo nano /etc/tomcat8/policy.d/05dspace.policy`

Nota: Copiar y pegar lo siguiente:

```
grant codeBase "file:/dspace/-" {
  permission java.security.AllPermission;
};
grant codeBase "file:/tmp/-" {
  permission java.security.AllPermission;
};
```

Nota: La dirección que se menciona en "file:/dspace" hace referencia a la ubicación del dspace base, por lo tanto si tu carpeta base se encuentra en otra dirección se deberá cambiar en la política.

#### Cambiar usuario y grupo de asignación de la política:

```
sudo chown root:tomcat8 /etc/tomcat8/policy.d/05dspace.policy
sudo chmod 640 /etc/tomcat8/policy.d/05dspace.policy
```

#### Agregar usurio dspace y tomcat8 a grupos tomcat8 y dspace respectivamente:
```
sudo usermod -G tomcat8 dspace
sudo usermod -G dspace tomcat8
```
### Validar Resultados:

```
groups tomcat8
tomcat8 : tomcat8 dspace
groups dspace
dspace : dspace tomcat8
```

#### Iniciar o Reiniciar el Tomcat8 (en caso de que lo haya dejado prendido):

`sudo service tomcat8 restart`

Nota: Validar Resultados
```
20-Jan-2019 13:16:10.593 INFO [localhost-startStop-1] org.apache.catalina.startup.HostConfig.deployDirectory Deployment of web application directory [/var/lib/tomcat8/webapps/ROOT] has finished in [1,905] ms
20-Jan-2019 13:16:10.604 INFO [main] org.apache.coyote.AbstractProtocol.start Starting ProtocolHandler ["http-nio-80"]
20-Jan-2019 13:16:10.619 INFO [main] org.apache.catalina.startup.Catalina.start Server startup in 2037 ms
```

#### 5. Instalación de Postgres

`sudo apt-get --assume-yes install postgresql postgresql-contrib`
***sudo apt-get --assume-yes install postgresql postgresql-contrib libpg-java**
**TODO: Falta completar según http://wiki.lib.sun.ac.za/index.php?title=SUNScholar/Prepare_Ubuntu/S06/Ubuntu-14.04

```
sudo su postgres
psql -V
```

`psql (PostgreSQL) 10.6 (Ubuntu 10.6-0ubuntu.18.04.1)`

`exit`

#### Cambiar permisos de usuarios de base de datos a solo "trust":

`sudo su`

```
sed -i 's/ident/trust/' /etc/postgresql/10/main/pg_hba.conf
sed -i 's/md5/trust/' /etc/postgresql/10/main/pg_hba.conf
sed -i 's/peer/trust/' /etc/postgresql/10/main/pg_hba.conf
```

`nano  /etc/postgresql/10/main/pg_hba.conf`

##### Como debe quedar:
```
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


##### Agregar al final del archivo "pg_hba.conf":

`echo "local dspace dspace md5" >> /etc/postgresql/10/main/pg_hba.conf`

#### Editar el archivo "postgresql.conf", ubicar la variable "max_connections" y cambiar su valor a 300 conexiones:

`nano /etc/postgresql/10/main/postgresql.conf`

```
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
#### Reiniciar el PostgreSQL
```
exit
sudo service postgresql restart
```

#### Agregar usuario de base de datos "dspace":
```
sudo su postgres
createuser --username=postgres --no-superuser --pwprompt dspace
```

```
Enter password for new role: dspace
Enter it again: dspace
```

#### Agregar base de datos "dspace":

`createdb --username=postgres --owner=dspace --encoding=UNICODE dspace`

#### Agregar extensión pgcrypto
```
psql -U postgres dspace -c "CREATE EXTENSION pgcrypto;"
exit
```

## 6. Instalación de servidor Postfix

`sudo apt-get --assume-yes install postfix`

#### Seleccionar la opción "Internet with Smarthost":

#### Configurar por defecto el nombre del servidor de correos:

`sudo nano /etc/mailname`

## 7. Configuración de variables de entorno

**TODO: Falta completar según http://wiki.lib.sun.ac.za/index.php?title=SUNScholar/Prepare_Ubuntu/S08

## 8. Instalar git

`sudo apt-get --assume-yes install git`

Verificación de Resultados

`git --version`

`git version 2.17.1`

## 9. Verificación de la instalación

**TODO: Falta completar según http://wiki.lib.sun.ac.za/index.php?title=SUNScholar/Prepare_Ubuntu/S09




Documentación basada en:
* [SUNScholar DSpace Wiki](http://wiki.lib.sun.ac.za/index.php?title=SUNScholar/Prepare_Ubuntu)
* [Guia de instalação DSpace-CRIS](https://www.researchgate.net/profile/Milton_Shintaku/publication/311572543_Guia_de_instalacao_DSpace-CRIS/links/584dfca408aecb6bd8c9b9b1/Guia-de-instalacao-DSpace-CRIS.pdf)
* [DSpace-CRIS Installation (Official)](https://wiki.duraspace.org/display/DSPACECRIS/Installation)
* [Installing DSpace - DSpace 5.x Documentation](https://wiki.duraspace.org/display/DSDOC5x/Installing+DSpace)

