A continuación, se presentan 120 escenarios sobre la aplicación Ghost. Están implementadas en este repositorio en Cypress y en Kraken.

|Escenario|Herramienta|Total|
|:----|:----|:----|
|Crear Post|Cypress| 15 |
|Crear Post|Kraken| 15 |
|Editar Post|Cypress|14|
|Editar Post|Kraken|13|
|Editar Tag|Cypess|15|
|Editar Tag|Kraken|7|
|Create Tag|Cypress|13|
|Create Tag|Kraken|10|
|Editar Password|Cypress|15|
|Editar Password|Kraken|15|
||Total|132|


## Funcionalidad: Crear Post
### 15 Escenarios Cypress
|Escenario|Generación datos|
|:----|:----|
|1. Crear un nuevo Post con titulo valido y contenido valido   |  Datos aleatorios- Faker   |
|2. Crear un nuevo Post con titulo valido y contenido vacio   |  Apriori (Mockaroo)  |
|3. Crear un nuevo Post con titulo vacio y contenido vacio  |  Datos aleatorios- Faker   |
|4. Crear un nuevo Post con titulo vacio y contenido valido  |  Datos aleatorios- Faker   |
|5. Crear un nuevo Post con titulo un solo caracter y contenido valido  |  Datos aleatorios- Faker   |
|6. Crear un nuevo Post con titulo valido y contenido de un solo caracter  |   Datos aleatorios- Faker  |
|7. Crear un nuevo Post con titulo un solo caracter y contenido un solo caracter  |   Datos aleatorios- Faker  |
|8. Crear un nuevo Post con titulo de mil caracter y contenido valido  |  Datos aleatorios- Faker   |
|9. Crear un nuevo Post con titulo valido y contenido de mil caracter  |   Datos aleatorios- Faker  |
|10. Crear un nuevo Post con titulo contenido de mil caracter y contenido de mil caracter  |  Datos aleatorios- Faker   |
|11. Crear un nuevo Post con titulo con caracter especial y contenido valido  | Apriori (Mockaroo)   |
|12. Crear un nuevo Post con titulo valido y contenido con caracteres especiales  |  Apriori (Mockaroo)   |
|13. Crear un nuevo Post con titulo con caracter especial y contenido con caracteres especiales  |  Apriori (Mockaroo)   |
|14. Crear un nuevo Post con titulo con inyección de SQL y contenido valido  |  Apriori (Mockaroo)   |
|15. Crear un nuevo Post con titulo valido  y contenido con inyección de SQL  |  Apriori (Mockaroo)  |

### 15 Escenarios kraken
|Escenario|Generación datos|
|:----|:----|
|1. Crear un nuevo Post con titulo valido y contenido valido   |  Datos aleatorios- Variables Kraken   |
|2. Crear un nuevo Post con titulo valido extenso y contenido valido   |  Datos aleatorios- Variables Kraken   |
|3. Crear un nuevo Post con titulo caracter especial y contenido valido  |  Datos aleatorios- Variables Kraken   |
|4. Crear un nuevo Post con titulo valido y contenido vacio  |  Datos aleatorios- Variables Kraken   |
|5. Crear un nuevo Post con titulo vacio caracter y contenido valido  |  Datos aleatorios- Variables Kraken   |
|6. Crear un nuevo Post con titulo valido y contenido de un solo caracter  |  Datos aleatorios- Variables Kraken   |
|7. Crear un nuevo Post con titulo un solo caracter, contenido con caracteres especiales y un tag tipo string  |  Datos aleatorios- Variables Kraken   |
|8. Crear un nuevo Post con titulo valido, contenido valido y un tag alfanumerico  |  Datos aleatorios- Variables Kraken   |
|9. Crear un nuevo Post con titulo valido, contenido valido y un tag tipo string  |  Datos aleatorios- Variables Kraken   |
|10. Crear un nuevo Post con titulo un solo caracter, contenido con caracteres especiales y un tag tipo númerico  |  Datos aleatorios- Variables Kraken   |
|11. Crear un nuevo Post con titulo inyección de sentencia sql y contenido valido  |  Datos aleatorios- Variables Kraken   |
|12. Crear un nuevo Post con titulo valido y contenido con inyección sql  |  Datos aleatorios- Variables Kraken   |
|13. Crear un nuevo Post con titulo con caracter especial y contenido con caracteres especiales  |  Datos aleatorios- Variables Kraken   |
|14. Crear un nuevo Post con titulo con inyección de SQL y contenido vacio  |  Datos aleatorios- Variables Kraken   |
|15. Crear un nuevo Post con titulo valido  y contenido con letras lenguaje extranjero  |  Datos aleatorios- Variables Kraken   |

