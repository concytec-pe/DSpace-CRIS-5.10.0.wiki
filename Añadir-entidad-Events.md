## Habilitar Entidad Eventos:
Ingresar al sistema CRIS
1. En la parte superior derecha ingresar a “Administrar”
1. En la parte superior izquierda Ingresar a CRIS Módulos 
1. Seleccionar Otras entidades CRIS (Manage other CRIS entities)
1. Ingresar a la entidad eventos (events)
1. Ingresar modo diseño de configuración (vista de edición) (Layout configuration (Edit view)) 
1. Editar la opción detalle (Edit Details)
1. Habilitar la visibilidad Solo propietario y administrador de RP (Only RP owner and Admin)

## Añadir campos: nombre corto y país 
1. Ingresar a la entidad eventos
1. Ingresar al tab detalle
1. Ingresar a la caja 
1. Ingresar a la configuración de diseño (vista de edición)
1. Seleccionamos “construir nueva definición de campos de propiedad”
1. Crear text field para “nombre corto”
1. Ingresamos los campos y guardamos
1. Seleccionamos “construir nueva definición de campos de propiedad”
1. Crear “Check-Radio-Dropdown field”
1. Ingresamos los campos y el código en las opciones de “Configuración String” guardamos

## Configuración de opciones en menú superior 
   En el archivo cris.cfg ubicado en /[dspacecris-base]/config/modules/ agregar la entidad eventos
<pre><code>navbar.cris-entities=publications,researcherprofiles,orgunits,fundings,events</code></pre>

En el archivo cris-processor.xml ubicado en /[dspacecris-base]/config/spring/cris/ agregar en nombre del buscador eventsnombrecorto para la entidad events:
 
```
<entry key="events">
 	<list>
		<bean class="org.dspace.app.webui.cris.components.BrowseProcessor">
			<property name="browseNames">
	     <list>						        <value>eventsnombrecorto</value>
             </list>  					</property>
	        </bean>
        </list>
</entry>
```

## Filtros de búsqueda 
### Navegación completa de un solo nivel
 <pre><code>webui.browse.index.[ítem_correlativo] = nombre_expresado:nombre_de_la_entidad:nombrecortodel_indice</code></pre>
Agregar la navegación
<pre><code>webui.browse.index.11 = eventsnombrecorto:crisevents:eventsnombrecorto</code></pre>

### Orden descendente sea el predeterminado para esa búsqueda
<pre><code>webui.itemlist.sort-option.[ítem_correlativo] = nombre_expresado:nombre_de_la_entidad.nombrecortodel_indice:title</code></pre>
 Agregar la búsqueda descendente 
<pre><code>webui.itemlist.sort-option.8 = eventsnombrecorto:crisevents.eventsnombrecorto:title</code></pre>

### Configuración definida para una entidad específica (crisrp, elemento, etc.) 
Se puede realizar una búsqueda específica utilizando la siguiente configuración
<pre><code>webui.itemlist.browse.[nombre_expresado].columns = [nombre_de_la_entidad].[campo1],[nombre_de_la_entidad].nombrecortodel_indice (cristitle),[nombre_de_la_entidad].[campo3]</code></pre>
Agregar búsqueda especifica 
<pre><code>webui.itemlist.browse.eventsnombrecorto.columns = crisevents.eventslocation,crisevents.eventsnombrecorto(cristitle),crisevents.eventsname</code></pre>

### Aplicar filtros a los índices de navegación:
<pre><code>browse.solr.bi_[entidad].filter = search.resourcetype:[id_tipo_definición]</code></pre>
Agregar código de la entidad 
<pre><code>browse.solr.bi_crisevents.filter = search.resourcetype:1002</code></pre>
### Correlativo opción:
<pre><code>browse.[entidad].sort-options = [ítem_correlativo]</code></pre>
Agregar el correlativo
<pre><code>browse.crisevents.sort-options = 8</code></pre>

