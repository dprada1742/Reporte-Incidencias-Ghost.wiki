| |Pros|Contras|
|:----|:----|:----|
|Monkey Testing|Generación de secuencia de eventos no comunes.|No es posible realizar pruebas sobre un único módulo de Ghost. Al ser acciones aleatorias, los monkeys pueden tomar caminos diferentes en las pruebas realizadas, lo cual dificulta la revisión de funcionalidades en módulos como posts y miembros.|
| |Es una herramienta de código abierto que ayuda a automatizar las pruebas en aplicaciones web. |Al realizar acciones aleatorias como "scroll down" sobre componentes que no tienen esta funcionalidad, el monkey se quedaba estancado y finalmente, acababa la ejecución de manera fallida.|
| |Este tipo de herramienta soporta pruebas en paralelo, lo que significa que puedes ejecutar múltiples pruebas al mismo tiempo hacia un endpoint ahorrando tiempo y recursos.|La ejecución de los monkeys puede ser inconclusa debido las acciones aleatorias. Pueden ejecutarse por horas sin identificar errores en la aplicación|
| |Tiene una sintaxis fácil de usar que permite a los Tester escribir pruebas rápidamente.|La aplicación no es adecuada para testear aplicaciones con funcionalidades complejas o interacciones de usuario.|
