# Funciones

## ¿Qué es una función?

Como en cualquier otro estilo de programación, las funciones dentro de la programación funcional son un fragmento de código delimitado, el cual puede recibir parámetros de entradas y devolver alguna repuesta. 

La peculiaridad que tiene las funciones, dentro de la programación funciona es que además de revivir y retornar datos, pueden recibir y devolver funciones. Por este motivo se dice que las funciones dentro del paradigma funcional son un tipo de dato.

## Tipos de funciones

### Funciones puras
Es una función que siempre genera el mismo resultado, para los mismos parámetros de entrada. Este tipo de funciones tiene la ventaja de ser deterministas, lo que facilita la creación de sus test.

Además, tiene la característica de no depender de terceros para funcionar, como puede ser Archivos, Base de datos, Internet, etc.

Otra característica importante de las funciones puras es que no generan efectos secundarios.

> Se puede encontrar un ejemplo de función pura en el método **calcularCuadrado** dentro de la clase  **com.jlv.java.functional.funcion.Funcion**

**Efectos secundarios**
Todo cambio observable desde fuera del sistema es un efecto secundario. Ejemplos de efectos secundarios típicos que se nos puede presentar durante la creación de un sistema son:
* Cambiar datos de una base de datos.
* Crea un archivo
* Modifica el sistema

### Funciones impuras
Simplemente son aquellas funciones que no son puras.

### Regla de invocación

    Función | Puede invocar: | Puede invocar:
            |     Pura       |    Impura:
    --------|----------------|---------------
    pura    |      yes       |      no
    impura  |      yes       |     yes

El objetivo de la tabla es remarcar el echo, de que si estamos trabajando sobre una función pura y realizamos una llamada impura, la función que estamos construyendo automáticamente se convierte en una función impura.

## Funciones de orden mayor
Dentro de las ciencias de computación, se denomina **funciones de orden mayor** a funciones que cumpla al menos una de las siguientes condiciones:
* Tener una o más funciones como entrada.
* Devolver una función como salida.

> Dentro del método **procesarCalculo** se puede observar un ejemplo de una función de orden mayor, que recibe una función como parámetro de entrada.

## Funciones lambda
Sus orígenes se remontan a los años 30, cuando Alonzo Church y Stephen Kleene utilizan el [cálculo lambda](https://es.wikipedia.org/wiki/C%C3%A1lculo_lambda) para resolver el [Entscheidungsproblem](https://es.wikipedia.org/wiki/Entscheidungsproblem). Por fortuna, no es necesario que nos preocupemos por sus orígenes matemáticos y podemos definirlo de una forma más simple.

En el ámbito de la programación, las funciones lambdas son funciones anónimas, o lo que es lo mismo, funciones que no tienen nombre. 

Es aconsejable que las funciones lambdas contengan una lógica simple.

### Formas de las expresiones lambda
La sintaxis general de una expresión la tiene la forma:

> (parámetros de entrada) => expresión





