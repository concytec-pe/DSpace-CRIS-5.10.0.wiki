Los items serán migrados desde el repositorio actual (DSpace 5.2) hacia el nuevo repositorio (DSpace 5.10-CRIS) usando la opción [AIP Backup and Restore](https://wiki.duraspace.org/display/DSDOC5x/AIP+Backup+and+Restore#AIPBackupandRestore-Ingesting/RestoringAIPs).

## Respaldo

La exportación se puede realizar, en el servidor de origen, con el comando:

`/dspace/bin/dspace packager -d -a -t AIP -e arivero@concytec.gob.pe -i CONCYTEC/0 /home/dspace/backup_rep_concytec_5.2/AIP/repo-concytec-aip.zip`

## Restauración
Considerar que el prefijo del handle importado sea igual al handle del archivo de configuración dspace.cfg ubicado en /[dspace_base]/config/
* En este caso modificar el prefix.handle a CONCYTEC     

Antes de restaurar los archivos, se debe verificar que se haya añadido los metadatos adicionales configurados en el servidor de origen. En nuestro caso, hizo falta añadir el esquema `thesis` con los siguientes metadatos: (ver instrucciones en el punto 2.4. del [Manual de Instalación](https://sites.google.com/a/concytec.gob.pe/alicia/implementacion-de-repositorios/instalacion-y-configuracion-de-repositorios/dspace))
* degree.name 
* degree.grantor 
* degree.level
* degree.discipline 
* degree.program 

Luego se debe copiar la carpeta `/home/dspace/backup_rep_concytec_5.2/AIP/` al servidor de destino y se realiza la restauración con el siguiente comando:

`/dspace/bin/dspace packager -r -a -f -t AIP -e arivero@concytec.gob.pe -i CONCYTEC/0 -o skipIfParentMissing=true /home/dspace/backup_rep_concytec_5.2/AIP/repo-concytec-aip.zip`