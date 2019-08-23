### Crear la relación "Lista de Items por Asesor"

* Abrir el archivo **[cris-relationpreference.xml](https://github.com/concytec-pe/DSpace/blob/dspace-5_x_x-cris-repositorio/dspace/config/spring/cris/cris-relationpreference.xml)** : 

```sh

vim dspace-src/dspace/config/spring/cris/cris-relationpreference.xml

```

* Crear relación [`relationAdvisorVSItemConfiguration`](https://github.com/concytec-pe/DSpace/blob/dspace-5_x_x-cris-repositorio/dspace/config/spring/cris/cris-relationpreference.xml#L101), guardar cambios y cerrar el editor de texto:

```xml
<bean id="relationAdvisorVSItemConfiguration" class="org.dspace.app.cris.configuration.RelationConfiguration">
        <property name="relationName" value="crisrp.publications" />
        <property name="relationClass" value="org.dspace.content.Item" />
        <property name="query">
                <value>dc.contributor.advisor_authority:{0}</value>
        </property>
</bean>

```
* Abrir el archivo **[cris-components.xml]()**

```sh

vim dspace-src/dspace/config/spring/cris/cris-components.xml

```

* Agregar la **entrada** [`dspaceitemsforadvisor`]() dentro del **servicio de componente** [`rpComponentsService`](https://github.com/concytec-pe/DSpace/blob/dspace-5_x_x-cris-repositorio/dspace/config/spring/cris/cris-components.xml#L27), y que la entrada esté vinculada con el **componente** `publicationlistforadvisor`

```xml
 <bean id="rpComponentsService" class="org.dspace.app.cris.integration.CrisComponentsService">
	<property name="components">
		<map>
			<entry key="dspaceitems" value-ref="publicationlist" />
			<entry key="projects" value-ref="projectlist" />
			<entry key="dspaceitemsforadvisor" value-ref="publicationlistforadvisor" />
		</map>
	</property>
</bean>
```

* Definir el **componente** [`publicationlistforadvisor`](https://github.com/concytec-pe/DSpace/blob/dspace-5_x_x-cris-repositorio/dspace/config/spring/cris/cris-components.xml#L57) vinculado con la **relación** [`relationAdvisorVSItemConfiguration`](https://github.com/concytec-pe/DSpace/blob/dspace-5_x_x-cris-repositorio/dspace/config/spring/cris/cris-components.xml#L59), guardar cambios y cerrar el editor de texto.

```xml
<bean id="publicationlistforadvisor" class="org.dspace.app.webui.cris.components.ItemsConfigurerComponent">
        <property name="relationConfiguration" ref="relationAdvisorVSItemConfiguration" />
	<property name="commonFilter">
        <util:constant 
        static-field="org.dspace.app.webui.cris.util.RelationPreferenceUtil.HIDDEN_FILTER" /></property>
	<property name="target" value="org.dspace.app.cris.model.ResearcherPage" />
	<property name="facets" ref="facetsItemConfiguration" />
	<property name="types">
	    <map>
		    <entry key="selected" value-ref="selectedComponent" />
		    <entry key="journal" value-ref="journalComponent" />
		    <entry key="conference" value-ref="conferenceComponent" />
		    <entry key="book" value-ref="bookComponent" />
		    <entry key="patent" value-ref="patentComponent" />
		    <entry key="dataset" value-ref="datasetComponent" />
		    <entry key="other" value-ref="otherComponent" />
	    </map>
	</property>
</bean>
```
* [Configuración ṕor interfaz gráfica para visualizar listado de publicaciones por asesor](https://drive.google.com/open?id=1WQ_JGkE7Nl8CMLlIBd9Er7Hpd96j2Ygb).
