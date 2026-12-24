- [19. Configuración y logging](#19-configuración-y-logging)
  - [19.1. Dónde vive la configuración](#191-dónde-vive-la-configuración)
  - [19.2. Global y por perfil](#192-global-y-por-perfil)
  - [19.3. Activar un perfil](#193-activar-un-perfil)
  - [19.4. Llevar la configuración al código](#194-llevar-la-configuración-al-código)
  - [19.5. Logging en Spring Boot](#195-logging-en-spring-boot)
  - [19.6. Desarrollo frente a producción](#196-desarrollo-frente-a-producción)
  - [19.7. Buenas prácticas](#197-buenas-prácticas)
  - [19.8. Reto: configuración por entornos de FunkoApp](#198-reto-configuración-por-entornos-de-funkoapp)
    - [19.8.1. Contexto](#1981-contexto)
    - [19.8.2. Modelo de datos](#1982-modelo-de-datos)
    - [19.8.3. Almacenamiento](#1983-almacenamiento)
    - [19.8.4. Retos](#1984-retos)



# 19. Configuración y logging

> 💡 **Punto de partida:** la misma aplicación corre en tu portátil con una base de datos inventada y en el servidor con una real, sin cambiar una línea de código. Lo que cambia es la configuración: dos ficheros, un perfil activo. Y cuando algo falla en el servidor, el registro de eventos es lo único que cuenta lo que pasó. En este punto dominas las dos cosas.

En este punto aprenderás a organizar la configuración en ficheros globales y por perfil, a activar un entorno desde fuera del código, a pasar valores con `@Value` y a configurar el registro de Spring Boot con niveles y patrones.

**Objetivos de aprendizaje:**

- Ubicar la configuración en `application.properties` y sus variantes
- Explicar el orden de carga entre fichero global y perfil activo
- Activar perfiles desde fichero, línea de comandos o variable de entorno
- Recibir valores de configuración con `@Value` y por variable de entorno
- Ajustar niveles y patrones de registro de Spring Boot
- Separar lo que es de desarrollo de lo que es de producción

📌 **Ejemplo real:** cualquier servicio en la nube arranca con la misma imagen que en tu máquina; lo que cambia es un juego de variables de entorno: la URL de la base de datos, la clave del API y el nivel de registro.

## 19.1. Dónde vive la configuración

La configuración de una aplicación Spring Boot vive en `src/main/resources` y se lee al arrancar. El fichero principal es `application.properties`:

```properties
# application.properties: configuración común a todos los entornos
server.port=5165
spring.application.name=productos-servicio
api.titulo=API de Productos
api.version=1.0
logging.level.org.springframework=INFO
```

Spring Boot acepta también `application.yml`, con la misma jerarquía pero anidada en YAML; el curso usa `properties` por ser el más directo de leer.

> 📝 **Nota:** cualquier propiedad de Spring Boot se puede fijar aquí: puertos, timeouts, claves de terceros. El catálogo completo de claves es el de la documentación de cada starter; lo que uses, va en tu fichero.

## 19.2. Global y por perfil

Un solo fichero no basta: lo que sirve en desarrollo suele estorbar en producción. Por eso existen los perfiles: ficheros de configuración que se superponen al global solo cuando están activos.

```
src/main/resources/
├── application.properties          # global: siempre se carga
├── application-dev.properties      # solo con perfil dev
└── application-prod.properties     # solo con perfil prod
```

El orden de carga es fijo:

1. Se carga `application.properties`.
2. Si hay un perfil activo, se carga `application-{perfil}.properties`.
3. **Las claves del perfil sobrescriben las del global**.

```mermaid
graph TD
    A[Arranque] --> G[Carga application.properties]
    G --> P{¿Perfil activo?}
    P -->|Sí| F[Carga application-perfil.properties]
    F --> S[Sobrescribe claves duplicadas]
    P -->|No| S2[Listo con el global]
    S --> L[Aplicación arrancada]
    S2 --> L
    style A fill:#2196F3,color:#fff
    style G fill:#4CAF50,color:#fff
    style P fill:#FF9800,color:#fff
    style F fill:#9C27B0,color:#fff
    style S fill:#607D8B,color:#fff
    style S2 fill:#607D8B,color:#fff
    style L fill:#2196F3,color:#fff
```

Un ejemplo completo con la base de datos cambiando de sitio según el entorno:

```properties
# application-dev.properties
spring.datasource.url=jdbc:h2:mem:productos
spring.datasource.username=sa
spring.jpa.show-sql=true
logging.level.dev.joseluisgs=DEBUG
```

```properties
# application-prod.properties
spring.datasource.url=jdbc:mysql://localhost:3306/productos
spring.datasource.username=app
spring.jpa.show-sql=false
logging.level.dev.joseluisgs=WARN
```

## 19.3. Activar un perfil

Hay tres vías para decirle a Spring qué perfil usar, y ninguna toca el código:

```properties
# 1) En el propio fichero global
spring.profiles.active=dev
```

```bash
# 2) En la línea de comandos, al arrancar el JAR
java -jar productos-servicio.jar --spring.profiles.active=prod
```

```bash
# 3) Por variable de entorno, la que usan los servidores
set SPRING_PROFILES_ACTIVE=prod
```

La variable de entorno tiene prioridad sobre el fichero, que es justo lo que hace posible que la misma imagen de Docker arranque distinta en cada sitio. Y los beans también pueden condicionarse al perfil con `@Profile`:

```java
import org.springframework.context.annotation.Profile;
import org.springframework.stereotype.Service;

@Service
@Profile("dev")
public class DatosPruebaService
{
    // Solo se crea si el perfil activo es dev: carga datos de ejemplo
}
```

📌 **Ejemplo real:** en los entornos de una empresa, `dev` apunta a una base de datos de prueba, `test` a la de pruebas automatizadas y `prod` a la real; el equipo de operaciones solo cambia la variable de entorno.

## 19.4. Llevar la configuración al código

Los valores de configuración llegan al código con `@Value`, que es la contraparte de las claves:

```properties
# application.properties
api.titulo=API de Productos
carpeta.datos=data
```

```java
@RestController
public class InfoController
{
    @Value("${api.titulo}")
    private String titulo;

    @Value("${carpeta.datos:data}")
    private String carpeta;   // valor por defecto si la clave no existe

    @GetMapping("/info")
    public Map<String, String> info()
    {
        return Map.of("titulo", titulo, "carpeta", carpeta);
    }
}
```

La sintaxis `${clave:valorPorDefecto}` aporta un respaldo; sin él, si la clave falta, la aplicación no arranca. Para secretos, la recomendación es no ponerlos en ningún fichero del repositorio:

```properties
# La variable de entorno sustituye a cualquier valor del fichero
app.clave-api=${MIO_API_KEY:}
```

> ⚠️ **Advertencia:** un `@Value` sin valor por defecto sobre una clave inexistente revienta el arranque con un error de placeholder. Si la configuración puede faltar, pon el `:valor` de rescate.

## 19.5. Logging en Spring Boot

Spring Boot configura el registro por defecto con Logback (el del punto 6) y expone sus ajustes como propiedades. Las dos que se usan todo el rato son el nivel y el patrón:

```properties
# Niveles por paquete: de menor a mayor detalle
logging.level.root=WARN
logging.level.org.springframework=INFO
logging.level.dev.joseluisgs.productos=DEBUG

# Formato de la consola: hora, hilo, nivel y clase
logging.pattern.console=%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n
```

- **`logging.level.root`** fija el nivel general; los paquetes que cuelgan de él lo afinan.
- **El nivel `DEBUG` de tu paquete** es la lupa para investigar; en producción se sube a `INFO` o `WARN`.
- **El patrón** decide qué se ve en cada línea: con él reconoces de un vistazo de qué hilo y de qué clase viene cada registro.

Las combinaciones habituales, según lo que estés haciendo:

| Situación | Niveles típicos |
|-----------|-----------------|
| **Depurar un fallo** | `DEBUG` en tu paquete, `INFO` en Spring |
| **Desarrollo normal** | `INFO` en tu paquete, `WARN` en Spring |
| **Producción** | `WARN` o `ERROR` en todo |
| **Ver SQL** | `spring.jpa.show-sql=true` y `DEBUG` en Hibernate |

> 📝 **Nota:** el `logback.xml` del punto 6 sigue siendo válido en Spring Boot; si necesitas ficheros con rueda diaria o filtros por nivel, se coloca en `src/main/resources` y las propiedades de arriba lo complementan.

## 19.6. Desarrollo frente a producción

La separación entre entornos no es solo la base de datos: cambia el registro, los mensajes de error y las utilidades de prueba.

| Aspecto | Desarrollo | Producción |
|---------|-----------|------------|
| **Perfil activo** | `dev` | `prod` |
| **Nivel de registro** | `DEBUG` en tu código | `WARN` o superior |
| **`show-sql`** | `true`, para ver las consultas | `false` |
| **Detalle de errores** | `server.error.include-message=always` | Oculto (punto 17) |
| **Datos de prueba** | Se cargan al arrancar | Nunca |
| **Consola H2 o utilidades** | Habilitadas | Deshabilitadas |

📌 **Ejemplo real:** cuando en un informe de un banco ves "modo demostración activado", ese es un perfil: la misma aplicación con la configuración de un entorno de prueba.

## 19.7. Buenas prácticas

- **Una clave por sitio, no por archivo**: si dos ficheros comparten una clave, el perfil la pisa; es la idea.
- **Perfiles con nombre de entorno**: `dev`, `test`, `prod`; nada de `nuevo`, `nuevo2`.
- **Activación por variable de entorno en servidores**: el código y el repositorio no cambian entre entornos.
- **Secretos fuera del repositorio**: variables de entorno, nunca un fichero subido.
- **`@Value` con valor por defecto** para todo lo que pueda faltar.
- **Nivel de registro acorde al entorno**: `DEBUG` para investigar, `WARN` para producción.
- **Nunca `show-sql` en producción**: ralentiza y filtra el esquema.

## 19.8. Reto: configuración por entornos de FunkoApp

### 19.8.1. Contexto

FunkoApp arranca igual en todos los sitios y no sabe distinguir si está en el portátil del equipo o en el servidor. El encargo: dos perfiles (`dev` y `prod`) con niveles de registro distintos, una clave de configuración leída con `@Value`, y el nivel de registro que cambia según el perfil activo.

### 19.8.2. Modelo de datos

El modelo sigue siendo el record de cinco campos; aquí lo que importa es cómo arranca y qué registra.

```java
public record Funko(long Id, String Nombre, String Categoria, double Precio, boolean Activo) { }
```

### 19.8.3. Almacenamiento

La configuración de los tres ficheros es el corazón del reto:

```properties
# application.properties (global)
server.port=5165
spring.profiles.active=dev
app.nombre=FunkoApp
app.modo=desarrollo
logging.level.dev.joseluisgs=INFO
```

```properties
# application-dev.properties
app.modo=desarrollo con datos de prueba
logging.level.dev.joseluisgs=DEBUG
server.error.include-message=always
```

```properties
# application-prod.properties
app.modo=produccion
logging.level.dev.joseluisgs=WARN
server.error.include-message=never
```

### 19.8.4. Retos

1. **En papel primero:** dibuja en una hoja los tres ficheros y anota qué clave gana en cada perfil y por qué
2. Crea los tres ficheros de configuración del apartado 19.8.3 en `src/main/resources`
3. Lee `app.nombre` y `app.modo` en el controlador con `@Value` y devuélvelos en una ruta `/info`
4. Arranca con `.\\gradlew.bat bootRun` y comprueba en la consola que el nivel de registro es el de `dev` (aparecen los `DEBUG`)
5. Detente y vuelve a arrancar con `.\gradlew.bat bootRun --args="--spring.profiles.active=prod"`; verifica que los `DEBUG` desaparecen y que `/info` muestra el modo de producción
6. Comprueba que con `prod` activo un error no muestra el mensaje (`include-message=never`) y con `dev` sí lo muestra
7. Pon una clave inventada en `application.properties` con valor por defecto y comprueba que la aplicación arranca aunque no exista

**Puntos extra:**

- Crea `application-test.properties` y actívalo desde un test con `@ActiveProfiles("test")`
- Sustituye una clave fija por una variable de entorno `${VAR_ENTORNO:valor}` y arranca con ella definida en la terminal

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **`application.properties`** | Fichero global, siempre cargado |
| **Perfiles** | Ficheros `application-{perfil}` que sobrescriben el global |
| **Activación** | Fichero, línea de comandos o variable de entorno |
| **`@Profile`** | Condiciona la creación de un bean al perfil |
| **`@Value`** | Lleva una clave al código, con valor por defecto opcional |
| **`logging.level`** | Nivel de registro por paquete y raíz |
| **`logging.pattern`** | Formato de cada línea de registro |
| **Separación de entornos** | Detalle, SQL y mensajes: distintos en dev y en prod |

**¿Qué viene después?**

En el siguiente punto llega el momento de demostrar que todo esto funciona: pruebas de integración con el contexto completo y pruebas de controlador con peticiones simuladas.
