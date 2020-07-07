# Operaciones Terminales

Las operaciones terminales más comunes que se encuentran en Stream son:
* anyMatch()
* allMatch()
* noneMatch()
* findAny()
* findFirst()
* min()
* max()
* reduce()
* count()
* toArray()
* collect()
* forEach()

## Operaciones terminales de coincidencia: anyMatch, allMatch y noneMatch

Las operaciones anyMatch, allMatch y noneMatch sirven para determinar si en un Stream hay elementos que cumplan con un cierto Predicate. Esto puede ser una forma simple de validar los datos de un Stream. Las tres retornan un boolean.

## Operaciones terminales de búsqueda: findAny y findFirst

Estas operaciones retornan un **Optional **como resultado de buscar un elemento dentro del **Stream**.
La diferencia entre ambas es que **findFirst **retornara un Optional conteniendo el primer elemento en el Stream, si el Stream tiene definida previamente una operación de ordenamiento. De lo contrario, funcionará igual que **findAny**, tratando de devolver cualquier elemento presente en el Stream de forma no determinista (random).

Si el elemento encontrado es null, tendremos que lidiar con una el famoso NullPointerException. Si el Stream esta vacío, el retorno es equivalente a Optional.empty().

## Operaciones terminales de reducción: min, max

Son dos operaciones cuya finalidad es obtener el elemento más pequeño (**min**) o el elemento más grande (**max**) de un Stream usando un **Comparator**. Puede haber casos de Stream vacíos, es por ello que las dos operaciones retornan un Optional.

## reduce

Esta operación existe en tres formas:
* reduce(valorInicial, BinaryOperator)
* reduce(BinaryAccumulator)
* reduce(valorInicial, BinaryFunction, BinaryOperator)

### La diferencia entre los 3 tipos de invocación:
#### reduce(BinaryAccumulator)
Retorna un Optional del mismo tipo que el Stream, con un solo valor resultante de aplicar el BinaryAccumulator sobre cada elemento o Optional.empty() si el stream estaba vacío. Puede generar un NullPointerException en casos donde el resultado de BinaryAccumulator sea null.

#### reduce(valorInicial, BinaryOperator)
Retorna un valor del mismo tipo que el Stream después de aplicar BinaryOperator sobre cada elemento del Stream. En caso de un Stream vacío, el valorInicial es retornado.

#### reduce(valorInicial, BinaryFunction, BinaryOperator)
Genera un valor de tipo V después de aplicar BinaryFunction sobre cada elemento de tipo T en el Stream y obtener un resultado V.

Esta versión de reduce usa el BinaryFunction como map + reduce. Es decir, por cada elemento en el Stream se genera un valor V basado en el valorInicial y el resultado anterior de la BinaryFunction. BinaryOperator se utiliza en streams paralelos (stream.parallel()) para determinar el valor que se debe mantener en cada iteración.

## count
Una operación sencilla: sirve para obtener cuantos elementos hay en el Stream.

## ToArray
Agrega todos los elementos del Stream a un arreglo y nos retorna dicho arreglo. La operación genera un Object[], pero es posible hacer castings al tipo de dato del Stream.

## Collect
Usando **java.util.stream.Collectors** podemos convertir sencillamente un Stream en un Set, Map, List, Collection, etc.

## Operaciones Terminales de iteración: forEach
forEach es una operación que recibe un Consumer y no tiene un valor de retorno (void). La principal utilidad de esta operación es dar un uso final a los elementos del Stream.

Su funcionamiento es el mismo que el clásico forEach.



