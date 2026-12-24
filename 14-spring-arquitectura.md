- [14. Arquitectura de Spring: Tomcat, filtros y pipeline](#14-arquitectura-de-spring-tomcat-filtros-y-pipeline)
  - [14.1. Qué ocurre entre el curl y tu controlador](#141-qué-ocurre-entre-el-curl-y-tu-controlador)
  - [14.2. El servidor embebido: Tomcat dentro del JAR](#142-el-servidor-embebido-tomcat-dentro-del-jar)
  - [14.3. El arranque: SpringApplication.run](#143-el-arranque-springapplicationrun)
  - [14.4. La cadena de peticiones](#144-la-cadena-de-peticiones)
  - [14.5. Filtros a mano con OncePerRequestFilter](#145-filtros-a-mano-con-onceperrequestfilter)
  - [14.6. El orden de los filtros](#146-el-orden-de-los-filtros)
  - [14.7. Del filtro al controlador](#147-del-filtro-al-controlador)
  - [14.8. Buenas prácticas](#148-buenas-prácticas)
  - [14.9. Reto: el pipeline de FunkoApp](#149-reto-el-pipeline-de-funkoapp)
    - [14.9.1. Contexto](#1491-contexto)
    - [14.9.2. Modelo de datos](#1492-modelo-de-datos)
    - [14.9.3. Almacenamiento](#1493-almacenamiento)
    - [14.9.4. Retos](#1494-retos)



# 14. Arquitectura de Spring: Tomcat, filtros y pipeline

> 💡 **Punto de partida:** haces una petición a tu API y en la consola solo ves `Started ProductosApplication`. ¿Qué pasó desde que pulsaste Enter hasta que el controlador devolvió el JSON? Entre medias hay un servidor, una cadena de filtros y un despachador. En este punto abres ese motor para entender dónde viven los problemas que después no sabes de dónde salen.

En este punto aprenderás qué hace Tomcat embebido dentro de tu JAR, cómo arranca Spring con `SpringApplication.run`, cómo recorre la petición la cadena de filtros y cómo escribir un filtro propio con `OncePerRequestFilter`.

**Objetivos de aprendizaje:**

- Explicar qué es el servidor embebido y por qué viaja en el JAR
- Describir el arranque de una aplicación Spring Boot paso a paso
- Reconstruir el recorrido de una petición desde el puerto hasta el controlador
- Escribir un filtro propio con `OncePerRequestFilter`
- Fijar el orden de los filtros con `@Order`
- Saber qué papel juega el despachador en la cadena

📌 **Ejemplo real:** cuando un error de tu API sale a la vez en diez máquinas distintas, el equipo reconstruye el recorrido de la petición: entró por el puerto, pasó por tres filtros, llegó al despachador y cayó en el controlador. Conocer esa ruta es lo que permite encontrar el fallo en minutos.

## 14.1. Qué ocurre entre el curl y tu controlador

Tu comando parece simple:

```bash
curl http://localhost:5165/productos
```

Pero antes de que tu método `findAll()` se ejecute, la petición ha pasado por una cadena de piezas, cada una con su responsabilidad:

```mermaid
graph LR
    C[curl / cliente] --> T[Tomcat, puerto 5165]
    T --> F[Cadena de filtros]
    F --> D[DispatcherServlet]
    D --> M[HandlerMapping]
    M --> K[ProductosController.findAll()]
    K --> J[JSON con Jackson]
    J --> C
    style C fill:#2196F3,color:#fff
    style T fill:#FF9800,color:#fff
    style F fill:#9C27B0,color:#fff
    style D fill:#4CAF50,color:#fff
    style M fill:#607D8B,color:#fff
    style K fill:#2196F3,color:#fff
    style J fill:#607D8B,color:#fff
```

Cada peldaño se ocupa de algo distinto: el servidor de escuchar y aceptar, los filtros de interceptar y transformar, el despachador de buscar quién responde y el controlador de hacer el trabajo de verdad. Si entiendes esta ruta, sabes dónde mirar cuando algo falla.

## 14.2. El servidor embebido: Tomcat dentro del JAR

Tradición: instalabas un servidor web (Tomcat, JBoss), copiabas un WAR dentro y lo arrancabas. Spring Boot invierte el esquema: **el servidor viaja dentro de tu JAR**.

- El proyecto añade el starter web, y Gradle empaqueta Tomcat en la dependencia de ejecución.
- Al ejecutar el JAR, tu `main()` arranca Spring y Spring arranca Tomcat en el puerto de `application.properties`.
- No hay servidor externo que configurar, y la misma línea de comando funciona en tu máquina y en la nube.

En la consola del ejemplo del punto anterior se veía exactamente esto:

```
Tomcat initialized with port 5165 (http)
Tomcat started on port 5165 (http) with context path '/'
Started ProductosServicioApplication in 1.208 seconds
```

> 📝 **Nota:** el servidor sigue siendo un servidor de verdad: acepta conexiones TCP, lee las cabeceras HTTP y maneja los hilos de entrada. Lo único que cambia es quién lo arranca: tu proceso, no un servicio del sistema.

📌 **Ejemplo real:** los contenedores Docker de las APIs modernas casi nunca llevan Tomcat instalado: el JAR lleva su Tomcat dentro y el contenedor solo necesita un runtime de Java.

## 14.3. El arranque: SpringApplication.run

Cuando lanzas la aplicación, ocurre una secuencia fija que conviene tener clara:

```mermaid
graph TD
    M[main: SpringApplication.run] --> C[Configura el contexto]
    C --> S[Escanea el paquete raíz con @ComponentScan]
    S --> A[Activa la autoconfiguración]
    A --> B[Crea y enlaza los beans en el contenedor]
    B --> T[Arranca Tomcat en el puerto configurado]
    T --> L[Started ProductosApplication]
    style M fill:#2196F3,color:#fff
    style C fill:#4CAF50,color:#fff
    style S fill:#4CAF50,color:#fff
    style A fill:#4CAF50,color:#fff
    style B fill:#FF9800,color:#fff
    style T fill:#9C27B0,color:#fff
    style L fill:#607D8B,color:#fff
```

Los puntos que merecen atención:

- **`@SpringBootApplication`** es la suma de `@Configuration`, `@EnableAutoConfiguration` y `@ComponentScan`: configura, deduce y escanea.
- **El escaneo empieza en el paquete de la clase principal**: todo lo que esté debajo se registra como bean; lo que quede fuera, no.
- **La autoconfiguración mira qué starters hay**: si está el starter web, monta MVC, el convertidor JSON y Tomcat sin que pidas nada.
- **El arranque es rápido**: el ejemplo de la UD arranca en unos segundos; si se alarga, suele ser por algo que la autoconfiguración está intentando resolver (un disco, una base de datos).

> ⚠️ **Advertencia:** el error clásico de arranque es que un componente no se registra porque está en un paquete fuera del escaneo. La consola lo avisa con algo de "no qualifying bean", y la solución es mover la clase principal al paquete raíz.

## 14.4. La cadena de peticiones

Una vez arrancado, cada petición recorre la misma ruta, en este orden:

1. **Tomcat** acepta la conexión en el puerto y construye el objeto de petición HTTP.
2. **La cadena de filtros** recorre cada filtro en orden; cada uno puede mirar, modificar o cortar la petición.
3. **`DispatcherServlet`**, el despachador de Spring MVC, recibe la petición que salga de los filtros.
4. **El despachador pregunta** con qué ruta y método se registró qué controlador.
5. **Se ejecuta el método** del controlador y se devuelve el resultado.
6. **El convertidor de JSON** serializa la respuesta y Tomcat la escribe en el socket.

Si el fallo está antes del punto 3, no lo verá ningún controlador: por eso un filtro mal escrito puede tumbar toda la aplicación sin que aparezca en tu código de negocio.

📌 **Ejemplo real:** el registro de acceso de cualquier servidor (quién pidió, a qué hora, cuánto tardó) se implementa como un filtro: se ejecuta en todos los caminos, incluso en los que acaban en error.

## 14.5. Filtros a mano con OncePerRequestFilter

Un filtro de servlet intercepta cada petición antes y después del controlador. La forma cómoda de escribirlo en Spring es extender `OncePerRequestFilter`, que garantiza que el filtro se ejecute una sola vez por petición, aunque la aplicación realice redirecciones internas.

```java
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

@Component
public class RegistroPeticionesFilter extends OncePerRequestFilter
{
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException
    {
        long inicio = System.nanoTime();

        // Dejamos pasar la petición al resto de la cadena
        filterChain.doFilter(request, response);

        long duracionMs = (System.nanoTime() - inicio) / 1_000_000;
        logger.info("{} {} -> {} ({} ms)",
                request.getMethod(),
                request.getRequestURI(),
                response.getStatus(),
                duracionMs);
    }
}
```

Las piezas del filtro:

- **`doFilterInternal`** es el método a rellenar: recibe la petición, la respuesta y la cadena siguiente.
- **`filterChain.doFilter(...)`** entrega la petición al siguiente filtro o al despachador; si no lo llamas, la petición se corta ahí.
- **`logger`** lo aporta `OncePerRequestFilter` (es un `Log` de SLF4J), así que no hace falta declararlo.
- **Antes de `doFilter`** preparas lo que necesites (cabeceras, contexto); **después** mides o transformas la respuesta.

> 💡 **Consejo:** el patrón "mido, dejo pasar y registro" es el 90% de los filtros de negocio: tiempos de respuesta, identificadores de trazado y cabeceras de auditoría.

## 14.6. El orden de los filtros

Si hay varios filtros, el orden importa: un filtro que corre antes puede rechazar algo que otro procesaría después. El orden se fija con `@Order` sobre la clase, de menor a mayor:

```java
@Component
@Order(1)   // Primero: auditar todo lo que entra
public class AuditoriaFilter extends OncePerRequestFilter
{
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException
    {
        logger.info("Entrada: {} {}", request.getMethod(), request.getRequestURI());
        filterChain.doFilter(request, response);
    }
}

@Component
@Order(2)   // Después: medir el tiempo con la auditoría ya hecha
public class TiempoRespuestaFilter extends OncePerRequestFilter
{
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException
    {
        long inicio = System.nanoTime();
        filterChain.doFilter(request, response);
        logger.info("Duración: {} ms", (System.nanoTime() - inicio) / 1_000_000);
    }
}
```

Con `@Order(1)` delante, la auditoría ve la entrada antes que la medición, y el orden queda explícito en el código.

> ⚠️ **Advertencia:** un filtro que olvida llamar a `filterChain.doFilter` deja la petición en seco: el cliente se queda esperando y no llega ningún error claro. Si una petición "no responde nunca", revisa primero los filtros.

## 14.7. Del filtro al controlador

Cuando la petición sale de la cadena de filtros, llega al `DispatcherServlet`, el corazón de Spring MVC. Su trabajo es mecánico:

- **Pregunta a qué controlador** corresponde la ruta y el método (`GET /productos` → `ProductosController.listar`).
- **Prepara los argumentos**: convierte la ruta en parámetros y el cuerpo JSON en objetos.
- **Invoca el método** y recoge el resultado.
- **Delega en el convertidor** para serializarlo y devolverlo por Tomcat.

Por eso las anotaciones de controlador que usas (`@GetMapping`, `@PathVariable`) no son más que anotaciones que el despachador lee para decidir. Si la ruta no coincide con ninguna, responde `404` sin llegar a ningún controlador; si coincide pero el método lanza una excepción, el manejador global del punto 17 se encarga.

📌 **Ejemplo real:** el despachador es como el conserje de un edificio: no hace el trabajo de las oficinas, pero sabe exactamente a cuál enviar cada visita y qué pasa si la oficina está cerrada.

## 14.8. Buenas prácticas

- **Un filtro con una responsabilidad**: auditoría, tiempos, cabeceras; no uno gigante que hace todo.
- **Llama siempre a `filterChain.doFilter`**, salvo que quieras cortar la petición a propósito.
- **`@Order` explícito** en cuanto haya más de un filtro.
- **Registra en el filtro lo que no puedes ver desde el controlador**: tiempos, cabeceras y peticiones rechazadas.
- **Mide antes de añadir filtros**: cada filtro suma tiempo a todas las peticiones.
- **Arranque limpio**: si la consola no llega a `Started`, el problema es de escaneo o de configuración, no del controlador.
- **Puerto en `application.properties`**: la configuración manda, no el código.

## 14.9. Reto: el pipeline de FunkoApp

### 14.9.1. Contexto

FunkoApp necesita saber cuánto tarda cada petición y quién la hace, sin tocar un solo controlador. El encargo es una pareja de filtros: uno que registre entrada y salida de cada llamada con su método y ruta, otro que mida los milisegundos, ambos en el orden correcto y sin romper ninguna respuesta.

### 14.9.2. Modelo de datos

El modelo es el record de cinco campos que ya viaja por la red desde el punto anterior.

```java
public record Funko(long Id, String Nombre, String Categoria, double Precio, boolean Activo) { }
```

### 14.9.3. Almacenamiento

No hay almacenamiento nuevo: los filtros se añaden al proyecto del punto 13 y rodean al controlador existente sin tocarlo.

```java
@Component
@Order(1)
public class AuditoriaFunkoFilter extends OncePerRequestFilter
{
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException
    {
        logger.info("Petición recibida: {} {}", request.getMethod(), request.getRequestURI());
        filterChain.doFilter(request, response);
        logger.info("Petición atendida con {}", response.getStatus());
    }
}
```

### 14.9.4. Retos

1. **En papel primero:** dibuja en una hoja el recorrido de un `GET /funkos` por el pipeline del apartado 14.1 y anota en qué punto entraría cada uno de tus dos filtros
2. Crea `AuditoriaFunkoFilter` con `OncePerRequestFilter` y `@Order(1)`, tal como en el apartado 14.9.3
3. Crea `TiempoRespuestaFunkoFilter` con `@Order(2)` que registre los milisegundos tras llamar a `filterChain.doFilter`
4. Arranca el servicio con `.\\gradlew.bat bootRun` y comprueba en la consola que el orden de los mensajes es siempre entrada, duración y respuesta
5. Pide `/funkos` con `Invoke-WebRequest` y verifica que la respuesta sigue siendo `200` con su JSON: los filtros no han cambiado el cuerpo
6. Comenta temporalmente la línea `filterChain.doFilter` del filtro de auditoría y comprueba que la petición se queda sin respuesta; vuelve a activarla
7. Añade un `@Order(3)` que devuelva `429` si se lanzan más de diez peticiones en el mismo segundo, y comprueba que su respuesta no pasa al despachador

**Puntos extra:**

- Registra en el filtro la cabecera `User-Agent` si existe
- Mide con `System.nanoTime()` el tiempo total y compáralo con el que tarda el `join` de un cliente con `CompletableFuture`

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Servidor embebido** | Tomcat viaja dentro del JAR y lo arranca tu `main` |
| **Arranque** | `SpringApplication.run` configura, escanea, deduce y levanta el puerto |
| **Cadena de peticiones** | Puerto → filtros → despachador → controlador → JSON |
| **`OncePerRequestFilter`** | Base de los filtros propios, con una sola ejecución por petición |
| **`filterChain.doFilter`** | La línea que entrega la petición al resto de la cadena |
| **`@Order`** | Fija el orden de los filtros, de menor a mayor |
| **`DispatcherServlet`** | Busca el controlador, prepara argumentos y despacha |

**¿Qué viene después?**

En el siguiente punto entramos en la pieza que el despachador despacha: los controladores REST, con sus rutas, sus parámetros y sus respuestas.
