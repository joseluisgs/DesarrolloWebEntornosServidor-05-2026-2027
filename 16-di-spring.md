- [16. Inyección de dependencias en Spring](#16-inyección-de-dependencias-en-spring)
  - [16.1. El problema de crear con new](#161-el-problema-de-crear-con-new)
  - [16.2. IoC y DI: el principio y la técnica](#162-ioc-y-di-el-principio-y-la-técnica)
  - [16.3. El contenedor y los beans](#163-el-contenedor-y-los-beans)
  - [16.4. Declarar beans: las cuatro anotaciones](#164-declarar-beans-las-cuatro-anotaciones)
  - [16.5. Configurar beans: @Configuration y @Bean](#165-configurar-beans-configuration-y-bean)
  - [16.6. Inyectar: el constructor manda](#166-inyectar-el-constructor-manda)
  - [16.7. Scopes: singleton y prototype](#167-scopes-singleton-y-prototype)
  - [16.8. Valores de configuración con @Value](#168-valores-de-configuración-con-value)
  - [16.9. DI en los tests](#169-di-en-los-tests)
  - [16.10. Buenas prácticas](#1610-buenas-prácticas)
  - [16.11. Reto: las capas de FunkoApp](#1611-reto-las-capas-de-funkoapp)
    - [16.11.1. Contexto](#16111-contexto)
    - [16.11.2. Modelo de datos](#16112-modelo-de-datos)
    - [16.11.3. Almacenamiento](#16113-almacenamiento)
    - [16.11.4. Retos](#16114-retos)



# 16. Inyección de dependencias en Spring

> 💡 **Punto de partida:** tu controlador necesita un repositorio para funcionar, pero en el código no hay ni un `new` que lo cree. ¿De dónde sale? De Spring: alguien se lo da cuando lo construye. Ese "alguien" es el contenedor, y el arte de recibir en vez de crear es la inyección de dependencias. En este punto aprendes a montar las capas de tu aplicación para que él las enlace.

En este punto aprenderás a declarar componentes con `@Component`, `@Service` y `@Repository`, a configurar beans con `@Configuration` y `@Bean`, a inyectar por constructor, a distinguir los scopes y a pasar valores de configuración con `@Value`.

**Objetivos de aprendizaje:**

- Explicar la inversión de control y la inyección de dependencias con tus palabras
- Declarar beans con las cuatro anotaciones de componente
- Configurar beans externos con `@Configuration` y `@Bean`
- Inyectar dependencias por constructor con `@Autowired`
- Distinguir el scope singleton del prototype
- Recibir valores de `application.properties` con `@Value`
- Comprobar la inyección en los tests con `@SpringBootTest`

📌 **Ejemplo real:** en los servicios de Netflix, el controlador no sabe cómo llega a la base de datos: solo conoce la interfaz del repositorio. Gracias a eso, en las pruebas se sustituye por un doble sin cambiar una línea del controlador.

## 16.1. El problema de crear con new

La forma naïve de programar acopla todo: cada clase crea lo que necesita y el árbol de dependencias se vuelve inmanejable.

```java
// ❌ MALO: el controlador decide qué repositorio usa y cómo se construye
public class ProductosController
{
    private final RepositorioProductos repositorio = new RepositorioProductosFichero("data/productos.db");
}
```

Los problemas son los de siempre: no puedes cambiar el repositorio sin tocar el controlador, no puedes probar con un doble sin heredar de la clase concreta, y si el repositorio necesita otra dependencia, la cadena se propaga hasta arriba.

> 💡 **Analogía:** es como si cada cocinero se fabricara sus cuchillos, sus hornos y sus neveras. Funciona hasta que quieres cambiar de horno: tienes que reescribir a todos los cocineros.

## 16.2. IoC y DI: el principio y la técnica

La solución invierte el control: en vez de que tus clases creen sus dependencias, alguien exterior las prepara y se las entrega.

- **Inversión de control (IoC)** es el principio: el flujo de "yo creo lo que necesito" se invierte a "me lo dan cuando me necesito".
- **Inyección de dependencias (DI)** es la técnica que lo aplica: la dependencia llega desde fuera, normalmente por el constructor.

```mermaid
graph LR
    subgraph "Sin IoC"
        A1[Controlador] -->|new| R1[Repositorio concreto]
    end
    subgraph "Con IoC y DI"
        S[Contenedor Spring] -->|crea| R2[Repositorio]
        S -->|inyecta| A2[Controlador]
    end
    style A1 fill:#f44336,color:#fff
    style R1 fill:#607D8B,color:#fff
    style S fill:#2196F3,color:#fff
    style R2 fill:#4CAF50,color:#fff
    style A2 fill:#4CAF50,color:#fff
```

En Spring, el contenedor es quien tiene esa lista de la compra: construye cada pieza, resuelve qué necesita cada una y las ensambla al arrancar.

## 16.3. El contenedor y los beans

Un **bean** es cualquier objeto gestionado por el contenedor, y el **contenedor** es el que los crea, los enlaza y los mantiene vivos durante la ejecución. El ciclo de vida completo se resume en tres fases:

1. **Lectura**: Spring lee las anotaciones y la configuración del proyecto.
2. **Construcción**: crea las instancias, inyecta dependencias y aplica los ajustes.
3. **Uso**: los beans quedan disponibles; el contenedor los reutiliza hasta que la aplicación termina.

Del ciclo interesa sobre todo el punto de inyección: cuando el contenedor construye un bean, mira su constructor, resuelve cada parámetro y le pasa el bean que corresponda.

> 📝 **Nota:** el nombre "bean" viene de la configuración original de Spring, que se declaraba en ficheros XML como `<bean id="...">`. Hoy todo es anotación, pero el término se quedó.

## 16.4. Declarar beans: las cuatro anotaciones

Para que el contenedor encuentre una clase, hay que marcarla. La anotación base es `@Component`, y Spring trae tres especializaciones según el papel:

```java
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Repository;
import org.springframework.stereotype.Service;
import org.springframework.web.bind.annotation.RestController;

// Anotación genérica: vale para cualquier pieza técnica
@Component
public class CacheLocal
{
    // ...
}

// Acceso a datos
@Repository
public class RepositorioProductos
{
    // ...
}

// Lógica de negocio
@Service
public class ProductosService
{
    // ...
}

// Entrada web: el que ya conoces
@RestController
public class ProductosController
{
    // ...
}
```

| Anotación | Para qué | Equivalente en el diseño |
|-----------|----------|--------------------------|
| **`@Component`** | Pieza técnica genérica | Utilidades, conversores, cachés |
| **`@Service`** | Lógica de negocio | Reglas, validaciones, coordinación |
| **`@Repository`** | Acceso a datos | Repositorios y DAO |
| **`@Controller` / `@RestController`** | Entrada web | Endpoints de la API |

Las cuatro registran la clase como bean; la distinción es de semántica (y de qué autoconfiguración se aplica: a `@Repository` Spring le añade, por ejemplo, la traducción de errores de persistencia).

> ⚠️ **Advertencia:** si la clase no lleva ninguna de las cuatro, el contenedor no la ve: al inyectarla, el error será "no qualifying bean of type". Es el fallo número uno de quien empieza con Spring.

## 16.5. Configurar beans: @Configuration y @Bean

A veces el objeto no lo escribes tú: lo trae una librería, o necesitas construirlo con lógica. Para esos casos está `@Configuration` con `@Bean` en sus métodos:

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class ConfiguracionAplicacion
{
    @Bean
    public ObjectMapper objectMapper()
    {
        return new ObjectMapper()
                .configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
    }

    @Bean
    public RepositorioProductos repositorioProductos()
    {
        return new RepositorioProductosFichero("data/productos.json");
    }
}
```

- **`@Component` y familia** van sobre clases que tú escribes: Spring las instancia solo.
- **`@Bean`** va sobre métodos de una clase `@Configuration`: el método devuelve el objeto y Spring lo registra.
- **El objeto devuelto se gestiona igual que cualquier otro**: se puede inyectar en cualquier sitio.

📌 **Ejemplo real:** la configuración de un cliente HTTP o de un mapeador de JSON suele declararse así: la librería no trae anotaciones de Spring, así que tú le dices cómo construirlo y él se encarga de repartirlo.

## 16.6. Inyectar: el constructor manda

Hay tres formas de recibir una dependencia, y una sola es la recomendada: el constructor.

```java
// ✅ BUENO: inyección por constructor, la forma recomendada
@Service
public class ProductosService
{
    private final RepositorioProductos repositorio;

    public ProductosService(RepositorioProductos repositorio)
    {
        this.repositorio = repositorio;
    }
}
```

```java
// ⚠️ Aceptado pero no recomendado: inyección por campo
@Service
public class ProductosService
{
    @Autowired
    private RepositorioProductos repositorio;
}
```

Por qué el constructor gana:

- **El objeto nace completo**: no hay un instante en el que falte una dependencia.
- **Los campos pueden ser `final`**: inmutabilidad de regalo.
- **Se prueba a mano**: en un test, `new ProductosService(repositorioFalso)` no necesita contenedor.
- **Con un solo constructor, `@Autowired` sobra**: Spring lo infiere; se reserva `@Autowired` para cuando hay varios constructores y hay que decirle cuál usar.

> 📝 **Nota:** la inyección por setter existe (`@Autowired` sobre un método), pero deja el objeto a medias entre la creación y el setter. Solo tiene sentido para dependencias opcionales que cambian después.

📌 **Ejemplo real:** en la DI de .NET que ya conoces, el constructor con parámetros es también la forma canónica (`services.AddScoped<IRepo, Repo>()` al registrar y el constructor al consumir); Spring funciona con el mismo patrón, con `@Service` en lugar del registro manual.

## 16.7. Scopes: singleton y prototype

El scope decide cuántas instancias existen de cada bean. En aplicaciones web hay cuatro, pero dos son los que usas:

| Scope | Instancias | Uso típico |
|-------|-----------|------------|
| **`singleton`** | Una sola para toda la aplicación | El 99% de los beans: servicios, repositorios |
| **`prototype`** | Una nueva cada vez que se pide | Objetos con estado propio que no se comparten |
| **`request`** | Una por petición HTTP | Contextos de una sola llamada |
| **`session`** | Una por sesión de usuario | Estado del usuario en servidor |

```java
@Component
@Scope("prototype")   // por defecto es singleton
public class ContadorPeticiones
{
    private int peticiones = 0;
    public void sumar() { peticiones++; }
    public int get() { return peticiones; }
}
```

La consecuencia práctica del singleton es importante: **el estado compartido es responsabilidad tuya**. Un `private int` en un bean singleton se comparte entre todas las peticiones, que es exactamente lo que provocaba la condición de carrera del punto 7.

> ⚠️ **Advertencia:** los beans singleton no deben guardar estado mutable de peticiones. Si necesitas acumular datos por llamada, el objeto vive en el scope `request` o se crea como `prototype`.

## 16.8. Valores de configuración con @Value

La configuración vive en `application.properties` y llega al código con `@Value`:

```properties
# application.properties
api.titulo=API de Productos
api.version=1.0
carpeta.datos=data
```

```java
@RestController
public class InfoController
{
    @Value("${api.titulo}")
    private String titulo;

    @Value("${api.version}")
    private String version;

    @Value("${carpeta.datos:data}")
    private String carpeta;   // con valor por defecto si no existe la clave

    @GetMapping("/info")
    public Map<String, String> info()
    {
        return Map.of("titulo", titulo, "version", version, "carpeta", carpeta);
    }
}
```

- **`${clave}`** lee del fichero de configuración.
- **`${clave:valor}`** aporta un valor por defecto si la clave no está.
- **Los secretos no van aquí**: contraseñas y tokens se pasan por variable de entorno, que tiene prioridad sobre el fichero.

📌 **Ejemplo real:** el puerto del servicio, la URL de la base de datos y la clave de un API externa viven todos en configuración; cambiar de entorno es cambiar de fichero, no de código.

## 16.9. DI en los tests

La inyección también se aprovecha en los tests, donde el contenedor arranca solo para la prueba:

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class ProductosServiceTest
{
    @Autowired
    private ProductosService servicio;   // el bean real, con sus dependencias

    @Test
    void listarDevuelveElCatalogo()
    {
        var todos = servicio.listar();
        org.junit.jupiter.api.Assertions.assertFalse(todos.isEmpty());
    }
}
```

Y para aislar la lógica, los tests unitarios se saltan el contenedor y construyen la clase a mano con dobles, como viste en el punto 9:

```java
@ExtendWith(MockitoExtension.class)
class ProductosServiceUnitTest
{
    @Mock
    private RepositorioProductos repositorio;

    @InjectMocks
    private ProductosService servicio;

    @Test
    void listarDevuelveLoQueTraigaElRepositorio()
    {
        when(repositorio.obtenerTodos()).thenReturn(List.of());
        org.junit.jupiter.api.Assertions.assertTrue(servicio.listar().isEmpty());
    }
}
```

La regla es: `@SpringBootTest` para comprobar que el conjunto encaja, tests unitarios con dobles para la lógica pura.

## 16.10. Buenas prácticas

- **Inyección por constructor siempre**: campos `final` y objetos nacidos completos.
- **`@Service` para negocio, `@Repository` para datos, `@Component` para el resto**: la anotación cuenta el papel de la clase.
- **Sin estado mutable en singletons**: lo compartido se protege o no se guarda.
- **Configuración fuera del código**: `@Value` con claves de `application.properties` y secretos por variable de entorno.
- **Un `@Bean` por pieza que no escribas tú**: las librerías externas se envuelven en `@Configuration`.
- **Pruebas ligeras primero**: dobles a mano; el contenedor completo solo cuando importe el ensamblaje.
- **Lee los errores de inyección con calma**: "no qualifying bean" casi siempre significa que falta la anotación.

## 16.11. Reto: las capas de FunkoApp

### 16.11.1. Contexto

FunkoApp tiene el controlador del punto anterior con la lógica dentro, y el equipo pide separar capas: controlador que solo recibe y responde, servicio con las reglas de negocio y repositorio con el almacenamiento, enlazados todos por Spring sin un solo `new` en el código.

### 16.11.2. Modelo de datos

El modelo es el record de cinco campos de siempre, compartido por las tres capas.

```java
public record Funko(long Id, String Nombre, String Categoria, double Precio, boolean Activo) { }
```

### 16.11.3. Almacenamiento

El repositorio guarda en memoria y el servicio aplica las reglas; el controlador solo delega:

```java
@Repository
public class RepositorioFunkos
{
    private final Map<Long, Funko> almacen = new ConcurrentHashMap<>();

    public List<Funko> obtenerTodos() { return List.copyOf(almacen.values()); }

    public void guardar(Funko funko) { almacen.put(funko.Id(), funko); }
}
```

```java
@Service
public class FunkosService
{
    private final RepositorioFunkos repositorio;

    public FunkosService(RepositorioFunkos repositorio)   // inyección por constructor
    {
        this.repositorio = repositorio;
    }

    public List<Funko> listar()
    {
        return repositorio.obtenerTodos();
    }

    public List<Funko> activos()
    {
        return repositorio.obtenerTodos().stream()
                           .filter(Funko::Activo)
                           .toList();
    }
}
```

### 16.11.4. Retos

1. **En papel primero:** dibuja en una hoja las tres capas y flechas de inyección; anota quién le da qué a quién y en qué momento del arranque
2. Crea `RepositorioFunkos` con `@Repository` y `FunkosService` con `@Service` y constructor, tal como en el apartado 16.11.3
3. Modifica el controlador para que reciba `FunkosService` por constructor y elimina el mapa interno que tenía
4. Arranca con `.\\gradlew.bat bootRun` y comprueba que el `GET /funkos` sigue respondiendo `200`: la lógica ha cambiado de sitio, no de comportamiento
5. Quita `@Repository` al repositorio y vuelve a arrancar; lee el mensaje de error de inyección y restaura la anotación
6. Añade una clave `api.titulo` a `application.properties` y devuélvela en una ruta `/info` con `@Value`
7. Escribe un test unitario con `@Mock` de repositorio para `FunkosService.activos()` y otro con `@SpringBootTest` que compruebe que el servicio se inyecta

**Puntos extra:**

- Declara en `@Configuration` un `ObjectMapper` con `@Bean` y úsalo en el servicio para serializar el catálogo
- Cambia el scope de un bean a `prototype` y observa con un log cómo se crean varias instancias

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **IoC** | El principio: en vez de crear tus dependencias, te las dan |
| **DI** | La técnica: la dependencia llega, normalmente por constructor |
| **Bean** | Objeto gestionado por el contenedor |
| **`@Component` / `@Service` / `@Repository`** | Registro de componentes según su papel |
| **`@Configuration` + `@Bean`** | Para objetos que no llevan anotaciones de Spring |
| **`@Autowired`** | Solo si hay varios constructores; el único basta |
| **Scopes** | `singleton` por defecto; `prototype` cuando cada llamada pide lo suyo |
| **`@Value`** | Configuración de `application.properties` dentro del código |

**¿Qué viene después?**

En el siguiente punto llega el momento de que los errores de negocio salgan de tus clases con el código de estado que corresponda, centralizados en un manejador global.
