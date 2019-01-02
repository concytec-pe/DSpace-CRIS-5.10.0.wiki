Los items serán migrados desde el repositorio actual (DSpace 5.2) hacia el nuevo repositorio (DSpace 5.10-CRIS) usando la opción [AIP Backup and Restore](https://wiki.duraspace.org/display/DSDOC5x/AIP+Backup+and+Restore#AIPBackupandRestore-Ingesting/RestoringAIPs).

## Respaldo

La exportación se puede realizar, en el servidor de origen, con el comando:

`/dspace/bin/dspace packager -d -a -t AIP -e arivero@concytec.gob.pe -i CONCYTEC/0 /home/dspace/backup_rep_concytec_5.2/AIP/repo-concytec-aip.zip`

## Restauración

Antes de restaurar los archivos, se debe verificar que se haya añadido los metadatos adicionales configurados en el servidor de origen. En nuestro caso, hizo falta añadir el esquema `thesis` con los siguientes metadatos: (ver instrucciones en el punto 2.4. del [Manual de Instalación](https://sites.google.com/a/concytec.gob.pe/alicia/implementacion-de-repositorios/instalacion-y-configuracion-de-repositorios/dspace))
* degree.name 
* degree.grantor 
* degree.level
* degree.discipline 
* degree.program 


Para evitar el bug [DS-1105](https://jira.duraspace.org/browse/DS-1105), añadir temporalmente los siguientes cambios en el archivo `$DSPACE/config/dspace.cfg`:

```
mets.dspaceAIP.ingest.crosswalk.METSRIGHTS = NIL
mets.dspaceAIP.ingest.crosswalk.DSPACE-ROLES = NIL
```

Luego se debe copiar la carpeta `/home/dspace/backup_rep_concytec_5.2/AIP/` al servidor de destino y se realiza la restauración con el comando:

`/dspace/bin/dspace packager -r -a -t AIP -e arivero@concytec.gob.pe -p CONCYTEC/0 /home/dspace/backup_rep_concytec_5.2/AIP/repo-concytec-aip.zip`

Una vez terminado, quitar los cambios temporales que se añadió arriba en el archivo `$DSPACE/config/dspace.cfg`.
