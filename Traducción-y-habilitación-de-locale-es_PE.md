## Configuración de archivo idioma 

`su [usuario_dspace]`

`[DSpace-src-5_x_x-cris]/dspace-api/src/main/resources/`

Modificar el archivo idioma

`nano Messages_es_PE.properties`

Guardar el archivo y agregando al nombre de este la cadena "_XX_XX" haciendo referencia al idioma 
en la ubicación misma ubicación

Ejemplo: Messages_es_PE.properties
El "_es_PE" hace referencia al idioma español de Perú.

Configurar el archivo "dspace.cfg" del directorio fuente del DSPACE':

`cd [DSpace-src-5_x_x-cris]/dspace/config`

Modificar el archivo de configuración

`nano dspace.cfg`

Modificar variable 

`default.locale = es_PE`

Para visualizar la opcion de cambio de idioma, agregar la variable: 

`webui.supported.locales = en, es_PE`

### Realizar copia de la base de datos
Exportar (Disseminate) por medio de AIP packager

### Recompilar 
`cd [dspace-src]`

Aplicar maven

`mvn package -Dhttps.protocols=TLSv1.2`

### Apagar el tomcat8

`sudo service tomcat8 stop`

### Construir
`cd [dspace-src]/dspace/target/dspace-installer`

Aplicar Ant

`ant update`

#Nota: Se esta aplicando "ant update" porque se asume que ya se tiene una instalación de DSPACE, por lo que solo es actualizar el DSPACE, en caso contrario si no se tiene una instalación de DSPACE se deberá usar "ant fresh_install" 

reiniciar tomcat

`sudo service tomcat8 restart && tail -f /var/log/tomcat8/catalina.out`

Debajo de la Barra de Navegación del DSPACE se verá la opción: ???jsp.layout.navbar-default.language.es_PE???

Dar click en "???jsp.layout.navbar-default.language.es_PE???" para ves los cambios

### Asignar nombre a la opción español 

Modificar el archivo `Messages_es_PE.properties`

Añadir el siguiente código 
jsp.layout.navbar-default.language.es_PE  = Castellano

Aplicar Maven y ant cada vez que realice un cambio, reiniciar el Tomcat8 y ver en el navegador. Al Aplicar ant pdate se restablece la base de datos como en una nueva instalación, por lo que se recomienda hacer un Back Up por medio de AIP.




