- [8. Excepciones y patrón result](#8-excepciones-y-patrón-result)
  - [8.1. Modelar también los casos incorrectos](#81-modelar-también-los-casos-incorrectos)
  - [8.2. El árbol de excepciones de Java](#82-el-árbol-de-excepciones-de-java)
  - [8.3. Excepciones comprobadas: la particularidad de Java](#83-excepciones-comprobadas-la-particularidad-de-java)
  - [8.4. try, catch y finally](#84-try-catch-y-finally)
  - [8.5. Excepciones personalizadas](#85-excepciones-personalizadas)
  - [8.6. El patrón result en Java](#86-el-patrón-result-en-java)
  - [8.7. Excepciones o result: cuándo usar cada uno](#87-excepciones-o-result-cuándo-usar-cada-uno)
  - [8.8. Buenas prácticas](#88-buenas-prácticas)
  - [8.9. Reto: alta de Funkos con manejo de errores](#89-reto-alta-de-funkos-con-manejo-de-errores)
    - [8.9.1. Contexto](#891-contexto)
    - [8.9.2. Modelo de datos](#892-modelo-de-datos)
    - [8.9.3. Almacenamiento](#893-almacenamiento)
    - [8.9.4. Retos](#894-retos)



# 8. Excepciones y patrón result

> 💡 **Punto de partida:** Intentas iniciar sesión en Netflix con una contraseña que no es: la aplicación no se rompe ni muestra una traza roja, te devuelve un mensaje claro: "La contraseña no es correcta". Un error de negocio no es un fallo del programa: es una respuesta. En este punto aprendes a distinguir los errores que deben tumbar el proceso de los que deben devolverse como resultado.

En este punto aprenderás a leer el árbol de excepciones de Java, a diferenciar las excepciones comprobadas de las no comprobadas, a escribir tus propias excepciones de negocio y a modelar los casos incorrectos con el patrón `Result`.

**Objetivos de aprendizaje:**

- Ubicar cada excepción en el árbol de `Throwable`
- Distinguir las excepciones comprobadas de las no comprobadas
- Usar `try`, `catch` y `finally` con varios tipos a la vez
- Crear excepciones personalizadas de negocio
- Modelar errores con un `Result` basado en interfaces selladas
- Elegir entre lanzar una excepción y devolver un `Result`

📌 **Ejemplo real:** las APIs de Stripe devuelven en el cuerpo de la respuesta un objeto con `error` y `mensaje`. Nunca lanzan una excepción al cliente: cada error posible está modelado como un resultado, que es exactamente el patrón que vas a montar.

## 8.1. Modelar también los casos incorrectos

Un dominio tiene dos mitades: lo que sale bien y lo que sale mal. Si solo programaste lo correcto, tu código miente sobre lo que puede pasar.

- **Errores de negocio**: la figura no existe, el precio es negativo, el stock está agotado. Son esperados y el usuario debe verlos como un mensaje.
- **Errores técnicos**: el disco no responde, la conexión de red cae, el fichero desaparece. Son inesperados y merecen registro y aviso al equipo.
- **Errores de programación**: un `null` donde no debía haberlo, un índice fuera de rango. Delatan un fallo del código y deben cortar cuanto antes.

📌 **Ejemplo real:** Amazon rechaza un pedido con tarjeta caducada sin gritar: recibe el rechazo del banco, lo convierte en un mensaje y te pide otra tarjeta. El error ya estaba previsto en su modelo.

## 8.2. El árbol de excepciones de Java

Todo lo lanzable en Java desciende de `Throwable`. De ahí salen dos ramas grandes: `Error`, que no se recupera, y `Exception`, que sí se puede tratar.

```mermaid
graph TD
    T[Throwable] --> E[Error]
    T --> X[Exception]
    E --> VM[VirtualMachineError]
    E --> OOM[OutOfMemoryError]
    X --> IO[IOException]
    X --> SQL[SQLException]
    X --> RT[RuntimeException]
    RT --> NPE[NullPointerException]
    RT --> IAE[IllegalArgumentException]
    RT --> IOOBE[IndexOutOfBoundsException]
    IO --> FNF[FileNotFoundException]
    style T fill:#2196F3,color:#fff
    style E fill:#f44336,color:#fff
    style X fill:#4CAF50,color:#fff
    style VM fill:#607D8B,color:#fff
    style OOM fill:#607D8B,color:#fff
    style IO fill:#607D8B,color:#fff
    style SQL fill:#607D8B,color:#fff
    style RT fill:#FF9800,color:#fff
    style NPE fill:#607D8B,color:#fff
    style IAE fill:#607D8B,color:#fff
    style IOOBE fill:#607D8B,color:#fff
    style FNF fill:#607D8B,color:#fff
```

La clasificación que de verdad se usa a diario separa las comprobadas de las no comprobadas:

| Característica | Comprobadas (`checked`) | No comprobadas (`unchecked`) |
|----------------|-------------------------|------------------------------|
| **Herencia** | De `Exception` directamente | De `RuntimeException` |
| **Compilador** | Obliga a capturar o declarar con `throws` | No obliga nada |
| **Uso típico** | Fallos externos previsibles: ficheros, red, base de datos | Errores de programación y de negocio |
| **Ejemplos** | `IOException`, `SQLException` | `NullPointerException`, `IllegalArgumentException` |

## 8.3. Excepciones comprobadas: la particularidad de Java

Esta es la gran diferencia con C#: Java obliga a tratar ciertas excepciones en tiempo de compilación. Si llamas a un método que declara `throws IOException`, o lo capturas o lo propagas; el compilador no te deja pasar.

```java
// El compilador exige decidir qué hacemos con el error
public String leerTitulo(Path ruta) throws IOException
{
    return Files.readString(ruta).lines().findFirst().orElse("");
}

// Otra forma: capturar en el punto donde se puede resolver
public String leerTituloConRescate(Path ruta)
{
    try
    {
        return Files.readString(ruta).lines().findFirst().orElse("");
    }
    catch (IOException e)
    {
        return "Sin título";
    }
}
```

> 💡 **Consejo:** `throws` en la firma no es un error escondido: es información para quien llama. Si quien llama tampoco sabe resolverlo, propaga; si tiene un valor alternativo, captura ahí.

## 8.4. try, catch y finally

La estructura de manejo tiene tres bloques: `try` para el código arriesgado, `catch` para la respuesta a cada tipo de error y `finally` para lo que debe ejecutarse siempre.

```java
try
{
    int resultado = 10 / 0;
    System.out.println(resultado);
}
catch (ArithmeticException e)
{
    System.err.println("No se puede dividir entre cero: " + e.getMessage());
}
catch (Exception e)
{
    System.err.println("Error inesperado: " + e.getMessage());
}
finally
{
    System.out.println("Este bloque se ejecuta siempre");
}
```

Los matices que conviene retener:

- **El orden de los `catch` importa**: primero los específicos y al final el genérico `Exception`, que lo atrapa todo.
- **`finally` se ejecuta siempre**, haya excepción o no, y también si dentro del `try` hay un `return`.
- **`try-with-resources` sustituye al `finally`** cuando solo se trata de cerrar un recurso: el recurso se declara entre paréntesis y se cierra solo.

```java
// Sin finally: el recurso se cierra solo
try (BufferedReader lector = Files.newBufferedReader(Path.of("data/notas.txt")))
{
    lector.lines().forEach(System.out::println);
}
catch (IOException e)
{
    System.err.println("Error de lectura: " + e.getMessage());
}
```

> ⚠️ **Advertencia:** un `catch (Exception e)` vacío, o con solo un comentario, es la peor práctica posible: el error desaparece y el problema aparece mucho más lejos, donde ya nadie lo relaciona con su causa.

## 8.5. Excepciones personalizadas

Las excepciones de la librería estándar son genéricas; tu dominio necesita nombres que se entiendan solos. Crear una es crear una clase, con la única regla de heredar de `Exception` o de `RuntimeException`.

```java
// Excepción de negocio no comprobada: quien llama decide si la captura
public class PrecioInvalidoException extends RuntimeException
{
    public PrecioInvalidoException(String mensaje)
    {
        super(mensaje);
    }
}

// Excepción comprobada: el compilador obliga a tratarla
public class FiguraNoEncontradaException extends Exception
{
    public FiguraNoEncontradaException(int id)
    {
        super("No existe ninguna figura con id " + id);
    }
}

// Uso
public void alta(Funko funko)
{
    if (funko.Precio() < 0)
    {
        throw new PrecioInvalidoException("El precio no puede ser negativo: " + funko.Precio());
    }
    repositorio.anadir(funko);
}
```

📌 **Ejemplo real:** en los cajeros automáticos, el error "Saldo insuficiente" es una excepción de negocio con su propio nombre: el cajero la captura y muestra un mensaje, mientras que un fallo de red sí escala a la central del banco.

## 8.6. El patrón result en Java

El patrón `Result` consiste en devolver un valor que o bien es el resultado correcto o bien es el error, sin lanzar nada. En Java moderno se modela con una interfaz sellada y dos variantes, de modo que el compilador obliga a tratar las dos ramas.

```java
public sealed interface Resultado<T> permits Resultado.Ok, Resultado.Fallo
{
    // Rama correcta: lleva el valor
    record Ok<T>(T valor) implements Resultado<T> { }

    // Rama incorrecta: lleva el mensaje del error
    record Fallo<T>(String codigo, String mensaje) implements Resultado<T> { }
}
```

El servicio devuelve el `Resultado` y quien lo recibe hace un `switch` con pattern matching, que el compilador comprueba que cubra todas las ramas:

```java
public Resultado<Funko> alta(Funko funko)
{
    if (funko == null)
    {
        return new Resultado.Fallo<>("NULO", "La figura no puede ser nula");
    }
    if (funko.Precio() < 0)
    {
        return new Resultado.Fallo<>("PRECIO", "El precio no puede ser negativo");
    }
    repositorio.anadir(funko);
    return new Resultado.Ok<>(funko);
}

// Consumo
Resultado<Funko> r = servicio.alta(candidato);
String mensaje = switch (r)
{
    case Resultado.Ok<Funko> ok    -> "Alta correcta: " + ok.valor().Nombre();
    case Resultado.Fallo<Funko> er -> "Error " + er.codigo() + ": " + er.mensaje();
};
System.out.println(mensaje);
```

> 📝 **Nota:** en Java existen bibliotecas como Vavr que traen un `Result` y un `Either` ya hechos. En ejemplos de clase se monta el propio, porque son quince líneas y enseña exactamente qué ocurre por dentro.

## 8.7. Excepciones o result: cuándo usar cada uno

Las dos herramientas no compiten: cada una tiene su terreno.

| Situación | Herramienta | Motivo |
|-----------|-------------|--------|
| **Error inesperado de sistema** | Excepción | No está previsto y debe escalar |
| **Fichero o conexión que puede fallar** | Excepción comprobada | El compilador obliga a contemplarlo |
| **Error de negocio esperado** | `Result` | Es una respuesta válida que el usuario verá |
| **Validación de entrada** | `Result` | El formulario debe mostrar todos los fallos |
| **Error de programación** | Excepción no comprobada | Debe cortar el flujo cuanto antes |
| **Cadena de varios pasos con fallos posibles** | `Result` | Evita el anidamiento de `try` dentro de `try` |

📌 **Ejemplo real:** el formulario de Booking te devuelve todos los campos con error a la vez, con sus mensajes. Eso es un `Result` con una lista de fallos; si el servidor se cayera, en cambio, recibirías una excepción 500 y un mensaje genérico.

## 8.8. Buenas prácticas

- **Captura lo que sabes resolver**: si no puedes hacer nada con el error, propágalo o regístralo con contexto.
- **Nunca un `catch` vacío**: al menos escribe un registro con `System.err.println` o con el logger del proyecto.
- **Excepción de negocio con mensaje útil**: quien la reciba debe poder mostrárselo al usuario tal cual.
- **`throws` documenta la firma**: usarlo en vez de capturar informa a quien llama de lo que puede fallar.
- **`Result` para lo esperado, excepción para lo raro**: si el caso está previsto en el diseño, devuélvelo; si no, lánzalo.
- **Un solo `finally` para limpieza**: para cerrar recursos, `try-with-resources` es mejor que `finally` a mano.

## 8.9. Reto: alta de Funkos con manejo de errores

### 8.9.1. Contexto

FunkoApp recibe las altas de figuras desde un formulario que ya no puede fallar en silencio: el precio negativo, el año fuera de rango y la figura duplicada deben responderse con un mensaje claro. El equipo pide que los errores de validación salgan como `Result` y que los fallos de fichero sigan siendo excepciones comprobadas.

### 8.9.2. Modelo de datos

El modelo es el record de seis campos de siempre, con su `Activo` para las altas.

```java
public record Funko(int Id, String Nombre, String Categoria, int Anio, double Precio, boolean Activo) { }
```

### 8.9.3. Almacenamiento

El repositorio valida antes de guardar y devuelve un `Resultado` con la figura dada de alta o con el código del problema.

```java
public class RepositorioFunkos
{
    private final List<Funko> funkos = new ArrayList<>();

    public Resultado<Funko> alta(Funko funko)
    {
        if (funko == null)
        {
            return new Resultado.Fallo<>("NULO", "La figura no puede ser nula");
        }
        if (funko.Precio() < 0)
        {
            return new Resultado.Fallo<>("PRECIO", "El precio no puede ser negativo");
        }
        if (funkos.stream().anyMatch(f -> f.Id() == funko.Id()))
        {
            return new Resultado.Fallo<>("DUPLICADO", "Ya existe una figura con el id " + funko.Id());
        }
        funkos.add(funko);
        return new Resultado.Ok<>(funko);
    }

    public List<Funko> obtenerTodos() { return List.copyOf(funkos); }
}
```

### 8.9.4. Retos

1. **En papel primero:** escribe en una hoja las tres ramas del `switch` del apartado 8.6 y anota qué mensaje ve el usuario en cada una
2. Crea las interfaces `Resultado` con sus `Ok` y `Fallo`, y las excepciones `PrecioInvalidoException` y `FiguraNoEncontradaException`
3. Implementa el repositorio del apartado 8.9.3 con sus tres comprobaciones de validación
4. Escribe un `Main` que dé de alta tres figuras válidas y dos inválidas (precio negativo e id repetido) y pinte cada resultado con un `switch`
5. Añade un método `buscarPorId` que lance `FiguraNoEncontradaException` cuando no exista, y captúralo en el `Main` con su mensaje
6. Guarda el catálogo en `data/funkos.json` con un `try-with-resources` de escritura y comprueba que el error de fichero inexistente se captura como `IOException`
7. Ejecuta con `.\\gradlew.bat run` y verifica que los fallos de negocio salen como mensajes y que los fallos técnicos salen como excepción capturada

**Puntos extra:**

- Añade al `Resultado` un método `map` que transforme el valor si la rama es `Ok` y devuelva el mismo `Fallo` si no lo es
- Devuelve una lista de fallos en vez de uno solo, para que el formulario muestre todos los errores de una vez

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Árbol de excepciones** | `Throwable` divide en `Error` (no recuperable) y `Exception` |
| **Comprobadas** | El compilador exige capturar o declarar con `throws` |
| **No comprobadas** | De `RuntimeException`; errores de programación y negocio |
| **`try` / `catch` / `finally`** | Intento, respuesta por tipo y limpieza siempre |
| **`try-with-resources`** | Cierra recursos `AutoCloseable` sin `finally` |
| **Excepción personalizada** | Clase propia con mensaje de negocio legible |
| **`Resultado`** | Interfaz sellada con `Ok` y `Fallo` para lo esperado |
| **Elección** | Excepción para lo inesperado, `Result` para lo previsto |

**¿Qué viene después?**

Con el apartado terminamos el puente entre C# y Java: en el resumen verás el mapa completo de los siete puntos y las preguntas de repaso antes de dar el salto a Spring Boot.
