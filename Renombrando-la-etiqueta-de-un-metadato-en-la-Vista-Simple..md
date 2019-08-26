### Formato de las claves de Idioma de la Vista Simple del Item :

Para personalizar el idioma del texto que se muestra en las etiquetas de los campos de la **Vista Simple**, se debe indicar lo siguiente dentro del archivo **[Messages_es.properties](https://github.com/concytec-pe/DSpace/blob/dspace-5_x_x-cris-repositorio/dspace-api/src/main/resources/Messages_es.properties)**.

<p>La <strong>clave</strong> que identifica a la etiqueta del campo correspondiente. </p>
<p>El <strong>valor</strong> que se mostrará en la etiqueta del campo. </p>



* Para los metadatos del **Esquema Dublin Core**, la clave tiene el **prefijo** `metadata.dc.` , seguido del `ELEMENTO` y el `CUALIFICADOR`

```properties
metadata.dc.ELEMENTO.CALIFICADOR = VALOR
```
**Ejemplo:**

```properties
metadata.dc.contributor.author  =  Investigadores (DSpace)
metadata.dc.contributor.advisor = Asesor

```


***


### 1.1) Renombrar la etiqueta del metadato `dc.contributor.author`.

* Abrir el archivo [**Messages_es.properties**](https://github.com/concytec-pe/DSpace/blob/dspace-5_x_x-cris-repositorio/dspace-api/src/main/resources/Messages_es.properties) :

```sh

vim /dspace-src/dspace-api/src/main/resources/Messages_es.properties

```

* Ubicar la clave que identifica al metadato `dc.contributor.author` y renombrarla su valor por `Autor`:

```properties

metadata.dc.contributor.author  =  Autor

```

* Guardar cambios y cerrar el editor.
* Compilar
* Apagar el Tomcat8
* Ejecutar `ant update`
* Iniciar el Tomcat8
* Quedaría de la siguiente forma:

<img src="https://drive.google.com/uc?export=view&id=1RTbKY5LfjztTH64TAJUZQrGTl9Y5zHh8" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." />
 
***

