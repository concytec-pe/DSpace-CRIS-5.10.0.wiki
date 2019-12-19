##### [Menú Principal](https://github.com/concytec-pe/DSpace/wiki) / Instalación DSpace CRIS Versión 5.10
### Índice

1. [Descargar directorio fuente de DSpaceCRIS](https://github.com/concytec-pe/DSpace/wiki/Instalaci%C3%B3n-DSpace-CRIS-Versi%C3%B3n-5.10#1-descargar-directorio-fuente-de-dspacecris)
2. [Compilar DspaceCRIS empleado Apache Maven](https://github.com/concytec-pe/DSpace/wiki/Instalaci%C3%B3n-DSpace-CRIS-Versi%C3%B3n-5.10#2-compilar-dspacecris-empleado-apache-maven)
3. [Construir DspaceCRIS desde el directorio fuente](https://github.com/concytec-pe/DSpace/wiki/Instalaci%C3%B3n-DSpace-CRIS-Versi%C3%B3n-5.10#3-construir-dspacecris-desde-el-directorio-fuente)
4. [Crear usuario administrador del sistemas DSpaceCRIS](https://github.com/concytec-pe/DSpace/wiki/Instalaci%C3%B3n-DSpace-CRIS-Versi%C3%B3n-5.10#4-crear-usuario-administrador-del-sistemas-dspacecris)
5. [Cargar archivo de configuración de entidades CRIS](https://github.com/concytec-pe/DSpace/wiki/Instalaci%C3%B3n-DSpace-CRIS-Versi%C3%B3n-5.10#5-cargar-archivo-de-configuraci%C3%B3n-de-entidades-cris)
6. [Agregar Esquema Thesis](https://github.com/concytec-pe/DSpace/wiki/Instalaci%C3%B3n-DSpace-CRIS-Versi%C3%B3n-5.10#6-agregar-esquema-thesis)
7. [Agregar metadatos adicionales al esquema Dublin Core](https://github.com/concytec-pe/DSpace/wiki/Instalaci%C3%B3n-DSpace-CRIS-Versi%C3%B3n-5.10#7-agregar-metadatos-adicionales-al-esquema-dublin-core)
8. [Desplegar DSpaceCRIS en Apache Tomcat8](https://github.com/concytec-pe/DSpace/wiki/Instalaci%C3%B3n-DSpace-CRIS-Versi%C3%B3n-5.10#8-desplegar-dspacecris-en-apache-tomcat8)

***

### 1. Descargar directorio fuente de DSpaceCRIS:

* Ingresar con el usuario **dspace** <br/>
```console
ubuntu_user@ubuntu:~$ sudo su dspace
```

* Ubicarse en el directorio personal del usuario **dspace**<br/>
```console
dspace@ubuntu:~$ cd ~
```

* Clonar el repositorio y renombrar el directorio contenedor con el nombre _**dspace-src**_<br/>
```console
dspace@ubuntu:~$ git clone https://github.com/concytec-pe/DSpace.git dspace-src
```

***

### 2. Compilar DspaceCRIS empleado Apache Maven

* Ubicarse dentro del directorio _**dspace-src**_
```console
dspace@ubuntu:~$ cd dspace-src
```

* Compilar
```console
dspace@ubuntu:~$ mvn package -Dhttps.protocols=TLSv1.2
```

* Una vez terminada la compilación se mostrará lo siguiente:

```console
[INFO] Reactor Summary:
[INFO] 
[INFO] DSpace Parent Project .............................. SUCCESS [  1.602 s]
[INFO] DSpace Services Framework :: API and Implementation  SUCCESS [  5.365 s]
[INFO] DSpace Kernel :: API and Implementation ............ SUCCESS [ 17.728 s]
[INFO] Article Metrics :: Modules ......................... SUCCESS [  0.126 s]
[INFO] Article Metrics :: All ............................. SUCCESS [  0.091 s]
[INFO] Article Metrics :: All :: Retrieve API ............. SUCCESS [  0.481 s]
[INFO] DSpace JSP-UI ...................................... SUCCESS [ 15.057 s]
[INFO] DSpace CRIS ........................................ SUCCESS [  0.057 s]
[INFO] DSpace CRIS :: API ................................. SUCCESS [  0.947 s]
[INFO] Article Metrics :: All :: Lookup API ............... SUCCESS [  0.168 s]
[INFO] Article Metrics :: PubMed :: Lookup JSP Web ........ SUCCESS [  0.094 s]
[INFO] DSpace Addon Modules ............................... SUCCESS [  0.043 s]
[INFO] DSpace Kernel :: Additions and Local Customizations  SUCCESS [  8.423 s]
[INFO] DSpace XML-UI (Manakin) ............................ SUCCESS [  5.548 s]
[INFO] DSpace CRIS :: Web Application Resources ........... SUCCESS [  0.993 s]
[INFO] DSpace CRIS :: JSPUI API ........................... SUCCESS [  1.856 s]
[INFO] DSpace CRIS :: API ................................. SUCCESS [  0.032 s]
[INFO] CRIS :: WS API ..................................... SUCCESS [  0.298 s]
[INFO] CRIS Webservices Webapp ............................ SUCCESS [  2.811 s]
[INFO] DSpace XML-UI (Manakin) :: Local Customizations .... SUCCESS [ 17.185 s]
[INFO] DSpace ResourceSync ................................ SUCCESS [  2.707 s]
[INFO] DSpace JSP-UI :: Local Customizations .............. SUCCESS [ 13.926 s]
[INFO] DSpace RDF ......................................... SUCCESS [  9.063 s]
[INFO] DSpace RDF :: Local Customizations ................. SUCCESS [ 16.685 s]
[INFO] DSpace REST :: API and Implementation .............. SUCCESS [ 15.065 s]
[INFO] DSpace REST :: Local Customizations ................ SUCCESS [ 20.555 s]
[INFO] DSpace SWORD ....................................... SUCCESS [  2.921 s]
[INFO] DSpace SWORD :: Local Customizations ............... SUCCESS [ 13.342 s]
[INFO] DSpace SWORD v2 .................................... SUCCESS [  5.276 s]
[INFO] DSpace SWORD v2 :: Local Customizations ............ SUCCESS [ 15.574 s]
[INFO] Apache Solr Webapp ................................. SUCCESS [ 16.400 s]
[INFO] DSpace SOLR :: Local Customizations ................ SUCCESS [ 12.129 s]
[INFO] DSpace OAI-PMH ..................................... SUCCESS [  4.356 s]
[INFO] DSpace OAI-PMH :: Local Customizations ............. SUCCESS [ 14.660 s]
[INFO] DSpace ResourceSync :: Local Customizations ........ SUCCESS [ 17.874 s]
[INFO] DSpace Assembly and Configuration .................. SUCCESS [01:03 min]
[INFO] DSpace XML-UI Mirage2 Theme ........................ SUCCESS [  1.135 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 05:25 min
[INFO] Finished at: 2019-04-16T13:17:33-05:00
[INFO] Final Memory: 87M/926M
[INFO] ------------------------------------------------------------------------
````

* Salir del usuario **dspace**:
```console
dspace@ubuntu:~$ exit
```
 
***

### 3. Construir DspaceCRIS desde el directorio fuente

* Crear el directorio base de nombre **dspace** en la raíz del sistema :
```console
ubuntu_user@ubuntu:~$ sudo mkdir /dspace
```

* Cambiar permisos, de manera recursiva, donde el grupo y el usuario propiertario deben ser **dspace**:

```console
ubuntu_user@ubuntu:~$ sudo chown -R dspace:dspace /dspace
```

* Ingresar con el usuario **dspace**:
```console
ubuntu_user@ubuntu:~$ sudo su dspace
```

* Ubicarse dentro del directorio /home/dspace-src/dspace/target/**dspace-installer**:
```console
dspace@ubuntu:~$ cd ~/dspace-src/dspace/target/dspace-installer/
```

* Ejecutar *Ant* para construir el proyecto DSpace:
```console
dspace@ubuntu:~$ ant fresh_install
```
* Una vez terminada la construcción se mostrará lo siguiente:

```console
    [untar] Expanding: /dspace/config/GeoLite2-City.tar.gz into /dspace/config
   [delete] Deleting: /dspace/config/GeoLite2-City.tar.gz
     [echo] 
     [echo] ====================================================================
     [echo]  The DSpace code has been installed.
     [echo] 
     [echo]  To complete installation, you should do the following:
     [echo] 
     [echo]  * Setup your Web servlet container (e.g. Tomcat) to look for your
     [echo]    DSpace web applications in: /dspace/webapps/
     [echo] 
     [echo]    OR, copy any web applications from /dspace-pgc/webapps/ to
     [echo]    the appropriate place for your servlet container.
     [echo]    (e.g. '$CATALINA_HOME/webapps' for Tomcat)
     [echo] 
     [echo]  * Start up your servlet container (e.g. Tomcat). DSpace now will
     [echo]    initialize the database on the first startup.
     [echo] 
     [echo]  * Make an initial administrator account (an e-person) in DSpace:
     [echo] 
     [echo]    /dspace/bin/dspace create-administrator
     [echo] 
     [echo]  You should then be able to access your DSpace's 'home page':
     [echo] 
     [echo]    http://localhost/jspui
     [echo] 
     [echo] ====================================================================
     [echo]         

BUILD SUCCESSFUL
Total time: 16 seconds

```

_**Nota:** Después de que se muestre el mensaje BUILD SUCCESS se creará dentro de carpeta **dspace**, ubicada en la raíz, todos los componentes necesarios para el funcionamiento del DSpaceCRIS_

***

### 4. Crear usuario administrador del sistemas DSpaceCRIS

* Ubicarse en el directorio **bin** dentro del directorio base de DSpace **(/dspace)**:
```console
dspace@ubuntu:~$ cd /dspace/bin/
```

* Ejecutar el siguiente comando para crear el usuario administrator DSpace:
```console
dspace@ubuntu:~$ sh dspace create-administrator
```
_**Nota:** A continuación, solicitará el ingreso de determinados datos que se especifícan en los siguientes enunciados. Los datos a ingresar deben ser personalizados a criterios de la institución o implementador_

* Ingresar el correo del administrador de DSpace:
```console
E-mail address: dspace@dspace.dspace
```

* Ingresar el Primer Nombre del Administrador de DSpace
```console
First name: dspace
```

* Ingresar el Segundo Nombre del Administrador de DSpace
```console
Last name: dspace
```

* Ingresar la contraseña del administrador de DSpace:
```console
Password will not display on screen.
Password: dspace
```

* Confirmar contraseña:
```console
Again to confirm: dspace 
```

* Confirmar validéz de los datos:
```console
Is the above data correct? (y or n): y
```
* Se muestra el siguiente mensaje en consola, trás haber registrado correctamente el usuario:
```console
Administrator account created
```

***

### 5. Cargar archivo de configuración de entidades CRIS:

* Ejecutar el siguiente comando para cargar el archivo de configuración CRIS:
```console
dspace@ubuntu:~$ sh dspace load-cris-configuration -f /dspace/etc/configuration-tool-concytec.xls
```
<br/>

* Se mostraá con salida:
```console
Build research object - journals
Build research object - events
Build research object - funding
Please relaunch the script... founded a transaction commit operation to save Research Object type... now you can continue
```

* Ejecutar el comando anterior por segunda véz, para registrar las entidades CRIS en el DSpace:
```console
dspace@ubuntu:~$ sh dspace load-cris-configuration -f /dspace/etc/configuration-tool-concytec.xls`
```

***

### 6. Agregar Esquema Thesis

* Ejecutar el siguiente comando para cargar el esquema Thesis:
```console
dspace@ubuntu:~$ sh dspace registry-loader -metadata /dspace/config/registries/thesis-types.xml
```

***

### 7. Agregar metadatos adicionales al esquema Dublin Core

* Ejecutar el siguiente comando para cargar metadatos adicionales a Dublin Core:
```console
dspace@ubuntu:~$ sh dspace registry-loader -metadata /dspace/config/registries/dc-addon-types.xml
```

***

### 8. Desplegar DSpaceCRIS en Apache Tomcat8:

* Salir del usuario **dspace**:
```console
dspace@ubuntu:~$ exit
```

_**Nota:** El servicio de Apache Tomcat8 debe estar apagado para poder continuar_
```console
ubuntu_user@ubuntu:~$ sudo service tomcat8 stop
```

* Ubicarse en el directorio /var/lib/tomcat8/**webapps*:
```console
ubuntu_user@ubuntu:~$ cd /var/lib/tomcat8/webapps/
```

* Eliminar el directorio existente **ROOT**
```console
ubuntu_user@ubuntu:~$ sudo mv ROOT ROOT.old
```

* Crear enlace simbólico para del directorio **jspui** con el nombre de **ROOT**:
```console
ubuntu_user@ubuntu:~$ sudo ln -s /dspace/webapps/jspui /var/lib/tomcat8/webapps/ROOT
```

* Crear enlace simbólico para del directorio **oai** con el nombre de **oai**:
```console
ubuntu_user@ubuntu:~$ sudo ln -s /dspace/webapps/oai /var/lib/tomcat8/webapps/oai
```

* Crear enlace simbólico para del directorio **solr** con el nombre de **solr**:
```console
ubuntu_user@ubuntu:~$ sudo ln -s /dspace/webapps/solr /var/lib/tomcat8/webapps/solr
```

***

* Iniciar servicio de Apache Tomcat8:

```console
ubuntu_user@ubuntu:~$ sudo service tomcat8 start
```

* Visualizar Logs de estado del despliege del DspaceCRIS:

_**Nota:** El procedimiento demora cierto tiempo, cuando la ultima linea sea similar a la de abajo entonces habrá iniciado el tomcat8. El resultado se final se visualizar en el navegador._

```console
ubuntu_user@ubuntu:~$ sudo tail -f /var/log/tomcat8/catalina.out
```

```console
log4j:WARN No appenders could be found for logger (org.dspace.servicemanager.DSpaceKernelInit).
log4j:WARN Please initialize the log4j system properly.
log4j:WARN See http://logging.apache.org/log4j/1.2/faq.html#noconfig for more info.
INFO: Loading provided config file: /dspace-pgc/config/dspace.cfg
INFO: Using dspace provided log configuration (log.init.config)
INFO: Loading: /dspace-pgc/config/log4j.properties
abr 22, 2019 2:33:14 PM org.apache.catalina.startup.HostConfig deployDirectory
INFO: Deployment of web application directory /var/lib/tomcat8/webapps/pgc/oai has finished in 25.987 ms
abr 22, 2019 2:33:14 PM org.apache.coyote.AbstractProtocol start
INFO: Starting ProtocolHandler ["http-nio-10080"]
abr 22, 2019 2:33:14 PM org.apache.catalina.startup.Catalina start
INFO: Server startup in 143256 ms
```