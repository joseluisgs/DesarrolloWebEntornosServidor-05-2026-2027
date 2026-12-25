- [12. Resumen del apartado de bases de Java](#12-resumen-del-apartado-de-bases-de-java)
  - [12.1. Mapa conceptual del apartado](#121-mapa-conceptual-del-apartado)
  - [12.2. Conceptos clave](#122-conceptos-clave)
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
  - [12.3. Herramientas y perfiles](#123-herramientas-y-perfiles)
  - [12.4. Errores comunes a evitar](#124-errores-comunes-a-evitar)
  - [12.5. Checklist de supervivencia](#125-checklist-de-supervivencia)
  - [12.6. Glosario de términos](#126-glosario-de-términos)
  - [12.7. Ejercicios de repaso](#127-ejercicios-de-repaso)
  - [12.8. ¿Qué viene después?](#128-qué-viene-después)
    - [Buenas prácticas](#buenas-prácticas)
  - [12.9. Mapa de conexiones entre temas](#129-mapa-de-conexiones-entre-temas)



# 12. Resumen del apartado de bases de Java

> 💡 **Punto de partida:** Has llegado al final del puente entre los dos lenguajes. Si ayer leías C# y no distinguías un `import` de un `using`, hoy ya sabes dónde vive LINQ en Java, cómo se cierra un fichero y qué hacer cuando un hilo toca un dato compartido. Repasa el mapa, comprueba lo que sabes y cierra el apartado antes de dar el salto a Spring Boot.

En este punto repasas los doce primeros puntos de la unidad, consolidas el vocabulario técnico y te preparas con las preguntas y comprobaciones del apartado.

**Objetivos de aprendizaje:**

- Repasar los conceptos fundamentales del apartado
- Consolidar el vocabulario técnico de la JVM
- Tener una referencia rápida para el examen

## 12.1. Mapa conceptual del apartado

```mermaid
graph TD
    A[Apdo. Bases de Java frente a C#] --> B[Guía de supervivencia]
    A --> C[Java frente a C#]
    A --> D[POO y records]
    A --> I[Gestión de paquetes y utilidades]
    A --> E[Ficheros y formatos]
    A --> F[Streams y colecciones]
    A --> J[Logging]
    A --> G[Concurrencia y asíncrono]
    A --> H[Excepciones y patrón result]
    A --> K[Pruebas con JUnit y Mockito]
    A --> L[SQLite con JDBI]
    A --> M[APIs con Retrofit]
    B --> B1[JDK, JVM y Gradle Wrapper]
    C --> C1[Tabla puente de sintaxis]
    D --> D1[Clases, interfaces y sealed]
    I --> I1[Anotaciones y documentación]
    E --> E1[NIO.2, CSV y JSON]
    F --> F1[Operaciones y coleccionadores]
    J --> J1[Niveles y patrones de mensaje]
    G --> G1[Hilos, pools y futuros]
    H --> H1[Árbol de excepciones y Result]
    K --> K1[Anotaciones, mocks y asserts]
    L --> L1[Consultas y transacciones]
    M --> M1[Rutas, convertidores y errores]
    style A fill:#2196F3,color:#fff
    style B fill:#4CAF50,color:#fff
    style C fill:#4CAF50,color:#fff
    style D fill:#4CAF50,color:#fff
    style I fill:#4CAF50,color:#fff
    style E fill:#4CAF50,color:#fff
    style F fill:#4CAF50,color:#fff
    style J fill:#4CAF50,color:#fff
    style G fill:#4CAF50,color:#fff
    style H fill:#4CAF50,color:#fff
    style K fill:#4CAF50,color:#fff
    style L fill:#4CAF50,color:#fff
    style M fill:#4CAF50,color:#fff
    style B1 fill:#607D8B,color:#fff
    style C1 fill:#607D8B,color:#fff
    style D1 fill:#607D8B,color:#fff
    style I1 fill:#607D8B,color:#fff
    style E1 fill:#607D8B,color:#fff
    style F1 fill:#607D8B,color:#fff
    style J1 fill:#607D8B,color:#fff
    style G1 fill:#607D8B,color:#fff
    style H1 fill:#607D8B,color:#fff
    style K1 fill:#607D8B,color:#fff
    style L1 fill:#607D8B,color:#fff
    style M1 fill:#607D8B,color:#fff
```

## 12.2. Conceptos clave

### Guía de supervivencia

- **JDK, JRE y JVM:** el JDK compila y contiene la JVM; la JVM ejecuta los bytecode en cada sistema.
- **Spring Initializr:** genera el proyecto con Gradle en Kotlin, Java 25 y el paquete que se le indique.
- **Gradle Wrapper:** `gradlew.bat build`, `gradlew.bat run` y `gradlew.bat test` funcionan sin instalar Gradle.
- **`build.gradle.kts`:** declara dependencias, toolchain y tareas en Kotlin DSL.
- **API REST:** los proyectos de la unidad responden JSON, sin páginas dinámicas de la JVM.

### Java frente a C#

- **Punto de entrada:** `public static void main(String[] args)`, en minúscula y sin `using`.
- **Constantes:** `final` y `static final` ocupan el lugar de `const` y de `static readonly`.
- **Nulos:** comprobación a mano y `Optional` como tipo de retorno.
- **Tabla puente:** la tabla del punto 1 resuelve casi cualquier duda de traducción.
- **Comparaciones:** `==` compara referencias y `equals` compara contenidos.

### POO y records

- **Constructores y sobrecarga:** inicialización del objeto y varias firmas con el mismo nombre.
- **Cuatro pilares:** encapsulamiento, herencia, polimorfismo y abstracción con sintaxis Java.
- **Interfaz y abstracta:** contrato sin estado frente a contrato con estado y código común.
- **`sealed` y `permits`:** cierran la jerarquía y obligan a listar las subclases.
- **`record`:** clase de datos inmutables con accessors sin `get`.

### Gestión de paquetes y utilidades

- **Gradle:** `build.gradle.kts` declara los plugins, las dependencias y las tareas; las librerías se descargan desde `mavenCentral()` y se guardan en `~/.gradle/caches`.
- **Maven:** `pom.xml` con coordenadas y ciclo de vida de fases (`compile`, `test`, `package`...); las librerías se guardan en `~/.m2/repository`.
- **Wrapper:** `gradlew` / `gradlew.bat` en Gradle y `mvnw` / `mvnw.cmd` en Maven ejecutan la versión exacta del proyecto sin instalarla.
- **Anotaciones de datos:** `@Data`, `@Getter` y `@Setter` generan los métodos de acceso de una clase con estado.
- **`@Builder`:** construcción paso a paso de objetos con muchos campos opcionales.
- **`@Slf4j`:** declara el `Logger` de la clase sin escribir la línea a mano.
- **Javadoc:** comentario `/** */` con `@param`, `@return` y `@throws` que documenta la firma.
- **Dos fases de compilación:** Lombok transforma el código antes de que lo vea el compilador.

### Ficheros y formatos

- **`Path` y `Files`:** la API moderna de ficheros con métodos estáticos.
- **`try-with-resources`:** cierra solo cualquier recurso `AutoCloseable`.
- **CSV:** texto tabular que se parsea con `split` y Streams.
- **JSON con Jackson:** `ObjectMapper` para leer y escribir objetos y listas.
- **`user.dir`:** el directorio de trabajo decide dónde cae una ruta relativa.

### Streams y colecciones

- **Genéricos:** tipo paramétrico con `extends` para lectura y `super` para escritura.
- **Listas y conjuntos:** `ArrayList` por defecto, `HashSet` sin duplicados y `TreeSet` ordenado.
- **Flujos perezosos:** operaciones intermedias encadenadas y una sola terminal.
- **Coleccionadores:** `groupingBy`, `joining`, `toMap` y `counting`.
- **`Optional`:** contenedor que obliga a preguntar si hay valor antes de cogerlo.

### Logging

- **SLF4J:** la fachada que decide qué librería de registro usa el programa.
- **Logback:** la implementación que escribe los registros, por defecto en Spring Boot.
- **Niveles:** `trace`, `debug`, `info`, `warn` y `error`, de menor a mayor gravedad.
- **Patrón de mensaje:** sustitución con llaves, `logger.info("Pedido {} de {}", id, cliente)`.
- **Configuración:** fichero `logback-spring.xml` o propiedades para fijar formato y nivel.

### Concurrencia y asíncrono

- **Sincronía y asincronía:** esperar en orden frente a lanzar y avisar al terminar.
- **Hilos y pools:** `Thread`, `Runnable` y `ExecutorService` con tamaño controlado.
- **Condiciones de carrera:** dos hilos sobre el mismo dato; se resuelven con `synchronized`.
- **`volatile`:** visibilidad inmediata de una bandera entre hilos.
- **`CompletableFuture`:** futuros encadenables con `thenApply`, `thenCombine` y `allOf`.

### Excepciones y patrón result

- **Árbol de `Throwable`:** `Error` no recuperable, `Exception` tratable.
- **Comprobadas y no comprobadas:** el compilador obliga a tratar las primeras.
- **`try`, `catch` y `finally`:** intento, respuesta por tipo y limpieza siempre.
- **Excepciones personalizadas:** clases propias con mensaje de negocio legible.
- **`Resultado`:** interfaz sellada con `Ok` y `Fallo` para los errores previstos.

### Pruebas con JUnit y Mockito

- **JUnit 5:** `@Test`, `@BeforeEach` y las aserciones de `Assertions`.
- **Patrón AAA:** organizar, ejecutar y comprobar, comentado en cada prueba.
- **Mockito:** `@Mock` crea el doble de una dependencia y `when` programa su respuesta.
- **`verify`:** comprueba que el colaborador se llamó con los argumentos esperados.
- **Unidad frente a integración:** una prueba aísla la lógica y la otra monta la pieza entera.

### SQLite con JDBI

- **JDBI:** capa ligera sobre JDBC que devuelve objetos sin recorrer `ResultSet` a mano.
- **`Jdbi.create`:** abre la conexión y registra los mapeos de tipos.
- **`@SqlQuery` y `@SqlUpdate`:** declaran la sentencia sobre los métodos de una interfaz.
- **SQLite:** base embebida en un fichero, sin servidor que levantar.
- **Transacciones:** `inTransaction` agrupa varias escrituras en un solo compromiso.

### APIs con Retrofit

- **Retrofit:** cliente HTTP declarativo montado sobre una interfaz Java.
- **`@GET` y `@POST`:** anotaciones que fijan la ruta de cada método.
- **Convertidor:** Jackson transforma la respuesta JSON en objetos del modelo.
- **Estado de la respuesta:** `Response.isSuccessful()` antes de tocar el cuerpo.
- **Encadenado:** `CompletableFuture` para lanzar la petición sin bloquear el hilo.

## 12.3. Herramientas y perfiles

### SDK y CLI

- **`java -version`**: comprueba la versión del JDK instalado.
- **`.\gradlew.bat build`**: compila y ejecuta los tests del proyecto.
- **`.\gradlew.bat run`**: arranca el punto de entrada de la aplicación.
- **`.\gradlew.bat test`**: solo los tests, con informe en `build/reports`.
- **`.\gradlew.bat bootRun`**: arranca el servicio Spring Boot en modo desarrollo.

### Initializr y dependencias

- **`gradle-project-kotlin`**: tipo de proyecto con `build.gradle.kts`.
- **`spring-boot-starter-web`**: controladores REST y servidor embebido.
- **`spring-boot-starter-data-jpa`**: acceso a bases de datos relacionales.
- **`jackson-databind`**: serialización JSON, ya incluida en los proyectos web.
- **`h2` y `sqlite-jdbc`**: bases de datos embebidas para practicar.

### IDE

- **JetBrains Rider** es el IDE principal del ciclo, también para Java y la JVM.
- **IntelliJ IDEA** es la alternativa de JetBrains centrada en Java.
- **Visual Studio Code** sirve como editor ligero multiplataforma.

## 12.4. Errores comunes a evitar

| Error | Por qué está mal | Cómo evitarlo |
|-------|------------------|---------------|
| **Ejecutar `run` sin `build` previo** | El error de compilación aparece tarde | Compilar antes de cada ejecución |
| **Comparar cadenas con `==`** | Compara referencias, no contenido | Usar `equals` siempre |
| **Usar `int` en un genérico** | Java no acepta primitivos en tipos | `List<Integer>` con su envoltorio |
| **`Optional` como atributo** | Esconde el problema en vez de resolverlo | `Optional` solo en retornos |
| **`catch` vacío** | El error desaparece y aparece más lejos | Registrar con mensaje y contexto |
| **Rutas relativas a ciegas** | `user.dir` cambia según cómo se ejecute | Comprobar el directorio antes |
| **Un hilo por tarea** | Cuesta memoria y tiempo de creación | Usar un `ExecutorService` |
| **`join` en medio de la cadena** | Anula el beneficio del asíncrono | `join` solo al final del encadenado |
| **Parsear CSV con comas dentro** | El `split` parte el valor por la mitad | Validar columnas o usar biblioteca |
| **Olvidar cerrar recursos** | Fugas de ficheros y conexiones | `try-with-resources` siempre |

## 12.5. Checklist de supervivencia

Antes de dar por cerrado el apartado, asegúrate de poder responder **SÍ** a estas preguntas:

- [ ] ¿Señalo la JVM, el JDK y el JRE y explico para qué sirve cada uno?
- [ ] ¿Genero un proyecto con Initializr y lo compilo con el Wrapper?
- [ ] ¿Traduzco un `record` de C# a uno de Java sin mirar apuntes?
- [ ] ¿Escribo un `filter` con Streams y sé qué operación lo cierra?
- [ ] ¿Leo un CSV y escribo un JSON en el mismo programa?
- [ ] ¿Encadeno dos futuros con `thenCombine` y manejo su error?
- [ ] ¿Distingo una excepción comprobada de una no comprobada y sé cuándo capturar?
- [ ] ¿Declaro una interfaz sellada con `Ok` y `Fallo` y la consumo con `switch`?

> 🔧 **Truco:** si al mirar una línea de C# te sale la palabra de Java sin pensar, el apartado está aprendido; si te paras, repasa la tabla puente del punto 1.

## 12.6. Glosario de términos

| Término | Definición |
|---------|------------|
| **JDK** | Kit de desarrollo: compilador, herramientas y librerías estándar |
| **JVM** | Máquina virtual que ejecuta el bytecode de Java |
| **Gradle Wrapper** | Script incluido en el proyecto para ejecutar Gradle sin instalarlo |
| **Kotlin DSL** | Sintaxis de configuración de Gradle basada en Kotlin |
| **`record`** | Clase de datos inmutable generada por el compilador |
| **Interfaz `sealed`** | Interfaz cuyas implementaciones se enumeran con `permits` |
| **Stream** | Flujo de datos perezoso sobre una colección |
| **Colector** | Operación terminal que recoge un flujo en una colección o cadena |
| **`Optional`** | Contenedor de un valor que puede no estar presente |
| **Pool de hilos** | Conjunto fijo de hilos reutilizados para ejecutar tareas |
| **Condición de carrera** | Resultado indeterminado por acceso simultáneo al mismo dato |
| **`CompletableFuture`** | Futuro encadenable que representa un valor aún no disponible |
| **Excepción comprobada** | Excepción que el compilador obliga a capturar o declarar |
| **Patrón result** | Devolver el resultado o el error en el mismo valor, sin lanzar nada |

## 12.7. Ejercicios de repaso

1. **Diferencias:** escribe tres diferencias entre C# y Java en el punto de entrada, en las constantes y en las propiedades.

2. **Tabla puente:** traduce a Java estas líneas de C#: `const int Max = 10;`, `public string Nombre { get; set; }` y `var lista = new List<int>();`.

3. **Streams:** dada una lista de `Producto`, escribe un flujo que devuelva los nombres de los activos ordenados por precio de mayor a menor.

4. **Ficheros:** explica qué hace este código y qué fallaría si el fichero no existe: `try (var l = Files.lines(Path.of("a.txt"))) { l.forEach(System.out::println); } catch (IOException e) { ... }`.

5. **Concurrencia:** describe con tus palabras una condición de carrera y pon un ejemplo de contador perdido.

6. **Errores:** decide si cada caso va con excepción o con `Resultado`: el disco no responde, el precio es negativo, no existe el usuario y el fichero de configuración falta.

## 12.8. ¿Qué viene después?

En el apartado **Servicios web con Spring Boot** montas sobre estas bases la segunda mitad de la unidad: controladores REST, inyección de dependencias, acceso a bases de datos con JPA, seguridad con JWT y despliegue con Docker. Todo lo que has practicado aquí, desde los `record` hasta los `CompletableFuture`, aparece dentro de un servicio real.

> 📌 **Ejemplo real:** Netflix expone APIs REST que devuelven JSON a la aplicación de la tele. En el siguiente apartado escribes el servidor de ese estilo: recibe peticiones HTTP, consulta la base de datos y responde con objetos convertidos a JSON.

### Buenas prácticas

- [ ] Compila con el Wrapper antes de cada ejecución y lee el primer error que salga
- [ ] Mantén la tabla puente a mano mientras traduzcas el primer proyecto
- [ ] Cierra siempre los recursos con `try-with-resources`
- [ ] Usa `Optional` en retornos y `Resultado` para los errores de negocio previstos
- [ ] Comprueba `user.dir` antes de programar una ruta de fichero
- [ ] Ejecuta el proyecto desde el IDE y desde la terminal al menos una vez

## 12.9. Mapa de conexiones entre temas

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
