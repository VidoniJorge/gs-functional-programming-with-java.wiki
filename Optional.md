# Optional

**Optional** es una clase que se incorpora a partir de Java 8, que nos facilita la manipulación de aquellos datos de los cuales no tenemos la certeza si contienen o no contienen valor. Posiblemente una forma más simple de ver esto es diciendo que los **Optional** nos ayuda a manejar los **null**, minimizando de esta forma las posibilidades de obtener el tan conocido **NullPointerException**.

El mecanismo de funcionamiento es muy simple, la idea es encapsular nuestro dato en un Objeto el cual nunca será nulo y que nos proporcionara una serie de métodos para manejar la información que este contenga. 

Personalmente, creo que unas de las mayores ventajas que obtenemos al incluir la utilización del **Optional** en nuestros proyectos, es que nos podemos olvidar de cuestionarnos si un objeto puede ser null. Esto se debe a que todos los objetos que podrían ser null los encapsulamos dentro del **Optional**.

Ahora bien, ¿cómo instanciamos un objeto Opcional? Personalmente las dos formas que más utilizo son:
* **Optional.of(objeto)**: Devuelve un objeto opctional con el objeto que le pasemos por parámetro.
* **Optional.empty()**: Devuelve un objeto opctional vació.

Bien, ya sabemos cómo crear nuestras instancias **Optional**. Pero ¿Cómo sabemos si mi instancia está vacía o tiene un valor? Esto lo podemos saber utilizando el método **isPresent()** de nuestra instancia. 

Ya tenemos las habilidades para crear una instancia Optional y para validar si tiene o no dato, nos queda por ver cómo obtener su contenido cuando nuestra instancia no está vacía. Para acceder los objetos encapsulados dentro de nuestro optional utilizamos el método **get()**.

Veamos un ejemplo de cómo podemos utilizar los métodos vistos hasta el momento:

    public static void main(String arg[]){
        Optional<String> op = Optional.of("Pepe");
        if(op.isPresent())
            System.out.println("El valor de op es: " + op.get());
        ....
    }

Proximamente: ifPresent y orElseGet

> Dentro de la clase **com.jlv.java.functional.optional.Opcional** se encuentran ejemplos de como utilizar los Optional

***
Para más información ver:
* [using optional correctly is not optional](https://dzone.com/articles/using-optional-correctly-is-not-optional)
* [difference map and flatmap](https://www.baeldung.com/java-difference-map-and-flatmap)


    