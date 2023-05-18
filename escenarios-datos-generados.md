A continuación, se presentan 60 escenarios sobre la aplicación Ghost. Están implementadas en este repositorio en Cypress y en Kraken, para un total de 120 escenarios

## Funcionalidad: Editar Post
### 14 Escenarios
|Escenario|Generación datos|
|:----|:----|
|1. Crear y editar el nombre de un post|Datos aleatorios|
|2. Crear dos posts con nombre diferente y editarlos para que queden con el mismo nombre|Datos aleatorios|
|3. Crear y editar el tag de un post|Datos aleatorios|
|4. Crear y editar la URL de un post|Datos aleatorios|
|**Crear y editar el post superando longitudes máximas. Cuatro Escenarios:** <br> 5. Nombre del post, más de 255 caracteres <br> 6. Meta título, más de 300 caracteres <br> 7. Meta descripción, más de 500 caracteres <br> 8. Twitter título, más de 300 caracteres|Apriori (Mockaroo) |
|**Crear y editar un post con un nombre con caracteres especiales** <br> 9. Nombre del post con caracteres especiales <br> 10. Campo Excerpt con caracteres especiales<br>11. Campo Tag con caracteres especiales|Pseudo aleatorio (Mockaroo API)|
|12. Crear y editar la URL de un post con una URL de 255 caracteres|Datos aleatorios|
|13. Crear y editar la URL de un post con una URL de 256 caracteres|Datos aleatorios|
|14. Editar autor inexistente|Datos aleatorios|

## Funcionalidad: Editar Tag
### 7 Escenarios
|Escenario|Generación datos|
|:--------------|:----|
|**Editar un nuevo tag con tamaños de campos inválidos** <br> **1.** Editar nombre con 192 caracteres o mas (frontera +1 o mas) <br> **2.** Editar Slug con 192 carateres o mas (frontera +1 o mas) <br> **3.** Editar Descripcion con 501 carateres o mas (frontera +1 o mas)<br>  **4.** Editar Nombre vacio|Pool de datos a priori. Disponibles en el archivo **Tag Tamaños Invalidos.json**.<br> La generacion de los datos se realizó con la ayuda de Mockaroo|
|**5.** Editar tag datos validos|Datos aleatorios|
|**6.** Editar tag nombre repetido|Datos aleatorios|
|**7.** Crea un nuevo tag y lo edita con slug vacio|Datos aleatorios|

## Funcionalidad: Editar Tag
### 7 Escenarios
|Escenario|Generación datos|
|:--------------|:----|
|**Editar un nuevo tag con tamaños de campos inválidos** <br> **1.** Editar nombre con 192 caracteres o mas (frontera +1 o mas) <br> **2.** Editar Slug con 192 carateres o mas (frontera +1 o mas) <br> **3.** Editar Descripcion con 501 carateres o mas (frontera +1 o mas)<br>  **4.** Editar Nombre vacio|Pool de datos a priori. Disponibles en el archivo **Tag Tamaños Invalidos.json**.<br> La generacion de los datos se realizó con la ayuda de Mockaroo|
|**5.** Editar tag datos validos|Datos aleatorios|
|**6.** Editar tag nombre repetido|Datos aleatorios|
|**7.** Crea un nuevo tag y lo edita con slug vacio|Datos aleatorios|

## Funcionalidad: CrearTag
###  Escenarios Cypress 
|Escenario|Generación datos|
|:--------------|:----|
|**1.** Crea un nuevo tag correcto y lo valida|Datos aleatorios|
|**2.** Crea dos tag con el mismo nombre|Datos aleatorios|
|**3.** Crea un nuevo tag con slug vacio|Datos aleatorios|
|**Crea un nuevo tag con tamaños de campos inválidos** <br> **4.** Crear tag con nombre vacio <br> **5.** Crear Tag con nombre de 192 caracteres o mas (frontera +1 o mas) <br> **6.** Crear tag con slug de 192 carateres o mas (frontera +1 o mas)<br>  **7.** Crear tag con descripcion de 501 carateres o mas (frontera +1 o mas)|Pool de datos a priori. Disponibles en el archivo **Tag Tamaños Invalidos.json**.<br> La generacion de los datos se realizó con la ayuda de Mockaroo|
|**Crea un nuevo tag con tamaños de campos frontera** <br> **8.** Crear tag nombre de 191 caracteres o menos (frontera) <br> **9.** Crear Tag con Slug de 190 carateres o menos (frontera) <br> **10.** Crear tag con descripcion con 500 carateres o menos (frontera)<br> |Pool de datos a priori. Disponibles en el archivo **Tag Tamaños Frontera.json**.<br> La generacion de los datos se realizó con la ayuda de Mockaroo|
|**11.** Crea un nuevo tag con nombre de caracteres especiales|Pseudo aleatorio [Mockaroo API Call](https://my.api.mockaroo.com/tag_name_chars.json?key=b779c690)|
|**12.** Crea un nuevo tag con slug de caracteres especiales|Pseudo aleatorio [Mockaroo API Call](https://my.api.mockaroo.com/tag_slug_chars.json?key=b779c690)|
|**13.** Crea un nuevo tag con descripción de caracteres especiales|Pseudo aleatorio [Mockaroo API Call](https://my.api.mockaroo.com/tag_description_tags.json?key=b779c690)|

























































