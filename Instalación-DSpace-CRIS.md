## Instalación del DSpace CRIS 5.10

#### Descargar Dspace CRIS 5.10 

Ingresar con el usuario dspace<br/>
`sudo su dspace`<br/><br/>
Ubicarse en el directorio personal del usuario **dspace**<br/>
`cd ~`<br/><br/>
Clonar el repositorio y renombrar el directorio contenedor con el nombre _dspace-src_<br/>
`git clone https://github.com/concytec-pe/DSpace.git dspace-src`<br/><br/>

#### Compilar Dspace con Maven

Ubicarse dentro del directorio _dspace-src_<br/>
`cd dspace-src`<br/><br/>
<br/>
Compilar<br/>
`mvn package -Dhttps.protocols=TLSv1.2`<br/><br/>
<br/>
#### Una vez terminada la compilación se mostrará lo siguiente:

``
[INFO] Reactor Summary:<br/>
[INFO] <br/>
[INFO] DSpace Parent Project .............................. SUCCESS [  1.602 s]<br/>
[INFO] DSpace Services Framework :: API and Implementation  SUCCESS [  5.365 s]<br/>
[INFO] DSpace Kernel :: API and Implementation ............ SUCCESS [ 17.728 s]<br/>
[INFO] Article Metrics :: Modules ......................... SUCCESS [  0.126 s]<br/>
[INFO] Article Metrics :: All ............................. SUCCESS [  0.091 s]<br/>
[INFO] Article Metrics :: All :: Retrieve API ............. SUCCESS [  0.481 s]<br/>
[INFO] DSpace JSP-UI ...................................... SUCCESS [ 15.057 s]<br/>
[INFO] DSpace CRIS ........................................ SUCCESS [  0.057 s]<br/>
[INFO] DSpace CRIS :: API ................................. SUCCESS [  0.947 s]<br/>
[INFO] Article Metrics :: All :: Lookup API ............... SUCCESS [  0.168 s]<br/>
[INFO] Article Metrics :: PubMed :: Lookup JSP Web ........ SUCCESS [  0.094 s]<br/>
[INFO] DSpace Addon Modules ............................... SUCCESS [  0.043 s]<br/>
[INFO] DSpace Kernel :: Additions and Local Customizations  SUCCESS [  8.423 s]<br/>
[INFO] DSpace XML-UI (Manakin) ............................ SUCCESS [  5.548 s]<br/>
[INFO] DSpace CRIS :: Web Application Resources ........... SUCCESS [  0.993 s]<br/>
[INFO] DSpace CRIS :: JSPUI API ........................... SUCCESS [  1.856 s]<br/>
[INFO] DSpace CRIS :: API ................................. SUCCESS [  0.032 s]<br/>
[INFO] CRIS :: WS API ..................................... SUCCESS [  0.298 s]<br/>
[INFO] CRIS Webservices Webapp ............................ SUCCESS [  2.811 s]<br/>
[INFO] DSpace XML-UI (Manakin) :: Local Customizations .... SUCCESS [ 17.185 s]<br/>
[INFO] DSpace ResourceSync ................................ SUCCESS [  2.707 s]<br/>
[INFO] DSpace JSP-UI :: Local Customizations .............. SUCCESS [ 13.926 s]<br/>
[INFO] DSpace RDF ......................................... SUCCESS [  9.063 s]<br/>
[INFO] DSpace RDF :: Local Customizations ................. SUCCESS [ 16.685 s]<br/>
[INFO] DSpace REST :: API and Implementation .............. SUCCESS [ 15.065 s]<br/>
[INFO] DSpace REST :: Local Customizations ................ SUCCESS [ 20.555 s]<br/>
[INFO] DSpace SWORD ....................................... SUCCESS [  2.921 s]<br/>
[INFO] DSpace SWORD :: Local Customizations ............... SUCCESS [ 13.342 s]<br/>
[INFO] DSpace SWORD v2 .................................... SUCCESS [  5.276 s]<br/>
[INFO] DSpace SWORD v2 :: Local Customizations ............ SUCCESS [ 15.574 s]<br/>
[INFO] Apache Solr Webapp ................................. SUCCESS [ 16.400 s]<br/>
[INFO] DSpace SOLR :: Local Customizations ................ SUCCESS [ 12.129 s]<br/>
[INFO] DSpace OAI-PMH ..................................... SUCCESS [  4.356 s]<br/>
[INFO] DSpace OAI-PMH :: Local Customizations ............. SUCCESS [ 14.660 s]<br/>
[INFO] DSpace ResourceSync :: Local Customizations ........ SUCCESS [ 17.874 s]<br/>
[INFO] DSpace Assembly and Configuration .................. SUCCESS [01:03 min]<br/>
[INFO] DSpace XML-UI Mirage2 Theme ........................ SUCCESS [  1.135 s]<br/>
[INFO] ------------------------------------------------------------------------<br/>
[INFO] BUILD SUCCESS<br/>
[INFO] ------------------------------------------------------------------------<br/>
[INFO] Total time: 05:25 min<br/>
[INFO] Finished at: 2019-04-16T13:17:33-05:00<br/>
[INFO] Final Memory: 87M/926M<br/>
[INFO] ------------------------------------------------------------------------<br/>
``
<br/>
Salir del usuario _dspace_<br/>
`exit`<br/><br/>
 
