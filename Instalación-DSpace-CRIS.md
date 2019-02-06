## Instalación del DSpace CRIS 5.10

### Crear carpeta build el directorio personal del usuario dspace

```
su dspace 
mkdir ~/cris_installation
cd ~/cris_installation
```

### Descargar Dspace CRIS 5.10 

```
git clone https://github.com/concytec-pe/DSpace.git
mv DSpace/ dspace-parent
```

### Configurar archivo build.properties 

```
cd dspace-parent/
nano build.properties

```
Editar las variables _**dspace.baseUrl**_ y _**solr.server**_ a 
`dspace.baseUrl = http://localhost`
`solr.server=http://localhost/solr`


### Compilar Dspace con Maven

```
cd dspace-parent/
mvn package -Dhttps.protocols=TLSv1.2
exit
```
 
### Construir Dspace'

Crear carpeta 'dspace' en la raíz y cambiar permisos, de manera recursiva, hacia el usuario y grupo dspace 
Nota Entrar con algún usuario con permisos de administrador

```
sudo mkdir /dspace
sudo chown -R dspace:dspace /dspace
```

### Generar el dspace

```
su dspace
cd ~/cris_installation/dspace-parent/dspace/target/dspace-installer/
ant fresh_install
```

Nota: Después de que se muestre el mensaje BUILD SUCCESS se creará una carpeta 'dspace' por defecto en la raíz

### Crear usuario administrador
```
su dspace
cd /dspace/bin/
sh dspace create-administrator
```

```
E-mail address: dspace
First name: dspace
Last name: dspace
Select one of the following languages: es_PE,en,pt_BR
Language: es_PE
Password will not display on screen.
Password: #dspace
Again to confirm: #dspace 
Is the above data correct? (y or n): y
Administrator account created
```

### Cargar modulos CRIS

`sh dspace load-cris-configuration -f /dspace/etc/configuration-tool-concytec.xls`

```
Warning:  Usage of a local non-builtin name
Build research object - journals
Build research object - events
Please relaunch the script... founded a transaction commit operation to save Research Object type... now you can continue
```

Nota: Ejecutar por segunda vez

`sh dspace load-cris-configuration -f /dspace/etc/configuration-tool-concytec.xls`

```
Warning:  Usage of a local non-builtin name
Research object already founded- skip journals
Research object already founded- skip events
```

`exit`

### Crear enlaces simbólicos en la carpeta webapps del tomcat8
Nota: Se debe haber iniciado con algún usuario sudo

### Renombrar la carpeta ROOT alojada en webapps o borrarla:

```
sudo service tomcat8 stop
cd /var/lib/tomcat8/webapps/
sudo rm -dfrv ROOT/
```

### Alojar enlaces simbólicos en la carpeta webapps:

```
sudo ln -s /dspace/webapps/jspui /var/lib/tomcat8/webapps/ROOT
sudo ln -s /dspace/webapps/oai /var/lib/tomcat8/webapps/oai
sudo ln -s /dspace/webapps/solr /var/lib/tomcat8/webapps/solr
```

### Iniciar tomcat8 y abrir navegador: iniciar Tomcat8 y ver Logs:

`sudo service tomcat8 restart && tail -f /var/log/tomcat8/catalina.out`

#### Ver Logs del Dspace:

Nota: El procedimiento demora cierto tiempo, cuando la ultima linea sea similar a la de abajo entonces habrá iniciado el tomcat8

`05-Jan-2019 23:00:52.147 INFO [main] org.apache.catalina.startup.Catalina.start Server startup in 101275 ms`


