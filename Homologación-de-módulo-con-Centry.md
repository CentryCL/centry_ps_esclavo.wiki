Para homologar en muchos de los casos necesitas utilizar la API de Centry la cual se encuentra documentada [aquí](https://centrycl.github.io/centry-rest-api-docs)

# Homologación de Productos

Se necesita el identificador del producto en Prestashop y Centry.

El identificador de Prestashop se puede encontrar en el apartado de Productos en la columna ID, también se puede descargar la planilla desde este mismo sector en la opción de exportar o en el Gestor SQL consultando por la información de la tabla $prefix+"_product"

El prefijo normalmente es "ps"

Para obtener los de Centry se pueden obtener desde la planilla Global llamada 'Soporte - Info Prestashop' o mediante una llamada de API al endpoint de Productos.

La planilla debe tener el siguiente formato, siendo la primera fila los encabezados.

![](https://i.imgur.com/PJxtytX.png)

# Homologación de Variantes

Se necesita el identificador de la Variante en Prestashop y Centry.

El identificador de Prestashop se puede encontrar en el Gestor SQL consultando por la información de la tabla $prefix+"_product_attribute"

El prefijo normalmente es "ps"

Para obtener los de Centry se pueden obtener desde la planilla Global llamada 'Soporte - Info Prestashop' o mediante una llamada de API al endpoint de Variantes.

La planilla debe tener el siguiente formato, siendo la primera fila los encabezados.

![](https://i.imgur.com/PJxtytX.png)

# Homologación de Marca

Se necesita el identificador de la Marca en Prestashop y Centry.

El identificador de Prestashop se puede encontrar en el Gestor SQL consultando por la información de la tabla $prefix+"_manufacturer"

El prefijo normalmente es "ps"

Para obtener los de Centry se pueden obtener mediante una llamada de API al endpoint de Marcas.

La planilla debe tener el siguiente formato, siendo la primera fila los encabezados.

![](https://i.imgur.com/PJxtytX.png)

# Homologación de Talla, Color

Primero se tiene que homologar el Grupo de Atributo correspondiente a cada uno. Se saca el identificador de la tabla $prefix+"_attribute_group_lang" de la columna "id_attribute_group". Aqui pueden identificar que atributo utilizan como talla o color. 

La planilla debe tener el siguiente formato, siendo la primera fila los encabezados.

![](https://i.imgur.com/oPsrMmC.png)

Es muy importante que ambos atributos esten escritos como "Talla" y "Color" en la planilla.

Para homologar los valores de que grupo se necesitan los identificadores en Prestashop y Centry.

El identificador de Prestashop se puede encontrar en el Gestor SQL consultando por la información de la tabla $prefix+"_ps_attribute_lang" utilizando el identificador de Prestashop el id de la columna "id_attribute"

El prefijo normalmente es "ps"

Para obtener los de Centry se pueden obtener mediante una llamada de API al endpoint de Color y Talla respectivamente.

La planilla debe tener el siguiente formato, siendo la primera fila los encabezados.

![](https://i.imgur.com/PJxtytX.png)

# Homologación de Categoría

Se necesita el identificador de la Categoría en Prestashop y Centry.

El identificador de Prestashop se puede encontrar en el Gestor SQL consultando por la información de la tabla $prefix+"_category_lang"

El prefijo normalmente es "ps"

Para obtener los de Centry se pueden obtener mediante una llamada de API al endpoint de Categorías.

La planilla debe tener el siguiente formato, siendo la primera fila los encabezados.

![](https://i.imgur.com/PJxtytX.png)

# Homologación de Imagen

Se necesita el identificador de la Imagen en Prestashop y Centry y el fingerprint si es que existe en Centry.

El identificador de Prestashop se puede encontrar en el Gestor SQL consultando por la información de la tabla $prefix+"_image"

El prefijo normalmente es "ps"

Para obtener los de Centry se pueden obtener mediante una llamada de API al endpoint de Productos revisando el arreglo "assets", se puede obtener el identificador y el fingerprint de la imagen.

La planilla debe tener el siguiente formato, siendo la primera fila los encabezados.

![](https://i.imgur.com/G8zmsjy.png)

# Homologación de Características

Primero se homologa el listado de Características como por ejemplo Genero, Garantia, Año de Temporada, Año, Atributos de Categoría, Etc.

Para Homologar Atributos de Categoría se necesita saber el identificador y nombre de Centry y el identificador de Prestashop.

El identificador de Prestashop se puede encontrar en el Gestor SQL consultando por la información de la tabla $prefix+"_feature_lang"

El prefijo normalmente es "ps"

Para obtener la información de Centry se pueden obtener mediante una llamada de API al endpoint de Atributos de Categoría utilizando el atributo "_id" y "name".

Para Homologar el resto solo se necesita el nombre, estos pueden ser Garantía, Año Temporada, Temporada y Género

La planilla debe tener el siguiente formato, siendo la primera fila los encabezados.

![](https://i.imgur.com/d9NgUrI.png)

Para homologar los valores de las características se necesita el identificador de prestashop, el identificador del producto en Prestashop, el nombre en Centry y/o el identificador en Centry

Las características que tienen identificadores como algunos atributos de categoría, temporada y género necesitan el identificador y el nombre. Estos se pueden encontrar en el endpoint de atributos de categoría o en los productos para el género y la temporada.

El identificador de Prestashop de la característica se puede encontrar en el Gestor SQL consultando por la información de la tabla $prefix+"_feature_value_lang" usando la columna "id_feature_value".

El identificador de Prestashop del producto se puede encontrar en el apartado de Productos en la columna ID, también se puede descargar la planilla desde este mismo sector en la opción de exportar o en el Gestor SQL consultando por la información de la tabla $prefix+"_product"

La planilla debe tener el siguiente formato, siendo la primera fila los encabezados.

![](https://i.imgur.com/OIozpE2.png)