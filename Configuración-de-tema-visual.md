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

