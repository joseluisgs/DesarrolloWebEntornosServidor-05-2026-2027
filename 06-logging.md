- [6. Logging con SLF4J y Logback](#6-logging-con-slf4j-y-logback)
  - [6.1. Por qué no basta System.out.println](#61-por-qué-no-basta-systemoutprintln)
  - [6.2. SLF4J y Logback: fachada e implementación](#62-slf4j-y-logback-fachada-e-implementación)
  - [6.3. Configurar el proyecto](#63-configurar-el-proyecto)
  - [6.4. El logger de la clase](#64-el-logger-de-la-clase)
  - [6.5. Los cinco niveles](#65-los-cinco-niveles)
  - [6.6. El patrón de mensaje](#66-el-patrón-de-mensaje)
  - [6.7. Configurar Logback](#67-configurar-logback)
  - [6.8. Niveles por paquete](#68-niveles-por-paquete)
  - [6.9. Buenas prácticas](#69-buenas-prácticas)
  - [6.10. Reto: registro de operaciones de FunkoApp](#610-reto-registro-de-operaciones-de-funkoapp)
    - [6.10.1. Contexto](#6101-contexto)
    - [6.10.2. Modelo de datos](#6102-modelo-de-datos)
    - [6.10.3. Almacenamiento](#6103-almacenamiento)
    - [6.10.4. Retos](#6104-retos)



# 6. Logging con SLF4J y Logback

> 💡 **Punto de partida:** A las tres de la madrugada, la aplicación de un banco deja de responder. Quien llega al equipo no ve la pantalla del usuario: ve un fichero con miles de líneas de registro, y ahí está la hora exacta, la operación y el error que lo empezó todo. Ese fichero lo escribe el logger, no un `println`. En este punto aprendes a registrar lo que pasa en tu programa.

En este punto aprenderás por qué el registro con loggers sustituye a los `println`, a distinguir la fachada SLF4J de la implementación Logback, a usar los cinco niveles de registro y a configurar el patrón de salida y el fichero de errores.

**Objetivos de aprendizaje:**

- Explicar las limitaciones de `System.out.println` en un programa real
- Diferenciar la fachada SLF4J de la implementación Logback
- Declarar el logger de una clase con `LoggerFactory`
- Usar los cinco niveles de registro en su contexto correcto
- Escribir mensajes con el patrón de sustitución de llaves
- Configurar `logback.xml` con consola, fichero de errores y patrón
- Fijar niveles de registro por paquete para depurar solo lo que interesa

📌 **Ejemplo real:** cuando Glovo te dice que tu pedido sale del restaurante, el repartidor ha tocado tres veces la app; cada toque deja un registro con hora, usuario y operación. Sin esos registros, nadie podría reconstruir qué pasó con tu comida.

## 6.1. Por qué no basta System.out.println

Los primeros programas usan `System.out.println` para ver qué pasa, y en la consola de clase funciona. En un programa real se queda corto por cuatro razones:

- **No distingue gravedad**: lo importante y lo trivial salen igual, sin forma de filtrar.
- **No lleva hora ni hilo**: cuando fallan veinte peticiones a la vez, no sabes cuál es cuál.
- **No se puede apagar**: para quitar el ruido hay que borrar líneas y volver a escribirlas.
- **No llega a un fichero**: la consola se pierde al cerrar la ventana.

El registro con loggers resuelve las cuatro cosas: cada mensaje lleva nivel, fecha, hilo y nombre de la clase, y se puede enviar a la consola y a un fichero a la vez, con el nivel que decidas para cada sitio.

```java
// ❌ MALO: sin nivel, sin hora y sin dónde guardarlo
System.out.println("Pedido " + id + " procesado");

// ✅ BUENO: nivel info, con hora y contexto en el registro
logger.info("Pedido {} procesado en {} ms", id, duracion);
```

> 📝 **Nota:** `System.out.println` sigue siendo válido en ejemplos de consola y en depuraciones puntuales. Lo que no debe aparecer en un repositorio es un `println` de producción: es un logger sin niveles, sin fichero y sin configuración.

## 6.2. SLF4J y Logback: fachada e implementación

El registro en Java se resuelve en dos capas, y entenderlas evita dolores de cabeza al cambiar de configuración:

- **SLF4J** es la fachada: el conjunto de interfaces (`Logger`, `LoggerFactory`) con el que escribes tu código. Solo declara cómo se registra, no dónde va a parar.
- **Logback** es la implementación: la librería que realmente escribe en la consola y en los ficheros, con sus filtros y sus patrones.

Tu código depende de la fachada; la implementación se cambia en el `build.gradle.kts` sin tocar una línea de las tuyas. Es el mismo principio que el del `IDisposable` de C#: el programa habla con la interfaz, no con la concreción.

```mermaid
graph LR
    C[Tu clase] -->|logger.info| F[Fachada SLF4J]
    F -->|resuelve| I[Implementación Logback]
    I --> K[Consola]
    I --> F2[Fichero de errores]
    style C fill:#2196F3,color:#fff
    style F fill:#4CAF50,color:#fff
    style I fill:#FF9800,color:#fff
    style K fill:#607D8B,color:#fff
    style F2 fill:#607D8B,color:#fff
```

## 6.3. Configurar el proyecto

En Gradle basta con añadir la implementación; SLF4J viene incluida en ella. Logback es el motor que trae por defecto cualquier proyecto moderno de Java:

```kotlin
dependencies {
    implementation("ch.qos.logback:logback-classic:1.5.13")
}
```

Si el proyecto depende de librerías que traen SLF4J por su cuenta, no hace falta declararla: Gradle la resuelve en árbol. Lo único que importa es que haya exactamente una implementación en el grafo; si hay dos (por ejemplo, Logback y `slf4j-simple`), el arranque avisa con el típico mensaje de bindings duplicados.

```powershell
.\gradlew.bat dependencies --configuration runtimeClasspath
```

## 6.4. El logger de la clase

Cada clase declara su propio logger, con su propio nombre: el de la clase que registra. Es una línea que va arriba, como un campo más:

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class RepositorioFunkos
{
    private static final Logger logger = LoggerFactory.getLogger(RepositorioFunkos.class);

    public void anadir(Funko funko)
    {
        logger.info("Añadiendo la figura {} al catálogo", funko.Nombre());
        // ... guardar el funko
    }
}
```

El nombre del logger es la clase, y eso tiene una ventaja enorme: en el patrón de salida se ve de qué clase viene cada línea, y se puede subir o bajar el nivel solo para ese paquete.

> 💡 **Consejo:** el logger es `static final` porque no cambia por instancia y es el mismo para toda la clase. Declararlo dentro de cada método duplica el trabajo y ensucia la salida.

📌 **Ejemplo real:** en los servicios de Spotify, cada registro lleva el nombre del servicio que lo emitió; cuando hay cientos de servicios en la misma máquina, esa columna es lo primero que se mira.

## 6.5. Los cinco niveles

Los niveles ordenan la información por gravedad. De menor a mayor, y con su uso:

| Nivel | Cuándo se usa | Ejemplo |
|-------|---------------|---------|
| **`trace`** | Detalle extremo, solo para depurar un problema concreto | Cada fila que recorre un filtro |
| **`debug`** | Información útil durante el desarrollo | Valores intermedios de un cálculo |
| **`info`** | El flujo normal del negocio, lo que leería un usuario técnico | Pedido procesado, arranque del servicio |
| **`warn`** | Algo inesperado que se ha resuelto solo | Configuración ausente, se usa el valor por defecto |
| **`error`** | Fallo que alguien tendrá que mirar | Excepción capturada, petición rechazada |

```java
public void procesar(Funko funko)
{
    logger.debug("Calculando el precio de {}", funko.Nombre());

    if (funko.Precio() < 0)
    {
        logger.warn("Figura {} con precio negativo: {}, se corrige a 0", funko.Nombre(), funko.Precio());
    }

    try
    {
        guardar(funko);
        logger.info("Figura {} guardada correctamente", funko.Nombre());
    }
    catch (SQLException e)
    {
        logger.error("No se pudo guardar la figura {}", funko.Nombre(), e);
    }
}
```

La regla de oro: `error` para lo que rompe, `warn` para lo raro que se ha resuelto, `info` para el negocio, `debug` para lo tuyo de desarrollo y `trace` casi nunca.

> ⚠️ **Advertencia:** un `logger.error` sin la excepción al final (`logger.error("fallo", e)`) es casi inútil: guarda el mensaje pero se pierde la pila completa, que es justo lo que necesitas para encontrar la línea del fallo.

## 6.6. El patrón de mensaje

Los mensajes se escriben con llaves `{}` como huecos para los parámetros. Logback sustituye al vuelo, sin construir la cadena antes: si el nivel está desactivado, no se gasta tiempo ni memoria en montar el texto.

```java
logger.info("Producto {} con precio {} EUR y {} unidades", nombre, precio, stock);

// Con dos parámetros y una excepción al final
logger.error("Error al leer el fichero {}", ruta, e);
```

- **Nunca concatenar con `+`** en el registro: `"Producto " + nombre` se evalúa siempre, incluso con el nivel `debug` desactivado.
- **La excepción va la última**: `logger.error("Mensaje {}", arg, e)` registra mensaje y pila de llamadas completos.
- **Los `{}` se llenan en orden**: tantas llaves como argumentos, ni una más.

## 6.7. Configurar Logback

La configuración vive en `src/main/resources/logback.xml`. Este es un patrón completo: consola con formato legible y fichero aparte solo para errores, con rueda diaria y treinta días de retención.

```xml
<configuration>

    <!-- Patrón común: fecha, hilo, nivel y clase -->
    <property name="LOG_PATTERN"
              value="[%d{yyyy-MM-dd HH:mm:ss}] [%thread] [%level] %logger{36} - %msg%n"/>

    <!-- Salida a consola -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>${LOG_PATTERN}</pattern>
        </encoder>
    </appender>

    <!-- Fichero solo de errores, con rueda diaria -->
    <appender name="ERROR_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/errors.log</file>
        <append>true</append>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>logs/errors.%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>30</maxHistory>
        </rollingPolicy>
        <encoder>
            <pattern>${LOG_PATTERN}</pattern>
        </encoder>
        <filter class="ch.qos.logback.classic.filter.LevelFilter">
            <level>ERROR</level>
            <onMatch>ACCEPT</onMatch>
            <onMismatch>DENY</onMismatch>
        </filter>
    </appender>

    <!-- Raíz: qué nivel sale por dónde -->
    <root level="DEBUG">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="ERROR_FILE"/>
    </root>

</configuration>
```

Las tres piezas de cualquier configuración son el patrón (cómo se pinta cada línea), los appenders (dónde va a parar) y el nivel de la raíz (qué se deja pasar). Con esto, la consola del desarrollo muestra `DEBUG` completo y `logs/errors.log` guarda solo los fallos para el equipo de mantenimiento.

## 6.8. Niveles por paquete

El nivel global se puede refinar paquete a paquete, que es la forma habitual de encender el detalle solo donde se investiga. En proyectos de Spring Boot esa misma opción se pone en `application.properties`:

```properties
# Solo detalle en nuestro código, la librería en modo normal
logging.level.dev.joseluisgs.productos=DEBUG
logging.level.org.hibernate=INFO
```

El efecto es el esperado: durante la depuración de un problema concreto se sube el nivel del paquete afectado, y al terminar se vuelve al nivel global. No hace falta tocar el código ni reinventar el XML.

> 💡 **Consejo:** si el registro crece demasiado, antes de subir el nivel global mira si puedes acotarlo a un paquete: el ruido de las librerías no ayuda a nadie.

## 6.9. Buenas prácticas

- **Un logger por clase, `static final`**, con el nombre de la propia clase.
- **Los cinco niveles en su sitio**: `error` para fallos, `warn` para lo raro resuelto, `info` para el negocio.
- **Siempre la excepción al final del `error`**: mensaje y pila juntos o el registro no sirve.
- **Llaves, nunca concatenación**: `logger.info("Hola {}", nombre)`, no `"Hola " + nombre`.
- **Sin datos sensibles en el registro**: contraseñas, tokens y datos completos de tarjetas no se loguean ni en `debug`.
- **`logback.xml` versionado**: la configuración de registro es parte del proyecto, no un asunto de cada máquina.
- **Mira el fichero de errores antes de preguntar**: casi siempre la respuesta ya está ahí, con su hora exacta.

## 6.10. Reto: registro de operaciones de FunkoApp

### 6.10.1. Contexto

FunkoApp funciona, pero nadie sabe qué hace cuando nadie mira. El equipo pide que cada operación del repositorio deje registro: altas en `info`, valores sospechosos en `warn` y fallos de fichero en `error` con su excepción, con la consola en modo desarrollo y un fichero `logs/errors.log` que se lo lleve todo a producción.

### 6.10.2. Modelo de datos

El modelo es el record de seis campos de siempre, con su `Activo` para las altas.

```java
public record Funko(int Id, String Nombre, String Categoria, int Anio, double Precio, boolean Activo) { }
```

### 6.10.3. Almacenamiento

El repositorio sigue en memoria; lo que cambia es que cada método deja su rastro en el registro con el logger de la clase.

```java
public class RepositorioFunkos
{
    private static final Logger logger = LoggerFactory.getLogger(RepositorioFunkos.class);

    private final List<Funko> funkos = new ArrayList<>();

    public void anadir(Funko funko)
    {
        logger.info("Añadiendo la figura {} de la categoría {}", funko.Nombre(), funko.Categoria());
        funkos.add(funko);
    }

    public List<Funko> porCategoria(String categoria)
    {
        logger.debug("Buscando figuras de la categoría {}", categoria);
        return funkos.stream()
                     .filter(f -> f.Categoria().equalsIgnoreCase(categoria))
                     .toList();
    }
}
```

### 6.10.4. Retos

1. **En papel primero:** escribe en una hoja qué mensaje, con qué nivel y con cuántos argumentos dejaría cada operación del repositorio: alta, consulta, figura nula y fichero ausente
2. Añade `logback-classic` al `build.gradle.kts` y comprueba con `.\\gradlew.bat dependencies` que aparece en el grafo de ejecución
3. Declara el logger en `RepositorioFunkos` con `LoggerFactory` y registra el alta y la consulta como en el apartado 6.10.3
4. Añade un `warn` en la validación de precios negativos y un `error` con la excepción al final en el método que falle al leer un fichero
5. Crea `src/main/resources/logback.xml` con el patrón del apartado 6.7, la consola y el fichero `logs/errors.log`
6. Ejecuta con `.\\gradlew.bat run` y comprueba en la consola que las líneas llevan fecha, hilo, nivel y clase; después comprueba que `logs/errors.log` se ha creado con los errores
7. Cambia el nivel de la raíz a `INFO` y observa cómo desaparecen las líneas `DEBUG` de la consulta

**Puntos extra:**

- Sube el nivel solo del paquete del repositorio a `DEBUG` y deja el resto en `info`
- Registra el tiempo de cada consulta con `System.nanoTime()` en un mensaje `debug`

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Registro frente a `println`** | Nivel, fecha, hilo y destino configurable |
| **SLF4J** | La fachada: interfaces con las que escribes tu código |
| **Logback** | La implementación: consola, ficheros, filtros y patrones |
| **Cinco niveles** | `trace`, `debug`, `info`, `warn` y `error`, de menor a mayor |
| **Patrón de llaves** | `{}` sustituido al vuelo, sin concatenar cadenas |
| **`logback.xml`** | Patrón, appenders y nivel de la raíz |
| **Niveles por paquete** | Encender el detalle solo donde se investiga |

**¿Qué viene después?**

En el siguiente punto vuelve la concurrencia: hilos, pools de hilos y futuros encadenables para repartir el trabajo sin esperar de más.
