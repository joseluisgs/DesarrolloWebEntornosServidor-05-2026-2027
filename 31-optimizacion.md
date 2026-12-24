- [31. Optimización de servicios](#31-optimizaci%C3%B3n-de-servicios)
  - [31.1. Dónde se va el rendimiento](#311-d%C3%B3nde-se-va-el-rendimiento)
  - [31.2. Paginación: nunca un findAll() sin red](#312-paginaci%C3%B3n-nunca-un-findall-sin-red)
  - [31.3. Compresión de respuestas](#313-compresi%C3%B3n-de-respuestas)
  - [31.4. Caché y carga de datos: lo que ya tienes](#314-cach%C3%A9-y-carga-de-datos-lo-que-ya-tienes)
  - [31.5. Rate limiting: cuántas peticiones aguanta](#315-rate-limiting-cu%C3%A1ntas-peticiones-aguanta)
  - [31.6. Resiliencia: reintentos y cortacircuitos](#316-resiliencia-reintentos-y-cortacircuitos)
  - [31.7. Salud y métricas con Actuator](#317-salud-y-m%C3%A9tricas-con-actuator)
  - [31.8. Buenas prácticas](#318-buenas-pr%C3%A1cticas)
  - [31.9. Reto: optimiza tu FunkoApp](#319-reto-optimiza-tu-funkoapp)
    - [31.9.1. Contexto](#3191-contexto)
    - [31.9.2. Modelo de datos](#3192-modelo-de-datos)
    - [31.9.3. Almacenamiento](#3193-almacenamiento)
    - [31.9.4. Retos](#3194-retos)



# 31. Optimización de servicios

> 💡 **Punto de partida:** tu API funciona perfecta en clase con cuatro usuarios, y el primer día con cuatrocientos el servidor tarda tres segundos en responder. Nada se ha roto: el código es el mismo, solo que las malas decisiones de diseño se cobran su precio con el volumen. En este punto aprendes a detectar dónde se va el rendimiento y a aplicar las palancas que lo devuelven.

En este punto aprenderás a paginar para no traer de más, a comprimir respuestas, a limitar las peticiones por cliente, a resistir fallos con reintentos y cortacircuitos, y a medir la salud del servicio con Actuator.

**Objetivos de aprendizaje:**

- Identificar las cuatro áreas donde se pierde rendimiento
- Paginar con `Pageable`, `Page` y una respuesta simplificada
- Activar la compresión de respuestas en configuración
- Explicar el algoritmo de token bucket y limitar peticiones con un filtro
- Conocer los patrones de resiliencia: reintento, cortacircuitos y tiempo de espera
- Exponer la salud del servicio con Actuator

📌 **Ejemplo real:** cuando Instagram limita las peticiones de su API a un número por hora por token, no está castigando a nadie: está asegurando que todos los consumidores sigan recibiendo respuesta. Ese límite es el rate limiting.

## 31.1. Dónde se va el rendimiento

Antes de optimizar, conviene saber dónde mirar. Las cuatro áreas donde se pierde rendimiento, de la más común a la menos:

| Área | Síntoma | Palanca |
|------|---------|---------|
| **Consultas a la base de datos** | El SQL tarda o se ejecuta de más | Paginación, índices, eager/lazy |
| **Trabajo repetido** | La misma consulta mil veces por minuto | Caché (punto 24) |
| **Respuestas gordas** | El cuerpo pesa más de lo necesario | Compresión, proyección de campos |
| **Sobrecarga del servidor** | Peticiones que el servicio no puede atender | Rate limiting, resiliencia |

Y una regla que lo resume: **mide antes de optimizar**. Un cambio de rendimiento sin número delante y después es una opinión, no una mejora.

## 31.2. Paginación: nunca un findAll() sin red

El error más caro de un listado es traer la tabla entera para pintar diez filas. Spring Data lo resuelve con `Pageable`:

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
}
```

```java
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;

@RestController
@RequestMapping("/productos")
public class ProductosPaginadosController
{
    private final ProductoRepository repositorio;

    public ProductosPaginadosController(ProductoRepository repositorio)
    {
        this.repositorio = repositorio;
    }

    @GetMapping
    public Page<Producto> listar(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size,
            @RequestParam(defaultValue = "id") String sortBy,
            @RequestParam(defaultValue = "asc") String direction)
    {
        Sort orden = "desc".equalsIgnoreCase(direction)
                ? Sort.by(sortBy).descending()
                : Sort.by(sortBy).ascending();

        Pageable pageable = PageRequest.of(page, size, orden);
        return repositorio.findAll(pageable);
    }
}
```

`Pageable` lleva el número de página, el tamaño y el orden; el repositorio se traduce eso en `LIMIT` y `OFFSET`. La respuesta de Spring incluye la página y las totales:

```json
{
  "content": [ ... diez productos ... ],
  "totalElements": 247,
  "totalPages": 25,
  "number": 0,
  "size": 10
}
```

Y como esa forma es ruidosa para el cliente, se envuelve en un DTO simplificado, con el patrón `PageResponse` del material:

```java
public record PageResponse<T>(
        List<T> content,
        int totalPages,
        long totalElements,
        int pageNumber,
        int pageSize,
        boolean last)
{
    public static <T> PageResponse<T> of(Page<T> page)
    {
        return new PageResponse<>(page.getContent(), page.getTotalPages(),
                page.getTotalElements(), page.getNumber(), page.getSize(), page.isLast());
    }
}
```

> ⚠️ **Advertencia:** `findAll()` sin paginación en un catálogo de producción es la consulta más cara que puedes escribir: la memoria del servidor crece con la tabla, no con la pantalla.

📌 **Ejemplo real:** cualquier listado de un panel de administración (clientes, pedidos, incidencias) muestra 20 filas y un selector de páginas; el servidor solo calcula esas 20.

## 31.3. Compresión de respuestas

Las respuestas viajan comprimidas sin tocar el código: solo configuración.

```properties
# application.properties
server.compression.enabled=true
server.compression.mime-types=application/json,application/xml,text/html,text/plain
server.compression.min-response-size=1024
```

- **`enabled`** activa la compresión gzip en el servidor.
- **`mime-types`** decide qué tipos se comprimen; el JSON es el que más gana.
- **`min-response-size`** no comprime por debajo de ese tamaño: comprimir un chicho cuesta más que enviarlo.

La comprobación se hace con la cabecera de la petición:

```bash
curl -H "Accept-Encoding: gzip" -I http://localhost:5170/productos
# Respuesta: Content-Encoding: gzip
```

## 31.4. Caché y carga de datos: lo que ya tienes

Dos de las palancas ya las cubriste, y este punto las conecta:

- **Caché** (punto 24): `@Cacheable` sobre lo que se consulta muchas veces, con Redis de cara a producción.
- **Carga de datos** (punto 22): `FetchType.LAZY` por defecto, `JOIN FETCH` contra el problema N+1.

El orden de ataque recomendado: primero la paginación (cambia el tamaño de lo que viaja), después la caché (evita repetir trabajo) y por último la compresión (reduce el peso de lo que sale). Los tres se pueden aplicar sin reescribir la lógica de negocio.

## 31.5. Rate limiting: cuántas peticiones aguanta

El límite de peticiones protege al servicio de picos y abusos. El algoritmo clásico es el de cubo de fichas (*token bucket*): cada cliente tiene un cubo que se rellena a ritmo constante y cada petición cuesta una ficha; sin fichas, la petición se rechaza.

La implementación más simple, con un filtro y sin dependencias:

```java
@Component
@Order(1)
public class RateLimitingFilter extends OncePerRequestFilter
{
    private static final int MAXIMO = 60;            // peticiones permitidas
    private static final long VENTANA_MS = 60_000;   // por minuto

    private final Map<String, Deque<Long>> ventanas = new ConcurrentHashMap<>();

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException
    {
        String cliente = request.getRemoteAddr();
        long ahora = System.currentTimeMillis();

        Deque<Long> tiempos = ventanas.computeIfAbsent(cliente, k -> new ArrayDeque<>());
        synchronized (tiempos)
        {
            // Fuera de la ventana: se olvidan
            while (!tiempos.isEmpty() && ahora - tiempos.peekFirst() > VENTANA_MS)
            {
                tiempos.removeFirst();
            }

            if (tiempos.size() >= MAXIMO)
            {
                response.setStatus(429);
                response.getWriter().write("{\"error\":\"Demasiadas peticiones\"}");
                return;   // sin pasar al resto de la cadena
            }
            tiempos.addLast(ahora);
        }

        filterChain.doFilter(request, response);
    }
}
```

La respuesta `429 Too Many Requests` es el código para "límite alcanzado", y con la cabecera `Retry-After` se puede decir cuándo volver a intentarlo. En proyectos con varios servicios, este filtro se sustituye por librerías especializadas como Bucket4j o el limitador de Resilience4j, con el mismo contrato.

> 📝 **Nota:** el material de la UD02 lo resolvía con un middleware y las cabeceras `RateLimit-*`; en la JVM el mecanismo es el mismo: un filtro que cuenta y decide antes de dejar pasar.

## 31.6. Resiliencia: reintentos y cortacircuitos

Cuando un servicio depende de otro (un pago, un tercero), los tres patrones de resiliencia evitan el efecto dominó:

| Patrón | Qué hace | Cuándo |
|--------|----------|--------|
| **Reintento** | Repite la petición un número limitado de fallos transitorios | Caída momentánea de red |
| **Cortacircuitos** | Si los fallos se acumulan, deja de llamar durante un tiempo | El tercero está caído de verdad |
| **Tiempo de espera** | Corta la petición si no responde en el plazo | Respuestas lentas que acumulan hilos |

La idea del cortacircuitos es la de un interruptor: cerrado (todo normal), abierto (los fallos cortan el paso y se falla rápido) y medio abierto (se prueba de vez en cuando si el tercero ya responde). En JVM estas políticas se implementan con Resilience4j, que añade las anotaciones y las métricas sobre tus métodos.

📌 **Ejemplo real:** cuando el banco de un comercio falla, el carrito sigue mostrando productos: las llamadas se cortan rápido y se reintentan más tarde, en vez de acumular peticiones muertas.

## 31.7. Salud y métricas con Actuator

Lo que no se mide no se optimiza, y Spring Boot trae sus endpoints de producción con un starter:

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-actuator")
}
```

```properties
# application.properties
management.endpoints.web.exposure.include=health,info,metrics
```

Por defecto solo el de salud está expuesto; el `include` añade los que quieras. La respuesta del de salud:

```bash
curl http://localhost:5170/actuator/health
```

```json
{
  "status": "UP",
  "components": {
    "db": { "status": "UP" },
    "diskSpace": { "status": "UP" }
  }
}
```

- **`status: UP`** significa que la aplicación y sus dependencias responden.
- **`DOWN`** en un componente (la base de datos, por ejemplo) es la señal de alarma que escucha el monitorización.
- **`metrics`** expone tiempos, conteos y uso de memoria para ver dónde se va el tiempo.

> ⚠️ **Advertencia:** en producción, los endpoints de actuator llevan información sensible; expón solo los necesarios y protégelos con las reglas del punto 27.

## 31.8. Buenas prácticas

- **Mide antes y después**: sin número, no hay mejora, hay opinión.
- **Pagina todo listado** que pueda crecer; `findAll()` es para pruebas.
- **Comprime el JSON** y no comprimes por debajo de `min-response-size`.
- **Caché sobre lo que se repite**, invalidándolo cuando cambia (punto 24).
- **Rate limiting por cliente** con `429` y `Retry-After`, no un bloqueo global.
- **Reintentos con límite**: nunca infinitos; con cortacircuitos para el caso largo.
- **Salud expuesta** para que el orquestador sepa cuándo reiniciarte.

## 31.9. Reto: optimiza tu FunkoApp

### 31.9.1. Contexto

El catálogo de FunkoApp crece y las respuestas tardan. El encargo: paginar el listado, comprimir las respuestas, limitar las peticiones por cliente a 60 por minuto y exponer la salud del servicio con Actuator, midiendo antes y después.

### 31.9.2. Modelo de datos

El modelo es la entidad del punto 22, que ahora se pide por páginas:

```java
@Entity
@Table(name = "funkos")
public class Funko
{
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;

    private String categoria;

    private double precio;

    private boolean activo;

    // Constructores, getters y setters...
}
```

### 31.9.3. Almacenamiento

La configuración de los tres frentes:

```properties
# application.properties
server.compression.enabled=true
server.compression.mime-types=application/json
server.compression.min-response-size=1024

management.endpoints.web.exposure.include=health,metrics
```

```java
@RestController
@RequestMapping("/funkos")
public class FunkosPaginadosController
{
    private final FunkoRepository repositorio;

    public FunkosPaginadosController(FunkoRepository repositorio)
    {
        this.repositorio = repositorio;
    }

    @GetMapping
    public PageResponse<Funko> listar(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size)
    {
        return PageResponse.of(repositorio.findAll(PageRequest.of(page, size)));
    }
}
```

### 31.9.4. Retos

1. **En papel primero:** escribe en una hoja las cuatro áreas del apartado 31.1 y anota en cada una qué medirías antes de tocar nada
2. Pagina el listado con `Pageable` y comprueba con `curl` que la respuesta trae `totalElements` y `totalPages`
3. Envuelve el `Page` en un `PageResponse` y compara el tamaño del cuerpo antes y después
4. Activa la compresión y comprueba con `curl -I -H "Accept-Encoding: gzip"` la cabecera `Content-Encoding`
5. Implementa el filtro de rate limiting del apartado 31.5 y comprueba que la petición 61 dentro del minuto responde `429`
6. Añade Actuator, expón `health` y `metrics` y comprueba el JSON de salud con la base de datos arriba
7. Detén la base de datos (o apaga el servicio externo) y observa cómo el de salud pasa a `DOWN`

**Puntos extra:**

- Añade `Retry-After` con los segundos que faltan en la respuesta `429`
- Registra el tiempo de respuesta de cada petición con `System.nanoTime()` en un filtro y compara el antes y el después de paginar

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Áreas de rendimiento** | Consultas, trabajo repetido, peso de respuesta y sobrecarga |
| **`Pageable` / `Page`** | Paginación con `LIMIT` y `OFFSET` traducidos por Spring Data |
| **`PageResponse`** | La forma limpia de la página para el cliente |
| **Compresión** | `server.compression.*` sin tocar el código |
| **Token bucket** | El algoritmo detrás del límite de peticiones |
| **`429`** | El código de "límite alcanzado", con `Retry-After` |
| **Resiliencia** | Reintento, cortacircuitos y tiempo de espera |
| **Actuator** | `GET /actuator/health` con estado y componentes |

**¿Qué viene después?**

En el siguiente punto la API se explica sola: con springdoc, cada endpoint publica su documentación OpenAPI y su interfaz de pruebas.
