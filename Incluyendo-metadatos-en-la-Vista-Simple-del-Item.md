### Incluyendo al metadato " dc.contributor.advisor " en la Vista Simple del Item

* Abrir el archivo _**[dspace.cfg](https://github.com/concytec-pe/DSpace/blob/dspace-5_x_x-cris-peru/dspace/config/dspace.cfg#L2053)**_ :

```sh
vi /dspace/config/dspace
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
* Agregar un " plugin de elección de Autoridades para el Investigador (RPAuthority)" para el metadato **dc.contributor.advisor**  :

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

* Ubicarse en el la clave " webui.itemdisplay.default " :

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




* Reiniciar el Tomcat8