#### Construir Dspace

Crear carpeta 'dspace' en la raíz y cambiar permisos, de manera recursiva, hacia el usuario y grupo dspace 
Nota Entrar con algún usuario con permisos de administrador

```
sudo mkdir /dspace
sudo chown -R dspace:dspace /dspace
```

#### Generar el dspace

```
sudo su dspace
cd ~/dspace-src/dspace/target/dspace-installer/
ant fresh_install
```

Nota: Después de que se muestre el mensaje BUILD SUCCESS se creará una carpeta 'dspace' por defecto en la raíz

#### Apagar el servidor Web Tomcat8

En caso el tomcat8 este ejecutandose 
`sudo service tomcat8 stop`

#### Crear usuario administrador
```
sudo su dspace
cd /dspace/bin/
sh dspace create-administrator
```
Se mostrará la siguiente salida y se deberá ingresar los datos correspondientes:
```
E-mail address: dspace
First name: dspace
Last name: dspace
Select one of the following languages: es,en
Language: es_PE
Password will not display on screen.
Password: #dspace
Again to confirm: #dspace 
Is the above data correct? (y or n): y
Administrator account created
```

#### Cargar modulos CRIS

`sh dspace load-cris-configuration -f /dspace/etc/configuration-tool-concytec.xls`

Nota: Ejecutar por segunda vez

`sh dspace load-cris-configuration -f /dspace/etc/configuration-tool-concytec.xls`

`exit`

#### Agregar Esquema Thesis

`sh dspace registry-loader -metadata /dspace/config/registries/thesis-types.xml`


#### Renombrar la carpeta ROOT alojada en webapps o borrarla:

```
cd /var/lib/tomcat8/webapps/
sudo rm -dfrv ROOT/
```
#### Alojar enlaces simbólicos en la carpeta webapps:

```
sudo ln -s /dspace/webapps/jspui /var/lib/tomcat8/webapps/ROOT
sudo ln -s /dspace/webapps/oai /var/lib/tomcat8/webapps/oai
sudo ln -s /dspace/webapps/solr /var/lib/tomcat8/webapps/solr
```

#### Iniciar tomcat8 y abrir navegador: iniciar Tomcat8 y ver Logs:

`sudo service tomcat8 start && sudo tail -f /var/log/tomcat8/catalina.out`

#### Ver Logs del Dspace:

Nota: El procedimiento demora cierto tiempo, cuando la ultima linea sea similar a la de abajo entonces habrá iniciado el tomcat8

`05-Jan-2019 23:00:52.147 INFO [main] org.apache.catalina.startup.Catalina.start Server startup in 101275 ms`


