##### [Preparación del servidor Ubuntu](https://github.com/concytec-pe/DSpace/wiki/Preparaci%C3%B3n-del-servidor-Ubuntu) \ Instalación y Configuración de Apache Tomca 8
<br>

### Instalación Básica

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

### Configuración del Tomcat8 para que funcione en puerto 80 y 443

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