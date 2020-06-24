# Lambdas

Las funciones lambdas, tienen las mismas características que las funciones que venimos viendo, pero con una sintaxis mucho más limpia y concisa.

Una expresión lambda se compone:
* Listado de parámetros separados por coma y encerrados en paréntesis: Ej (a, b)
* El símbolo de flecha hacia la derecha: ->
* Un cuerpo que puede ser un bloque encerrado entre llaves o una solo expresión

Ejemplos de expresiones lambdas
    
    () -> System.out.println(LocalDate.now())

    (a) -> a * a
    
    (a) -> { 
        System.out.println(LocalDate.now());
        return a * a;
    }

## Funciones vs Lambdas

Vamos una comparativa entre la implementación de una función que calcula el cuadrado de un número, sin utilizar y utilizando lambda.

Sin utilizar la expresión lambda:

    Function<Integer,Integer> cuadrado = new Function<Integer, Integer>() {
        @Override
        public Integer apply(Integer x) {
            return x * x;
        }
    };

Utilizando la expresión lambda:

    Function<Integer,Integer> cuadrado = (x) -> x * x;

> Se puede encontrar mas ejemplo de funciones lambdas  dentro de la clase **com.jlv.java.functional.lambda.LambdaAplicacion**

Para mas informacion ver : [oracle expresiones lambda](https://www.oracle.com/lad/technical-resources/articles/java/expresiones-lambda-api-stream-java.html)