## Funcionalidad: Editar Post
### 14 Escenarios Cypress y los mismos implementados en Kraken
|Escenario|Generación datos|
|:----|:----|
|1. Crear y editar el nombre de un post|Datos aleatorios- Faker|
|2. Crear dos posts con nombre diferente y editarlos para que queden con el mismo nombre|Datos aleatorios- Faker|
|3. Crear y editar el tag de un post|Datos aleatorios- Faker|
|4. Crear y editar la URL de un post|Datos aleatorios- Faker|
|**Crear y editar el post superando longitudes máximas. Cuatro Escenarios:** <br> 5. Nombre del post, más de 255 caracteres <br> 6. Meta título, más de 300 caracteres <br> 7. Meta descripción, más de 500 caracteres <br> 8. Twitter título, más de 300 caracteres|Apriori (Mockaroo) |
|**Crear y editar un post con un nombre con caracteres especiales** <br> 9. Nombre del post con caracteres especiales <br> 10. Campo Excerpt con caracteres especiales<br>11. Campo Tag con caracteres especiales|Pseudo aleatorio (Mockaroo API)<br>[Excerpt API](https://my.api.mockaroo.com/post_excerpt_special_characters.json?key=8daae1b0)<br>[Post Title API](https://my.api.mockaroo.com/post_special_characters.json?key=8daae1b0)<br>[Tag API](https://my.api.mockaroo.com/post_tag_special_characters.json?key=8daae1b0)|
|12. Crear y editar la URL de un post con una URL de 185 caracteres|Datos aleatorios- Faker|
|13. Crear y editar la URL de un post con una URL de 186 caracteres|Datos aleatorios- Faker|
|14. Editar autor inexistente (no incluido en Kraken) |Datos aleatorios- Faker|


## Funcionalidad: Editar Tag
### 15 Escenarios Cypress
|Escenario|Generación datos|
|:--------------|:----|
|**Editar un nuevo tag con tamaños de campos inválidos** <br> **1.** Editar nombre con 192 caracteres o mas (frontera +1 o mas) <br> **2.** Editar Slug con 192 carateres o mas (frontera +1 o mas) <br> **3.** Editar Descripcion con 501 carateres o mas (frontera +1 o mas)<br>  **4.** Editar Nombre vacio|Pool de datos a priori. Disponibles en el archivo **Tag Tamaños Invalidos.json**.<br> La generacion de los datos se realizó con la ayuda de Mockaroo|
|**5.** Editar tag con nombre de caracteres especiales|Pseudo aleatorio [Mockaroo API Call](https://my.api.mockaroo.com/tag_name_chars.json?key=b779c690)|
|**6.** Editar tag con descripción de caracteres especiales|Pseudo aleatorio [Mockaroo API Call](https://my.api.mockaroo.com/tag_description_tags.json?key=b779c690)|
|**7.** Editar tag con nombre de longitud igual a 1 caracter|Pseudo aleatorio|
|**8.** Editar tag con descripción Vacia|Datos aleatorios- Faker|
|**9.** Editar tag datos validos|Datos aleatorios- Faker|
|**10.** Editar tag nombre repetido|Datos aleatorios- Faker|
|**11.** Crea un nuevo tag y lo edita con slug vacio|Datos aleatorios- Faker|
|**12.** Editar el campo Color con un valor hexadecimal valido|Datos aleatorios- Faker|
|**13.** Editar el campo Color con un valor hexadecimal invalido|Datos aleatorios- Faker|
|**14.** Editar el campo Color con un valor hexadecimal de 1 caracter|Datos aleatorios- Faker|
|**15.** Editar el campo Color con un valor hexadecimal de 7 caracteres o mas (frontera +1)|Datos aleatorios- Faker|

### 7 Escenarios Kraken
|Escenario|Generación datos|
|:--------------|:----|
|**1.** Editar tag datos validos|Datos aleatorios- Variables Kraken|
|**2.** Editar tag nombre repetido|Datos aleatorios- Variables Kraken|
|**3.** Editar tag Descripcion invalida|Datos aleatorios- Variables Kraken|
|**4.** Editar tag sin slug|Datos aleatorios- Variables Kraken|
|**Editar tag caracteres especiales** <br> **5.** Editar tag noombre con caracteres especiales <br> **6.** Editar tag slug caracteres especiales. <br> **7.** Editar tag descripción caracteres especiales|Pool de datos a priori. Gherkin|

## Funcionalidad: Crear Tag
### 13 Escenarios Cypress 
|Escenario|Generación datos|
|:--------------|:----|
|**1.** Crea un nuevo tag correcto y lo valida|Datos aleatorios- Faker|
|**2.** Crea dos tag con el mismo nombre|Datos aleatorios - Faker|
|**3.** Crea un nuevo tag con slug vacio|Datos aleatorios- Faker|
|**Crea un nuevo tag con tamaños de campos inválidos** <br> **4.** Crear tag con nombre vacio <br> **5.** Crear Tag con nombre de 192 caracteres o mas (frontera +1 o mas) <br> **6.** Crear tag con slug de 192 carateres o mas (frontera +1 o mas)<br>  **7.** Crear tag con descripcion de 501 carateres o mas (frontera +1 o mas)|Pool de datos a priori. Disponibles en el archivo **Tag Tamaños Invalidos.json**.<br> La generacion de los datos se realizó con la ayuda de Mockaroo|
|**Crea un nuevo tag con tamaños de campos frontera** <br> **8.** Crear tag nombre de 191 caracteres o menos (frontera) <br> **9.** Crear Tag con Slug de 190 carateres o menos (frontera) <br> **10.** Crear tag con descripcion con 500 carateres o menos (frontera)<br> |Pool de datos a priori. Disponibles en el archivo **Tag Tamaños Frontera.json**.<br> La generacion de los datos se realizó con la ayuda de Mockaroo|
|**11.** Crea un nuevo tag con nombre de caracteres especiales|Pseudo aleatorio [Mockaroo API Call](https://my.api.mockaroo.com/tag_name_chars.json?key=b779c690)|
|**12.** Crea un nuevo tag con slug de caracteres especiales|Pseudo aleatorio [Mockaroo API Call](https://my.api.mockaroo.com/tag_slug_chars.json?key=b779c690)|
|**13.** Crea un nuevo tag con descripción de caracteres especiales|Pseudo aleatorio [Mockaroo API Call](https://my.api.mockaroo.com/tag_description_tags.json?key=b779c690)|

### 10 Escenarios Kraken

|Escenario|Generación datos|
|:--------------|:----|
|**1.** Crea dos tag con el mismo nombre|Datos aleatorios- Variables Kraken|
|**2.** Crear un tag con slug vacio|Datos aleatorios- Variables Kraken|
|**3.** Crear un tag y valido|Datos aleatorios- Variables Kraken|
|**Crear un tag con caracteres especiales** <br> **4.** Crear tag con nombre caracteres especiales <br> **5.** Crear Tag con slug caracteres especiales <br> **6.** Crear tag con descripcion caracteres especiales<br> |Pool de datos a priori. Gherkin|
|**Crear un nuevo tag con tamaños de campos inválidos** <br> **7.** Crear tag con nombre vacio <br> **8.** Crear Tag con nombre de 192 caracteres o mas (frontera +1 o mas) <br> **9.** Crear tag con slug de 192 carateres o mas (frontera +1 o mas)<br>  **10.** Crear tag con descripcion de 501 carateres o mas (frontera +1 o mas)|Pool de datos a priori. Gherkin|


## Funcionalidad: Editar Password
### 15 Escenarios Cypress

|Escenario|Generación datos|
|:----|:----|
|1. Cambio de contraseña válida|Datos aleatorios- Faker|
|2. Contraseña antigua y contraseña nueva son iguales|Datos aleatorios- Faker|
|3. Contraseña antigua no válida|Datos aleatorios- Faker|
|4. La nueva contraseña y la confirmación no coinciden:|Datos aleatorios- Faker|
|5. Cambio de contraseña con longitud minima (10 caracteres)|Datos aleatorios- Faker|
|6. Cambio de contraseña con longitud máxima|Datos aleatorios- Faker|
|7. Cambio de contraseña con un solo caracter|Datos aleatorios- Faker|
|8. Cambio de contraseña con campo Old password faltante|Apriori (Mockaroo) |
|9. Cambio de contraseña con nueva contraseña en blanco|Pseudo aleatorio (Mockaroo API)|
|10. Cambio de contraseña con contraseña de verificación en blanco|Datos aleatorios- Faker|
|11. Cambio de contraseña con todos los campos en blanco|Datos aleatorios- Faker|
|12. Cambio de contraseña con caracteres especiales|Datos aleatorios- Faker|
|13. Cambio de contraseña con contraseña insegura |Apriori (Mockaroo)|
|14. Cambio de contraseñas que cumplan parcialmente los requisitos de complejidad (Solo mayusculas) |Apriori (Mockaroo)|
|15. Cambio de contraseñas que cumplan parcialmente los requisitos de complejidad (Solo minusculas) |Apriori (Mockaroo)|

### 15 Escenarios Kraken

|Escenario|Generación datos|
|:----|:----|
|1. Cambio de contraseña válida|Datos aleatorios- Variables Kraken|
|2. Contraseña antigua y contraseña nueva son iguales|Datos aleatorios- Variables Kraken|
|3. Contraseña antigua no válida|Datos aleatorios- Variables Kraken|
|4. Cambio de contraseña que es el mismo email del usuario|Datos aleatorios- Variables Kraken|
|5. Cambio de contraseña con longitud minima (10 caracteres)|Datos aleatorios- Variables Kraken|
|6. Cambio de contraseña con longitud muy grande (50 caracteres)|Datos aleatorios- Variables Kraken|
|7. Cambio de contraseña con un solo caracter|Datos aleatorios- Variables Kraken|
|8. Cambio de contraseña con campo Old password faltante|Datos aleatorios- Variables Kraken|
|9. Cambio de contraseña con nueva contraseña en blanco|Datos aleatorios- Variables Kraken|
|10. Cambio de contraseña con contraseña de verificación en blanco|Datos aleatorios- Variables Kraken|
|11. Cambio de contraseña con todos los campos en blanco|Datos aleatorios- Variables Kraken|
|12. Cambio de contraseña con caracteres especiales|Datos aleatorios- Variables Kraken|
|13. Cambio de contraseña con contraseña insegura |Datos aleatorios- Variables Kraken|
|14. Cambio de contraseñas que cumplan parcialmente los requisitos de complejidad (Solo mayusculas) |Datos aleatorios- Variables Kraken|
|15. Cambio de contraseñas que cumplan parcialmente los requisitos de complejidad (Solo minusculas) |Datos aleatorios- Variables Kraken|






















































