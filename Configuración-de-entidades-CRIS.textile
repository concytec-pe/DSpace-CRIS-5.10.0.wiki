* Generalidades al configuración vía UI:   
* Entidades 
##Gestionar lengüetas (tab)
#Crear nuevo tab:
1.- Ingresar a la entidad 
2.- Ingresar a la configuración de diseño (vista de edición)
3.- Crear nuevo tab “Create new Tab”
4.- Ingrese el nombre corto, titulo, prioridad, visibilidad e icono  

#Modificar tab:
1.- Ingresar a la entidad 
2.- Ingresar a la vista pública “Layout configuration (Public view)”
3.- Ingresar al tab que desea editar 
4.- Puede modificar: el nombre corto, titulo, prioridad, visibilidad e icono

##Gestionar cajas (boxes)
#Crear nueva caja:
1.- Ingresar a la entidad 
2.- Ingresar a la vista pública “Layout configuration (Public view)”
3.- Ingresar al tab
4.- Seleccione “crear nueva caja (box)”
5.- Ingresar el nombre corto, titulo, orden de prioridad, mostrar contraído (solo se aplica a la pantalla) mostrar ayuda, visibilidad, ayuda externa 

#Modificar la caja:
1.- Ingresar a la entidad 
2.- Ingresar a la vista pública “Layout configuration (Public view)”
3.- Ingresar al tab
4.- Ingresar a la caja 
5.- Modificar el nombre corto, titulo, orden de prioridad, mostrar contraído (solo se aplica a la pantalla) mostrar ayuda, visibilidad, ayuda externa

##Gestionar los campos disponibles: 
1.- Ingresar a la entidad 
2.- Ingresar a la vista pública “Layout configuration (Public view)”
2.- Ingresar al tab requerido 
3.- Ingresar a la caja 
4.- Seleccionamos “construir nueva definición de campos de propiedad”
5.- Crear los campos según requerimientos

#Tipos de campos: 
Se puede crear los siguientes campos
-	Fecha 
-	Texto
-	Link
-	Archivo
-	Campo de referencia de perfil de investigador
-	Campo de referencia de perfil de proyecto
-	Campo de referencia de perfil de unidad organizacional
-	Campo de referencia genérico de investigación de entidades
-	Booleano
-	Check / radio / lista desplegable
-	Clasificación de árbol
-	Nuevo grupo de personas
-	Nuevo persona

* Publicaciones:
Para mostrar en el UI principal campos como ID Scopus (dc.identifier.scopus(link)), otros autores ( dc.contributor.authors, dc.contributor.other) se debe añadir el metadato en el despliegue de items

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

<pre><code>#webui.resolver.1.urn = doi
#webui.resolver.1.baseurl = http://dx.doi.org/
#webui.resolver.2.urn = hdl
#webui.resolver.2.baseurl = http://hdl.handle.net/
#webui.resolver.3.urn = scopus
#webui.resolver.3.baseurl = http://
#webui.resolver.3.urn = scopus
#webui.resolver.3.baseurl = http://
</code></pre>





