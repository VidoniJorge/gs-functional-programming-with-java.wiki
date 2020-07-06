# Streams
En mi experiencia personal es una de los mejores feature que se incluyeron dentro de java 8. 

Un **Stream en Java** se puede definir como una secuencia de elementos de una fuente que admite operaciones agregadas en ellos. La fuente aquí se refiere a una colección o matriz que proporciona datos a una secuencia. 

Es importante saber que **Java 8 Streams** están diseñados de tal manera que la **mayoría de las operaciones de stream solo devuelven streams**. Esto nos ayuda a crear una cadena de operaciones de flujo. Esto se llama **revestimiento de tubería (pipe-pining)**. 

Características de los Streams:
* Son inmutables.
* Mantiene el orden de los datos tal como están en la fuente.
* Solo puede ser consumido una vez.
* Son una colección auto iterable.
* Una vez que generamos un Stream de un tipo específico, todas las operaciones van a trabajar sobre ese mismo tipo.
* Se puede generar un Stream directamente desde una Collection.

## Operaciones de Streams

Cuando trabajamos cobre un Stream, lo que estaremos haciendo es ejecutar sobre este una serie de operaciones. 

Los Stream tiene 2 tipos de operaciones
* Intermedia: Son operaciones devuelven un Stream.
* Terminales o finales: Son operaciones que no devuelven nada o devuelven algo que no es un Stream.








