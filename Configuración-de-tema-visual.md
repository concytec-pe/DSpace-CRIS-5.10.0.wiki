# Personalizar Contenido de Top News

La sección de Top News se encuentra en `[dspace-src]/dspace/config/news-top.html` 

#### Estructura de paginas

Toda configuración visual que se desee efectuar en DSpace CRIS debe darle dentro del directorio **dspace-jspui**




Dentro de la carpeta /[dspace_base]/config/webapps/jspui/ mostramos las carpetas basicas que se modificaran 

* imagen
* images
* layaout (diseño)

#### Modificar logos
En la carpeta image ubicada en /[dspace_base]/config/jspui/imagen/ cambiar los logos: principal y del menú. Los archivos que deben modificarse respectivamente son: dspace-logo-only.png y logo.gif

#### Modificar el icono 
En la carpeta images ubicado en /[dspace_base]/config/jspui/images/ cambiar el archivo que tiene por nombre favicon.ico

#### Modificar el diseño
En la carpeta /[dspace_base]/config/jspui/layaout modificar el código de la siguiente manera


### Habilitación de Most-Downloaded, Most-Views y RedLab
#### Manualmente (Most Downloaded and Most Views)
Ingresar con el usuario dspace
```
su dspace
```
Ubicarse en dspace-base (/dspace/bin)
```
cd dspace/bin/
```
Ejecutar la siguiente línea
```
sh view-and-download-retrieve
```
#### Manualmente (RedLab)
Ingresar con el usuario dspace
```
su dspace
```
Ubicarse en dspace-base (/dspace/bin)
```
cd dspace/bin/
```
Ejecutar la siguiente línea
```
sh network-builder
```
#### Por medio de Crontab

*Ingresar con el usuario dspace
*Ejecutar la siguiente línea
```
ingresar la opción 2 y pulsamos ENTER
```
Las reglas para la creación de una tarea programada son:
```
m (Minuto): Se debe escribir valores numéricos del 0 al 59.
h (Horas):  Se debe escribir valores numéricos del 0 al 23. 
Dom (Día del Mes): Se debe escribir valores numéricos del 1 al 31.
Mon (Mes): Se debe escribir valores numéricos del 1 al 12.
dow (Día de la Semana): Se debe escribir valores numéricos del 0 al 6 (0 representa el domingo)
comand (La ubicación completa del comando a ejecutar):  /dspace/bin/view-and-download-retrieve
Nota: El asterisco(*) representa “todos”.
```
•	El siguiente cronjob declara que el comando /dspace/bin/view-and-download-retrieve se ejecutará a las 23 horas con 30 minutos, todos los días del mes, todos los meses, todos los días de la semana.
```	
30 23 * * * /dspace/bin/view-and-download-retrieve
```
•	El siguiente cronjob declara que el comando /dspace/bin/network-builder se ejecutará a las 23 horas con 30 minutos, todos los días del mes, todos los meses, todos los días de la semana.
```	
59 23 * * * /dspace/bin/network-builder
```
Una vez escrito le damos en para guardar (CTRL+O) y salir (CTRL-W)
