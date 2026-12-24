- [7. Concurrencia y asíncrono](#7-concurrencia-y-asíncrono)
  - [7.1. Sincronía y asincronía](#71-sincronía-y-asincronía)
  - [7.2. Hilos](#72-hilos)
  - [7.3. Pools de hilos](#73-pools-de-hilos)
  - [7.4. Condiciones de carrera y bloqueos](#74-condiciones-de-carrera-y-bloqueos)
  - [7.5. Futuros encadenables con CompletableFuture](#75-futuros-encadenables-con-completablefuture)
    - [7.5.1. Encadenar operaciones](#751-encadenar-operaciones)
    - [7.5.2. Manejar los errores](#752-manear-los-errores)
    - [7.5.3. Combinar varios futuros](#753-combinar-varios-futuros)
  - [7.6. Task y async-await frente a CompletableFuture](#76-task-y-async-await-frente-a-completablefuture)
  - [7.7. Buenas prácticas](#77-buenas-prácticas)
  - [7.8. Reto: informe asíncrono de FunkoApp con futuros](#78-reto-informe-asíncrono-de-funkoapp-con-futuros)
    - [7.8.1. Contexto](#781-contexto)
    - [7.8.2. Modelo de datos](#782-modelo-de-datos)
    - [7.8.3. Almacenamiento](#783-almacenamiento)
    - [7.8.4. Retos](#784-retos)



# 7. Concurrencia y asíncrono

> 💡 **Punto de partida:** Pides tres cosas en Glovo a la vez: la pizza, las bebidas y el postre. La aplicación no espera a que el repartidor entregue la pizza para empezar a buscar al siguiente: lanza las tres gestiones y va recibiendo respuestas cuando llegan. En Java eso se hace con hilos y con futuros, y en este punto aprendes a montar el reparto de trabajo de tu programa.

En este punto aprenderás a diferenciar la sincronía de la asincronía, a crear hilos y a agruparlos en pools, a detectar y evitar las condiciones de carrera, y a encadenar operaciones con `CompletableFuture`, la contraparte funcional de tus `Task`.

**Objetivos de aprendizaje:**

- Explicar la diferencia entre ejecución síncrona y asíncrona
- Crear hilos con `Thread` y con `Runnable`
- Agrupar hilos en un pool con `ExecutorService`
- Detectar condiciones de carrera y aplicar `synchronized` y `volatile`
- Encadenar operaciones con `thenApply`, `thenAccept` y `thenCompose`
- Manejar errores en un futuro con `exceptionally` y `handle`
- Combinar varios futuros con `thenCombine` y `allOf`

📌 **Ejemplo real:** Netflix descarga a la vez las miniaturas de la primera fila, la ficha de la serie y los subtítulos. Si esperara en orden, tardaríamos el triple en ver la portada; en Java, cada descarga es un futuro que se resuelve cuando le toca.

## 7.1. Sincronía y asincronía

La ejecución síncrona hace las cosas en orden: una instrucción tras otra, esperando a que cada una termine. La asíncrona lanza una tarea y sigue, avisando cuando la tarea termina.

```java
// Síncrono: se bloquea hasta tener la respuesta
String ficha = servicio.descargarFicha();
String resumen = servicio.descargarResumen();
System.out.println(ficha + resumen);

// Asíncrono: lanza las dos y espera al final
CompletableFuture<String> ficha = CompletableFuture.supplyAsync(() -> servicio.descargarFicha());
CompletableFuture<String> resumen = CompletableFuture.supplyAsync(() -> servicio.descargarResumen());
CompletableFuture.allOf(ficha, resumen).join();
System.out.println(ficha.join() + resumen.join());
```

La pregunta que decide un estilo u otro es sencilla: si mientras esperas puedes hacer otra cosa útil, merece la pena el asíncrono; si después del dato no hay nada más que hacer, la sincronía es más simple y más fácil de leer.

> 📝 **Nota:** la asincronía no hace que el trabajo sea más rápido, reparte mejor el tiempo de espera. Si las tres descargas tardan un segundo cada una, en paralelo tardan como máximo un segundo en total.

## 7.2. Hilos

Un hilo es el hilo de ejecución más fino: cada hilo corre su código por separado dentro del mismo programa. La clase `Thread` y la interfaz `Runnable` son las dos formas de arrancarlo.

```java
// Forma 1: subclasear Thread
class DescargadorMiniaturas extends Thread
{
    @Override
    public void run()
    {
        System.out.println("Descargando miniaturas en " + getName());
    }
}

// Forma 2: Runnable con lambda, la que se usa en la práctica
Thread hilo = new Thread(() -> System.out.println("Trabajo en " + Thread.currentThread().getName()));
hilo.start();   // arranca el hilo; run() se ejecuta en su propio hilo
hilo.join();    // espera a que termine

System.out.println("Principal sigue por aquí");
```

Los estados de un hilo son los de siempre: nuevo, en ejecución, bloqueado, esperando y terminado. Lo importante es recordar que `start()` es lo que arranca el hilo: llamar a `run()` directamente ejecuta el código en el hilo principal, sin concurrencia ninguna.

📌 **Ejemplo real:** cuando abres el gestor de descargas del navegador, cada archivo avanza por su lado: son hilos independientes que se quedan en cola si hay muchos.

## 7.3. Pools de hilos

Crear un hilo por tarea cuesta memoria y tiempo. En su lugar se usa un pool: un grupo fijo de hilos que se reutilizan para las tareas que van llegando.

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

// Pool de 4 hilos reutilizables
ExecutorService pool = Executors.newFixedThreadPool(4);

for (int i = 1; i <= 10; i++)
{
    final int tarea = i;
    pool.submit(() -> System.out.println("Procesando el pedido " + tarea + " en " + Thread.currentThread().getName()));
}

pool.shutdown();   // no acepta más tareas; espera a terminar las pendientes
```

La elección del pool depende del trabajo:

| Tipo de pool | Cuándo usarlo |
|--------------|---------------|
| **`newFixedThreadPool(n)`** | Trabajo constante y previsible, con el mismo número de hilos siempre |
| **`newCachedThreadPool()`** | Muchas tareas cortas e irregulares |
| **`newSingleThreadExecutor()`** | Tareas que deben ejecutarse en estricto orden, una tras otra |
| **`newScheduledThreadPool(n)`** | Tareas que se repiten cada cierto tiempo |

> ⚠️ **Advertencia:** `newCachedThreadPool` crea hilos sin límite si el ritmo de tareas lo pide. En un servidor puede acabar con cientos de hilos y tumbar la máquina; para servicios web, mejor un pool de tamaño fijo.

## 7.4. Condiciones de carrera y bloqueos

Cuando dos hilos tocan el mismo dato a la vez, el resultado depende del azar: eso es una condición de carrera. El contador clásico se pierde actualizaciones porque ambos hilos leen, suman y escriben sin enterarse el uno del otro.

```java
// ❌ MALO: dos hilos leen 0, ambos escriben 1 y el contador se queda corto
class Contador
{
    private int valor = 0;
    public void incrementar() { valor++; }
    public int getValor() { return valor; }
}

// ✅ BUENO: solo un hilo puede estar dentro a la vez
class ContadorSeguro
{
    private int valor = 0;

    public synchronized void incrementar() { valor++; }
    public synchronized int getValor() { return valor; }
}
```

Las dos herramientas de sincronización básicas son:

- **`synchronized`**: bloquea el método o el bloque para que solo un hilo lo ejecute cada vez. Es la forma más directa de eliminar la carrera.
- **`volatile`**: garantiza que todos los hilos ven el último valor escrito, sin cachés intermedias. Sirve para banderas de estado, no para operaciones compuestas como `valor++`.

```java
// Bandera de apagado controlada: volatile es suficiente
private volatile boolean enMarcha = true;

public void detener() { enMarcha = false; }

public void bucle()
{
    while (enMarcha)
    {
        // trabajo mientras nadie haya pedido parar
    }
}
```

> 💡 **Consejo:** si la operación es "leer, calcular y escribir", hace falta `synchronized`; si solo es "cambiar una bandera de verdad o falso", basta `volatile`.

## 7.5. Futuros encadenables con CompletableFuture

`CompletableFuture` es un valor que llegará más tarde. En lugar de esperar, se le encadenan acciones que se ejecutan solas cuando el resultado esté listo.

### 7.5.1. Encadenar operaciones

El futuro se crea con un trabajo dentro y encadena acciones con métodos que devuelven otro futuro. Cada pieza tiene un papel fijo: transformar, consumir o disparar algo más.

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.Executors;

var pool = Executors.newFixedThreadPool(4);

// supplyAsync crea el futuro; el trabajo corre en el pool
CompletableFuture<String> precio = CompletableFuture.supplyAsync(() -> {
    // simulamos una consulta lenta
    try { Thread.sleep(500); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    return "24.99";
}, pool);

// thenApply transforma el resultado (como un map)
CompletableFuture<Double> convertido = precio.thenApply(Double::parseDouble);

// thenAccept consume el resultado (como un forEach)
convertido.thenAccept(v -> System.out.println("Precio en euros: " + v));

// thenRun ejecuta algo sin usar el resultado
precio.thenRun(() -> System.out.println("Consulta terminada"));

pool.shutdown();
```

El encadenado tiene tres piezas con un significado fijo: `thenApply` transforma, `thenAccept` consume y `thenCompose` encadena otro futuro que depende del primero, evitando el anidamiento.

### 7.5.2. Manejar los errores

Cuando el trabajo falla, el futuro queda en estado de excepción. `exceptionally` ofrece una alternativa por defecto y `handle` recoge el resultado y la excepción en el mismo paso.

```java
CompletableFuture<String> usuario = CompletableFuture.supplyAsync(() -> {
    if (true) { throw new IllegalStateException("Usuario no encontrado"); }
    return "ana";
});

// Alternativa si algo falla
CompletableFuture<String> rescatado = usuario
        .exceptionally(e -> "invitado");

// Recibir resultado o error juntos
usuario.handle((valor, error) -> {
    if (error != null)
    {
        return "Error: " + error.getMessage();
    }
    return "Bienvenido, " + valor;
});

System.out.println(rescatado.join());
```

### 7.5.3. Combinar varios futuros

Para esperar a varios a la vez hay dos opciones: combinar dos resultados con `thenCombine` o esperar a todos con `allOf`.

```java
CompletableFuture<Double> envio = CompletableFuture.supplyAsync(() -> 4.99);
CompletableFuture<Double> descuento = CompletableFuture.supplyAsync(() -> 2.00);

// Dos futuros en paralelo, sus resultados combinados
CompletableFuture<Double> total = envio.thenCombine(descuento, (e, d) -> e - d);
System.out.println("Total: " + total.join());

// Todos los futuros, sin combinar resultados
CompletableFuture<Void> todos = CompletableFuture.allOf(envio, descuento);
todos.thenRun(() -> System.out.println("Todo terminado"));
```

> 📝 **Nota:** `join()` es la espera del futuro: bloquea el hilo actual hasta tener el resultado y lanza una excepción si el futuro falló. Es el equivalente a `await` de C#, pero escrito al final de la cadena.

## 7.6. Task y async-await frente a CompletableFuture

La tabla que te acompaña mientras traduzcas código de C# a Java:

| C# | Java | Observación |
|----|------|-------------|
| **`Task<T>`** | `CompletableFuture<T>` | El futuro con resultado tipado |
| **`async` / `await`** | Encadenado con `thenApply` | Java no tiene `await` |
| **`Task.Run`** | `CompletableFuture.supplyAsync` | Lanza el trabajo en un pool |
| **`Task.Delay`** | `CompletableFuture.delayedExecutor` o `Thread.sleep` dentro del futuro | La espera también se encadena |
| **`task.Result`** | `future.join()` | Bloquea; se usa con cuidado |
| **`try` / `catch` dentro de `async`** | `exceptionally` / `handle` | El error viaja por el futuro |
| **`Task.WhenAll`** | `CompletableFuture.allOf` | Esperar a todos |
| **`Task.WhenAny`** | `CompletableFuture.anyOf` | El primero que termine |

📌 **Ejemplo real:** Uber calcula en paralelo el tiempo de llegada del conductor, el precio estimado y la ruta; cuando los tres están, pinta la pantalla. Eso es `allOf` sobre tres futuros.

## 7.7. Buenas prácticas

- **Un pool, no hilos sueltos**: en servicios, los hilos se sacan siempre de un `ExecutorService` dimensionado.
- **Nada de `Thread.sleep` en el hilo principal**: los tiempos de espera van dentro de los futuros.
- **`join` solo al final**: esperar en medio de la cadena anula el beneficio del asíncrono.
- **Maneja siempre el error del futuro**: un `exceptionally` evita que la excepción quede silenciada.
- **`volatile` para banderas, `synchronized` para datos**: cada herramienta para su caso.
- **Mide antes de paralelizar**: con listas cortas, el asíncrono suele ser más lento por el propio reparto.

## 7.8. Reto: informe asíncrono de FunkoApp con futuros

### 7.8.1. Contexto

FunkoApp necesita cargar el catálogo y las categorías desde dos ficheros distintos, calcular el informe y publicarlo, todo sin bloquear la consola. El equipo pide que las dos cargas corran en paralelo, que se combinen al final y que un fichero corrupto no tumbe el proceso entero.

### 7.8.2. Modelo de datos

El modelo es el record de seis campos del punto anterior, con su `Activo` para filtrar.

```java
public record Funko(int Id, String Nombre, String Categoria, int Anio, double Precio, boolean Activo) { }
```

### 7.8.3. Almacenamiento

El repositorio sigue en memoria, pero sus métodos de carga devuelven futuros para que el informe pueda esperar a los dos a la vez.

```java
public class RepositorioFunkos
{
    private final List<Funko> funkos = new ArrayList<>();
    private final ObjectMapper mapper = new ObjectMapper();

    public CompletableFuture<List<Funko>> cargarAsync(Path ruta)
    {
        return CompletableFuture.supplyAsync(() -> {
            try
            {
                return mapper.readValue(ruta.toFile(), new TypeReference<List<Funko>>() { });
            }
            catch (IOException e)
            {
                throw new IllegalStateException("No se pudo leer el catálogo", e);
            }
        });
    }

    public List<Funko> obtenerTodos() { return List.copyOf(funkos); }

    public void guardar(List<Funko> nuevos) { funkos.clear(); funkos.addAll(nuevos); }
}
```

### 7.8.4. Retos

1. **En papel primero:** dibuja en una hoja el grafo de futuros: dos cargas en paralelo, la combinación en un `thenCombine` y el informe final; anota en qué hilo se ejecuta cada recuadro
2. Crea dos ficheros JSON de ejemplo, `data/funkos.json` y `data/categorias.json`, con datos de prueba
3. Implementa el repositorio del apartado 7.8.3 con su `cargarAsync` basado en `supplyAsync`
4. En el `Main`, lanza las dos cargas con `supplyAsync`, combínalas con `thenCombine` e imprime el resultado con `join()`
5. Añade un `exceptionally` que, si el fichero no existe, devuelva una lista vacía y muestre un aviso por consola sin cortar el programa
6. Usa un pool de cuatro hilos con `Executors.newFixedThreadPool(4)` y observa en los nombres de hilo que las cargas corren separadas
7. Ejecuta con `.\\gradlew.bat run` y comprueba que el informe sale completo y que el error simulado aparece como aviso, no como traza

**Puntos extra:**

- Añade un `handle` que mida con `System.nanoTime()` cuánto tardó la combinación de las dos cargas
- Lanza tres futuros de precios y combínalos con `allOf` para calcular el total del carrito
- Cambia el pool a `newSingleThreadExecutor` y comprueba en consola que las cargas ya no corren en paralelo

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Sincronía / asincronía** | Esperar en orden frente a lanzar y avisar cuando termine |
| **Hilos** | `Thread` y `Runnable`; `start()` arranca, `run()` solo ejecuta |
| **Pools** | `ExecutorService` con hilos reutilizados y tamaño controlado |
| **Carrera** | Dos hilos sobre el mismo dato; se resuelve con `synchronized` |
| **`volatile`** | Visibilidad inmediata de una bandera entre hilos |
| **`CompletableFuture`** | Futuro encadenable con `thenApply`, `thenAccept` y `thenCompose` |
| **Errores** | `exceptionally` para alternativa y `handle` para resultado o fallo |
| **Combinación** | `thenCombine` para dos y `allOf` para todos |

**¿Qué viene después?**

En el siguiente punto volvemos al terreno de los errores: el árbol de excepciones de Java, las excepciones comprobadas y el patrón `Result` para los errores de negocio.
