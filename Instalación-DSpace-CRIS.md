## Instalación del DSpace CRIS 5.10

#### Descargar Dspace CRIS 5.10 

* Ingresar con el usuario **dspace** <br/>
```console
ubuntu_user@ubuntu:~$ sudo su dspace
```
<br/>

* Ubicarse en el directorio personal del usuario **dspace**<br/>
```console
dspace@ubuntu:~$ cd ~
```
<br/>

* Clonar el repositorio y renombrar el directorio contenedor con el nombre _dspace-src_<br/>
```console
dspace@ubuntu:~$ git clone https://github.com/concytec-pe/DSpace.git dspace-src
```
<br/>


#### Compilar Dspace con Maven

* Ubicarse dentro del directorio _dspace-src_<br/>
```console
dspace@ubuntu:~$ cd dspace-src
```
<br/>

* Compilar<br/>
```console
dspace@ubuntu:~$ mvn package -Dhttps.protocols=TLSv1.2
```
<br/>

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
```
dspace@ubuntu:~$ exit
```
 
#### Construir Dspace

* Crear el directorio base de nombre **dspace** en la raíz :
```console
ubuntu_user@ubuntu:~$ sudo mkdir /dspace
```

* Cambiar permisos, de manera recursiva, donde el grupo y el usuario propiertario debe ser **dspace**:

```console
ubuntu_user@ubuntu:~$ sudo chown -R dspace:dspace /dspace
```

#### Generar el dspace

* Ingresar con usuario **dspace**:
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
Una vez terminada la construcción se mostrará lo siguiente:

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

_Nota: Después de que se muestre el mensaje BUILD SUCCESS se creará una carpeta 'dspace' por defecto en la raíz_


#### Crear usuario administrador de DSpace

* Ubicarse en el directorio **bin** dentro del directorio base de DSpace **(/dspace)**:
```console
dspace@ubuntu:~$ cd /dspace/bin/
```

* Ejecutar el siguiente comando para crear el usuario administrator DSpace:
```console
dspace@ubuntu:~$ sh dspace create-administrator
```
Se mostrará la siguiente salida y se deberá ingresar los datos correspondientes:

* Ingresar el correo del administrador de DSpace:
```console
E-mail address: dspace
```
* Ingresar el Primer Nombre del Administrador de DSpace
```console
First name: dspace
```
* Ingresar el Segundo Nombre del Administrador de DSpace
```console
Last name: dspace
```
* Ingresar el idioma por defecto del la plataforma de administración de DSpace:
```console
Select one of the following languages: es,en
Language: es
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

#### Cargar entidades CRIS:

* Ejecutar el siguiente comando para cargar el archivo de configuración CRIS:
```console
dspace@ubuntu:~$ sh dspace load-cris-configuration -f /dspace/etc/configuration-tool-concytec.xls
```
<br/>

...Se mostraá con salida:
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

#### Agregar Esquema Thesis

* Ejecutar el siguiente comando para cargar el esquema Thesis:
```console
dspace@ubuntu:~$ sh dspace registry-loader -metadata /dspace/config/registries/thesis-types.xml
```

#### Agregar metadatos adicionales de Dublic Core

* Ejecutar el siguiente comando para cargar el esquema extensión de Dublin Core:
```console
dspace@ubuntu:~$ sh dspace registry-loader -metadata /dspace/config/registries/dc-addon-types.xml
```


#### Agregar Vistas al directorio /var/lib/tomcat8/**webapps**:

* Salir del usuario **dspace**:
```console
dspace@ubuntu:~$ exit
```

* Ubicarse en el directorio /var/lib/tomcat8/**webapps*:
```console
ubuntu_user@ubuntu:~$ cd /var/lib/tomcat8/webapps/
```

* Eliminar el directorio existente **ROOT**
```console
ubuntu_user@ubuntu:~$ sudo rm -dfrv ROOT/
```
* Crear enlace simbólico para del directorio /dspace/webapps/**jspui** con el nombre de **ROOT**:
```console
ubuntu_user@ubuntu:~$ sudo ln -s /dspace/webapps/jspui /var/lib/tomcat8/webapps/ROOT
```

* Crear enlace simbólico para del directorio /dspace/webapps/**oai** con el nombre de **oai**:
```console
ubuntu_user@ubuntu:~$ sudo ln -s /dspace/webapps/oai /var/lib/tomcat8/webapps/oai
```

* Crear enlace simbólico para del directorio /dspace/webapps/**solr** con el nombre de **solr**:
```console
ubuntu_user@ubuntu:~$ sudo ln -s /dspace/webapps/solr /var/lib/tomcat8/webapps/solr
```

#### Iniciar tomcat8 y abrir navegador: iniciar Tomcat8 y ver Logs:

```console
ubuntu_user@ubuntu:~$ sudo service tomcat8 start && sudo tail -f /var/log/tomcat8/catalina.out
```

#### Ver Logs del Dspace:

Nota: El procedimiento demora cierto tiempo, cuando la ultima linea sea similar a la de abajo entonces habrá iniciado el tomcat8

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

#### Visualizar DSpace en un navegador Web

* Acceder a DSPace, por medio de un navegador web. 
    - Si se instaló DSpace CRIS localmente: 127.0.0.1
    - Si se instaló DSpace CRIS en un servidor remoto: IP_DE_SERVIDOR.
Nota: En el caso que se desee acceder al Solr de un DSpace CRIS alojado en un servidor remoto, se deberá hacerlo
por medio de un tunel ssh.

#### Agregar metadatos al esquema Dublin-Core

* Acceder a DSPace, por medio de un navegador web. 
    - Si se instaló DSpace CRIS localmente: 127.0.0.1
    - Si se instaló DSpace CRIS en un servidor remoto: _IP_DE_SERVIDOR_.

* Iniciar sesión como administrador
    - Presionar el Botón **Iniciar Sesión**, ubicado en al parte superior derecha.
    - Se desplegará un conjunto de opciones. Dar click en la opción **Mi DSpace**
    - Se mostrará un formulario de inicio de sesión.
    - Ingresar el usuario y contraseña registrados en el punto "Crear usuario administrador de DSpace".
    - Una vez iniciado sesión, presionar el botón "admin", ubicado en la parte superior derecha (anteriormente "Iniciar Sesión.").
    - Se desplegará un conjunto de opciones. Dar click en la opción "Administrar".
    - En la barra de Navegación, dar click en el botón "Configuración General", una vez que se desplegue las opciones, dar click en "Registros de Metadatos".
    - Se mostraá una lista de esquemas, dar click en el enlace "http://dublincore.org/documents/dcmi-terms/", ubicando en la primera fila de la columna de "Namespace".
    - Buscar la sección "Añadir campo metadatos". Se deberá escribir los metadatos manualmente.
    - Ingresar en el campo "Elemento: " el valor "identifier", ingresar en el campo "Cualificar: " el valor "journal", luego dar click en el botón "Añadir nuevo".
    - Ingresar en el campo "Elemento: " el valor "description", ingresar en el campo "Cualificar: " el valor "peer-review", luego dar click en el botón "Añadir nuevo".
    - Ingresar en el campo "Elemento: " el valor "subject", ingresar en el campo "Cualificar: " el valor "ocde", luego dar click en el botón "Añadir nuevo".