- [9. Pruebas con JUnit y Mockito](#9-pruebas-con-junit-y-mockito)
  - [9.1. Qué es un test unitario](#91-qué-es-un-test-unitario)
  - [9.2. El primer test con JUnit 5](#92-el-primer-test-con-junit-5)
  - [9.3. Aserciones: comprobar de verdad](#93-aserciones-comprobar-de-verdad)
  - [9.4. El patrón AAA](#94-el-patrón-aaa)
  - [9.5. Dobles de prueba con Mockito](#95-dobles-de-prueba-con-mockito)
  - [9.6. Comprobar excepciones y llamadas](#96-comprobar-excepciones-y-llamadas)
  - [9.7. Ejecutar los tests y leer el informe](#97-ejecutar-los-tests-y-leer-el-informe)
  - [9.8. Buenas prácticas](#98-buenas-prácticas)
  - [9.9. Reto: tests para la lógica de FunkoApp](#99-reto-tests-para-la-lógica-de-funkoapp)
    - [9.9.1. Contexto](#991-contexto)
    - [9.9.2. Modelo de datos](#992-modelo-de-datos)
    - [9.9.3. Almacenamiento](#993-almacenamiento)
    - [9.9.4. Retos](#994-retos)



# 9. Pruebas con JUnit y Mockito

> 💡 **Punto de partida:** Actualizas Netflix en el móvil y, entre versión y versión, la cola de reproducción sigue funcionando. Detrás hay miles de pruebas que se ejecutan solas antes de que nadie suba una línea de código a producción. En Java, esas pruebas se escriben con JUnit y, cuando hay dependencias de por medio, con Mockito. En este punto aprendes a montar tu propia batería de pruebas.

En este punto aprenderás a montar un proyecto de pruebas con JUnit 5, a comprobar valores, colecciones y excepciones con las aserciones, a organizar cada prueba con el patrón AAA y a aislar las dependencias con los dobles de Mockito.

**Objetivos de aprendizaje:**

- Explicar qué es un test unitario y por qué se escribe antes que el código
- Declarar pruebas con `@Test` y `@BeforeEach` en JUnit 5
- Comprobar resultados con `assertEquals`, `assertThrows` y `assertAll`
- Organizar cada prueba con el patrón AAA (organizar, ejecutar, comprobar)
- Crear dobles con `@Mock` y `@InjectMocks` de Mockito
- Programar respuestas con `when` y comprobar llamadas con `verify`
- Ejecutar los tests con el Wrapper y leer el informe que genera Gradle

📌 **Ejemplo real:** Spotify ejecuta sus pruebas en cada cambio de código; si una falla, la versión no avanza. Tus proyectos de clase merecen lo mismo: un `gradlew.bat test` en rojo avisa antes que cualquier bug en producción.

## 9.1. Qué es un test unitario

Un test unitario comprueba una pieza pequeña de tu código, aislada del resto, y devuelve una respuesta clara: ha pasado o ha fallado. Su valor no está en el código escrito, sino en la tranquilidad de volver a tocar cualquier cosa sin miedo a romper lo que ya funcionaba.

Las diferencias entre las dos familias de pruebas son las de siempre:

| Tipo | Qué prueba | Velocidad | Ejemplo |
|------|-----------|-----------|---------|
| **Unidad** | Un método o una clase, con sus dependencias dobladas | Rápida, miles en segundos | El cálculo del total de un carrito |
| **Integración** | Varias piezas juntas, contra una base de datos real | Más lenta | Que el repositorio guarda y recupera bien |

En este punto trabajas con las de unidad. Las de integración, con MockMvc y la base de datos del contexto, llegan en el apartado de Spring Boot.

> 📝 **Nota:** el acrónimo TDD (desarrollo guiado por pruebas) propone escribir primero la prueba que falla, después el código que la hace pasar y, por último, limpiar. El orden importa: si escribes la prueba después, tiendes a probar lo que ya funciona y no lo que puede romperse.

## 9.2. El primer test con JUnit 5

JUnit 5 es el framework de pruebas por defecto del ecosistema Java. En Gradle se añade con el BOM de versiones, que unifica todas las piezas del framework:

```kotlin
dependencies {
    testImplementation(platform("org.junit:junit-bom:5.10.0"))
    testImplementation("org.junit.jupiter:junit-jupiter")
}

tasks.test {
    useJUnitPlatform()
}
```

Los tests viven en `src/test/java`, con el mismo paquete que la clase que prueban. Este es un test completo de una calculadora, con su configuración previa y sus cuatro comprobaciones:

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

class CalculadoraTest
{
    private Calculadora calculadora;

    // Se ejecuta antes de cada @Test: siempre se parte de un objeto limpio
    @BeforeEach
    void setUp()
    {
        calculadora = new Calculadora();
    }

    @Test
    void sumar()
    {
        assertAll("Suma",
                () -> assertEquals(5, calculadora.sumar(2, 3), "2 + 3 = 5"),
                () -> assertEquals(5, calculadora.sumar(3, 2), "3 + 2 = 5"),
                () -> assertEquals(0, calculadora.sumar(0, 0), "0 + 0 = 0"),
                () -> assertEquals(-1, calculadora.sumar(2, -3), "2 + (-3) = -1"));
    }
}
```

Las reglas de nombrado que conviene seguir desde el primer test:

- **El nombre del método describe el caso**: `sumar`, `dividirPorCeroLanzaExcepcion`, `precioNegativoDevuelveError`.
- **Un `@Test` = una aserción de comportamiento**, aunque dentro uses `assertAll` para varias comprobaciones del mismo caso.
- **`@BeforeEach` para el estado inicial**: lo que todos los tests necesitan, arriba; lo particular, dentro del test.

📌 **Ejemplo real:** el formulario de login de cualquier banco tiene su prueba: usuario correcto y contraseña correcta entra; contraseña errónea no entra; cuenta bloqueada avisa. Tres tests, tres resultados esperados.

## 9.3. Aserciones: comprobar de verdad

La aserción es la línea que dice qué se espera. Si la comprobación falla, JUnit detiene el test y señala la frase con el que falló. Las esenciales son pocas y se aprenden de un vistazo:

```java
@Test
void comprobacionesBasicas()
{
    var precio = 19.99;

    assertEquals(19.99, precio, "El precio es el esperado");
    assertNotEquals(20.0, precio, "El precio no es este otro");
    assertTrue(precio < 20, "Es un precio bajito");
    assertFalse(precio < 0, "Nunca puede ser negativo");
    assertNull(null, "Esto es nulo");
    assertNotNull(List.of(), "Esto tiene contenido");
}

@Test
void listasYColecciones()
{
    var categorias = List.of("Marvel", "DC");

    assertIterableEquals(List.of("Marvel", "DC"), categorias, "Mismo contenido en el mismo orden");
    assertEquals(2, categorias.size(), "Dos categorías");
    assertTrue(categorias.contains("Marvel"), "Está Marvel");
}
```

> ⚠️ **Advertencia:** `assertEquals` espera primero el valor esperado y después el real: `assertEquals(5, calculadora.sumar(2, 3))`. Si los inviertes, el mensaje de error confunde a cualquiera que lea el fallo.

📌 **Ejemplo real:** Amazon comprueba en sus pruebas que el precio mostrado coincide con el calculado al céntimo; una aserción de décimas de euro mal puesta haría aprobar un redondeo que cuesta dinero.

## 9.4. El patrón AAA

Cada prueba se organiza en tres bloques, siempre en el mismo orden. Comentarlos ayuda a leerlas y a escribirlas sin atascos:

```java
@Test
void anadirFiguraAumentaElTotal()
{
    // Arrange: preparar los datos y el objeto bajo prueba
    var carrito = new Carrito();
    var funko = new Funko(1, "Spider-Man", "Marvel", 2023, 24.99, true);

    // Act: ejecutar la acción que se quiere probar
    carrito.anadir(funko);

    // Assert: comprobar lo que debe haber pasado
    assertEquals(1, carrito.getCantidad(), "El carrito tiene una figura");
    assertEquals(24.99, carrito.getTotal(), "El total es el precio de la figura");
}
```

- **Arrange (organizar)**: crear el objeto, sus datos y cualquier dependencia doblada.
- **Act (ejecutar)**: una sola llamada, la que se quiere probar.
- **Assert (comprobar)**: las expectativas, con mensaje descriptivo por si falla.

> 💡 **Consejo:** si tu test necesita más de una acción en el bloque central, probablemente estés probando dos cosas a la vez. Divídelo en dos tests.

## 9.5. Dobles de prueba con Mockito

Cuando el método que pruebas depende de otro (un repositorio, un cliente HTTP), no quieres montar la dependencia entera: quieres un doble que responda lo que tú le digas. Eso es un mock, y lo crea Mockito.

```kotlin
dependencies {
    testImplementation("org.mockito:mockito-core:5.12.0")
    testImplementation("org.mockito:mockito-junit-jupiter:5.12.0")
}
```

```java
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class CarritoServiceTest
{
    // El doble: se comporta como un repositorio, pero no toca la base de datos
    @Mock
    private RepositorioFunkos repositorio;

    // La clase bajo prueba, con sus dependencias inyectadas
    @InjectMocks
    private CarritoService carritoService;

    @Test
    void totalDeLaCategoria()
    {
        // Arrange: programamos qué responde el doble
        when(repositorio.porCategoria("Marvel"))
                .thenReturn(List.of(
                        new Funko(1, "Spider-Man", "Marvel", 2023, 24.99, true),
                        new Funko(2, "Batman", "Marvel", 2022, 19.99, true)));

        // Act
        double total = carritoService.totalDeCategoria("Marvel");

        // Assert
        assertEquals(44.98, total, "Suma de las dos figuras");

        // Comprobación extra: el repositorio se consultó una sola vez
        verify(repositorio, times(1)).porCategoria("Marvel");
    }
}
```

Las tres piezas encajan siempre igual: `@Mock` crea el doble, `@InjectMocks` monta la clase de negocio con ese doble dentro y `when` le dice qué debe responder.

| Método | Para qué sirve |
|--------|----------------|
| **`when(...).thenReturn(...)`** | Devuelve un valor fijo cuando se llama |
| **`when(...).thenThrow(...)`** | Lanza una excepción, para probar el camino del error |
| **`anyInt()`, `anyString()`** | Comodines: sirve con cualquier argumento de ese tipo |
| **`verify(mock, times(1))`** | Comprueba que se llamó una vez, con esos argumentos |

## 9.6. Comprobar excepciones y llamadas

Los errores de negocio también se prueban: `assertThrows` espera la excepción y devuelve el objeto capturado para examinar su mensaje.

```java
@Test
void precioNegativoLanzaExcepcion()
{
    // Arrange
    var carrito = new Carrito();

    // Act y Assert juntos: se espera el fallo
    var excepcion = assertThrows(IllegalArgumentException.class,
            () -> carrito.anadir(null),
            "Una figura nula no se puede añadir");

    assertEquals("La figura no puede ser nula", excepcion.getMessage(),
            "El mensaje es el que ve el usuario");
}
```

Y en Mockito, programar el error de la dependencia sigue el mismo patrón:

```java
@Test
void figuraInexistentePropagaElError()
{
    when(repositorio.buscarPorId(99))
            .thenThrow(new FiguraNoEncontradaException(99));

    assertThrows(FiguraNoEncontradaException.class,
            () -> carritoService.totalDeCategoria(99),
            "El error del repositorio llega al servicio");
}
```

> 📝 **Nota:** `assertThrows` comprueba que la excepción se lanza; si el código no la lanza, el test falla. Es la forma correcta de probar un camino incorrecto sin dejar que el error se escape sin control.

## 9.7. Ejecutar los tests y leer el informe

Los tests se lanzan desde el Wrapper o desde el IDE, con la misma orden:

```powershell
.\gradlew.bat test
```

Cuando todo pasa, Gradle responde con `BUILD SUCCESSFUL`. Cuando algo falla, el primer fallo se muestra con su frase y su mensaje:

```
CalculadoraTest > dividirPorCeroLanzaExcepcion FAILED
    Expected java.lang.ArithmeticException to be thrown, but nothing was thrown.
```

El informe navegable queda en `build/reports/tests/test/index.html`, con el detalle de cada prueba, su duración y la pila de la que falló. La opción `-q` silencia el ruido y `--tests "clase.O metodo"` lanza un único caso mientras desarrollas.

```powershell
.\gradlew.bat test --tests "CalculadoraTest"
```

> ⚠️ **Advertencia:** un test en rojo no se arregla cambiando el resultado esperado. Primero se entiende qué ha cambiado; solo si la nueva respuesta es la correcta, se actualiza la aserción.

## 9.8. Buenas prácticas

- **Un nombre que se lea sin abrir el código**: el método del test debe contar el caso, no el método que prueba.
- **AAA siempre, y comentado**: los tres bloques hacen que cualquier test se entienda en cinco segundos.
- **`@BeforeEach` para lo común**: estado inicial compartido, sin repetirlo en cada test.
- **Dobles para las dependencias lentas**: base de datos y red se sustituyen por `@Mock` en las pruebas de unidad.
- **`verify` con moderación**: comprueba que algo ocurrió; no conviertas cada prueba en una inspección de llamadas.
- **El test en rojo manda**: primero se investiga, después se toca la aserción.
- **`gradlew.bat test` antes de cada entrega**: si está en rojo, el código no está terminado.

## 9.9. Reto: tests para la lógica de FunkoApp

### 9.9.1. Contexto

El repositorio y el carrito de FunkoApp ya funcionan a mano, pero nadie los ha probado. El equipo pide una batería de pruebas que cubra el alta correcta, las validaciones que rechazan datos, el cálculo del total del carrito y el comportamiento del repositorio consultado desde el servicio, con los dobles de Mockito para lo que toque a la base de datos.

### 9.9.2. Modelo de datos

El modelo es el record de seis campos de siempre, con su `Activo` para las altas.

```java
public record Funko(int Id, String Nombre, String Categoria, int Anio, double Precio, boolean Activo) { }
```

### 9.9.3. Almacenamiento

El repositorio sigue en memoria y el servicio lo usa para calcular totales; en las pruebas del servicio, el repositorio se sustituye por un doble.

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
        funkos.add(funko);
        return new Resultado.Ok<>(funko);
    }

    public List<Funko> porCategoria(String categoria)
    {
        return funkos.stream()
                     .filter(f -> f.Categoria().equalsIgnoreCase(categoria))
                     .toList();
    }
}
```

### 9.9.4. Retos

1. **En papel primero:** escribe en una hoja los cuatro tests que probarían `alta`: alta válida, figura nula, precio negativo y resultado correcto; anota para cada uno el Arrange, el Act y el Assert
2. Añade al proyecto las dependencias de JUnit y Mockito del apartado 9.2 y 9.5, y comprueba con `.\\gradlew.bat test` que el ciclo de pruebas arranca en verde sin ningún test
3. Crea `RepositorioFunkosTest` con `@BeforeEach` y un test que dé de alta una figura válida y compruebe que la lista tiene un elemento
4. Añade los tests de los dos casos inválidos con `assertThrows` o con la comprobación del `Resultado.Fallo`, según el diseño del apartado 6.9
5. Crea `CarritoServiceTest` con `@ExtendWith(MockitoExtension.class)`, un `@Mock` de `RepositorioFunkos` y un `@InjectMocks` del servicio, y programa con `when` una lista de dos figuras para comprobar el total
6. Comprueba con `verify(repositorio, times(1))` que el servicio consultó el repositorio una sola vez en la prueba anterior
7. Ejecuta `.\\gradlew.bat test` y abre `build/reports/tests/test/index.html` para ver el detalle de las pruebas; después rompe a propósito una aserción y lee el mensaje de fallo

**Puntos extra:**

- Añade un test con `thenThrow` para que el repositorio simulado lance `FiguraNoEncontradaException` y compruebe el manejo del error
- Usa `assertAll` para agrupar en un solo test las tres comprobaciones del alta válida

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Test unitario** | Una pieza aislada, sin base de datos ni red, que responde en milisegundos |
| **JUnit 5** | `@Test` y `@BeforeEach` con aserciones de `Assertions` |
| **`assertThrows`** | Comprueba que un caso incorrecto lanza su excepción |
| **Patrón AAA** | Organizar, ejecutar y comprobar, en ese orden y comentado |
| **Mockito** | `@Mock` para el doble, `@InjectMocks` para la clase bajo prueba |
| **`when` / `verify`** | Programar la respuesta del doble y comprobar que se usó |
| **Informe** | `build/reports/tests/test/index.html` con el detalle de cada prueba |

**¿Qué viene después?**

En el siguiente punto volvemos al disco con una capa más cómoda que JDBC: JDBI, para consultar y guardar en SQLite declarando el SQL directamente sobre los métodos de una interfaz.
