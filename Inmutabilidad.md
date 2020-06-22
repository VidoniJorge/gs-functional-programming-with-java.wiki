# Inmutabilidad
En el contexto de la programación, una variable es inmutable cuando su valor no se puede modificar. Y un objeto lo es cuando su estado no puede ser actualizado tras la creación del objeto.

Por lo tanto **es un mecanismo por el cual podemos asegurarnos que nuestros objetos no se modifican en lugares inesperados**.

**Ventajas de datos inmutables**
* Una ves que se crea un objeto, no se puede alterar.
* Facilita crear funciones puras.
* Facilita usar threads/concurrencia: esto se debe al punto anterior.
* Hace nuestro código mucho mas predecible: Porque somos más cociente de donde se producen los cambios de estado.

**Desventajas**
* Se tiene que generar una nueva copia de los datos, cada ves que se quiera hacer modificaciones.
* Requiere especial atención al diseño.
* En lenguajes como java, existirán objetos mutables de nuestro alcance

## Inmutabilidad en Java

Dentro de java, tendremos que trabajar un poco para tener nuestros datos inmutables. Cuando trabajamos con valores primitivos (int, boolean, float, etc) solo tendremos que agregar el keyword **final** en la declaración de la variable.

Pero todo cambia cuando trabajamos con objetos. Lo primero a entender es que cuando instanciamos una clase y asociamos esa instancia a un variable, lo que estamos haciendo es almacenar una referencia a memoria en una variable. Por lo que, si agregamos el keyword **final** cuando declaramos nuestra variable, lo único que restringiremos es la posibilidad de asociar una nueva referencia a memoria sobre nuestra variable.

El agregar el keyword final cuando declaramos una variable, es una práctica que podemos adoptar cuando trabajamos con clases que están fuera de nuestro _dominio de control_. Pero, ¿que sucede cuando trabajamos con clases propias?.

Dentro de **java**, cuando declaramos una clase, que queremos que sus instancias sean inmutable, hay una serie de consideración que tendríamos que tener en cuenta:
* **Clase:** Se le agrega el keyword final a la clase que queremos hacer inmutable. Con esto logramos que nadie pueda extender de ella y cambiar su comportamiento.
* **Atributos:** Establecemos todos sus atributos como final. 
* **Constructor:** Declaramos un constructor que exige todos los atributos de la clase. 
* **Métodos set:** Eliminamos los métodos set.
* **Métodos get:** Cuando tengamos que retornar un objeto, en lugar de retornar una referencia a la instancia originar, lo que hacemos es retornar una copia.

> Dentro del paquete **com.jlv.java.functional.immutable** se deja un ejemplo de como pasar una clase mutable a inmutable, utilizando las recomendaciones anteriores. 