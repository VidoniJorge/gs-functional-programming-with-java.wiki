# SAM

Antes de comenzar a ver las **FunctionalInterface** nos sera útil entender el concepto de **SAM**. 

**SAM** es el acrónimo de **Simple Abstract Method** y traducido a nuestro contexto de estudio, seria una interfaz que solo contenga un método declarado. Como se puede observar todas las interfaces funcionales que nos provee Java son del tipo **SAM**.

# FunctionalInterface
Una ves aclarado el concepto de SAM, comencemos a ver que son las **FunctionalInterface**. 

Java 8 incorpora una nueva anotación llamada **FunctionalInterface**, la que nos permite declarar una **SAM** como una **interfaz funcional**. Esto lo que nos permite es ampliar el catalogo de funciones de Java tanto como nos sea necesario.

Veamos como podemos crear nuestra propia función. Para hacer esto, solo tenemos que seguir los siguientes pasasos
1. Crear una interfaces: En nuestro ejemplo crearemos la interfaz **TriFunction**.
2. Definir los la cantidad de tipos de datos con los que vamos a trabajar: En nuestro ejemplo manejaremos 4 tipos de datos **<T,U,V,R>**.
3. Definir el método que vamos a declarar en nuestra firma: En nuestro ejemplo el nombre del método elegido es **apply**.
4. agregar la anotación @FunctionalInterface

Ejemplo de una interfaz funcinal creada por nosotros

    @FunctionalInterface
    public interface TriFunction<T,U,V,R> {
        R appliy(T t, U u, V v);
    }

> Se puede encontrar un ejemplo de como utilizar la interfaz recién creada dentro del método **ejemploTriFunction** de la clase **com.jlv.java.functional.funcion.Funcion**

Para más información ver: [FunctionalInterfaces](https://howtodoinjava.com/java8/functional-interface-tutorial/)