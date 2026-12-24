- [4. Streams y colecciones](#4-streams-y-colecciones)
  - [4.1. Genéricos y comodines](#41-genéricos-y-comodines)
  - [4.2. La jerarquía de colecciones](#42-la-jerarquía-de-colecciones)
    - [4.2.1. Listas y conjuntos](#421-listas-y-conjuntos)
    - [4.2.2. Mapas y colas](#422-mapas-y-colas)
  - [4.3. Streams: procesar datos como un flujo](#43-streams-procesar-datos-como-un-flujo)
  - [4.4. Operaciones intermedias](#44-operaciones-intermedias)
  - [4.5. Operaciones terminales](#45-operaciones-terminales)
  - [4.6. Coleccionadores: de un flujo a una colección](#46-coleccionadores-de-un-flujo-a-una-colección)
  - [4.7. Optional, el resultado que puede no estar](#47-optional-el-resultado-que-puede-no-estar)
  - [4.8. De SQL y LINQ a Streams](#48-de-sql-y-linq-a-streams)
  - [4.9. Buenas prácticas](#49-buenas-prácticas)
  - [4.10. Reto: informe de tu catálogo de Funkos con Streams](#410-reto-informe-de-tu-catálogo-de-funkos-con-streams)
    - [4.10.1. Contexto](#4101-contexto)
    - [4.10.2. Modelo de datos](#4102-modelo-de-datos)
    - [4.10.3. Almacenamiento](#4103-almacenamiento)
    - [4.10.4. Retos](#4104-retos)



# 4. Streams y colecciones

> 💡 **Punto de partida:** Netflix te recomienda una serie y la sección "Porque viste..." tiene tres títulos seguidos. Detrás hay una lista enorme de reproducciones que se filtra, se agrupa por género y se ordena por afinidad. En Java eso no se hace con bucles anidados: se hace con Streams, que tratan la colección como un flujo de datos y declaran qué quieres obtener.

En este punto aprenderás a elegir entre listas, conjuntos y mapas, a componer consultas con las operaciones intermedias y terminales de los Streams, a recoger el resultado con coleccionadores y a usar `Optional` como tipo de retorno.

**Objetivos de aprendizaje:**

- Declarar y usar clases genéricas con comodines `extends` y `super`
- Elegir entre `ArrayList`, `LinkedList`, `HashSet`, `TreeSet` y `HashMap`
- Componer un flujo con `filter`, `map`, `sorted` y `distinct`
- Cerrar un flujo con `collect`, `reduce`, `count` y las comprobaciones de coincidencia
- Agrupar y agregar datos con los coleccionadores de `Collectors`
- Usar `Optional` para devolver valores que pueden no estar
- Traducir una consulta SQL o una expresión LINQ a un flujo de Java

📌 **Ejemplo real:** Booking.com agrupa millones de alojamientos por ciudad, por precio y por puntuación para enseñarte la primera página. Ese agrupar, ordenar y limitar es exactamente el recorrido de un Stream sobre una lista enorme.

## 4.1. Genéricos y comodines

Una clase genérica trabaja con un tipo que se decide al usarla: `Pila<Integer>` guarda enteros y `Pila<String>` guarda cadenas, con el mismo código.

```java
public class Pila<T>
{
    private final List<T> elementos = new ArrayList<>();

    public void push(T elemento) { elementos.add(elemento); }

    public T pop()
    {
        if (elementos.isEmpty())
        {
            throw new NoSuchElementException("La pila está vacía");
        }
        return elementos.remove(elementos.size() - 1);
    }

    public boolean isEmpty() { return elementos.isEmpty(); }
}

// Uso
Pila<Integer> pila = new Pila<>();
pila.push(10);
pila.push(20);
int valor = pila.pop();   // 20
```

Los comodines permiten abrir o cerrar el tipo sin escribir otra clase. `? extends` acepta ese tipo o cualquiera de sus subtipos, y `? super` acepta ese tipo o cualquiera de sus supertipos.

```java
// Acepta lista de Number o de cualquier subclase: Integer, Double...
public static double sumar(List<? extends Number> lista)
{
    double total = 0;
    for (Number n : lista) { total += n.doubleValue(); }
    return total;
}

// Acepta lista de Integer o de cualquier superclase: Number, Object...
public static void rellenar(List<? super Integer> lista, int valor)
{
    lista.add(valor);
}
```

> 💡 **Consejo:** `extends` se lee "solo lectura" y `super` se lee "solo escritura". Si el método solo mira la lista, pide `extends`; si solo mete elementos, pide `super`.

## 4.2. La jerarquía de colecciones

Una colección es un objeto que agrupa otros objetos, y todas nacen de la misma raíz: la interfaz `Collection`. De ahí salen las tres familias principales, y cada familia tiene implementaciones con rendimientos distintos.

```mermaid
graph TD
    C[Collection] --> L[List]
    C --> S[Set]
    C --> Q[Queue]
    L --> AL[ArrayList]
    L --> LL[LinkedList]
    S --> HS[HashSet]
    S --> TS[TreeSet]
    Q --> PQ[PriorityQueue]
    M[Map] --> HM[HashMap]
    M --> TM[TreeMap]
    style C fill:#2196F3,color:#fff
    style L fill:#4CAF50,color:#fff
    style S fill:#4CAF50,color:#fff
    style Q fill:#4CAF50,color:#fff
    style M fill:#4CAF50,color:#fff
    style AL fill:#607D8B,color:#fff
    style LL fill:#607D8B,color:#fff
    style HS fill:#607D8B,color:#fff
    style TS fill:#607D8B,color:#fff
    style PQ fill:#607D8B,color:#fff
    style HM fill:#607D8B,color:#fff
    style TM fill:#607D8B,color:#fff
```

`Map` no hereda de `Collection`: vive por su lado, porque sus elementos son pares clave-valor.

### 4.2.1. Listas y conjuntos

La lista guarda el orden de inserción y admite duplicados; el conjunto no admite duplicados y, en el caso de `TreeSet`, además los mantiene ordenados.

```java
// Lista: orden de inserción, con duplicados
List<String> categorias = new ArrayList<>();
categorias.add("Marvel");
categorias.add("DC");
categorias.add("Marvel");
System.out.println(categorias);   // [Marvel, DC, Marvel]

// Conjunto: sin duplicados
Set<String> unicas = new HashSet<>(categorias);
System.out.println(unicas);       // [DC, Marvel]

// Conjunto ordenado por naturalidad
Set<String> ordenadas = new TreeSet<>(categorias);
System.out.println(ordenadas);    // [DC, Marvel]
```

La elección se resuelve con tres preguntas:

| Tipo | Orden | Duplicados | Cuándo usarlo |
|------|-------|-----------|---------------|
| **`ArrayList`** | De inserción | Sí | El caso por defecto: acceso por posición y recorrido |
| **`LinkedList`** | De inserción | Sí | Inserciones muy frecuentes al principio o al final |
| **`HashSet`** | Arbitrario | No | Pertenencia rápida, sin importar el orden |
| **`TreeSet`** | Natural | No | Recorrer siempre ordenado o buscar rangos |

### 4.2.2. Mapas y colas

El mapa asocia una clave con un valor, y la cola entrega los elementos según su prioridad.

```java
// Mapa: clave única, valor libre
Map<String, Integer> stock = new HashMap<>();
stock.put("Spider-Man", 5);
stock.put("Batman", 3);
stock.put("Spider-Man", 7);   // la clave se repite: se sobrescribe el valor

System.out.println(stock.get("Spider-Man"));   // 7
System.out.println(stock.getOrDefault("Wonder Woman", 0));   // 0

// Cola con prioridad: sale siempre el menor según el comparador
Queue<Integer> cola = new PriorityQueue<>();
cola.offer(30);
cola.offer(10);
cola.offer(20);
System.out.println(cola.poll());   // 10
```

> ⚠️ **Advertencia:** `HashMap` no garantiza ningún orden. Si necesitas que la clave-valor salga siempre ordenada, usa `TreeMap`; si necesitas mantener el orden de inserción, usa `LinkedHashMap`.

## 4.3. Streams: procesar datos como un flujo

Un Stream no es una colección: es una vista perezosa sobre los datos. Se abre con `stream()`, se encadenan operaciones intermedias que no se ejecutan todavía, y todo se procesa de golpe cuando llega una operación terminal.

```java
List<Funko> funkos = repositorio.obtenerTodos();

long total = funkos.stream()
                   .filter(Funko::Activo)          // intermedia: no se ejecuta aún
                   .map(f -> f.Precio())           // intermedia: no se ejecuta aún
                   .count();                       // terminal: aquí se procesa todo
```

El flujo se recorre una sola vez, los elementos no se guardan en ningún sitio intermedio y, si no hay operación terminal, no se hace absolutamente nada. También existe la versión paralela, `parallelStream`, que reparte el trabajo entre varios hilos: es interesante con listas grandes y cálculos caros, y inútil con listas cortas.

📌 **Ejemplo real:** el buscador de Amazon filtra millones de productos por precio y disponibilidad en milisegundos. El Stream es el mecanismo que permite decir "los de menos de 20 euros que tengan stock" sin escribir tres bucles.

## 4.4. Operaciones intermedias

Las operaciones intermedias transforman el flujo y devuelven otro flujo, encadenables hasta el infinito.

- **`filter(Predicate)`**: conserva solo los elementos que cumplen la condición.
- **`map(Function)`**: convierte cada elemento en otro, por ejemplo de objeto a precio.
- **`sorted(Comparator)`**: ordena, natural o con un comparador propio.
- **`distinct()`**: elimina los duplicados.
- **`limit(n)`** y **`skip(n)`**: recortan el flujo por arriba o por abajo, útiles para paginar.
- **`peek(Consumer)`**: deja mirar el elemento sin modificarlo, para depurar.

```java
// Los tres caros, ordenados por precio descendente, en una página de dos
List<Funko> destacados = funkos.stream()
                               .filter(f -> f.Precio() > 20)
                               .sorted(Comparator.comparing(Funko::Precio).reversed())
                               .limit(2)
                               .toList();
```

Las operaciones de cortocircuito se detienen en cuanto pueden responder: `findFirst`, `findAny`, `anyMatch`, `allMatch` y `noneMatch` no recorren la lista entera si no hace falta.

## 4.5. Operaciones terminales

La terminal cierra el flujo y produce un valor: una colección, un número, un booleano o un `Optional`.

```java
// Contar y comprobar
long activos = funkos.stream().filter(Funko::Activo).count();
boolean hayNovatos = funkos.stream().anyMatch(f -> f.Anio() == 2024);

// Reducir: combinar todos los elementos en uno solo
double total = funkos.stream()
                     .map(Funko::Precio)
                     .reduce(0.0, Double::sum);

// Estadísticas
OptionalDouble media = funkos.stream()
                             .mapToDouble(Funko::Precio)
                             .average();
System.out.println("Precio medio: " + media.orElse(0.0));

// Ordenar con Comparator y quedarse con el primero
funkos.stream()
      .max(Comparator.comparing(Funko::Precio))
      .ifPresent(f -> System.out.println("El más caro: " + f.Nombre()));
```

> 📝 **Nota:** `mapToDouble` abre un flujo de primitivos, que evita el envoltorio de `Double` en cada paso. Para medias, sumas y recuentos, los flujos numéricos son más rápidos.

## 4.6. Coleccionadores: de un flujo a una colección

`collect` es la terminal más versátil: recoge el flujo en una lista, en un conjunto, en una cadena concatenada o en un mapa agrupado. Los coleccionadores vienen de la clase estática `Collectors`.

```java
import static java.util.stream.Collectors.groupingBy;
import static java.util.stream.Collectors.joining;
import static java.util.stream.Collectors.toMap;

// Lista y conjunto
List<Funko> activos = funkos.stream().filter(Funko::Activo).toList();
Set<String> categorias = funkos.stream().map(Funko::Categoria).collect(Collectors.toSet());

// Agrupar por categoría
Map<String, List<Funko>> porCategoria = funkos.stream()
                                              .collect(groupingBy(Funko::Categoria));

// Agrupar y agregar: cantidad de figuras por categoría
Map<String, Long> recuento = funkos.stream()
                                   .collect(groupingBy(Funko::Categoria, Collectors.counting()));

// Concatenar nombres con coma
String nombres = funkos.stream()
                       .map(Funko::Nombre)
                       .collect(joining(", "));

// Mapa precio por nombre
Map<String, Double> precioPorNombre = funkos.stream()
                                            .collect(toMap(Funko::Nombre, Funko::Precio));
```

📌 **Ejemplo real:** Instagram muestra tu lista de hashtags más usados agrupando tus publicaciones por etiqueta. El `groupingBy` hace exactamente eso: convierte una lista plana en un mapa de listas.

## 4.7. Optional, el resultado que puede no estar

`Optional` envuelve un valor que puede no existir y obliga a preguntar antes de cogerlo. Se usa como tipo de retorno, nunca como atributo ni como parámetro.

```java
// Creación
Optional<String> conValor = Optional.of("Spider-Man");
Optional<String> talVez = Optional.ofNullable(null);
Optional<String> vacio = Optional.empty();

// Consumo seguro
String nombre = conValor.orElse("Sin nombre");
String caro = funkos.stream()
                    .max(Comparator.comparing(Funko::Precio))
                    .map(Funko::Nombre)
                    .orElse("Catálogo vacío");

// Acción solo si hay valor
conValor.ifPresent(n -> System.out.println("Figura: " + n));

// Excepción con mensaje si no hay valor
String obligatorio = vacio.orElseThrow(() -> new IllegalStateException("Falta el nombre"));
```

> ⚠️ **Advertencia:** llamar a `get()` sin comprobar nada es volver al problema del `null` con otro nombre: si el `Optional` está vacío, lanza `NoSuchElementException`. Usa `orElse`, `orElseGet`, `orElseThrow` o `ifPresent`.

## 4.8. De SQL y LINQ a Streams

Si sabes SQL, ya sabes leer Streams: la correspondencia es literal. Esta tabla es la traducción de una consulta a un flujo.

| SQL | LINQ | Stream |
|-----|------|--------|
| `SELECT` | `Select` | `map` |
| `WHERE` | `Where` | `filter` |
| `ORDER BY` | `OrderBy` | `sorted` |
| `DISTINCT` | `Distinct` | `distinct` |
| `LIMIT` | `Take` | `limit` |
| `OFFSET` | `Skip` | `skip` |
| `COUNT` | `Count` | `count` |
| `GROUP BY` | `GroupBy` | `Collectors.groupingBy` |
| `JOIN` | `Join` | `flatMap` con el segundo flujo |
| `SUM`, `AVG` | `Sum`, `Average` | `reduce`, `mapToDouble().sum()` |

La consulta de un vistazo, en las tres versiones:

```java
// Stream: las figuras Marvel de 2023, por precio
List<Funko> marvel2023 = funkos.stream()
                               .filter(f -> f.Categoria().equals("Marvel"))
                               .filter(f -> f.Anio() == 2023)
                               .sorted(Comparator.comparing(Funko::Precio))
                               .toList();
```

```sql
SELECT * FROM funkos
 WHERE categoria = 'Marvel'
   AND anio = 2023
 ORDER BY precio;
```

```csharp
// LINQ
var marvel2023 = funkos
    .Where(f => f.Categoria == "Marvel" && f.Anio == 2023)
    .OrderBy(f => f.Precio)
    .ToList();
```

## 4.9. Buenas prácticas

- **Una sola terminal por flujo**: cada `collect`, `count` o `reduce` recorre los datos; encadenar terminales vuelve a procesar todo.
- **`toList()` sobre `Collectors.toList()`**: desde Java 16 el flujo ya tiene `toList()`, que devuelve una lista no modificable.
- **`Optional` solo en retornos**: ni como atributo, ni como parámetro, ni dentro de una lista.
- **`Comparator.comparing` en vez de comparadores a mano**: es más corto y más difícil de romper.
- **Agrupa con `groupingBy` antes que con bucles**: un mapa de listas se lee mejor que tres bucles anidados.
- **Cuidado con los nulos dentro del flujo**: `Optional.ofNullable` y `filter(Objects::nonNull)` evitan que un dato sucio tumbe el recorrido entero.

## 4.10. Reto: informe de tu catálogo de Funkos con Streams

### 4.10.1. Contexto

El gerente de FunkoApp quiere un informe por consola antes del fin de semana: cuántas figuras hay por categoría, cuál es la más cara, los nombres de las activas y el precio medio del catálogo. Tienes el repositorio cargado desde el CSV del punto anterior y debes resolverlo todo con Streams, sin un solo bucle `for`.

### 4.10.2. Modelo de datos

El modelo tiene seis campos, con los getters generados por el propio record:

```java
public record Funko(int Id, String Nombre, String Categoria, int Anio, double Precio, boolean Activo) { }
```

### 4.10.3. Almacenamiento

El repositorio mantiene la lista en memoria y expone la colección completa para que el informe la recorra.

```java
public class RepositorioFunkos
{
    private final List<Funko> funkos = new ArrayList<>();

    public void anadir(Funko funko) { funkos.add(funko); }

    public List<Funko> obtenerTodos() { return List.copyOf(funkos); }
}
```

### 4.10.4. Retos

1. **En papel primero:** escribe en una hoja la consulta SQL que respondería "precio medio por categoría" y traduce cada cláusula a su operación de Stream con la tabla del apartado 4.8 delante
2. Carga cinco figuras en el repositorio desde un `Main` con datos variados: dos categorías distintas, algún precio repetido y al menos una dada de baja
3. Imprime el recuento por categoría con `Collectors.groupingBy` y `Collectors.counting()`
4. Muestra la figura más cara con `max` y `Comparator.comparing`, usando `orElse` para el caso del catálogo vacío
5. Calcula el precio medio con `mapToDouble` y `average`, y redondea el resultado a dos decimales con `Math.round`
6. Concatena los nombres de las figuras activas en una sola cadena con `joining(", ")` e imprímela
7. Ejecuta con `.\\gradlew.bat run` y comprueba que la consola muestra el informe completo sin excepciones

**Puntos extra:**

- Pagina el catálogo: imprime la segunda página de tres figuras con `skip(3).limit(3)`
- Crea un mapa con los nombres como clave y el precio como valor, y comprueba con `getOrDefault` qué pasa con un nombre inexistente
- Añade una figura con `null` en el nombre y filtra los nulos antes de agrupar con `filter(Objects::nonNull)`

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Genéricos** | Clases con tipo paramétrico; `extends` para lectura, `super` para escritura |
| **Listas** | Orden de inserción y duplicados; `ArrayList` es la por defecto |
| **Conjuntos** | Sin duplicados; `HashSet` sin orden y `TreeSet` ordenado |
| **Mapas** | Pares clave-valor fuera de la jerarquía `Collection` |
| **Streams** | Flujos perezosos: intermedias encadenadas y una terminal |
| **Coleccionadores** | `groupingBy`, `joining` y `toMap` para recoger el resultado |
| **`Optional`** | Contenedor que obliga a preguntar si hay valor |

**¿Qué viene después?**

En el siguiente punto vemos cómo se ejecuta trabajo en paralelo: hilos, pools de hilos, futuros encadenables y la sincronización de los recursos compartidos.
