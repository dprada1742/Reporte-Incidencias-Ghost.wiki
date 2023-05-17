A continuación, se presentan 60 escenarios sobre la aplicación Ghost. Están implementadas en este repositorio en Cypress y en Kraken, para un total de 120 escenarios

## Funcionalidad: Editar Post
### 14 Escenarios
|Escenario|Generación datos|
|:----|:----|
|1. Crear y editar el nombre de un post|Datos aleatorios|
|2. Crear dos posts con nombre diferente y editarlos para que queden con el mismo nombre|Datos aleatorios|
|3. Crear y editar el tag de un post|Datos aleatorios|
|4. Crear y editar la URL de un post|Datos aleatorios|
|||
|Crear y editar el post superando longitudes máximas. 4 Escenarios: |Apriori [Generación de datos](https://api.mockaroo.com/api/71fd9690?count=50&key=8daae1b0)|
|5. Nombre del post, más de 255 caracteres||
|6. Meta título, más de 300 caracteres||
|7. Meta descripción, más de 500 caracteres||
|8. Twitter título, más de 300 caracteres|||Crear y editar el nombre de un post con un título con caracteres especiales|Apriori|
|||
|Crear y editar un post con un nombre con caracteres especiales|Pseudo aleatorio|
|9. Nombre del post con caracteres especiales||
|10. Campo Excerpt con caracteres especiales||
|11. Campo Tag con caracteres especiales||
|||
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

























































