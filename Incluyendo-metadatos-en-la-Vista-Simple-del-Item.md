### 1.1) Incluyendo al metadato " dc.contributor.advisor " en la Vista Simple del Item

* Abrir el archivo _**[dspace.cfg](https://github.com/concytec-pe/DSpace/blob/dspace-5_x_x-cris-peru/dspace/config/dspace.cfg#L2053)**_ :

```sh
vi /dspace-src/dspace/config/dspace
```

* Ubicarse en el siguiente fragmento de código:

```properties
choices.plugin.dc.contributor.author = RPAuthority
choices.presentation.dc.contributor.author = lookup
authority.controlled.dc.contributor.author = true

choices.plugin.dc.relation = ProjectAuthority
choices.presentation.dc.relation = suggest
authority.controlled.dc.relation = true

...


```
* Agregar [plugin de elección de Autoridades para la Entidad Investigador **(RPAuthority)**](https://github.com/concytec-pe/DSpace/blob/dspace-5_x_x-cris-repositorio/dspace/config/dspace.cfg#L2409) para el metadato **dc.contributor.advisor**  :

```properties
choices.plugin.dc.contributor.author = RPAuthority
choices.presentation.dc.contributor.author = lookup
authority.controlled.dc.contributor.author = true

choices.plugin.dc.relation = ProjectAuthority
choices.presentation.dc.relation = suggest
authority.controlled.dc.relation = true

choices.plugin.dc.contributor.advisor= RPAuthority 
choices.presentation.dc.contributor.advisor= lookup 
authority.controlled.dc.contributor.advisor= true
```

* Ubicarse en el la clave **"[webui.itemdisplay.default](https://github.com/concytec-pe/DSpace/blob/dspace-5_x_x-cris-repositorio/dspace/config/dspace.cfg#L2052) "** :

```properties
webui.itemdisplay.default = dc.title, dc.title.alternative, \
        dc.contributor.author(itemcrisref), \
        dc.contributor.advisor(itemcrisref), \
        dc.subject(nobreakline), dc.date.issued(date), dc.publisher, \
        dc.identifier.citation, dc.relation(itemcrisref), \
        dc.relation.publication(itemref), dc.relation.dataset(itemref),\
        dc.relation.ispartof(itemcrisref), dc.relation.ispartofseries,\
        dc.relation.conference(itemcrisref), dc.description.abstract(abstract), \
        dc.description, \
        dc.identifier.govdoc, dc.identifier.uri(link), \
        dc.identifier.isbn, dc.identifier.issn, \
        dc.identifier.ismn, dc.identifier, dc.identifier.doi(doi), dc.rights, \
        dc.identifier.scopus(link), \
        dc.contributor.authors, dc.contributor.other

```

* Incluir al metadato **dc.contributor.advisor** y que redireccione a la ficha del investigador correspondiente **(itemcrisref)**, guardar los cambios y cerrar el editor :

```properties
webui.itemdisplay.default = dc.title, dc.title.alternative, \
        dc.contributor.author(itemcrisref), \
        dc.contributor.advisor(itemcrisref), \
        dc.subject(nobreakline), dc.date.issued(date), dc.publisher, \
        dc.identifier.citation, dc.relation(itemcrisref), \
        dc.relation.publication(itemref), dc.relation.dataset(itemref),\
        dc.relation.ispartof(itemcrisref), dc.relation.ispartofseries,\
        dc.relation.conference(itemcrisref), dc.description.abstract(abstract), \
        dc.description, \
        dc.identifier.govdoc, dc.identifier.uri(link), \
        dc.identifier.isbn, dc.identifier.issn, \
        dc.identifier.ismn, dc.identifier, dc.identifier.doi(doi), \
        dc.rights, dc.identifier.scopus(link), \
        dc.contributor.authors, dc.contributor.other


```
### 1.2) Asignandole el nombre " Asesor ", a la etiqueta del campo " dc.contributor.advisor " :

* Abrir el archivo [Messages_es.properties](https://github.com/concytec-pe/DSpace/blob/dspace-5_x_x-cris-repositorio/dspace-api/src/main/resources/Messages_es.properties#L1524) :

```sh

vim /dspace-src/dspace-api/src/main/resources/Messages_es.properties

```
* Agregar la siguiente clave de idioma, guardar cambios y cerrar el editor:

```properties

metadata.dc.contributor.advisor = Asesor

```


* Compilar
* Apagar el Tomcat8
* Ejecutar `ant update`
* Iniciar el Tomcat8


***


### 2.1) Incluyendo al metadato " dc.relation.uri " en la Vista Simple del Item

* Abrir el archivo _**[dspace.cfg](https://github.com/concytec-pe/DSpace/blob/dspace-5_x_x-cris-peru/dspace/config/dspace.cfg#L2053)**_ :

```sh
vi /dspace-src/dspace/config/dspace
```

* Ubicarse en el la clave **"[webui.itemdisplay.default](https://github.com/concytec-pe/DSpace/blob/dspace-5_x_x-cris-repositorio/dspace/config/dspace.cfg#L2052) "** :

```properties
webui.itemdisplay.default = dc.title, dc.title.alternative, \
        dc.contributor.author(itemcrisref), \
        dc.contributor.advisor(itemcrisref), \
        dc.subject(nobreakline), dc.date.issued(date), dc.publisher, \
        dc.identifier.citation, dc.relation(itemcrisref), \
        dc.relation.publication(itemref), dc.relation.dataset(itemref),\
        dc.relation.ispartof(itemcrisref), dc.relation.ispartofseries,\
        dc.relation.conference(itemcrisref), dc.description.abstract(abstract), \
        dc.description, \
        dc.identifier.govdoc, dc.identifier.uri(link), \
        dc.identifier.isbn, dc.identifier.issn, \
        dc.identifier.ismn, dc.identifier, dc.identifier.doi(doi), \
        dc.rights, dc.identifier.scopus(link), \
        dc.contributor.authors, dc.contributor.other

```

* Incluir al metadato **[dc.relation.uri](https://github.com/concytec-pe/DSpace/blob/dspace-5_x_x-cris-repositorio/dspace/config/dspace.cfg#L2054)** y que redireccione al _handle_ correspondiente del _Item_ **(hdl)**, guardar los cambios y cerrar el editor :

```properties
webui.itemdisplay.default = dc.title, dc.title.alternative, \
        dc.contributor.author(itemcrisref), \
        dc.contributor.advisor(itemcrisref), \
        dc.subject(nobreakline), dc.date.issued(date), dc.publisher, \
        dc.identifier.citation, dc.relation(itemcrisref), dc.relation.uri(hdl)\
        dc.relation.publication(itemref), dc.relation.dataset(itemref),\
        dc.relation.ispartof(itemcrisref), dc.relation.ispartofseries,\
        dc.relation.conference(itemcrisref), dc.description.abstract(abstract), \
        dc.description, \
        dc.identifier.govdoc, dc.identifier.uri(link), \
        dc.identifier.isbn, dc.identifier.issn, \
        dc.identifier.ismn, dc.identifier, dc.identifier.doi(doi), \
        dc.rights, dc.identifier.scopus(link), \
        dc.contributor.authors, dc.contributor.other


```

### 2.2) Asignandole el nombre " Identificador relacionado ", a la etiqueta del campo " dc.relation.uri " :

* Abrir el archivo [Messages_es.properties](https://github.com/concytec-pe/DSpace/blob/dspace-5_x_x-cris-repositorio/dspace-api/src/main/resources/Messages_es.properties#L1548) :

```sh

vim /dspace-src/dspace-api/src/main/resources/Messages_es.properties

```
* Agregar la siguiente clave de idioma, guardar cambios y cerrar el editor:

```properties

metadata.dc.relation.uri = Identificador relacionado

```


* Compilar
* Apagar el Tomcat8
* Ejecutar `ant update`
* Iniciar el Tomcat8


***