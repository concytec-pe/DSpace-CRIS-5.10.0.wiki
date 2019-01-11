# Generalidades al configuración vía UI:   
## Gestionar lengüetas (tab)
### Crear nuevo tab
1. Ingresar a la entidad 
1. Ingresar a la configuración de diseño (vista de edición)
1. Crear nuevo tab “Create new Tab”
1. Ingrese el nombre corto, titulo, prioridad, visibilidad e icono  

### Modificar tab:
1. Ingresar a la entidad 
1. Ingresar a la vista pública “Layout configuration (Public view)”
1. Ingresar al tab que desea editar 
1. Puede modificar: el nombre corto, titulo, prioridad, visibilidad e icono

## Gestionar cajas (boxes)
### Crear nueva caja:
1. Ingresar a la entidad 
1. Ingresar a la vista pública “Layout configuration (Public view)”
1. Ingresar al tab
1. Seleccione “crear nueva caja (box)”
1. Ingresar el nombre corto, titulo, orden de prioridad, mostrar contraído (solo se aplica a la pantalla) mostrar ayuda, visibilidad, ayuda externa 

### Modificar la caja:
1. Ingresar a la entidad 
1. Ingresar a la vista pública “Layout configuration (Public view)”
1. Ingresar al tab
1. Ingresar a la caja 
1. Modificar el nombre corto, titulo, orden de prioridad, mostrar contraído (solo se aplica a la pantalla) mostrar ayuda, visibilidad, ayuda externa

## Gestionar los campos disponibles: 
1. Ingresar a la entidad 
1. Ingresar a la vista pública “Layout configuration (Public view)”
1. Ingresar al tab requerido 
1. Ingresar a la caja 
1. Seleccionamos “construir nueva definición de campos de propiedad”
1. Crear los campos según requerimientos

### Tipos de campos: 
En todos los tipos de campos registrar el nombre corto, etiqueta de campo, el tipo de acceso, seleccionar si es mandatorio, repetible, la prioridad, si empieza en nueva linea, mínimo de tamaña de la etiqueta, tamaño mínimo del campo (columna), tamaño mínimo de campo (fila)
#### Campos estándares:
* Fecha: año mínimo y máximo 
* Texto: establecer tamaño del cuadrado de texto, validación de la expresión regular y habilitar el texto para mostrar con una representación personalizada.
* Link: etiqueta para la cabecera, etiqueta URL 
* Archivo: descripción del archivo, etiqueta de hipertexto y seleccionar para realizar seguimiento de las descargas en el índice de estadísticas.
* Booleano: marcar el valor como predeterminado y ocultar este campo cuando se establece en falso
* Check / radio / lista desplegable: establezca este campo en 1 para mostrar como una lista de cheque / radio, registrar la cadena desplegable y habilitar si es desplegable.
* Clasificación de árbol: tipo de objeto (entidades), relación de entidades padres a hijos y el valor expresado.
* Nuevo grupo de personas:
* Nuevo persona

#### Campos de referencia (Campo de puntero) 
Metadatos para el campo de referencia del perfil del investigador: valor para mostrar, consulta de filtro, nombre de indice y ruta de URL para el recurso. Aplica para las siguientes entidades
* Campo de referencia de perfil de investigador    
* Campo de referencia de perfil de proyecto
* Campo de referencia de perfil de unidad organizacional
* Campo de referencia genérico de investigación de entidades: añade el objeto (entidad) 

## Gestionar Entidades:
### Crear entidad
1. Ingresar a otras entidad 
1. Seleccionar agregar entidad
1. Registrar el nombre corto y de etiqueta

## Exportar archivo de configuración(xls)
`cd /[dspacecris-base]/bin`

`./dspace export-cris-configuration -f ~/[dspace-backup/configuration_${today}].xls`

# Configuración por archivo 
## Publicaciones: 
#### Añadir metadatos en la vista previa del ítem: 
Para mostrar en el UI principal campos como ID Scopus (dc.identifier.scopus(link)), otros autores ( dc.contributor.authors, dc.contributor.other) se debe añadir el metadato en el despliegue de items en el archivo dspace.cdg ubicado en /[dspace-base]/config/

<pre><code>webui.itemdisplay.simple = dc.title, dc.title.alternative, dc.contributor.author(itemcrisref), \
                            dc.subject(nobreakline), dc.date.issued(date), dc.publisher, \
                            dc.identifier.citation, dc.relation(itemcrisref), \
			    dc.relation.publication(itemref), dc.relation.dataset(itemref),\
                            dc.relation.ispartof(itemcrisref), dc.relation.ispartofseries,\
                            dc.relation.conference(itemcrisref), dc.description.abstract, dc.description, \
                            dc.identifier.govdoc, dc.identifier.uri(link), \
                            dc.identifier.isbn, dc.identifier.issn, \
                            dc.identifier.ismn, dc.identifier, dc.identifier.doi(doi), dc.rights, dc.identifier.scopus(link), dc.contributor.authors, dc.contributor.other
                            
webui.itemdisplay.default = dc.title, dc.title.alternative, dc.contributor.author(itemcrisref), \
                            dc.subject(nobreakline), dc.date.issued(date), dc.publisher, \
                            dc.identifier.citation, dc.relation(itemcrisref), \
							dc.relation.publication(itemref), dc.relation.dataset(itemref),\
                            dc.relation.ispartof(itemcrisref), dc.relation.ispartofseries,\
                            dc.relation.conference(itemcrisref), dc.description.abstract, dc.description, \
                            dc.identifier.govdoc, dc.identifier.uri(link), \
                            dc.identifier.isbn, dc.identifier.issn, \
                            dc.identifier.ismn, dc.identifier, dc.identifier.doi(doi), dc.rights, dc.identifier.scopus(link), dc.contributor.authors, dc.contributor.other
</code></pre>

Para vincular a enlaces ID de Scopus: 

<pre><code>#webui.itemdisplay.default = dc.title, dc.title.alternative, dc.contributor.*, \
#                            dc.subject(nobreakline), dc.date.issued(date), dc.publisher, \
#                            dc.identifier.citation, dc.relation.ispartofseries, \
#                            dc.description.abstract, dc.description, \
#                            dc.identifier.govdoc, dc.identifier.uri(link), \
#                            dc.identifier.isbn, dc.identifier.issn, \
#                            dc.identifier.ismn, dc.identifier, dc.identifier.scopus(link)</code></pre>


<pre><code>#webui.resolver.1.urn = doi
#webui.resolver.1.baseurl = http://dx.doi.org/
#webui.resolver.2.urn = hdl
#webui.resolver.2.baseurl = http://hdl.handle.net/
#webui.resolver.3.urn = scopus
#webui.resolver.3.baseurl = http://
#webui.resolver.3.urn = scopus
#webui.resolver.3.baseurl = http://
</code></pre>

### traducir el metadato 
#### Caso identificador SCOPUS
Añadir la siguiente linea en el archivo messages_es_PE.properties   
<pre><code>
metadata.dc.identifier.scopus						= SCOPUS</code></pre>





