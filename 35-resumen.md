- [35. Resumen](#35-resumen)
  - [35.1. Mapa conceptual de la unidad](#351-mapa-conceptual-de-la-unidad)
  - [35.2. Conceptos clave](#352-conceptos-clave)
    - [Guía de supervivencia](#guía-de-supervivencia)
    - [Java frente a C#](#java-frente-a-c)
    - [POO y records](#poo-y-records)
    - [Gestión de paquetes y utilidades](#gestión-de-paquetes-y-utilidades)
    - [Ficheros y formatos](#ficheros-y-formatos)
    - [Streams y colecciones](#streams-y-colecciones)
    - [Logging](#logging)
    - [Concurrencia y asíncrono](#concurrencia-y-asíncrono)
    - [Excepciones y patrón result](#excepciones-y-patrón-result)
    - [Pruebas con JUnit y Mockito](#pruebas-con-junit-y-mockito)
    - [SQLite con JDBI](#sqlite-con-jdbi)
    - [APIs con Retrofit](#apis-con-retrofit)
    - [Servicios web y APIs REST](#servicios-web-y-apis-rest)
    - [Arquitectura de Spring](#arquitectura-de-spring)
    - [Controladores REST](#controladores-rest)
    - [Inyección de dependencias](#inyección-de-dependencias)
    - [Excepciones y errores en servicios](#excepciones-y-errores-en-servicios)
    - [DTOs y validación](#dtos-y-validación)
    - [Configuración y logging](#configuración-y-logging)
    - [Pruebas de servicios](#pruebas-de-servicios)
    - [Arquitectura limpia](#arquitectura-limpia)
    - [Spring Data JPA](#spring-data-jpa)
    - [NoSQL: MongoDB y Cassandra](#nosql-mongodb-y-cassandra)
    - [Caché con Redis](#caché-con-redis)
    - [Transacciones y concurrencia](#transacciones-y-concurrencia)
    - [Autenticación con JWT](#autenticación-con-jwt)
    - [Autorización](#autorización)
    - [WebSockets](#websockets)
    - [GraphQL](#graphql)
    - [Ficheros, email y tareas](#ficheros-email-y-tareas)
    - [Optimización](#optimización)
    - [Documentación con springdoc](#documentación-con-springdoc)
    - [Docker y despliegue](#docker-y-despliegue)
    - [API Gateway](#api-gateway)
  - [35.3. Herramientas y perfiles](#353-herramientas-y-perfiles)
  - [35.4. Errores comunes a evitar](#354-errores-comunes-a-evitar)
  - [35.5. Checklist de supervivencia](#355-checklist-de-supervivencia)
  - [35.6. Glosario de términos](#356-glosario-de-términos)
  - [35.7. Ejercicios de repaso](#357-ejercicios-de-repaso)
  - [35.8. ¿Qué viene después?](#358-qué-viene-después)
    - [Buenas prácticas](#buenas-prácticas)
  - [35.9. Mapa de conexiones entre temas](#359-mapa-de-conexiones-entre-temas)



# 35. Resumen

> 💡 **Punto de partida:** has llegado al final de un recorrido que empezó con un `gradlew.bat` y termina con un servicio en un contenedor detrás de un gateway. Entre medias: Java, Spring y todo lo que sostiene una API real. Repasa el mapa, comprueba lo que sabes y cierra la unidad.

En este punto repasas la unidad entera, consolidas el vocabulario técnico y te preparas con las preguntas y comprobaciones antes del examen.

**Objetivos de aprendizaje:**

- Repasar los conceptos fundamentales de la unidad
- Consolidar el vocabulario técnico de la JVM y Spring
- Tener una referencia rápida para el examen

## 35.1. Mapa conceptual de la unidad

```mermaid
graph TD
    UD05[UD05: Desarrollo de servicios web en JVM] --> A[Apartado: Bases de Java frente a C#]
    UD05 --> B[Apartado: Servicios web con Spring Boot]
    A --> A1[00 Guía de supervivencia]
    A --> A2[01 Java frente a C#]
    A --> A3[02 POO y records]
    A --> A4[03 Gestión de paquetes y utilidades]
    A --> A5[04 Ficheros y formatos]
    A --> A6[05 Streams y colecciones]
    A --> A7[06 Logging]
    A --> A8[07 Concurrencia y asíncrono]
    A --> A9[08 Excepciones y patrón result]
    A --> A10[09 Pruebas JUnit y Mockito]
    A --> A11[10 SQLite con JDBI]
    A --> A12[11 APIs con Retrofit]
    A --> A13[12 Resumen del apartado]
    B --> B1[13 Servicios web y REST]
    B --> B2[14 Arquitectura de Spring]
    B --> B3[15 Controladores REST]
    B --> B4[16 Inyección de dependencias]
    B --> B5[17 Excepciones y errores]
    B --> B6[18 DTOs y validación]
    B --> B7[19 Configuración y logging]
    B --> B8[20 Pruebas de servicios]
    B --> B9[21 Arquitectura limpia]
    B --> B10[22 Spring Data JPA]
    B --> B11[23 NoSQL: Mongo y Cassandra]
    B --> B12[24 Caché con Redis]
    B --> B13[25 Transacciones]
    B --> B14[26 Autenticación JWT]
    B --> B15[27 Autorización]
    B --> B16[28 WebSockets]
    B --> B17[29 GraphQL]
    B --> B18[30 Ficheros, email y tareas]
    B --> B19[31 Optimización]
    B --> B20[32 Documentación springdoc]
    B --> B21[33 Docker y despliegue]
    B --> B22[34 API Gateway]
    style UD05 fill:#2196F3,color:#fff
    style A fill:#4CAF50,color:#fff
    style B fill:#FF9800,color:#fff
    style A1 fill:#607D8B,color:#fff
    style A2 fill:#607D8B,color:#fff
    style A3 fill:#607D8B,color:#fff
    style A4 fill:#607D8B,color:#fff
    style A5 fill:#607D8B,color:#fff
    style A6 fill:#607D8B,color:#fff
    style A7 fill:#607D8B,color:#fff
    style A8 fill:#607D8B,color:#fff
    style A9 fill:#607D8B,color:#fff
    style A10 fill:#607D8B,color:#fff
    style A11 fill:#607D8B,color:#fff
    style A12 fill:#607D8B,color:#fff
    style A13 fill:#607D8B,color:#fff
    style B1 fill:#607D8B,color:#fff
    style B2 fill:#607D8B,color:#fff
    style B3 fill:#607D8B,color:#fff
    style B4 fill:#607D8B,color:#fff
    style B5 fill:#607D8B,color:#fff
    style B6 fill:#607D8B,color:#fff
    style B7 fill:#607D8B,color:#fff
    style B8 fill:#607D8B,color:#fff
    style B9 fill:#607D8B,color:#fff
    style B10 fill:#607D8B,color:#fff
    style B11 fill:#607D8B,color:#fff
    style B12 fill:#607D8B,color:#fff
    style B13 fill:#607D8B,color:#fff
    style B14 fill:#607D8B,color:#fff
    style B15 fill:#607D8B,color:#fff
    style B16 fill:#607D8B,color:#fff
    style B17 fill:#607D8B,color:#fff
    style B18 fill:#607D8B,color:#fff
    style B19 fill:#607D8B,color:#fff
    style B20 fill:#607D8B,color:#fff
    style B21 fill:#607D8B,color:#fff
    style B22 fill:#607D8B,color:#fff
```

## 35.2. Conceptos clave

### Guía de supervivencia

- **JDK, JRE y JVM:** el JDK compila y contiene la JVM; la JVM ejecuta los bytecode.
- **Gradle Wrapper:** `gradlew.bat build`, `run`, `test` y `bootRun` sin instalar Gradle.
- **Spring Initializr:** genera el proyecto con Gradle, Java 25 y el paquete que se le indique.
- **API REST:** los proyectos responden JSON, sin páginas dinámicas de la JVM.

### Java frente a C#

- **Punto de entrada:** `public static void main(String[] args)`, en minúscula.
- **Tabla puente:** `final`, `extends`, `Optional` y la comparación con `equals`.
- **Streams:** la contraparte de LINQ, con `filter`, `map` y `collect`.

### POO y records

- **Cuatro pilares:** encapsulamiento, herencia, polimorfismo y abstracción.
- **Interfaz y abstracta:** contrato sin estado frente a contrato con estado.
- **`sealed` y `record`:** jerarquías cerradas y clases de datos inmutables.

### Gestión de paquetes y utilidades

- **Gradle y Maven:** dos gestores de construcción; declaras la librería en `build.gradle.kts` o en `pom.xml` y el gestor la descarga y la cachea.
- **Anotaciones de datos:** `@Data`, `@Getter`, `@Setter` y `@Builder`.
- **Javadoc:** `@param`, `@return` y `@throws` en cada método público.
- **`gradlew javadoc`:** genera la documentación HTML del proyecto.

### Ficheros y formatos

- **`Path` y `Files`:** la API moderna de ficheros.
- **CSV y JSON:** `split` con Streams y `ObjectMapper` con Jackson.

### Streams y colecciones

- **Flujos perezosos:** intermedias encadenadas y una sola terminal.
- **Coleccionadores:** `groupingBy`, `joining`, `toMap` y `counting`.

### Logging

- **SLF4J y Logback:** fachada e implementación.
- **Cinco niveles:** `trace`, `debug`, `info`, `warn` y `error`.

### Concurrencia y asíncrono

- **Hilos y pools:** `Thread` y `ExecutorService`.
- **`CompletableFuture`:** futuros encadenables con `thenApply` y `thenCombine`.

### Excepciones y patrón result

- **Árbol de `Throwable`:** `Error` no recuperable, `Exception` tratable.
- **`Resultado`:** interfaz sellada con `Ok` y `Fallo` para errores previstos.

### Pruebas con JUnit y Mockito

- **Patrón AAA:** organizar, ejecutar y comprobar.
- **Mockito:** `@Mock`, `when` y `verify` para aislar dependencias.

### SQLite con JDBI

- **SQL Object:** interfaces con `@SqlQuery` y `@Bind`.
- **`@RegisterConstructorMapper`:** mapea columnas al constructor del record.

### APIs con Retrofit

- **Cliente declarativo:** interfaces con `@GET`, `@Path` y `@Body`.
- **`CompletableFuture`:** peticiones encadenadas sin bloquear.

### Servicios web y APIs REST

- **REST:** recursos con URL, verbos HTTP y representaciones en JSON.
- **Códigos de estado:** `200`, `201`, `204`, `404` y `500` como contrato.
- **`@RestController`:** la clase atiende y devuelve datos.

### Arquitectura de Spring

- **Spring:** el motor con IoC, AOP, MVC, Data y Security.
- **Spring Boot:** autoconfiguración, Tomcat embebido y starters.

### Controladores REST

- **Rutas:** `@RequestMapping` en clase y los cinco `*Mapping` en métodos.
- **Entradas:** `@PathVariable`, `@RequestParam` y `@RequestBody`.
- **`ResponseEntity`:** control de estado, cabeceras y cuerpo.

### Inyección de dependencias

- **IoC y DI:** el contenedor crea y entrega las dependencias.
- **`@Component`, `@Service`, `@Repository`:** registro de componentes.
- **Inyección por constructor:** la recomendada, con campos `final`.

### Excepciones y errores en servicios

- **`ResponseStatusException`:** error con estado desde cualquier capa.
- **`@ControllerAdvice`:** manejador global de excepciones.
- **ProblemDetails:** el formato RFC 9457 de los errores.

### DTOs y validación

- **DTO por dirección:** lo que entra y lo que sale, sin exponer el modelo.
- **`jakarta.validation`:** `@NotBlank`, `@Min` y compañía sobre el DTO.
- **`@Valid`:** el interruptor que activa la validación en el controlador.

### Configuración y logging

- **Perfiles:** `application.properties` global y `application-{perfil}.properties`.
- **`@Value`:** las claves de configuración dentro del código.
- **`logging.level`:** niveles por paquete según el entorno.

### Pruebas de servicios

- **`@SpringBootTest`:** el contexto entero dentro del test.
- **MockMvc:** peticiones simuladas con `perform` y `andExpect`.
- **`@MockitoBean`:** dobles dentro del contexto (antes `@MockBean`).

### Arquitectura limpia

- **Capas:** dominio, aplicación e infraestructura, con dependencias hacia dentro.
- **Repositorio como contrato:** interfaz en el dominio, implementación fuera.

### Spring Data JPA

- **`@Entity` y `@Id`:** la clase es tabla y la clave se genera.
- **`JpaRepository`:** CRUD gratis y consultas derivadas del nombre.
- **`@Transactional`:** el todo o nada de las escrituras.

### NoSQL: MongoDB y Cassandra

- **MongoDB:** documentos flexibles con `@Document` y `MongoRepository`.
- **Cassandra:** primero las consultas, después las tablas; partition key y desnormalización.

### Caché con Redis

- **`@EnableCaching` y `@Cacheable`:** el interruptor y la anotación.
- **`@CacheEvict`:** invalidación cuando el dato cambia.

### Transacciones y concurrencia

- **`@Transactional`:** agrupa escrituras; `readOnly` para lecturas.
- **`@Version`:** bloqueo optimista frente a la carrera de dos usuarios.

### Autenticación con JWT

- **Contraseñas cifradas** con `PasswordEncoder`.
- **JWT:** `cabecera.cuerpo.firma`; la firma se verifica con `verify`.
- **Filtro JWT:** convierte la cabecera en usuario autenticado.

### Autorización

- **Roles y autoridades:** con el prefijo `ROLE_` para `hasRole`.
- **`@PreAuthorize`:** permisos por método con `@EnableMethodSecurity`.
- **`401` frente a `403`:** sin identidad frente a sin permiso.

### WebSockets

- **Conexión persistente** frente al sondeo de HTTP.
- **Handler y sesiones:** `TextWebSocketHandler` con su conjunto de sesiones.

### GraphQL

- **Un solo endpoint** donde el cliente pide los campos que necesita.
- **SDL y resolvers:** `schema.graphqls` con `@QueryMapping` y `@MutationMapping`.

### Ficheros, email y tareas

- **`MultipartFile`:** subida de ficheros con ruta configurable.
- **`JavaMailSender`:** correos simples y HTML con Mailtrap en desarrollo.
- **`@Scheduled`:** tareas con `fixedRate`, `fixedDelay` y cron.

### Optimización

- **Paginación:** `Pageable` y `Page`; nunca un `findAll()` en producción.
- **Rate limiting:** token bucket y el código `429`.
- **Actuator:** `GET /actuator/health` con estado y componentes.

### Documentación con springdoc

- **springdoc 3.x:** la versión para Spring Boot 4; genera OpenAPI y Swagger UI.
- **Anotaciones:** `@Operation`, `@ApiResponses` y `@Schema` con ejemplos.

### Docker y despliegue

- **Multi-stage:** compila en una etapa y ejecuta en otra ligera.
- **Compose:** varios servicios con un solo fichero y volúmenes.

### API Gateway

- **Puerta única:** enruta, reescribe, filtra y balancea.
- **Spring Cloud Gateway:** rutas con predicados y filtros, con `lb://`.

## 35.3. Herramientas y perfiles

### SDK y CLI

- **`java -version`**: comprueba la versión del JDK instalado.
- **`.\gradlew.bat build`**: compila y ejecuta los tests.
- **`.\gradlew.bat bootRun`**: arranca el servicio Spring Boot.
- **`.\gradlew.bat test`**: solo las pruebas, con informe en `build/reports`.

### Dependencias habituales

- **`spring-boot-starter-webmvc`**: controladores REST y Tomcat embebido.
- **`spring-boot-starter-data-jpa`** y **`-mongodb`**: persistencia relacional y de documentos.
- **`spring-boot-starter-security`** y **`java-jwt`**: autenticación con token.
- **`spring-boot-starter-validation`**, **`-cache`**, **`-actuator`**, **`-websocket`**: según el punto.
- **`springdoc-openapi-starter-webmvc-ui:3.3.1`**: documentación de la API.

### IDE

- **JetBrains Rider** es el IDE principal del ciclo, también para Java.
- **IntelliJ IDEA** es la alternativa de JetBrains centrada en Java.
- **Visual Studio Code** sirve como editor ligero multiplataforma.

## 35.4. Errores comunes a evitar

| Error | Por qué está mal | Cómo evitarlo |
|-------|------------------|---------------|
| **Ejecutar `run` sin `build`** | El error tarda en aparecer | Compilar antes de cada ejecución |
| **Comparar cadenas con `==`** | Compara referencias | Usar `equals` |
| **`@Valid` olvidado** | La validación no se ejecuta | Pegarlo siempre a `@RequestBody` |
| **`@EnableCaching` ausente** | `@Cacheable` no hace nada | Ponerlo en la clase principal |
| **Token decodificado sin verificar** | Cualquiera fabrica uno válido | `JWT.require(...).verify(...)` |
| **`ROLE_` sin prefijo** | `hasRole` no encuentra nada | Prefijo al crear las autoridades |
| **`findAll()` sin paginación** | La memoria crece con la tabla | `Pageable` en todo listado |
| **Fichero sin `try-with-resources`** | Fugas de recursos | Cerrar siempre en el propio `try` |
| **`javax.*` en proyectos nuevos** | No compila desde Spring Boot 3 | `jakarta.*` desde el primer import |
| **Métodos de negocio en español** | Rompe la convención del curso | `findAll`, `findById`, `create` |
| **Dockerfile con el JDK en runtime** | Imagen pesada sin necesidad | Multi-stage con JRE al final |
| **Ruta relativa sin mirar `user.dir`** | El fichero cae en otro sitio | Comprobar el directorio de trabajo |

## 35.5. Checklist de supervivencia

Antes de dar por cerrada la unidad, asegúrate de poder responder **SÍ** a estas preguntas:

- [ ] ¿Compilo y arranco un proyecto con el Wrapper y el Initializr?
- [ ] ¿Traduzco un modelo de C# a Java con records, streams y Optional?
- [ ] ¿Creo un servicio Spring Boot y lo pruebo con peticiones reales?
- [ ] ¿Inyecto dependencias por constructor y explico qué hace el contenedor?
- [ ] ¿Separo la forma de entrada con DTOs y la valido con `@Valid`?
- [ ] ¿Agrupo escrituras con `@Transactional` y detecto una carrera con `@Version`?
- [ ] ¿Genero, verifico y filtro tokens JWT con `JwtService`?
- [ ] ¿Protejo rutas y métodos con `401` y `403` bien diferenciados?
- [ ] ¿Consulto bases de datos con JPA, Mongo y CQL según el caso?
- [ ] ¿Pagino, comprimo y limito peticiones midiendo con Actuator?
- [ ] ¿Documento la API con springdoc y la pruebo desde Swagger UI?
- [ ] ¿Contenedorizo el servicio con Docker y lo levanto con Compose?

> 🔧 **Truco:** si al mirar un endpoint sabes de memoria su ruta, su código de estado y qué anotación lo protege, la unidad está aprendida.

## 35.6. Glosario de términos

| Término | Definición |
|---------|------------|
| **JVM** | Máquina virtual que ejecuta el bytecode de Java |
| **Gradle Wrapper** | Script que ejecuta Gradle sin instalarlo |
| **Starter** | Dependencia con nombre de tarea que trae un ecosistema |
| **Bean** | Objeto gestionado por el contenedor de Spring |
| **IoC / DI** | Contenedor crea y entrega las dependencias |
| **Stream** | Flujo de datos perezoso sobre una colección |
| **DTO** | Objeto que transporta datos entre capas |
| **JWT** | Token firmado con cabecera, cuerpo y firma |
| **ORM** | Mapeo objeto-relacional: clases a tablas |
| **Partición** | Unidad de distribución de datos en Cassandra |
| **Token bucket** | Algoritmo de límite de peticiones por ventana |
| **ProblemDetails** | Formato RFC 9457 de los errores HTTP |
| **Gateway** | Puerta única que enruta peticiones a los servicios |
| **Contenedor** | Instancia en ejecución de una imagen Docker |

## 35.7. Ejercicios de repaso

1. **Traducción:** escribe en Java un `record` con validación, su DTO de entrada con `@NotBlank` y el mapper con `toModel` y `toResponse`.

2. **Streams:** dada una lista de `Producto`, escribe un flujo que devuelva el precio medio por categoría sin usar bucles.

3. **Seguridad:** explica con tus palabras la diferencia entre `401` y `403`, y anota qué anotación produce cada uno.

4. **Persistencia:** diseña la entidad `Pedido` con su relación `@OneToMany` hacia `LineaPedido`, indicando qué lado lleva la clave foránea.

5. **Transacciones:** dibuja el ciclo de una transacción y explica qué pasa si la tercera operación lanza una excepción.

6. **Despliegue:** escribe el Dockerfile multi-stage de un servicio con Gradle y anota por qué las dependencias van antes que el código.

## 35.8. ¿Qué viene después?

La unidad cierra con la base para cualquier proyecto de servicios en la JVM: modelas, persistes, proteges, documentas y despliegas. Lo que viene es ponerlo todo junto en el proyecto práctico de la unidad y en las prácticas de evaluación, donde tocará decidir tú la arquitectura de principio a fin.

> 📌 **Ejemplo real:** el servicio que montaste en el punto 13 con sus capas, sus pruebas y su contenedor es, a escala, el esqueleto de las APIs que sostienen aplicaciones como las que usas a diario.

### Buenas prácticas

- [ ] Revisa el Wrapper y el arranque antes de tocar código nuevo
- [ ] Mapea DTOs en la frontera y deja el modelo dentro
- [ ] Valida siempre con `@Valid` y prueba los cuatro caminos: `200`, `201`, `400` y `404`
- [ ] Agrupa las escrituras con `@Transactional` antes de tocar datos
- [ ] Verifica los tokens y protege rutas con `401` y `403` correctos
- [ ] Pagina, comprime y mide con Actuator antes de hablar de optimización
- [ ] Documenta con springdoc y contenedoriza con multi-stage
- [ ] Mantén los nombres de métodos en inglés, como el resto del curso

## 35.9. Mapa de conexiones entre temas

```mermaid
graph LR
    UD01[UD01: Introducción al desarrollo web] --> UD02[UD02: Desarrollo web en entorno servidor]
    UD02 --> UD03[UD03: Desarrollo de páginas web dinámicas en .NET]
    UD03 --> UD04[UD04: Aplicaciones web híbridas y componentes de servidor en .NET]
    UD04 --> UD05[UD05: Desarrollo de servicios web en JVM]

    UD01 -.->|HTTP, arquitecturas y C#| UD02
    UD02 -.->|servicios, EF Core y configuración| UD03
    UD03 -.->|Razor, MVC, páginas y despliegue| UD04
    UD04 -.->|componentes e interacción en la web| UD05

    style UD01 fill:#4CAF50,color:#fff
    style UD02 fill:#2196F3,color:#fff
    style UD03 fill:#FF9800,color:#fff
    style UD04 fill:#9C27B0,color:#fff
    style UD05 fill:#f44336,color:#fff
```