## traducir las opciones de eventos
### Ingreso principal
Añadir la siguiente linea en el archivo messages_es_PE.properties   
<pre><code>
</code></pre>
### Filtros
<pre><code>
</code></pre>
### Visualización 
<pre><code>
</code></pre>

## Configuración para relacionar entidades 
### Archivo de preferencia de relaciones
En el archivo cris-relationpreference.xml  ubicado en `[dspace-src]/dspace/config/spring/cris/`
debe añadir una nueva relación mediante el siguiente código 
Referencia: https://github.com/4Science/DSpace/blob/dspace-5_x_x-cris/dspace/config/spring/cris/cris-relationpreference.xml
```
<bean id="relationEVENTVSItemConfiguration" 
            class="org.dspace.app.cris.configuration.RelationConfiguration">                 
                <property name="relationName" value="crisevents.publications" />
                <property name="relationClass" value="org.dspace.content.Item" />
                <property name="query">
                        <value>dc.relation.conference_authority:{0}</value>
                </property>
        </bean>
```

En el archivo cris-components.xml ubicado en `[dspace-src]/dspace/config/spring/cris/` debe agregar un componente para visualizarlo 
Referencia: https://github.com/4Science/DSpace/blob/dspace-5_x_x-cris/dspace/config/spring/cris/cris-components.xml#L39

```
<!-- Publication list for Event dynamic entity -->
	<bean id="publicationlistforevents"
		class="org.dspace.app.webui.cris.components.ItemsConfigurerComponent">
		<property name="relationConfiguration" ref="relationEVENTVSItemConfiguration" />
		<property name="commonFilter"><util:constant static- field="org.dspace.app.webui.cris.util.RelationPreferenceUtil.HIDDEN_FILTER" /></property>		
		<property name="target" value="org.dspace.app.cris.model.ResearchObject" />
		<property name="facets" ref="facetsItemConfiguration"/>		
		<property name="types">
			<map>
				<entry key="selected" value-ref="selectedPublicationForEventComponent" />				
				<entry key="all" value-ref="allPublicationForEventComponent" />
			</map>
		</property>


        </bean>
	
	<bean id="selectedPublicationForEventComponent" class="org.dspace.app.webui.cris.components.BeanFacetComponent">
		<property name="componentIdentifier" value="selected" />
		<property name="facetQuery">
			<value>relationpreferences.crisevents.publications.selected:{1}
			</value>
		</property>
		<property name="order">
			<value>asc</value>
		</property>
		<property name="rpp">
			<value>20</value>
		</property>
		<property name="sortby">
			<value>1</value>
		</property>
	</bean>

	<bean id="allPublicationForEventComponent" class="org.dspace.app.webui.cris.components.BeanFacetComponent">
		<property name="componentIdentifier" value="all" />
		<property name="facetQuery">
			<value>*:*</value>
		</property>
		<property name="order">
			<value>asc</value>
		</property>
		<property name="rpp">
			<value>20</value>
		</property>
		<property name="sortby">
			<value>1</value>
		</property>
	</bean>
```
Una vez que haya hecho eso, puede crear un cuadro en la configuración de la página del investigador para mostrar dicha relación inversa. El nombre corto de la caja debe coincidir con la clave utilizada en el archivo spring del componente para registrar el componente con el servicio rp, 

Añadir, en la sección doComponentsService -> propery -> map:

```
                        <map>
                                <entry key="journalspublications" value-ref="publicationlistforjournals" />
                                <entry key="eventspublications" value-ref="publicationlistforevents" />
                        </map>

```
Crear en la configuración de vista de Events, una caja con el nombre eventspublications, y un custom jsp: dspaceitems

Como jsp personalizado, puede utilizar el que se proporciona aquí fuera de la caja. https://github.com/4Science/DSpace/blob/dspace-5_x_x-cris/dspace-cris/jspui-webapp/src/main/webapp/dspace-cris/jdyna/custom/researchobjects.jsp para que ingreses a researchobjects como valor customjsp en la configuración de la caja

