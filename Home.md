# Programación funcional

## Introducción

Antes de empezar a generar código en java, seria de utilidad que perdamos una media hora en entender los conceptos básicos de la programación funcional. Por tal motivo durante las primeras secciones solo me voy a dedicar en exponer los conceptos que me ayudaron a comprender este hermoso paradigma. 

## ¿Qué es la programación funcional?

Durante mis primeros pasos, cuanto intenté encontrar la respuesta a esta pregunta me topé con muchas definiciones, pero ninguna que me hiciera entender el objetivo o las características de la programación funcional. Por lo que voy a tratar de expresas una definición, destacando los puntos que considero clave. Dejando de lado la parte matemática.

**_La programación funcional_** es un **paradigma**, que pertenece a la rama de la _programación declarativa_. Este paradigma tiene como eje central a las **funciones**. Al tener a las funciones como jugador central, el paradigma funcional enfatiza el **qué** se tiene que resolver y no el **como** resolver un problema. 

Una característica importe para entender la programación funcional, es la capacidad que tienen sus funciones de poder recibir y retornar **funciones** (A esta característica se la conoce como _“Funciones de orden mayor”_ o _“Funciones de alto orden”_).

Considero que estos son los puntos que tenemos que tener presente, a la hora de adentrarnos dentro de la programación funcional. Aunque es verdad, que estoy dejando de lado muchas características interesantes. Pero esto lo hago con el objetivo de mantener un cierto grado de simplicidad, en nuestro primer acercamiento. 

## Ventajas

* **Legibilidad:** Al centrarnos en que resolver y no en el cómo, se obtiene un código más limpio, con funciones más explicitas y reducidas las que se especializan en resolver un solo problema. 
* **Testing:** Se simplifica la tarea de creación de test, debido a que nuestro código está separado o estructurado en funciones pequeñas. Esto se hace más evidente o notorio cuando trabajamos con [funciones puras](https://github.com/VidoniJorge/C_Java_FunctionalProgramming/wiki/Funciones#funciones-puras).
* **Concurrencia:** Se puede realizar programas concurrentes de una manera más simple y dinámica. 
* **Sin estados:** Los programas no tienen estado.
* Fácil de combinar con la programación imperativa y orientada a objetos
* Código más preciso y más corto

## Inconvenientes
* Los datos (por ejemplo, las variables) no se pueden modificar
* No se permite el acceso eficiente a grandes cantidades de datos
* No se recomienda para conexiones a bases de datos y servidores
* No es adecuado para muchas recursiones de la misma pila
* La programación recurrente puede dar lugar a errores graves
* No apto para todas las tareas

***

## Material adicional

**_Lectura:_**
 * [dialnet](https://dialnet.unirioja.es/descarga/articulo/4902462.pdf)
 * [domingogallardo.github.io](https://domingogallardo.github.io/apuntes-lpp/teoria/tema02-programacion-funcional/tema02-programacion-funcional.html)
 * [www.ionos.es](https://www.ionos.es/digitalguide/paginas-web/desarrollo-web/paradigmas-de-programacion/)
 * [¿Que es la programación funcional?](https://blog.thedojo.mx/2019/03/30/que-es-la-programacion-funcional.html)
 * [inmutabilidad](https://www.genbeta.com/desarrollo/entendiendo-la-inmutabilidad-que-es-para-que-sirve-y-como-usarla)
 * [FunctionalInterfaces](https://howtodoinjava.com/java8/functional-interface-tutorial/)
 * [oracle expresiones lambda](https://www.oracle.com/lad/technical-resources/articles/java/expresiones-lambda-api-stream-java.html)

**_Videos_**
 * https://www.youtube.com/watch?v=plRF1dSXzqU
