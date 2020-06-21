Ahora sí, empecemos a inspeccionar que nos proporciona java para hacer programación funcional.  

Lo primero que tenemos que ver es, como crear funciones con Java. Para esto vamos a escarbar un poco sobre el **package function**.

# Function
**Funtion** es una interfaz que recibe y retorna un dato o función. Además, nos proporciona el método **apply**, el cual tendremos que implementar. 

La forma de crear una variable que almacene nuestra función es la siguiente

    Function<T, U> var1 = new Function<T,U >(){
        @Override
        Public U apply(Y x){
            return <lógica de la función>
        }
    }

Para ejecutar la función lo único que tenemos que hacer llamar al método apply de nuestra variable.

    var1.apply(T);

> Se puede encontrar un ejemplo de función pura en el método **calcularCuadrado** dentro de la clase **com.jlv.java.functional.funcion.Funcion**
