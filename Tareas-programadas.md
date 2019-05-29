# Las reglas para la creación de una tarea programada son:
```
m (Minuto): Se debe escribir valores numéricos del 0 al 59.
h (Horas):  Se debe escribir valores numéricos del 0 al 23. 
Dom (Día del Mes): Se debe escribir valores numéricos del 1 al 31.
Mon (Mes): Se debe escribir valores numéricos del 1 al 12.
dow (Día de la Semana): Se debe escribir valores numéricos del 0 al 6 (0 representa el domingo)
comand (La ubicación completa del comando a ejecutar):  /dspace/bin/view-and-download-retrieve
Nota: El asterisco(*) representa “todos”.
```
# Actualización del Protocolo oai-pmh

### ingresar con usuario dspace

### abrir el crontab
```
crontab -e
```
### Añadir las lineas de actualización de oai-pmh al ultimo 
```
00 01 * * * /dspace/bin/dspace oai clean-cache
30 01 * * * /dspace/bin/dspace oai import -c
```

# Actualización de vistas

•	El siguiente cronjob declara que el comando /dspace/bin/view-and-download-retrieve se ejecutará a las 23 horas con 30 minutos, todos los días del mes, todos los meses, todos los días de la semana.
```	
30 23 * * * /dspace/bin/view-and-download-retrieve
```
•	El siguiente cronjob declara que el comando /dspace/bin/network-builder se ejecutará a las 23 horas con 30 minutos, todos los días del mes, todos los meses, todos los días de la semana.
```	
59 23 * * * /dspace/bin/network-builder
```
Una vez escrito le damos en para guardar (CTRL+O) y salir (CTRL-W)
