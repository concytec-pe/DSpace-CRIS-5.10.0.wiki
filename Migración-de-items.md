Los items serán migrados desde el repositorio actual (DSpace 5.2) hacia el nuevo repositorio (DSpace 5.10-CRIS) usando la opción [AIP Backup and Restore](https://wiki.duraspace.org/display/DSDOC5x/AIP+Backup+and+Restore#AIPBackupandRestore-Ingesting/RestoringAIPs).

## Respaldo

La exportación se puede realizar, en el servidor de origen, con el comando:

`/dspace/bin/dspace packager -d -a -t AIP -e arivero@concytec.gob.pe -i CONCYTEC/0 /home/dspace/[backup_dspace_dir]/AIP/repo-concytec-aip.zip`

## Restauración

Se debe copiar la carpeta `/home/dspace/[backup_dspace_dir]/AIP/` al servidor de destino y se realiza la restauración con el siguiente comando:


### Validar que el handle del DSPACE origen y el handle del DSPACE destino sean los mismos:
Considerar que el prefijo del handle importado sea igual al handle del archivo de configuración dspace.cfg ubicado en /[dspace_base]/config/

`sudo nano /dspace/conf/dspace.cfg`

* En este caso modificar el prefix.handle 123456789 a CONCYTEC     

### Verificar que se haya añadido los metadatos adicionales configurados en el servidor de origen:
En nuestro caso, hizo falta añadir el esquema `thesis` con los siguientes metadatos: (ver instrucciones en el punto 2.4. del [Manual de Instalación](https://sites.google.com/a/concytec.gob.pe/alicia/implementacion-de-repositorios/instalacion-y-configuracion-de-repositorios/dspace))
* degree.name 
* degree.grantor 
* degree.level
* degree.discipline 
* degree.program 
* subject.ocde

### Ir a la carpeta base del DSPACE

`cd /dspace/bin`

### Cargar por medio de la herramienta packager los archivos exportados por AIP':

`sh dspace packager -r -t AIP -f -a -e admin@concytec.gob.pe -i CONCYTEC/0 -o skipIfParentMissing=true /home/dspace/[backup_dspace_dir]/AIP/repo-concytec-aip.zip`

### visualizar el mensaje de importación:
``
WARNING -- You are running the packager in REPLACE mode.

REPLACE mode may be potentially dangerous as it will automatically remove and replace contents within DSpace.
We highly recommend backing up all your DSpace contents (files & database) before continuing.

Would you like to continue? [y/n]: 
`
* Nota: presionar 'y' y dar entre para continuar
* ver el archivo `/dspace/log/dspace.log_[fecha_de_actual]` los logs del DSpace para estar al tanto del estado de la importación

### Ejemplo de visualización en el archivo importado correctamente desde el archivo "dspace.log"

* 2019-01-14 09:43:44,646 INFO  org.dspace.content.packager.AbstractMETSIngester @ admin::package_parse:Parsing package for replace, file=ITEM@CONCYTEC-539.zip
* 2019-01-14 09:43:44,654 INFO  org.dspace.content.Item @ admin::update_item:item_id=190
* 2019-01-14 09:43:44,654 INFO  org.dspace.content.Item @ admin::create_item:item_id=190
* 2019-01-14 09:43:44,658 INFO  org.dspace.content.Item @ admin::update_item:item_id=190
* 2019-01-14 09:43:44,659 INFO  org.dspace.content.WorkspaceItem @ admin::create_workspace_item:workspace_item_id=-1item_id=190collection_id=2
* 2019-01-14 09:43:44,662 WARN  org.dspace.core.PluginManager @ Cannot find named plugin for interface=org.dspace.content.crosswalk.IngestionCrosswalk, name="NULLSTREAM"
* 2019-01-14 09:43:44,753 INFO  org.dspace.content.Bundle @ admin::create_bundle:bundle_id=442
* 2019-01-14 09:43:44,755 INFO  org.dspace.content.Bundle @ admin::update_bundle:bundle_id=442
* 2019-01-14 09:43:44,767 INFO  org.dspace.content.Item @ admin::add_bundle:item_id=190,bundle_id=442
* 2019-01-14 09:43:44,858 INFO  org.dspace.content.Bitstream @ admin::create_bitstream:bitstream_id=585
* 2019-01-14 09:43:44,863 INFO  org.dspace.content.Bundle @ admin::add_bitstream:bundle_id=442,bitstream_id=585
* 2019-01-14 09:43:44,866 INFO  org.dspace.content.Bitstream @ admin::update_bitstream:bitstream_id=585
* 2019-01-14 09:43:44,873 INFO  org.dspace.content.Bitstream @ admin::update_bitstream:bitstream_id=585
* 2019-01-14 09:43:44,875 INFO  org.dspace.content.Bitstream @ admin::update_bitstream:bitstream_id=585
* 2019-01-14 09:43:44,883 INFO  org.dspace.content.Bundle @ admin::create_bundle:bundle_id=443
* 2019-01-14 09:43:44,886 INFO  org.dspace.content.Bundle @ admin::update_bundle:bundle_id=443
* 2019-01-14 09:43:44,895 INFO  org.dspace.content.Item @ admin::add_bundle:item_id=190,bundle_id=443
* 2019-01-14 09:43:44,905 INFO  org.dspace.content.Bitstream @ admin::create_bitstream:bitstream_id=586
* 2019-01-14 09:43:44,908 INFO  org.dspace.content.Bundle @ admin::add_bitstream:bundle_id=443,bitstream_id=586
* 2019-01-14 09:43:44,911 INFO  org.dspace.content.Bitstream @ admin::update_bitstream:bitstream_id=586
* 2019-01-14 09:43:44,923 INFO  org.dspace.content.Bitstream @ admin::update_bitstream:bitstream_id=586
* 2019-01-14 09:43:44,925 INFO  org.dspace.content.Bitstream @ admin::update_bitstream:bitstream_id=586
* 2019-01-14 09:43:44,931 INFO  org.dspace.content.Bundle @ admin::update_bundle:bundle_id=442
* 2019-01-14 09:43:44,933 INFO  org.dspace.content.Bundle @ admin::update_bundle:bundle_id=443
* 2019-01-14 09:43:44,935 INFO  org.dspace.content.Item @ admin::update_item:item_id=190
* 2019-01-14 09:43:44,951 INFO  org.dspace.content.Collection @ admin::add_item:collection_id=2,item_id=190
* 2019-01-14 09:43:44,953 INFO  org.dspace.content.Item @ admin::update_item:item_id=190
* 2019-01-14 09:43:44,959 INFO  org.dspace.content.WorkspaceItem @ admin::delete_workspace_item:workspace_item_id=188item_id=190collection_id=2
* 2019-01-14 09:43:44,962 INFO  org.dspace.content.Item @ admin::update_item:item_id=190
* 2019-01-14 09:43:44,962 INFO  org.dspace.content.packager.AbstractMETSIngester @ admin::package_replace:Created new Object, type=ITEM, handle=CONCYTEC/539, dbID=190

#### Lee el archivo ITEM@CONCYTEC-539.zip

`2019-01-14 09:43:44,962 INFO  org.dspace.content.packager.AbstractMETSIngester @ admin::package_parse:Parsing package for replace, file=ITEM@CONCYTEC-539.zip`

#### Procedimiento para crear el ITEM@CONCYTEC-539.zip
`......
......`

#### El archivo ITEM@CONCYTEC-539.zip fue agregado exitosamente

`2019-01-14 09:43:44,962 INFO  org.dspace.content.packager.AbstractMETSIngester @ admin::package_replace:Created new Object, type=ITEM, handle=CONCYTEC/539, dbID=190`


# Casos de error al ejecutar la importación
## Error en registros vacíos (metadatos) en un ítem 

* Error: 
`org.dspace.content.packager.PackageValidationException: Item cannot be created without the required "title" DC metadata`

- Descripción: El error informa que uno de los 'ITEMS' ingestados (importados) no posee un título, que el título esta en blanco o algún inconveniente con la ausencia de título.

### Ej. de importación de un ítem no creado 

Por lo tanto en caso de que se lea el ITEM y en el `"dspace.log"` no se muestre las lineas que indican que no se creo el objeto

#### Lee el archivo ITEM@CONCYTEC-469.zip

`2019-01-14 09:43:44,962 INFO  org.dspace.content.packager.AbstractMETSIngester @ admin::package_replace:Created new Object, type=ITEM, handle=CONCYTEC/469, dbID=190`

#### Procedimiento para crear el ITEM@CONCYTEC-539.zip

`
......
......
`

#### Ejemplo de visualización en el archivo "dspace.log":

* 2019-01-14 09:43:44,962 INFO  org.dspace.content.packager.AbstractMETSIngester @ admin::package_parse:Parsing package for replace, file=ITEM@CONCYTEC-469.zip
* 2019-01-14 09:43:44,970 INFO  org.dspace.content.Item @ admin::update_item:item_id=191
* 2019-01-14 09:43:44,971 INFO  org.dspace.content.Item @ admin::create_item:item_id=191
* 2019-01-14 09:43:44,981 INFO  org.dspace.content.Item @ admin::update_item:item_id=191
* 2019-01-14 09:43:44,982 INFO  org.dspace.content.WorkspaceItem @ admin::create_workspace_item:workspace_item_id=-1item_id=191collection_id=2

## Solución 1:

1.- Identificar el ítem: existen dos maneras 

1.1- Por la interfaz gráfica (UI): búsqueda general para visualizar todos los objetos de las colecciones que no poseen título. Al encontrar el ITEM sin título, se deberá eliminarlo u agregarle uno depende de la necesidad de cada uno.

1.2.- Para identificar el ID del ITEM que causa problemas se deberá ver el archivo `/dspace/log/dspace.log_[fecha_de_actual]` y buscar el ID.

2.- Una vez hecho proceder a volver a exportar (disemintar) el repositorio por medio de AIP y volver a ejecutar el procedimiento de carga de backup.

3.- El proceso de exportación por AIP consta, primero, en parsear el ITEM y luego crearlo. Una vez creado procede a pasar al siguiente ITEM.

## Solución 2: eliminación por archivos 

Como las lineas del Ej. de importación de un ítem no creado indican que el ITEM 469 (ITEM@CONCYTEC-469.zip) se ha leído, sin embargo no se ha creado, debido a que no muestra la línea "2019-01-14 09:43:44,962 INFO  org.dspace.content.packager.AbstractMETSIngester @ admin::package_replace:Created new Object, type=ITEM, handle=CONCYTEC/469, dbID=190" por lo tanto ese es el que debe ser eliminado.

### Para poder eliminar el ITEM-469 completamente:

* Primero,  en el archivo "mets.xml" encontrar la colección donde hereda, se deberá eliminar la etiqueta que menciona  
* Segundo, eliminar el paquete que representa al ITEM-469, osea "ITEM@CONCYTEC-469.zip"

### Eliminación del ITEM 469
Ubicar el paquete archivo "ITEM@CONCYTEC-469.zip" en el directorio donde realizó el backup mediante AIP: para poder ubicar el identificador de la colección que lo tiene registrado.

`cd /home/dspace/[backup-dspace.dir]`

buscar:

`ls -lah ITEM@CONCYTEC-469.zip`

Deberá visualizar de la siguiente manera:

`-rw-rw-r-- 1 dspace dspace 1,2K Sak  31 17:03 ITEM@CONCYTEC-469.zip`

### Descomprimir el archivo "ITEM@CONCYTEC-469.zip".

`unzip ITEM@CONCYTEC-469.zip`

Deberá visualizar de la siguiente manera:
<code><pre>
Archive:  ITEM@CONCYTEC-469.zip
 METS archive created by DSpace 5.2
   inflating: mets.xml
</code></pre>

* Nota: Podrán extraerse más archivos, pero todos los registros están en el archivo "mets.xml"

### Modificar el archivo mets.xml
Leer el archivo `"mets.xml"` y buscar la etiqueta con los atributos `LABEL="Parent of this DSpace Object" y TYPE="AIP Parent Link"`

Dentro de la etiqueta `<mptr>` se encuentra un atributo llamado `xlink:href="CONCYTEC/63"`, este atributo indica que el paquete de la colección, en donde el archivo ITEM@CONCYTEC-469.zip se encuentra registrado, se llama COLLECTION@CONCYTEC-63.zip.
<code><pre><structMap ID="struct_13" LABEL="Parent" TYPE="LOGICAL">
<div ID="div_14" LABEL="Parent of this DSpace Object" TYPE="AIP Parent Link">
<mptr ID="mptr_15" LOCTYPE="HANDLE" xlink:type="simple" xlink:href="CONCYTEC/63"/>
</div>
</structMap></code></pre>

* Nota: el identificador 'CONCYTEC/63' se deberá buscar y elimina el archivo mets.xml extraído del ITEM@CONCYTEC-469.zip

Eliminar el archivo 

`rm mets.xml`

### Ubicar el archivo identificado 

`COLLECTION@CONCYTEC-63.zip`

buscar:

`ls -lah COLLECTION@CONCYTEC-63.zip.`

Deberá visualizar de la siguiente manera:

`-rw-rw-r-- 1 dspace dspace 6,1K Sak  31 17:02 COLLECTION@CONCYTEC-63.zip`

### Desempaquetar el archivo COLLECTION@CONCYTEC-63.zip:

`unzip COLLECTION@CONCYTEC-63.zip`

Al ejecutar muestra el siguiente resultado 
<code><pre>Archive:  COLLECTION@CONCYTEC-63.zip
METS archive created by DSpace 5.2
inflating: mets.xml</code></pre>

* Nota: El archivo que se editará se llama mets.xml

### Leer el archivo `"mets.xml"` extraído de `COLLECTION@CONCYTEC-63.zip` y buscar la etiqueta que identifica al paquet ITEM@CONCYTEC-469.zip

Modificar 
`nano mets.xml`

Nota: Una vez encontradas las linea siguiente línea se procederá a borrarla

<code><pre>
<div ID="div_574" TYPE="DSpace ITEM">
  <mptr ID="mptr_575" LOCTYPE="HANDLE" xlink:type="simple" xlink:href="CONCYTEC/469"/>
  <mptr ID="mptr_576" LOCTYPE="URL" xlink:type="simple" xlink:href="ITEM@CONCYTEC-469.zip"/>
</div>
</code></pre>

* Nota:	Se puede ver que en las etiquetas `<mptr>` el atributo `xlink:href` hace referencia al `ITEM@CONCYTEC-469.zip`

### Actualizar el contenido del paquete COLLECTION@CONCYTEC-63.zip
Agregando y reemplazando el archivo `"mets.xml"` por el que se desempaquetó y editar

`zip -u COLLECTION@CONCYTEC-63.zip mets.xml`
<code><pre>
updating: mets.xml
zip warning: Local Entry CRC does not match CD: mets.xml
(deflated 91%)</code></pre>

* Nota: Una vez actualizado el contenido del paquete `COLLECTION@CONCYTEC-63.zip` se procederá a eliminar el archivo `mets.xml` que se desempaquetó y se modifico para que no queden residuos.

Eliminar el archivo mets:

`rm mets.xml`

### Eliminar el paquete `'ITEN@CONCYTEC-469.zip'`

`cd /home/dspace/[backup-dspace.dir]`

Eliminar el paquete del ítem 
`rm ITEN@CONCYTEC-469.zip`

### Ejecutar el la importación AIP:

* Nota: En caso que se salga el mismo error significa que hay más ITEM's con el mismo problema y solo se deberá hacer el mismo procedimiento anterior mencionado.
