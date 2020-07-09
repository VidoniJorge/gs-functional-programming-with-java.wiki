# Operaciones intermedias
Se le dice **operación intermedia** a toda operación dentro de un **Stream** que como resultado devuelva un nuevo **Stream**. Es decir, tras invocar una operación intermedia con un cierto tipo de dato, obtendremos como resultado un nuevo **Stream** conteniendo los datos ya modificados.

El **Stream** que recibe la operación intermedia pasa a ser “consumido” posterior a la invocación de la operación, quedando inutilizable para posteriores operaciones. Si decidimos usar el **Stream** para algún otro tipo de operaciones tendremos un **IllegalStateException**.

_Las operaciones intermedias con las que cuenta Stream son:_
* filter(…)
* map(…)
* flatMap(…)
* distinct(…)
* limit(…)
* peek(…)
* skip(…)
* sorted(…)

## Operación intermedia - filter
La **operación filter** recibe como entrada un **Predicate**, el cual utiliza para evaluar cada uno de los elementos del stream y retornará un nuevo stream el cual contendrá todos los elementos que sé que el Predicate allá evaluado como verdadero.

_ejemplo:_

    public Stream getJavaCourses(List courses){
        return courses.stream()
            .filter(course -> course.contains("Java"));
    }


## Operación intermedia - map

La **operación map** toma cada elemento del tipo **T** del stream y devuelve un stream con la misma cantidad de elementos del tipo **R**. 

En otras palabas lo que hace es generar un nuevo stream con todos los elementos casteados de un tipo T a R.

## Operación intermedia - flapMap
La **operación flatMap** es especialmente útil cuando tenemos que trabajar con un Stream dónde cada elemento en lista. Ya que nos permite aplacar este todas las listas en un solo Stream.

Trataremos de traer más claridad al asunto con el siguiente ejemplo. Supongamos que tenemos una lista por provincia, cuyo contenido son las ciudades donde nuestra empresa tiene una sucursal. 

Ejemplo:

    private List<List<String>> getCiudades() {
        List<String> ciudadesCapital = getList("caballito","flores","ramos");
        List<String> ciudadesCordoba = getList("nueva cordoba","alta cordoba","villa allende");

        List<List<String>> ciudades = new ArrayList<List<String>>();

        ciudades.add(ciudadesCapital);
        ciudades.add(ciudadesCordoba);

        return ciudades;
    }

Ahora lo que queremos hacer es imprimir todas las ciudades. La forma clásica de resolver este problema es con 2 for anidados. Para evitar la utilización anidados, lo que podemos hacer es usar la **operación flatMap** de stream de la siguiente forma:

    private void testFlatMap(){
        List<List<String>> ciudades = getCiudades();
            ciudades.stream().flatMap(p->
                p.stream()
            ).forEach(p-> System.out.println(p));
    }


## Operación intermedia - distinct

La **operación distinct** compara cada elemento del **stream** con el resto de elementos. Esta comparación la realiza mediante la utilización del método **equals **de los elementos del stream. El resultado del distinct es un stream no contiene elementos duplicados.

## Operación intermedia - limit

La **operación limit** recibe un **long** el cual utilizara para limitar la cantidad de elementos de un stream. 
Es importante destacar que los elementos resultantes serán los primeros que aparezcan en el stream que se este operando.

## Operación intermedia - peek

La **operación peek** procesa todos los datos del stream y genera como resultado un stream idéntico al de entrada. Si bien esto parece no tener mucho sentido, el objetivo de este método es brindarnos la capacidad de realizar algún tipo de operación sobre un stream (por ejemplo, la de logear nuestros datos) y luego seguir trabajando con este. Para poder entender la utilidad del método peek, es muy importante recordad que una vez que recorremos un stream este queda inutilizable.

ejemplo

    Stream serverConnections =
        server.getConnectionsStream()
            .peek(connection -> logConnection(connection, new Date()))
            .filter(…)
            .map(…)


## Operación intermedia - skip
La **operación skip** simplemente descarta los primeros n elementos del stream y genera un stream con los restantes elementos.

ejemplo:

    Stream first10Numbers = Stream.of(0,1,2,3,4,5,6,7,8,9);
    Stream last7Numbers = first10Numbers.skip(3); // resultado 3,4,5,6,7,8,9

## Operación intermedia - sorted

La **operación sorted** genera un stream ordenado. Para esto requiere que sus elementos implementen la **interfaz comparable**.


