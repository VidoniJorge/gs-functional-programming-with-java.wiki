Ahora sí, empecemos a inspeccionar que nos proporciona java para hacer programación funcional.  

Lo primero que tenemos que ver es, como crear funciones con Java. Para esto vamos a escarbar un poco sobre el **package function**.

# Function
**Funtion** es una interfaz que recibe y retorna un dato o función. Además, nos proporciona el método **apply**, el cual tendremos que implementar. 

La forma de crear una variable que almacene nuestra función es la siguiente

    Function<T, U> var1 = new Function<T,U >(){
        @Override
        Public U apply(T x){
            return <lógica de la función>;
        }
    }

Para ejecutar la función lo único que tenemos que hacer llamar al método apply de nuestra variable.

    var1.apply(T);

> Se puede encontrar un ejemplo de función pura en el método **calcularCuadrado** dentro de la clase **com.jlv.java.functional.funcion.Funcion**

La forma en como se tiene que declarar las funciones es un poco sucia y verbosa, pero es bueno entender la base de como Java trabaja las funciones antes de pasar a una notación mas limpia.

# Predicate
La interfaz **Predicate** es una función que recibe de entrada algún tipo de dato y retorne un boolean. Al igual que la interfaz Function, la interfaz Predicate nos proporciona un único método que tendremos que implementar, aunque esta ves el nombre del método es **test**.

La forma de crear una variable que almacene nuestro predicado es la siguiente
    
    Predicate<T> var1= new Predicate<T>() {
        @Override
        public boolean test(T x) {
            return <lógica del predicado>;
        }
    };

Para ejecutar el predicado lo único que tenemos que hacer llamar al método test de nuestra variable.

    var1.test(T);

> Se puede encontrar un ejemplo de como implementar un predicado en el método **main** dentro de la clase **com.jlv.java.functional.predicado.PredicadoAplicacion**

Como veremos más adelante se utilizan mucho como filtros.

# Consumer
La interfaz **Consumer** es una función que recibe un dato y lo procesa, pero no retorna nada. El objetivo de esta funciones es consumir datos mediante la implementación del método **accept**.

La forma de crear una variable que almacene nuestro consumidor es la siguiente

    Consumer<T> var1= new Consumer<T>() {
        @Override
        public void accept(T x) {
            <lógica de nuestro consumidor>;
        }
    };

Para ejecutar el consumidor lo único que tenemos que hacer llamar al método accept de nuestra variable.

    var1.accept(T);

> Se puede encontrar un ejemplo de como implementar un consumidor en el método **main** dentro de la clase **com.jlv.java.functional.consumidor.ConsumidorAplicacion**

# Supplier
La interfaz Suppplier nos provee una función que se encargara de generar o proveer datos. El método que tendremos que implementar para poder ejecutar esta funión es el **get**.

La forma de crear una variable que almacene nuestro proveedor es la siguiente
    
    Supplier<T> var1 = new Supplier<T>() {
        @Override
        public T get() {
            return <lógica del proveedor>;
        }
    };    

Para ejecutar el proveedor lo único que tenemos que hacer llamar al método get de nuestra variable.

    var1.get();

> Se puede encontrar un ejemplo de como implementar un proveedor en el método **main** dentro de la clase 
**com.jlv.java.functional.proveedor.ProveedorAplicacion**

# Operators
Los **Operators** son un tipo especial de interfaces funcionales. Tanto los parámetros de entrada como los parámetros de salida de un Operator son del mismo tipo. Ademas, todas las interfaces Operators nos pide que implementemos el método **apply**.

Algunas de las interfaces Operators que podemos encontrar son:
* UnaryOperator
* DoubleBinaryOperator
* DoubleUnaryOperator
* IntUnaryOperator
* BinaryOperator

La forma de crear una variable que almacene nuestro operador es la siguiente

    BinaryOperator<T> var1 = new BinaryOperator<T>() {
        @Override
        public T apply(T s, T s2) {
            return <Lógica del operador>;
        }
    };

Para ejecutar el operador lo único que tenemos que hacer llamar al método apply de nuestra variable.

    var1.apply(T, T);

Como se puede observar, en el ejemplo se utilizo la interfaz BinaryOperator, pero el ejemplo es valido para el resto de las interfaces lo único que cambia es la cantidad de parámetros que tiene el método apply.

> Se puede encontrar un ejemplo de como implementar las interfaces UnaryOperator y BinaryOperatoren los métodos **ejemploUnaryOperator** y **ejemploBinaryOperator** dentro de la clase **com.jlv.java.functional.funcion.OperatorAplicacion**

# BiFunction
La ultima interfaz que quiero ver es la **BiFunction**. Si bien no tiene nada en particular, considero que nos deja las puestas abiertas para seguir investigando sobre las distintas interfaces que nos proporciona Java.

La diferencia existente una **BiFunction** y una **Funtion** es la cantidad de parámetros que reciben. Las **BiFunction** nos permite declarar una función que reciba 2 parámetros de entradas, pero a diferencia del operador **BinaryOperator**, las **BiFunction** no tiene el requisito que todos los parámetros sean del mismo tipo.

Nuevamente el método que tendremos que implementar es el **apply**.

La forma de crear una variable que almacene nuestra función es la siguiente

    BiFunction<T, U, D> var1= new BiFunction<T, U, D>(){
        @Override
        public D apply(T x, U y){
            return <lógica de la función>;
        }
    };

Para ejecutar la función lo único que tenemos que hacer llamar al método **apply** de nuestra variable.

    var1.apply(T, U);

> Se puede encontrar un ejemplo de como implementar una BiFunction en el método **ejemploBiFunction** dentro de la clase **com.jlv.java.functional.funcion.Funcion**