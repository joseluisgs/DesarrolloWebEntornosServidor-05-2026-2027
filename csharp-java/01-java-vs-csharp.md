- [1. El mismo código, otro idioma: Java frente a C#](#1-el-mismo-código-otro-idioma-java-frente-a-c)
  - [1.1. El primer programa, lado a lado](#11-el-primer-programa-lado-a-lado)
  - [1.2. Tipos de datos y constantes](#12-tipos-de-datos-y-constantess)
  - [1.3. Nulos: la comprobación a mano](#13-nulos-la-comprobación-a-mano)
  - [1.4. Clases, herencia e interfaces](#14-clases-herencia-e-interfaces)
  - [1.5. Funciones: lambdas y referencias a método](#15-funciones-lambdas-y-referencias-a-método)
  - [1.6. De LINQ a Streams](#16-de-linq-a-streams)
  - [1.7. Ficheros y excepciones de un vistazo](#17-ficheros-y-excepciones-de-un-vistazo)
  - [1.8. Concurrencia: Task frente a hilos](#18-concurrencia-task-frente-a-hilos)
  - [1.9. Tabla puente: de C# a Java](#19-tabla-puente-de-c-a-java)
  - [1.10. Buenas prácticas](#110-buenas-prácticas)
  - [1.11. Reto: traduce tu primera clase de Funkos a Java](#111-reto-traduce-tu-primera-clase-de-funkos-a-java)
    - [1.11.1. Contexto](#1111-contexto)
    - [1.11.2. Modelo de datos](#1112-modelo-de-datos)
    - [1.11.3. Almacenamiento](#1113-almacenamiento)
    - [1.11.4. Retos](#1114-retos)



# 1. El mismo código, otro idioma: Java frente a C#

> 💡 **Punto de partida:** Copias un fragmento de C# de tu práctica del primer trimestre y lo pegas en el proyecto Java que te han entregado: casi compila, pero sobran los `using`, cambian los tipos y el editor se llena de rojo. La lógica de dentro es la misma de siempre; lo que ha cambiado es el idioma. En este punto aprendes a leer Java con ojos de C# y a traducir de un golpe lo que ya sabes hacer.

En este punto aprenderás a reconocer la estructura de un programa Java y su punto de entrada, a traducir tipos, constantes y nulos, a escribir clases e interfaces con la sintaxis de Java, y a localizar dónde vive cada cosa que conoces de C#: LINQ, los ficheros, las excepciones y la concurrencia.

**Objetivos de aprendizaje:**

- Reconocer la estructura de un programa Java y su punto de entrada
- Traducir tipos de datos, constantes y variables entre C# y Java
- Explicar cómo se manejan los nulos en Java
- Escribir clases, herencia e interfaces con la sintaxis de Java
- Usar lambdas y referencias a método
- Detectar dónde viven en Java los ficheros, las excepciones y la concurrencia

📌 **Ejemplo real:** Netflix. Sus servicios de streaming están escritos en Java, y es el mismo lenguaje que vas a usar aquí: el que mueve la cola de reproducción que abres cada noche.

## 1.1. El primer programa, lado a lado

C# y Java comparten la misma idea de partida: la unidad básica es la clase, y el programa arranca por un método estático que no devuelve nada. La diferencia está en los detalles: el nombre del método, las mayúsculas y las palabras clave de apoyo.

```csharp
// C#: el punto de entrada es Main, con mayúscula
using System;

public class Program
{
    public static void Main(string[] args)
    {
        Console.WriteLine("Hello, World!");

        // Constante y variable
        const string ReadOnly = "Este es un valor inmutable";
        int mutable = 10;
    }
}
```

```java
// Java: el punto de entrada es main, en minúscula
public class Program
{
    public static void main(String[] args)
    {
        System.out.println("Hello, World!");

        // Constante y variable
        final String readOnly = "Este es un valor inmutable";
        int mutable = 10;
    }
}
```

Hay tres diferencias que se repiten en todo el lenguaje:

- **No hay `using` de espacio de nombres**: se importa clase a clase con `import`, y solo cuando la usas.
- **`const` se sustituye por `final`**: una variable `final` no se puede reasignar después de inicializarla.
- **El fichero tiene nombre propio**: en Java, el nombre del `.java` debe coincidir con la clase pública que contiene.

> 💡 **Analogía:** si C# es el castellano que ya hablas, Java es el portugués: se entiende casi todo a primera vista, pero hay que acostumbrarse a que "main" va en minúscula y a que cada clase vive en su fichero con su nombre.

## 1.2. Tipos de datos y constantes

Java conserva los tipos primitivos que conoces y añade una particularidad importante: para usarlos dentro de colecciones o genéricos hay que envolverlos en sus clases equivalentes. Los primitivos son `int`, `long`, `double`, `float`, `boolean`, `char`, `byte` y `short`; sus envoltorios son `Integer`, `Long`, `Double`, `Boolean` y compañía.

| C# | Java | Nota |
|----|------|------|
| **`int`** | `int` | Mismo nombre y mismo tamaño |
| **`string`** | `String` | En Java es una clase, por eso lleva mayúscula |
| **`bool`** | `boolean` | Primitivo; su envoltorio es `Boolean` |
| **`decimal`** | `BigDecimal` | Java no trae `decimal`; se usa la clase de la librería estándar |
| **`var`** | `var` | Desde Java 10 deduce el tipo igual que en C# |
| **`object`** | `Object` | La raíz de la jerarquía de tipos |

Las constantes se escriben con `final`, y las que pertenecen a la clase llevan también `static`. Esta es la convención de nombres que verás en todos los proyectos Java:

```java
public final class Constantes
{
    // Equivalente a un const de C#: no cambia nunca
    public static final int MAXIMO_FUNKOS = 100;

    // Equivalente a un static readonly de instancia
    private final String nombre;

    public Constantes(String nombre)
    {
        this.nombre = nombre;
    }
}
```

> ⚠️ **Advertencia:** los envoltorios admiten `null`, los primitivos no. Una `Integer` puede ser nula y un `int` nunca; al pasar de una a otra en un bucle largo es donde nacen las sorpresas.

📌 **Ejemplo real:** Amazon guarda los precios de sus millones de productos con cuidado, y por eso en el mundo Java los importes se calculan con `BigDecimal` y no con `double`, igual que en C# se usa `decimal`: el redondeo de los decimales no se deja al azar.

## 1.3. Nulos: la comprobación a mano

C# 8 te ofrece `string?`, el operador `?.` y el `??` de rescate. Java no tiene anotaciones de nulo que valide el compilador, así que la defensa contra las nulidades se escribe a mano con comprobaciones explícitas.

```java
String nullableString = null;   // Puede ser nulo
// Equivalente a nullableString?.Length
Integer length = (nullableString != null) ? nullableString.length() : null;
// Equivalente a nullableString?.Length ?? 0
int defaultLength = (nullableString != null) ? nullableString.length() : 0;
```

Java ofrece además `Optional<T>`, un contenedor que obliga a preguntar si hay valor antes de cogerlo. Se reserva para el tipo de retorno de los métodos, nunca para campos ni parámetros.

```java
Optional<String> nombre = Optional.ofNullable(nullableString);
int largo = nombre.map(String::length).orElse(0);
```

> 📝 **Nota:** `Optional` no es un sustituto del `null`, sino la forma de decir en la firma del método que el resultado puede no estar ahí. Lo verás en detalle en el punto 4, junto a los Streams.

## 1.4. Clases, herencia e interfaces

La OO de Java es la misma que la de C# con otra sintaxis: encapsulamiento con los mismos modificadores de acceso, herencia con `extends` en lugar de los dos puntos, e interfaces que se implementan en vez de heredarse.

```java
public class Animal
{
    private String name = "Animal";

    // En Java no hay propiedades: getters y setters a mano
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    // Todos los métodos son virtuales por defecto, como un virtual de C#
    public void sound() { System.out.println("Some sound"); }
}

public class Dog extends Animal
{
    @Override
    public void sound() { System.out.println("Bark"); }
}

public interface Pet
{
    void play();
}

public class Cat extends Animal implements Pet
{
    @Override
    public void sound() { System.out.println("Meow"); }

    @Override
    public void play() { System.out.println("Playing with ball"); }
}
```

Las reglas que conviene tener presentes:

- **No hay herencia múltiple de clases**: una sola superclase con `extends`, pero tantas interfaces como quieras con `implements`.
- **No hay propiedades**: se escriben métodos `getName()` y `setName()`, y la convención pide que coincidan con el nombre del atributo.
- **`@Override` es una anotación**: comprueba en compilación que estás sobrescribiendo de verdad, igual que el `override` de C#.
- **Las interfaces admiten métodos `default`**: con implementación propia, para ampliar sin romper a quien ya las usa.

📌 **Ejemplo real:** Instagram usa Java desde su origen, y su modelo de datos sigue esta misma forma: clases con atributos privados, métodos de acceso y jerarquías de tipos para distinguir usuarios, publicaciones y comentarios.

## 1.5. Funciones: lambdas y referencias a método

C# trae `Func<>`, `Action<>` y `Predicate<>`; Java trae sus propias interfaces funcionales en `java.util.function`. La sintaxis de la lambda cambia de `=>` a `->`, y la referencia a método se escribe con dos puntos.

```java
import java.util.function.BiFunction;
import java.util.function.Consumer;
import java.util.function.Function;
import java.util.function.Predicate;

// Lambdas: la flecha es -> en vez de =>
Function<Integer, Integer> doble = x -> x * 2;
Consumer<String> printMessage = message -> System.out.println(message);
BiFunction<Integer, Integer, Integer> sumar = (a, b) -> a + b;
Predicate<Integer> mayorQueDos = n -> n > 2;

// Referencia a método: String::toUpperCase, igual que el nameof de C#
Consumer<String> imprimir = System.out::println;
```

Y las funciones de orden superior, que reciben otras funciones como parámetro, se escriben igual de cómodas:

```java
public static <T> List<T> filtrar(List<T> lista, Predicate<T> criterio)
{
    return lista.stream()
                .filter(criterio)
                .collect(Collectors.toList());
}
```

> 💡 **Consejo:** cuando traduzcas un `Where`, un `Select` o un `ForEach` de C#, el primer instinto es buscar su nombre en Java. Espera un momento: casi siempre la respuesta está en el punto siguiente, en los Streams.

## 1.6. De LINQ a Streams

LINQ y los Streams son la misma idea con dos nombres: tratar una colección como un flujo de datos y declarar qué quieres, sin decir cómo se consigue. Esta es la traducción directa de una filtración.

```csharp
// C#: LINQ
var pares = numeros.Where(n => n % 2 == 0).ToList();
```

```java
// Java: Streams
List<Integer> pares = numeros.stream()
                             .filter(n -> n % 2 == 0)
                             .collect(Collectors.toList());
```

El patrón es siempre el mismo: abres el flujo con `stream()`, encadenas operaciones intermedias como `filter` o `map`, y lo cierras con una operación terminal como `collect` o `forEach`. El punto 4 está dedicado entero a este recorrido, con todas sus operaciones y sus comparativas con SQL.

## 1.7. Ficheros y excepciones de un vistazo

Leer y escribir ficheros cambia de librería: donde en C# usabas la clase `File`, en Java usas la API de ficheros de `java.nio.file`. El `try-with-resources`, en cambio, es exactamente el mismo en los dos lenguajes.

```csharp
// C#
string text = File.ReadAllText("input.txt");
File.WriteAllText("output.txt", "Hello, World");
```

```java
// Java
String text = Files.readString(Path.of("input.txt"));
Files.writeString(Path.of("output.txt"), "Hello, World");
```

En cuanto a las excepciones, Java añade una regla que C# no tiene: las excepciones comprobadas, que el compilador te obliga a capturar o a declarar con `throws` en la firma del método. Ese matiz, y el árbol completo de excepciones, son el asunto del punto 6.

## 1.8. Concurrencia: Task frente a hilos

C# resuelve la asincronía con `async` y `await` sobre `Task`. Java ofrece dos caminos: los hilos y el `ExecutorService` de toda la vida, y `CompletableFuture`, que es la contraparte funcional de tus `Task`.

```csharp
// C#
await Task.Delay(1000);
Console.WriteLine("Terminado");
```

```java
// Java
CompletableFuture.runAsync(() -> {
    try { Thread.sleep(1000); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    System.out.println("Terminado");
});
```

No hay `await` en Java: la espera se resuelve encadenando métodos como `thenApply` y `thenAccept`, o bloqueando con `get()` cuando de verdad hace falta. El punto 5 recorre hilos, pools, futuros y sincronización con calma.

## 1.9. Tabla puente: de C# a Java

Esta tabla es el mapa que vas a usar mientras dura la unidad. Guárdala: casi cualquier duda de sintaxis se resuelve en una de sus filas.

| C# | Java | Observación |
|----|------|-------------|
| **`namespace`** | `package` | Se declara al inicio del fichero |
| **`using`** | `import` | Clase a clase, solo la que usas |
| **`const` / `static readonly`** | `final` / `static final` | Inmutable tras inicializar |
| **Propiedades `{ get; set; }`** | `getName()` / `setName()` | Sin azúcar sintáctico |
| **`:` herencia** | `extends` / `implements` | Clases e interfaces se separan |
| **`virtual` / `override`** | Por defecto / `@Override` | Todo es virtual salvo `final` |
| **`record`** | `record` | Igual desde Java 16 |
| **`?.` y `??`** | Comprobación a mano y `Optional` | El compilador no ayuda |
| **LINQ** | Streams | `filter`, `map`, `collect` |
| **`Task` / `async-await`** | `CompletableFuture` | Encadenado en vez de `await` |
| **`File.ReadAllText`** | `Files.readString` | API `java.nio.file` |
| **`try-with-resources`** | `try-with-resources` | Igual en los dos |
| **`exception.Message`** | `e.getMessage()` | Getter, como todo lo demás |
| **`string.Empty`** | `""` o `String.join` | No hay campo vacío compartido |
| **`==` para objetos** | `equals()` para objetos | `==` compara referencias |

> ⚠️ **Advertencia:** la última fila es la que más errores de novato provoca. En Java, `==` sobre dos objetos pregunta si son el mismo objeto en memoria; para comparar el contenido hace falta `equals()`.

## 1.10. Buenas prácticas

- **Un fichero por clase pública**: el nombre del `.java` debe ser el de la clase que contiene, y conviene que cada clase viva en su paquete.
- **`var` cuando el tipo se deduce**: desde Java 10 se usa igual que en C#, pero sin esconder tipos que no se entiendan a la vista.
- **Envoltorios en los genéricos**: `List<Integer>`, nunca `List<int>`; el compilador no acepta primitivos como argumento de tipo.
- **`equals` para comparar objetos**: `==` solo para primitivos y para preguntar si dos referencias apuntan al mismo objeto.
- **Traduce leyendo, no a ciegas**: ante un fragmento de C#, di en voz alta qué palabra de Java le corresponde antes de escribirla.

## 1.11. Reto: traduce tu primera clase de Funkos a Java

### 1.11.1. Contexto

Tu práctica de FunkoApp en C# ya funciona: tiene el modelo, un repositorio en memoria y una lista que se pinta por consola. El equipo te ha dado un proyecto Java vacío con el Gradle Wrapper dentro y te pide que dejes el modelo funcionando en Java, igual que estaba en C#. Antes de tocar el teclado, saca el modelo en papel y anota qué palabra de Java le corresponde a cada línea.

### 1.11.2. Modelo de datos

Este es el modelo que tienes en C#, con su record y sus propiedades.

```csharp
public record Funko(
    int Id,
    string Nombre,
    string Categoria,
    int Anio,
    decimal PrecioReferencia,
    bool Activo,
    bool EsNovedad
);
```

En Java, el `record` existe desde la versión 16 y se declara con la misma forma; solo cambia `string` por `String` y `decimal` por `double` para este ejercicio.

```java
public record Funko(
    int Id,
    String Nombre,
    String Categoria,
    int Anio,
    double PrecioReferencia,
    boolean Activo,
    boolean EsNovedad
) { }
```

### 1.11.3. Almacenamiento

De momento el repositorio sigue siendo en memoria, igual que en tu práctica de C#: una lista privada con métodos para añadir y para obtener todos. La base de datos llega más adelante; aquí solo interesa que el modelo se pueda crear y consultar desde Java.

```java
public class RepositorioFunkos
{
    private final List<Funko> funkos = new ArrayList<>();

    public void anadir(Funko funko) { funkos.add(funko); }

    public List<Funko> obtenerTodos() { return List.copyOf(funkos); }
}
```

### 1.11.4. Retos

1. **En papel primero:** con la tabla puente del apartado 1.9 delante, escribe en una hoja la traducción de cada línea del record de C# antes de abrir el editor
2. Crea en el proyecto la clase `Funko` como `record` y comprila con `.\gradlew.bat build` para ver que no hay errores
3. Crea `RepositorioFunkos` con su lista privada, su método `anadir` y su método `obtenerTodos`, y vuelve a compilar
4. Escribe una clase `Main` con un `main` que cree tres figuras (una activa y novedad, una activa sin novedad y una dada de baja), las añada al repositorio e imprima el resultado con `System.out.println`
5. Ejecuta el proyecto con `.\gradlew.bat run` y comprueba en la consola que salen las tres figuras con sus datos
6. Cambia en `Main` una comparación de cadenas por `==` y observa el resultado; después escríbela con `equals` y comprueba que ahora compara el contenido

**Puntos extra:**

- Añade al repositorio un método `buscarPorCategoria` que devuelva una `List<Funko>` filtrada y úsalo desde `Main`
- Importa solo las clases que uses y observa cómo el editor marca en gris los `import` que sobran

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Punto de entrada** | `public static void main(String[] args)`, en minúscula y sin `using` |
| **Constantes** | `final` para lo inmutable, `static final` para las de la clase |
| **Nulos** | Comprobación a mano y `Optional` como tipo de retorno |
| **POO** | `extends`, `implements` y `@Override` en lugar de los dos puntos |
| **Funciones** | Interfaces de `java.util.function` con la flecha `->` |
| **Streams** | La contraparte de LINQ, con `filter`, `map` y `collect` |
| **Tabla puente** | La tabla 1.9 resuelve casi cualquier duda de traducción |

**¿Qué viene después?**

En el siguiente punto abrimos la caja de la POO en Java: constructores con sobrecarga, encapsulamiento de verdad, interfaces con métodos `default` y los `record` como alternativa a las clases de datos.
