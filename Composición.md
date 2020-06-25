# Composición de funciones
La composición lo que me permite es generar una función en base a otras funciones.

Java nos proporciona varios métodos para implementar la composición.

## Método compose
El método **compose** nos permite crear una función que este compuestas de otras 2 y su estructura su sintaxis es la siguiente:

    funcionUno.compose(funcionDos)

El orden de ejecución de las funciones sera
* funcionDos
* funcionUno

## Método andThen
Al igual que el método compose el método **andThen** nos permite crear una función que este compuestas de otras 2 y su estructura su sintaxis es la siguiente:

    funcionUno.andThen(funcionDos)

La diferencia entre estos 2 métodos radica en el orden de ejecución, para el caso del método **andThen** el orden sera el siguiente:
* funcionUno
* funcionDos

> Se puede encontrar ejemplo de la utilización de estos dos métodos dentro de la clase **com.jlv.java.functional.composicion.ComposicionAplicacion**
