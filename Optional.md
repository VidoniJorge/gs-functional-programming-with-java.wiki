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

## Método ifPresent
El método **ifPresent** nos permite procesar los datos encapsulados en el **Optional**, pero a través de un **Consumer**. 

A continuación se muestra un ejemplo de como utilizar el método **ifPresent**:

    Optional<String> ops = Optional.of("Pepe");
    names.ifPresent(System.out::println);

Si comparamos esté ejemplo con el del **isPresent()**, podremos notar una disminución en la cantidad de líneas de código y un aumento en la limpieza del mismo.

## Métedo orElseGet
El método ** orElseGet** nos devuelve el dato que tenga nuestro optional y si esté se encuentra vacío nos permite generar un valor mediante la utilización de un **Supplier**.

A continuación se muestra un ejemplo de como utilizar el método **orElseGet**:

    Optional<String> names = Optional.empty();
    System.out.println(names.orElseGet(() -> "Valor por defecto"));

## Map vs FlatMap
La diferencia está en cómo trabajan de forma interna el opcional. El método **flatMap** al declarar que recibe un Opcional en su firma, por defecto elimina el **Optinal** que se encuentre más a la derecha. Por su parte el método **map** no hace esto.
Esto parece un poco enredado de entender, por eso dejo 2 ejemplos, que espero sirvan para arrojar luz sobre el asunto.

### Ejemplo 1
    Optional<String> nombre = Optional.of("Pepe"); 
    System.out.println("Map " + nombre.map(x -> { 
        System.out.println(x);
        return x; // Diferencia 
    })); 
    System.out.println("flatMap : " + nombre.flatMap( x ->{ 
        System.out.println(x); 
        return Optional.of(x);// Diferencia 
    }));

_**Su resultado es:**_

print map -->  Pepe

print map -->  Map Optional[Pepe]

print flatMap -->  Pepe

print flatMap --> Optional[Pepe]

### Ejemplo 2
    Optional<Optional<String>> nombreOp = Optional.of(Optional.of("Pepe")); 
    System.out.println("map : " + nombreOp.map( x -> { 
        System.out.println(x.get()); 
        return x; 
    })); 
    System.out.println("flatMap : " + nombreOp.flatMap(x -> { 
        System.out.println(x.get()); 
        return x; 
    }));

_**Su resultado es:**_

print map --> Pepe

print map --> Optional[Optional[Pepe]] <-- Diferencia

print flatMap --> Pepe

print flatMap --> flatMap : Optional[Pepe] <-- Diferencia


> Dentro de la clase **com.jlv.java.functional.optional.Opcional** se encuentran ejemplos de como utilizar los Optional

***
Para más información ver:
* [using optional correctly is not optional](https://dzone.com/articles/using-optional-correctly-is-not-optional)
* [difference map and flatmap](https://www.baeldung.com/java-difference-map-and-flatmap)


    