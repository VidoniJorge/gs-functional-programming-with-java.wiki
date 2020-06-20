# Inmutabilidad
En el contexto de la programación, una variable es inmutable cuando su valor no se puede modificar. Y un objeto lo es cuando su estado no puede ser actualizado tras la creación del objeto.

Por lo tanto **es un mecanismo por el cual podemos asegurarnos que nuestros objetos no se modifican en lugares inesperados**.

**Ventajas de datos inmutables**
* Una ves que se crea un objeto, no se puede alterar.
* Facilita crear funciones puras.
* Facilita usar threads/concurrencia: esto se debe al punto anterior.
* Hace nuestro código mucho mas predecible: Porque somos más cociente de donde se producen los cambios de estado.

**Desventajas**
* Se tiene que generar una nueva copia de los datos, cada ves que se quiera hacer modificacioens.
* Requiere especial atención al diseño.
* En lenguajes como java, existirán objetos mutables de nuestro alcance
