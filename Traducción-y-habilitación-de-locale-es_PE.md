# Modificar el archivo de idioma

# Procedimiento para habilitar
## Añadir archivo idioma en español y configuración
`[DSpace-src-5_x_x-cris]/dspace-api/src/main/resources/Messages_es_PE.properties`

`[DSpace-src-5_x_x-cris]/dspace-parents/dspace/config/dspace.cfg`

### Modificar variable 
`default.locale = es_PE`
### Para visualizar la opcion de cambio de idioma, agregar la variable: 
`webui.supported.locales = en, es_PE`

## Habilitación

### Realizar copia de la base de datos
Exportar (Disseminate) por medio de AIP packager

### Recompilar 
`cd /dspace_src/`

`mvn package -Dhttps.protocols=TLSv1.2`

### Apagar el tomcat8


### Construir
`cd dspace/target/dspace-installation`

`ant update`


