- [24. Sistemas de caché con Redis](#24-sistemas-de-caché-con-redis)
  - [24.1. El problema de preguntar siempre lo mismo](#241-el-problema-de-preguntar-siempre-lo-mismo)
  - [24.2. Redis: memoria compartida con caducidad](#242-redis-memoria-compartida-con-caducidad)
  - [24.3. Configurar el proyecto](#243-configurar-el-proyecto)
  - [24.4. @EnableCaching y @Cacheable](#244-enablecaching-y-cacheable)
  - [24.5. Invalidar y actualizar: @CacheEvict y @CachePut](#245-invalidar-y-actualizar-cacheevict-y-cacheput)
  - [24.6. Desarrollo frente a producción](#246-desarrollo-frente-a-producción)
  - [24.7. Redis con Docker](#247-redis-con-docker)
  - [24.8. Leer los aciertos en los registros](#248-leer-los-aciertos-en-los-registros)
  - [24.9. Buenas prácticas](#249-buenas-prácticas)
  - [24.10. Reto: caché del catálogo de FunkoApp](#2410-reto-caché-del-catálogo-de-funkoapp)
    - [24.10.1. Contexto](#24101-contexto)
    - [24.10.2. Modelo de datos](#24102-modelo-de-datos)
    - [24.10.3. Almacenamiento](#24103-almacenamiento)
    - [24.10.4. Retos](#24104-retos)



# 24. Sistemas de caché con Redis

> 💡 **Punto de partida:** el informe de ventas se consulta veinte veces por minuto y cada vez recorre la misma tabla de la base de datos. Veinte veces el mismo trabajo para el mismo resultado. La caché guarda la respuesta la primera vez y la devuelve las restantes. En este punto montas una caché con Redis, el motor que usan las grandes aplicaciones para ir rápido.

En este punto aprenderás a habilitar la caché en Spring, a marcar los métodos que se cachean, a invalidar las entradas cuando los datos cambian, a separar el entorno de desarrollo del de producción y a leer los aciertos en los registros.

**Objetivos de aprendizaje:**

- Explicar qué es una caché y cuándo aporta
- Diferenciar la caché en memoria de Redis
- Configurar el proyecto con los starters de caché y Redis
- Habilitar la caché con `@EnableCaching` y marcar métodos con `@Cacheable`
- Invalidar entradas con `@CacheEvict` y actualizar con `@CachePut`
- Configurar TTL y tipos de caché por perfil
- Levantar Redis con Docker y leer los aciertos en el registro

📌 **Ejemplo real:** cuando abres Netflix, la portada llega en milisegundos aunque el motor de recomendaciones tarde segundos: los resultados ya calculados viven en caché y se sirven mientras el sistema real sigue trabajando.

## 24.1. El problema de preguntar siempre lo mismo

Muchas consultas se repiten: el catálogo, las categorías, la configuración. Cada repetición cuesta lo mismo que la primera: conexión, consulta, mapeo. La caché resuelve el ciclo:

1. **Primera vez**: no está; se consulta la fuente, se guarda y se devuelve.
2. **Las siguientes**: está; se devuelve sin tocar la fuente.

Y aparecen las dos preguntas que gobiernan todo el diseño: **cuánto tiempo vive** la copia (caducidad) y **qué pasa cuando el dato cambia** (invalidación).

## 24.2. Redis: memoria compartida con caducidad

Redis es un almacén en memoria que corre como servidor propio, con sus ventajas frente a una caché dentro de tu proceso:

| Aspecto | Caché en memoria (local) | Redis |
|---------|--------------------------|-------|
| **Persistencia** | Se pierde al reiniciar | Puede persistir |
| **Escalabilidad** | Una instancia por proceso | Compartido entre instancias |
| **Memoria** | Limitada por la JVM | Memoria dedicada |
| **Caducidad** | Básica | Flexible, por entrada |
| **Distribución** | No compartida | Compartida por toda la aplicación |
| **Monitoreo** | Limitado | Herramientas especializadas |

La caché local (el `simple` de Spring) vale para desarrollo y para una sola instancia; Redis es lo que usas cuando varias instancias del mismo servicio deben ver las mismas respuestas.

## 24.3. Configurar el proyecto

Dos starters: el de abstracción de caché y la implementación Redis:

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-webmvc")
    implementation("org.springframework.boot:spring-boot-starter-cache")

    // Redis como implementación de la caché
    implementation("org.springframework.boot:spring-boot-starter-data-redis")
}
```

> 📝 **Nota:** el starter de caché trae la abstracción (`@Cacheable` y compañía); el de Redis trae el cliente. Si cambiaras a Caffeine o a otro motor, solo cambiaría el segundo.

## 24.4. @EnableCaching y @Cacheable

La caché se activa con una sola anotación y se usa con otra. `@EnableCaching` va en la clase principal:

```java
import org.springframework.cache.annotation.EnableCaching;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
@EnableCaching   // sin esta línea, @Cacheable no hace nada
public class ProductosCacheApplication
{
    public static void main(String[] args)
    {
        SpringApplication.run(ProductosCacheApplication.class, args);
    }
}
```

Y `@Cacheable` marca el método cuyo resultado se guarda:

```java
import org.springframework.cache.annotation.Cacheable;

@Service
public class ProductosService
{
    private final ProductoRepository repositorio;

    public ProductosService(ProductoRepository repositorio)
    {
        this.repositorio = repositorio;
    }

    @Cacheable("productos")
    public List<Producto> findAll()
    {
        // Esta línea solo se ejecuta cuando la caché no tiene el resultado
        return repositorio.findAll();
    }

    @Cacheable(key = "#id", value = "productos")
    public Producto findById(long id)
    {
        return repositorio.findById(id)
                .orElseThrow(() -> new IllegalArgumentException("No existe " + id));
    }
}
```

El funcionamiento es exactamente el del esquema:

```mermaid
graph LR
    S[Servicio] -->|1. Pregunta| C{¿En caché?}
    C -->|Sí| R[Devuelve la copia]
    C -->|No| B[Consulta la base de datos]
    B -->|2. Guarda| C
    B --> R
    style S fill:#2196F3,color:#fff
    style C fill:#FF9800,color:#fff
    style R fill:#4CAF50,color:#fff
    style B fill:#607D8B,color:#fff
```

- **`value`** es el nombre de la caché (una sección por tipo de dato).
- **`key`** es la clave; por defecto, el primer parámetro del método.
- **Si el método lanza excepción, no se cachea nada**: la caché solo guarda resultados.

## 24.5. Invalidar y actualizar: @CacheEvict y @CachePut

Un dato cacheado que cambia en la base se vuelve mentira. Hay dos formas de mantenerlo vivo:

```java
import org.springframework.cache.annotation.CacheEvict;
import org.springframework.cache.annotation.CachePut;

@Service
public class ProductosService
{
    // Borra la entrada cuando se elimina un producto
    @CacheEvict(key = "#id", value = "productos")
    public void delete(long id)
    {
        repositorio.deleteById(id);
    }

    // Borra toda la caché de productos: útil tras un alta masiva
    @CacheEvict(value = "productos", allEntries = true)
    public void recargarCatalogo()
    {
        repositorio.deleteAll();
    }

    // Actualiza la entrada con el nuevo valor, sin borrar
    @CachePut(key = "#producto.id", value = "productos")
    public Producto update(Producto producto)
    {
        return repositorio.save(producto);
    }
}
```

| Anotación | Efecto | Cuándo |
|-----------|--------|--------|
| **`@Cacheable`** | Lee de caché o calcula y guarda | Consultas |
| **`@CacheEvict`** | Borra entradas (`key` o `allEntries`) | Bajas y recargas |
| **`@CachePut`** | Ejecuta el método y actualiza la entrada | Actualizaciones |

> ⚠️ **Advertencia:** olvidar el `@CacheEvict` es el bug clásico de la caché: el cliente ve datos viejos y nadie sabe por qué. Si una operación modifica un tipo de dato, esa operación debe limpiar su caché.

## 24.6. Desarrollo frente a producción

La caché se configura por perfiles, como todo lo demás del punto 19:

```properties
# application-dev.properties: caché simple, en memoria, sin instalar nada
spring.cache.type=simple
logging.level.org.springframework.cache=DEBUG
```

```properties
# application-prod.properties: Redis con caducidad
spring.cache.type=redis
spring.data.redis.host=${REDIS_HOST:localhost}
spring.data.redis.port=${REDIS_PORT:6379}
spring.data.redis.password=${REDIS_PASSWORD:}
spring.cache.cache-names=productos,categorias
spring.cache.redis.time-to-live=10m
```

- **`spring.cache.type`** elige el motor: `simple` (memoria) o `redis`.
- **`spring.cache.redis.time-to-live`** fija la caducidad de todas las entradas; en la configuración avanzada se puede dar un TTL distinto por caché con un `CacheManager` propio.
- **Las variables de entorno** con valor por defecto permiten que el mismo fichero funcione en todos los sitios.

## 24.7. Redis con Docker

Para desarrollo, un contenedor basta:

```yaml
services:
  redis-db:
    container_name: productos_redis
    image: redis:7-alpine
    restart: always
    command: redis-server --requirepass ${REDIS_PASSWORD}
    ports:
      - "${REDIS_PORT}:6379"
    networks:
      - productos-network

networks:
  productos-network:
    driver: bridge
```

```bash
# Arrancar Redis y la aplicación con el perfil de producción
docker compose up -d
.\gradlew.bat bootRun --args="--spring.profiles.active=prod"
```

En producción se añade persistencia (`--appendonly yes`) y un volumen para que los datos sobrevivan a los reinicios del contenedor. Redis Commander, una interfaz web para mirar las claves, se levanta como otro contenedor apuntando al mismo servidor.

## 24.8. Leer los aciertos en los registros

La caché se confirma mirando los registros. Con el nivel `DEBUG` del paquete `org.springframework.cache`:

```
DEBUG o.s.cache.interceptor.CacheInterceptor - Cache miss: key 'productos' for cache(s) [productos]
DEBUG o.s.cache.interceptor.CacheInterceptor - Cache hit: key 'productos' for cache(s) [productos]
```

- **`Cache miss`**: no estaba; se fue a la base de datos.
- **`Cache hit`**: estaba; ni una consulta.

La prueba de rendimiento es la misma idea: dos llamadas seguidas al mismo método, y en la segunda el método no debe ejecutarse (se comprueba con un registro o con un `verify` de Mockito en los tests).

📌 **Ejemplo real:** el panel de monitorización de cualquier servicio muestra la tasa de aciertos de la caché; por encima del 90% el sistema respira, por debajo conviene revisar qué se cachea y cuánto dura.

## 24.9. Buenas prácticas

- **`@EnableCaching` en la clase principal**: sin él, las anotaciones son decoración.
- **Una caché por tipo de dato**: `productos`, `categorias`; nada de una caché genérica para todo.
- **Invalida en la misma operación que modifica**: `@CacheEvict` junto al `save` o al `delete`.
- **Caducidad corta en datos que cambian**: TTL por caché, con el `CacheManager` de la configuración avanzada.
- **`DEBUG` solo en desarrollo**: los registros de caché no van a producción.
- **No caches lo que no se repite**: cada entrada tiene un coste de memoria y de invalidación.
- **Prueba los dos caminos**: primera llamada (miss) y segunda (hit), con el método comprobado.

## 24.10. Reto: caché del catálogo de FunkoApp

### 24.10.1. Contexto

El catálogo de FunkoApp se consulta en cada visita y cada consulta recorre la base de datos. El encargo: caché sobre el listado y sobre la búsqueda por id, invalidación en altas y bajas, configuración por perfiles (memoria en dev, Redis en prod) y evidencia de los aciertos en los registros.

### 24.10.2. Modelo de datos

El modelo es la entidad del punto 22, que sigue siendo lo que se guarda y lo que se cachea.

```java
@Entity
@Table(name = "funkos")
public class Funko
{
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String nombre;

    @Column(nullable = false)
    private String categoria;

    @Column(nullable = false)
    private double precio;

    // Constructores, getters y setters...
}
```

### 24.10.3. Almacenamiento

El servicio es quien cachea; el repositorio no se entera:

```java
@Service
public class FunkosService
{
    private final FunkoRepository repositorio;

    public FunkosService(FunkoRepository repositorio)
    {
        this.repositorio = repositorio;
    }

    @Cacheable("funkos")
    public List<Funko> findAll()
    {
        return repositorio.findAll();
    }

    @CacheEvict(value = "funkos", allEntries = true)
    public Funko alta(Funko funko)
    {
        return repositorio.save(funko);
    }
}
```

```properties
# application-dev.properties
spring.cache.type=simple
logging.level.org.springframework.cache=DEBUG
```

### 24.10.4. Retos

1. **En papel primero:** dibuja en una hoja el ciclo miss → guardar → hit del apartado 24.4 y anota en qué línea de tu servicio se ejecuta cada cosa
2. Añade `starter-cache` y `starter-data-redis` al `build.gradle.kts` y comprueba el grafo con `.\\gradlew.bat dependencies`
3. Pone `@EnableCaching` en la clase principal y marca `findAll()` con `@Cacheable("funkos")`
4. Añade `@CacheEvict(allEntries = true)` al alta y a la baja, y comprueba que la entrada se limpia
5. Arranca en dev con el nivel `DEBUG` de caché y haz dos peticiones seguidas al listado: la primera debe mostrar `Cache miss` y la segunda `Cache hit`
6. Levanta Redis con Docker, arranca con `--spring.profiles.active=prod` y repite la prueba contra Redis
7. Escribe un test con `@MockitoBean` del repositorio que llame dos veces a `findAll()` y verifique con `verify(repositorio, times(1))` que la base solo se tocó una vez

**Puntos extra:**

- Configura un `CacheManager` con TTL distinto por caché: 24 horas para categorías, 10 minutos para el catálogo
- Añade un `@Cacheable` con `condition = "#precio > 100"` que solo cachee los productos caros

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Caché** | Copia reutilizable que evita repetir el mismo cálculo |
| **Redis** | Servidor en memoria compartido entre instancias |
| **`starter-cache` + `starter-data-redis`** | Abstracción e implementación por separado |
| **`@EnableCaching`** | El interruptor; sin él, nada cachea |
| **`@Cacheable`** | Lee o calcula y guarda, con `value` y `key` |
| **`@CacheEvict` / `@CachePut`** | Invalidan o actualizan cuando el dato cambia |
| **Perfiles** | `simple` en desarrollo, `redis` con TTL en producción |
| **Hit / miss** | El registro que confirma si la caché funciona |

**¿Qué viene después?**

En el siguiente punto llega la integridad: cómo asegurar que una operación de varios pasos se confirma entera o se deshace entera, y cómo resolver la competencia entre dos usuarios que tocan el mismo dato.
