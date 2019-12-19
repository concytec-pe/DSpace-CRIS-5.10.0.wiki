##### [Preparación del servidor Ubuntu](https://github.com/concytec-pe/DSpace/wiki/Preparaci%C3%B3n-del-servidor-Ubuntu) \ Instalación y Configuración de Apache Tomcat 8
<br>

### Instalación

* Descargar e Instalar Tomcat 8:

```console
ubuntu_user@ubuntu:~$ sudo apt-get --assume-yes install tomcat8
```

* Validar que la instalación se realizó correctamente:

```console
ubuntu_user@ubuntu:~$ sudo service tomcat 8 status
```

* Se muestra en pantalla el siguiente resultado:

```console
tomcat8.service - LSB: Start Tomcat.
   Loaded: loaded (/etc/init.d/tomcat8; bad; vendor preset: enabled)
   Active: active (running) since Tue 2019-12-17 10:11:42 -05; 1 day 3h ago
     Docs: man:systemd-sysv-generator(8)
  Process: 25274 ExecStop=/etc/init.d/tomcat8 stop (code=exited, status=0/SUCCESS)
  Process: 25707 ExecStart=/etc/init.d/tomcat8 start (code=exited, status=0/SUCCESS)
    Tasks: 331
   Memory: 3.3G
      CPU: 22min 44.421s
   CGroup: /system.slice/tomcat8.service
           25732 /usr/lib/jvm/default-java/bin/java -Djava.util.logging.config.file=/var/lib/tomcat8/conf/logging.properties ...

Dec 17 10:11:37 degc-svr2018 systemd[1]: Starting LSB: Start Tomcat....
Dec 17 10:11:37 degc-svr2018 tomcat8[25707]:  * Starting Tomcat servlet engine tomcat8
Dec 17 10:11:42 degc-svr2018 tomcat8[25707]:    ...done.
Dec 17 10:11:42 degc-svr2018 systemd[1]: Started LSB: Start Tomcat..

```
***
### Configuración

#### Configuración de Variables de Entorno de Tomcat8

* Apagar el Tomcat:

```console
ubuntu_user@ubuntu:~$ sudo service tomcat8 stop
```

* Hacer una copia de respaldo del archivo de configuración de variables de entorno de Tomcat 8 :

```console
ubuntu_user@ubuntu:~$ cd /etc/default
ubuntu_user@ubuntu:~$ sudo cp tomcat8 tomcat8.default
```

* Modificar el archivo de configuración de variables de entorno de Tomcat 8 :

```console
ubuntu_user@ubuntu:~$ sudo nano /etc/default/tomcat8
```

* Incluir en el archivo las siguientes variables de entorno:

##### JAVA_OPTS : 
```sh
JAVA_OPTS="-Dorg.apache.el.parser.SKIP_IDENTIFIER_CHECK=true -Dfile.encoding=UTF-8 -Xmx2048m -Xms1024m 
-Djava.awt.headless=true -XX:+UseConcMarkSweepGC"
```
##### AUTHBIND : 
```sh
AUTHBIND=yes
```
##### umask : 
```sh
umask 0002
```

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

_Para guarde los cambios con las teclas **CTRL-o** seguido de la tecla **ENTER**. Para cerrar el editor de texto presionar las teclas **CTRL-x**_

***

#### Configurar Tomcat8 para que use los puertos 80 y 443

* Crear archivos **80** y **443**

```console
ubuntu_user@ubuntu:~$ cd/etc/authbind/byport/
ubuntu_user@ubuntu:~$ sudo touch 80
ubuntu_user@ubuntu:~$ sudo touch 443
```

* Cambiar permisosde los archivos **80** y **443**: 

```console
ubuntu_user@ubuntu:~$ sudo chmod 0755 80
ubuntu_user@ubuntu:~$ sudo chmod 0755 443

```
* Cambiar usuario y grupo de asignación:

```console
ubuntu_user@ubuntu:~$ sudo chown tomcat8:tomcat8 80
ubuntu_user@ubuntu:~$ sudo chown tomcat8:tomcat8 443
```

* Validar la creación de los archivos resultados:

```console
ubuntu_user@ubuntu:~$ ls -lah
```

* Se muestra en consola lo siguiente:

```console
  -rwxr-xr-x 1 tomcat8 tomcat8    0 Pet  18 09:33 443
  -rwxr-xr-x 1 tomcat8 tomcat8    0 Pet  18 09:32 80
```
***

* Hacer copia de seguridad del archivo **server.xml**:
```console 
ubuntu_user@ubuntu:~$ cd /etc/tomcat8/
ubuntu_user@ubuntu:~$ sudo cp server.xml server.xml.default
```
* Editar el archivo **server.xml**:
```console
ubuntu_user@ubuntu:~$ sudo nano server.xml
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
_Para guarde los cambios con las teclas **CTRL-o** seguido de la tecla **ENTER**. Para cerrar el editor de texto presionar las teclas **CTRL-x**_


* Incluir el usuario **dspace** en el grupo **tomcat8** :

```console
ubuntu_user@ubuntu:~$ sudo usermod -aG tomcat8 dspace
```
* Validar que el usuario **dspace** se encuentre en el grupo **tomcat8** :

```console
ubuntu_user@ubuntu:~$ groups dspace
```
* Se muestra en consola lo siguiente:
```console
dspace : dspace tomcat8
```

* Incluir el usuario **tomcat8** en el grupo **dspace**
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
***
* [(Opcional) Aplicando política de permisos](https://github.com/concytec-pe/DSpace/wiki/Aplicando-pol%C3%ADtica-de-permisos)
***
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