# Migración de items

Los items serán migrados desde el repositorio actual (DSpace 5.2) hacia el nuevo repositorio (DSpace 5.10-CRIS) usando la opción [AIP Backup and Restore](https://wiki.duraspace.org/display/DSDOC5x/AIP+Backup+and+Restore#AIPBackupandRestore-Ingesting/RestoringAIPs).

La exportación se puede realizar, en el servidor de origen, con el comando:

`/dspace/bin/dspace packager -d -a -t AIP -e arivero@concytec.gob.pe -i CONCYTEC/0 /home/dspace/backup_rep_concytec_5.2/AIP/repo-concytec-aip.zip`

Luego se debe copiar la carpeta `/home/dspace/backup_rep_concytec_5.2/AIP/` al servidor de destino y se realiza la restauración con el comando:

``