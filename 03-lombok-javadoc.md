- [3. Gestión de paquetes y utilidades](#3-gestión-de-paquetes-y-utilidades)
  - [3.1. Gestión de paquetes: Gradle y Maven](#31-gestión-de-paquetes-gradle-y-maven)
    - [3.1.1. Cómo funciona Gradle](#311-cómo-funciona-gradle)
    - [3.1.2. Añadir librerías en Gradle](#312-añadir-librerías-en-gradle)
    - [3.1.3. Cómo funciona Maven y cómo añade librerías](#313-cómo-funciona-maven-y-cómo-añade-librerías)
    - [3.1.4. Gradle frente a Maven](#314-gradle-frente-a-maven)
  - [3.2. Lombok: el código que no quieres escribir](#32-lombok-el-código-que-no-quieres-escribir)
    - [3.2.1. El código que no quieres escribir](#321-el-código-que-no-quieres-escribir)
    - [3.2.2. Configurar Lombok en el proyecto](#322-configurar-lombok-en-el-proyecto)
  - [3.3. Las anotaciones de datos](#33-las-anotaciones-de-datos)
  - [3.4. Constructores y el patrón builder](#34-constructores-y-el-patrón-builder)
  - [3.5. Lombok frente a records](#35-lombok-frente-a-records)
  - [3.6. Los tres tipos de comentario](#36-los-tres-tipos-de-comentario)
  - [3.7. Documentar con Javadoc](#37-documentar-con-javadoc)
  - [3.8. Generar la documentación](#38-generar-la-documentación)
  - [3.9. Buenas prácticas](#39-buenas-prácticas)
  - [3.10. Reto: modelo de Funkos con Lombok y Javadoc](#310-reto-modelo-de-funkos-con-lombok-y-javadoc)
    - [3.10.1. Contexto](#3101-contexto)
    - [3.10.2. Modelo de datos](#3102-modelo-de-datos)
    - [3.10.3. Almacenamiento](#3103-almacenamiento)
    - [3.10.4. Retos](#3104-retos)



# 3. Gestión de paquetes y utilidades

> 💡 **Punto de partida:** Abres la clase `Producto` de un proyecto Java y ves cuatro anotaciones (`@Data`, `@Builder`…) antes del primer atributo, y encima un bloque de comentario que explica para qué sirve la clase. El resto del fichero tiene tres líneas. Ese código no lo escribió el programador a mano: lo genera Lombok, y el comentario es Javadoc. Antes de poder usar Lombok, el proyecto tiene que descargarlo, y de eso se encargan Gradle o Maven. En este punto aprendes a manejar las dos cosas.

En este punto aprenderás primero cómo funcionan Gradle y Maven y cómo añaden librerías al proyecto; después, a eliminar el código repetitivo de las clases con estado usando las anotaciones de Lombok, a construir objetos paso a paso con `@Builder`, a distinguir cuándo conviene Lombok y cuándo un `record`, y a documentar tus clases con Javadoc y generar su documentación.

**Objetivos de aprendizaje:**

- Explicar cómo funcionan Gradle y Maven y cómo se añaden librerías con ellos
- Explicar qué es el código repetitivo y por qué ahorra tiempo eliminarlo
- Configurar Lombok en un proyecto Gradle con el Wrapper
- Usar `@Data`, `@Getter`, `@Setter` y `@Builder` en una clase
- Elegir entre una clase con Lombok y un `record`
- Escribir comentarios `//`, `/* */` y `/** */` con su propósito
- Documentar clases y métodos con Javadoc (`@param`, `@return`, `@throws`)
- Generar la documentación del proyecto con Gradle

📌 **Ejemplo real:** los equipos de Instagram escriben cada entidad del sistema una sola vez con Lombok; los getters, los constructores y las comparaciones los genera el compilador. El tiempo que se ahorra se va en las pruebas del punto 9.

## 3.1. Gestión de paquetes: Gradle y Maven

Hasta ahora tus programas usaban solo lo que trae el JDK. Para Lombok, JUnit, JDBI o Retrofit necesitas librerías externas, y en Java no se copian a mano dentro del proyecto: las descarga y coordina un **gestor de construcción**. Los dos que te vas a encontrar son **Gradle**, que es el que usan los proyectos de esta unidad, y **Maven**, el más veterano, presente en muchos proyectos heredados y en la mayoría de las librerías que consultarás. Ambos hacen lo mismo: leen la configuración del proyecto, descargan sus librerías, compilan el código, ejecutan los tests y empaquetan el resultado.

> 📝 **Nota:** en Java la palabra *paquete* también nombra el espacio de nombres de las clases (`package dev.joseluisgs.productos`). En este apartado la usamos en el otro sentido, el de las dependencias externas, como los paquetes NuGet de .NET.

### 3.1.1. Cómo funciona Gradle

Gradle lee la configuración de dos ficheros: `settings.gradle.kts`, que fija el nombre del proyecto y qué módulos lo forman, y `build.gradle.kts`, que aplica los plugins, declara las dependencias y registra las tareas. Se escriben en Kotlin DSL; en proyectos antiguos verás `build.gradle` y `settings.gradle` con Groovy, la sintaxis anterior.

Gradle construye el proyecto ejecutando **tareas**, y cada orden que lanzas desde la terminal es una tarea o un grupo de tareas. Los plugins son los que las aportan: el plugin `java` añade `compileJava`, `test` y `javadoc`; el plugin `application` añade `run`; y más adelante, el plugin de Spring Boot añadirá `bootRun` y `bootJar`.

| Fase | Qué hace |
|------|----------|
| **Inicialización** | Lee `settings.gradle.kts` y decide qué proyectos participan |
| **Configuración** | Evalúa los `build.gradle.kts`, registra las tareas y arma el grafo |
| **Ejecución** | Ejecuta las tareas pedidas y las que dependen de ellas |

Cada tarea declara sus entradas y sus salidas, así que Gradle sabe si está al día: si no ha cambiado nada, no la repite. Por eso un segundo `build` tarda mucho menos que el primero.

El **Gradle Wrapper** es un lanzador que viaja dentro del proyecto (`gradlew` para Linux y macOS, `gradlew.bat` para Windows) y se descarga y usa la versión exacta de Gradle indicada en `gradle/wrapper/gradle-wrapper.properties`. Por eso no hace falta instalar Gradle en el equipo ni preocuparse de qué versión tiene cada uno. El **demonio** es un proceso de Gradle que queda vivo entre una orden y la siguiente para arrancar más rápido; puedes verlo con `.\gradlew.bat --status` y pararlo con `.\gradlew.bat --stop`. Todo lo que Gradle descarga (Gradle, plugins y librerías) se guarda en la carpeta `~/.gradle` (en Windows, `%USERPROFILE%\.gradle`); los resultados de compilar el proyecto van a `build/`.

### 3.1.2. Añadir librerías en Gradle

Una librería no se instala con un comando dentro del proyecto: se declara en el bloque `dependencies` del `build.gradle.kts` y Gradle la resuelve cuando compila. Resolver significa buscarla en los repositorios declarados en `repositories` (en Java, casi siempre `mavenCentral()`), descargarla en la caché local `~/.gradle/caches` y llevarse también las librerías de las que dependa. A partir de ahí, las compilaciones siguientes tiran de la caché y no repiten la descarga.

> ⚠️ **Advertencia:** Maven trae Maven Central como repositorio por defecto; Gradle no trae ninguno. Si falta `repositories { mavenCentral() }`, Gradle no encontrará la librería aunque hayas escrito bien sus coordenadas.

Cada librería se identifica por tres coordenadas: `grupo:artefacto:versión`. Este es el bloque que añade la librería de logging que acompaña a Lombok en el proyecto:

```kotlin
repositories {
    mavenCentral()
}

dependencies {
    implementation("ch.qos.logback:logback-classic:1.5.13")
}
```

La configuración que envuelve la coordenada decide en qué momento se necesita la librería:

| Configuración | Para qué sirve | Ejemplo |
|---------------|----------------|---------|
| **`implementation`** | Compilar y ejecutar; tu código la usa directamente | JDBI, Retrofit |
| **`compileOnly`** | Solo al compilar; al ejecutar lo aporta el entorno | Lombok declarado a mano |
| **`annotationProcessor`** | Procesadores de anotaciones que generan código al compilar | Lombok declarado a mano |
| **`runtimeOnly`** | Solo al ejecutar; tu código no la nombra | Driver de SQLite o PostgreSQL |
| **`testImplementation`** | Compilar y ejecutar los tests | JUnit, Mockito |
| **`testRuntimeOnly`** | Solo para arrancar los tests | `junit-platform-launcher` |
| **`developmentOnly`** | Solo en desarrollo | DevTools de Spring Boot |

La versión se escribe cuando nadie la gestiona por ti, como en `implementation("org.jdbi:jdbi3-core:3.49.5")`. En los proyectos con Spring Boot (punto 13) el plugin de Boot aplica su BOM (su tabla de versiones compatibles) y los starters se escriben sin versión; en esta parte de Java cada librería lleva la suya.

> 📝 **Nota:** en proyectos grandes las versiones suelen centralizarse en `gradle/libs.versions.toml`, el catálogo de versiones que genera `gradle init`. Es una comodidad para no repetir números; el mecanismo es el mismo.

> ⚠️ **Advertencia:** después de tocar el `build.gradle.kts` hay que volver a lanzar `.\gradlew.bat build`. Si cambias una versión y parece que Gradle no se entera, `.\gradlew.bat build --refresh-dependencies` le obliga a comprobar de nuevo los repositorios.

> 💡 **Consejo:** la guía de supervivencia (punto 00, apartado 4) tiene la chuleta de comandos de Gradle: `dependencies` para ver el árbol completo, `dependencyInsight` para saber de dónde sale una versión y `--offline` para compilar sin red.

### 3.1.3. Cómo funciona Maven y cómo añade librerías

Maven guarda la configuración del proyecto en un único fichero XML, el `pom.xml` (Project Object Model). Cada proyecto se identifica por sus coordenadas (`groupId`, `artifactId` y `version`), y en el POM van las dependencias, los plugins, las propiedades y, si lo tiene, el proyecto padre del que hereda configuración. Su wrapper se llama `mvnw` en Linux y macOS y `mvnw.cmd` en Windows; Spring Initializr lo incluye si eliges Maven, y si no, se genera con `mvn wrapper:wrapper`.

Maven no tiene tareas libres como Gradle: tiene un ciclo de vida fijo de fases que se ejecutan siempre en el mismo orden. Las más usadas del ciclo `default`:

| Fase | Qué hace |
|------|----------|
| `validate` | Comprueba que el `pom.xml` es correcto |
| `compile` | Compila el código fuente |
| `test` | Ejecuta los tests |
| `package` | Empaqueta el jar en `target/` |
| `verify` | Pasa las comprobaciones de integración y calidad |
| `install` | Copia el artefacto terminado al repositorio local `~/.m2/repository` |
| `deploy` | Publica el artefacto en un repositorio remoto |

Cuando pides una fase, Maven ejecuta todas las anteriores: `mvn package` valida, compila, prueba y empaqueta. Además del ciclo `default` están `clean` (borra `target/`) y `site` (genera la documentación del proyecto). Cada fase delega en un plugin: `maven-compiler-plugin` compila, `maven-surefire-plugin` ejecuta los tests, `maven-jar-plugin` empaqueta; más adelante, `spring-boot-maven-plugin` aportará `mvn spring-boot:run`.

Las librerías también se declaran en el `pom.xml`, dentro de `<dependencies>`, y se descargan en el repositorio local `~/.m2/repository`. Maven Central viene configurado por defecto. Ojo con una confusión muy común: `mvn install` no instala librerías de terceros; publica tu propio proyecto en `~/.m2/repository` para que otro proyecto tuyo pueda depender de él.

```xml
<dependencies>
    <dependency>
        <groupId>ch.qos.logback</groupId>
        <artifactId>logback-classic</artifactId>
        <version>1.5.13</version>
    </dependency>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.10.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

El elemento `<scope>` es el equivalente al tipo de configuración de Gradle:

| Scope | Cuándo se usa | Equivalente en Gradle |
|-------|---------------|-----------------------|
| `compile` | Compilar y ejecutar; es el que se aplica si no escribes `<scope>` | `implementation` |
| `provided` | Solo al compilar; al ejecutar lo aporta el entorno | `compileOnly` |
| `runtime` | Solo al ejecutar | `runtimeOnly` |
| `test` | Compilar y ejecutar los tests | `testImplementation` |
| `import` | Importa un BOM dentro de `<dependencyManagement>` | `platform(...)` |

En un proyecto Spring Boot con Maven, el `pom.xml` hereda de `spring-boot-starter-parent`, que actúa como el BOM de Gradle: los starters se añaden sin `<version>` y la versión la pone el padre.

### 3.1.4. Gradle frente a Maven

Ninguno de los dos es mejor en todo. Maven es más rígido y predecible: cualquier proyecto Maven se construye con las mismas fases. Gradle es más flexible y rápido en proyectos grandes, porque sus tareas solo se rehacen cuando cambian sus entradas y el demonio evita arrancar de cero en cada orden. En esta unidad usamos Gradle con Kotlin DSL; Maven te lo encontrarás en proyectos heredados y en la documentación de muchas librerías, así que conviene saber leer los dos.

| Aspecto | Gradle | Maven |
|---------|--------|-------|
| Fichero de construcción | `build.gradle.kts` (Kotlin DSL) y `settings.gradle.kts` | `pom.xml` (XML) |
| Modelo | Tareas con entradas y salidas que forman un grafo | Ciclo de vida fijo de fases que delegan en plugins |
| Declarar una dependencia | `implementation("grupo:artefacto:versión")` | `<dependency>` con `groupId`, `artifactId`, `version` y `<scope>` |
| Versiones gestionadas | Plugin de Spring Boot o BOM con `platform(...)` | `spring-boot-starter-parent` o `<dependencyManagement>` |
| Repositorio por defecto | Ninguno: hay que declarar `mavenCentral()` | Maven Central |
| Caché local | `~/.gradle/caches` | `~/.m2/repository` |
| Wrapper | `gradlew` / `gradlew.bat` | `mvnw` / `mvnw.cmd` |
| Compilar y empaquetar | `.\gradlew.bat build` | `mvn package` |
| Limpiar las salidas | `.\gradlew.bat clean` (borra `build/`) | `mvn clean` (borra `target/`) |
| Ver el árbol de dependencias | `.\gradlew.bat dependencies` | `mvn dependency:tree` |
| Ejecutar Spring Boot | `.\gradlew.bat bootRun` | `mvn spring-boot:run` |

> 💡 **Consejo:** los comandos de ambos están en la guía de supervivencia (punto 00, apartado 4). Aquí queda la teoría y allí la chuleta para copiar y pegar.

📌 **Ejemplo real:** Maven Central. Es el repositorio público donde se publican las librerías Java con sus coordenadas y su POM; Gradle y Maven lo consultan para descargar Logback, JDBI, Retrofit o el driver de PostgreSQL. La librería `ch.qos.logback:logback-classic:1.5.13` que estás usando en el curso vive ahí.

## 3.2. Lombok: el código que no quieres escribir

Lombok es una librería que genera por ti el código repetitivo de las clases con estado. En este apartado ves primero por qué ese código sobra y después cómo se añade Lombok al proyecto.

### 3.2.1. El código que no quieres escribir

En Java, una clase con estado necesita mucho cortejo: getters, setters, constructores, `toString`, `equals` y `hashCode`. Todo eso es código predecible: su contenido no depende de la lógica, solo de los atributos. A ese código repetitivo se le llama *boilerplate*, y Lombok lo genera por ti a partir de unas anotaciones.

```java
// ❌ MALO: doce líneas que no dicen nada nuevo sobre la lógica
public class Producto
{
    private String nombre;
    private double precio;

    public Producto() { }

    public Producto(String nombre, double precio)
    {
        this.nombre = nombre;
        this.precio = precio;
    }

    public String getNombre() { return nombre; }
    public void setNombre(String nombre) { this.nombre = nombre; }
    public double getPrecio() { return precio; }
    public void setPrecio(double precio) { this.precio = precio; }
}
```

```java
// ✅ BUENO: la misma clase, con Lombok encima
@Data
public class Producto
{
    private String nombre;
    private double precio;
}
```

Las dos clases compilan a un bytecode equivalente: Lombok trabaja durante la compilación, generando el mismo código que habrías escrito a mano. La diferencia es lo que tienes que mantener.

> 📝 **Nota:** Lombok no es magia ni cambia el lenguaje: es un procesador de anotaciones que, antes de que el compilador vea tu clase, le añade los métodos que faltan. Si quitas la anotación, el código desaparece; si la dejas, el método existe y puedes usarlo igual que si lo hubieras escrito.

### 3.2.2. Configurar Lombok en el proyecto

En un proyecto Gradle con Kotlin DSL, Lombok se añade con el plugin del ecosistema, que se encarga de las dependencias internas de compilación y de pruebas:

```kotlin
plugins {
    java
    id("io.freefair.lombok") version "9.0.0"
}

dependencies {
    implementation("ch.qos.logback:logback-classic:1.5.13")
}
```

El plugin aporta el soporte de Lombok sin que tengas que declarar nada más.

> 📝 **Nota:** en Maven, Lombok se declara como dependencia con `<scope>provided</scope>` y, desde JDK 23, hay que añadirlo también en `<annotationProcessorPaths>` del `maven-compiler-plugin`. El plugin `io.freefair.lombok` de Gradle se encarga de ambas cosas por ti.

En el IDE hace falta además instalar el plugin de Lombok y habilitar el procesamiento de anotaciones, sobre todo en IntelliJ IDEA; sin eso, el editor subraya en rojo métodos que en realidad existen.

```powershell
.\gradlew.bat build
```

Si la compilación pasa, Lombok está haciendo su trabajo: los métodos generados están disponibles para el resto del proyecto.

> ⚠️ **Advertencia:** el síntoma clásico de que falta el plugin del IDE es que el programa compile y funcione, pero el editor marque en rojo `producto.getNombre()`. Es un problema del editor, no del código: instala el plugin de Lombok y vuelve a compilar.

## 3.3. Las anotaciones de datos

Las anotaciones se aplican a la clase y generan bloques completos de métodos. Estas son las que se usan todos los días:

| Anotación | Qué genera |
|-----------|-----------|
| **`@Getter`** | Un `getXxx()` por cada atributo |
| **`@Setter`** | Un `setXxx(valor)` por cada atributo |
| **`@ToString`** | Un `toString()` con el valor de cada atributo |
| **`@EqualsAndHashCode`** | `equals` y `hashCode` comparando los atributos |
| **`@Data`** | Los cuatro anteriores más el constructor sin parámetros |
| **`@NoArgsConstructor`** | Solo el constructor vacío |
| **`@AllArgsConstructor`** | Un constructor con todos los atributos |

```java
@Data // getters, setters, toString, equals, hashCode y constructor vacío
@NoArgsConstructor
@AllArgsConstructor
public class Producto
{
    private String nombre;
    private String categoria;
    private double precio;
}
```

La anotación `@Data` es el atajo total, pero conviene conocer las individuales: cuando solo quieres lectura, `@Getter` basta y deja la inmutabilidad intacta.

```java
// Solo lectura: quien recibe el objeto no puede cambiarlo
@Getter
public class Configuracion
{
    private final String rutaDatos;
    private final int tiempoEspera;

    public Configuracion(String rutaDatos, int tiempoEspera)
    {
        this.rutaDatos = rutaDatos;
        this.tiempoEspera = tiempoEspera;
    }
}
```

📌 **Ejemplo real:** en los modelos que intercambian los servicios, las entidades llevan `@Data` completo porque necesitan construirse, leerse y compararse; en las configuraciones, solo `@Getter`, porque nadie debe cambiarlas una vez creadas.

## 3.4. Constructores y el patrón builder

Cuando una clase tiene muchos atributos, el constructor con todos los parámetros se vuelve ilegible: cinco `String` seguidos y sin pista de qué va en cada sitio. El patrón builder resuelve el problema construyendo el objeto paso a paso.

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Producto
{
    private String nombre;
    private String categoria;
    private double precio;
    private int stock;
    private boolean activo;
}

// Sin builder: hay que acordarse del orden de los cinco parámetros
var a = new Producto("Teclado", "Periféricos", 59.99, 12, true);

// Con builder: se nombra cada campo y el orden deja de importar
var b = Producto.builder()
                .nombre("Teclado")
                .categoria("Periféricos")
                .precio(59.99)
                .stock(12)
                .activo(true)
                .build();
```

`@Builder` deja fuera los campos que no se toquen y los rellena con su valor por defecto, que es justo lo que necesitas cuando un objeto tiene veinte atributos y solo tres cambian en cada creación.

> 💡 **Consejo:** si tu constructor de cinco parámetros te obliga a mirar la firma cada vez que lo llamas, es el momento de añadir `@Builder`.

## 3.5. Lombok frente a records

El `record` del punto 2 resuelve el mismo problema de otra forma: inmutabilidad total y menos anotaciones. La elección no es de gustos, sino de propósito:

| Situación | Herramienta | Motivo |
|-----------|-------------|--------|
| **Objeto inmutable que solo transporta datos** | `record` | Inmutables por diseño, sin setters que mantener |
| **Entidad con identidad y estado que cambia** | Clase con `@Data` | Tiene identidad, setters y a veces lógica |
| **Objeto construido con muchos campos opcionales** | `@Builder` | El builder pide solo lo que importa |
| **Clase con lógica de negocio encima** | Clase con `@Getter` | Lombok solo aligera el acceso; la lógica es tuya |

📌 **Ejemplo real:** en una API de Netflix, el objeto que viaja por la red suele ser inmutable; el objeto que representa un usuario en sesión, con sus preferencias cambiando, es una clase con anotaciones.

## 3.6. Los tres tipos de comentario

Java distingue tres formas de comentar, y cada una tiene su sitio. Confundirlas ensucia el código o, peor, esconde la intención.

```java
// Comentario de una línea: una aclaración rápida sobre lo que hace esta línea
var total = carrito.calcularTotal();

/* Comentario de bloque: explica un trozo de varias líneas
   cuando no cabe en una sola, por ejemplo un caso especial
   del cálculo de envíos con peso y distancia. */

/** Comentario Javadoc: documenta una clase, un método o una constante
 *  y se convierte en documentación navegable. */
public double calcularTotal() { ... }
```

- **`//`**: para lo que se ve de un vistazo dentro del método. Si necesitas tres líneas seguidas, quizá mejor un nombre más claro.
- **`/* */`**: para trozos de código que se descartan temporalmente o se explican juntos.
- **`/** */`**: solo para la firma pública: clases, interfaces, métodos y constantes. Es el que convierte tu código en documentación.

> ⚠️ **Advertencia:** comentar el obvio (`// sumo el precio`) es ruido; lo que hay que comentar es el porqué (`// el envío es gratuito a partir de 50 EUR, política del 2026`). Un código sin comentarios es malo; un código con comentarios de relleno, peor.

## 3.7. Documentar con Javadoc

Javadoc es el lenguaje de los comentarios de documentación. Se coloca justo encima de la declaración y usa etiquetas estandarizadas que cualquier generador de documentación entiende.

```java
/**
 * Repositorio de productos que guarda y recupera el catálogo.
 * <p>
 * Autor: JoseLuisGS
 *
 * @author joseluisgs
 * @see dev.joseluisgs.models.Producto
 */
public interface RepositorioFunkos
{
    /**
     * Recupera todos los productos del catálogo.
     *
     * @return lista de productos, vacía si no hay ninguno
     */
    List<Funko> findAll();

    /**
     * Busca un producto por su identificador.
     *
     * @param id identificador del producto
     * @return el producto encontrado
     * @throws FiguraNoEncontradaException si no existe ningún producto con ese id
     */
    Funko findById(long id);
}
```

Las etiquetas que se usan a diario son pocas y todas significan lo mismo en cualquier proyecto:

| Etiqueta | Significado |
|----------|-------------|
| **`@param`** | Qué representa cada parámetro, con su nombre exacto |
| **`@return`** | Qué devuelve, incluidos los casos especiales |
| **`@throws`** | Qué excepciones lanza y en qué circunstancias |
| **`@author`** | Quién escribió la clase |
| **`@see`** | Relación con otras clases del proyecto |

📌 **Ejemplo real:** la documentación que lees cuando usas una librería nueva (Spring, Jackson) está escrita en Javadoc; tus compañeros de equipo navegarán por la tuya con el mismo IDE.

## 3.8. Generar la documentación

Gradle trae la tarea `javadoc` incorporada. La ejecutas desde el Wrapper y el resultado queda en `build/docs/javadoc` como un conjunto de páginas HTML navegables:

```powershell
.\gradlew.bat javadoc
```

Tras la ejecución, `build/docs/javadoc/index.html` muestra el índice con todos tus paquetes, y desde cada clase se llega a sus métodos, sus parámetros y sus excepciones. En el informe, las líneas amarillas de Javadoc avisan de etiquetas incompletas o de parámetros sin documentar; conviene dejarlas en cero antes de cerrar una clase pública.

> 💡 **Consejo:** si Javadoc avisa de un `@param` que no corresponde a ningún parámetro real, te has equivocado al renombrar uno y no te has enterado. La documentación también es una prueba.

## 3.9. Buenas prácticas

- **Lombok solo donde aporta**: clases con estado y muchos métodos de acceso; para datos puros, el `record` sigue ganando.
- **`@Getter` en lugar de `@Data` cuando no hay setters**: la inmutabilidad se defiende con menos anotaciones.
- **`@Builder` a partir de cinco atributos**: antes, el constructor ya se lee bien.
- **Documenta la firma pública**: los métodos privados no necesitan Javadoc; un buen nombre basta.
- **Comenta el porqué, no el qué**: el código cuenta lo que hace; el comentario, por qué lo hace así.
- **`javadoc` en verde antes de dar una clase por buena**: sin avisos de parámetros sin documentar.
- **Revisa el plugin del IDE**: compilar bien y ver rojo en el editor es el síntoma clásico de Lombok sin configurar.

## 3.10. Reto: modelo de Funkos con Lombok y Javadoc

### 3.10.1. Contexto

El equipo de FunkoApp ha recibido una clase modelo con getters, setters y constructores escritos a mano. La pide aligerada con Lombok y documentada con Javadoc, de modo que cualquier compañero abra el fichero y sepa qué representa la clase, qué devuelve cada método y qué excepciones puede lanzar.

### 3.10.2. Modelo de datos

Este es el modelo actual, escrito a mano, con todo el código que Lombok debe ahorrarte.

```java
public class Producto
{
    private String nombre;
    private String categoria;
    private double precio;
    private int stock;

    public Producto() { }

    public Producto(String nombre, String categoria, double precio, int stock)
    {
        this.nombre = nombre;
        this.categoria = categoria;
        this.precio = precio;
        this.stock = stock;
    }

    public String getNombre() { return nombre; }
    public void setNombre(String nombre) { this.nombre = nombre; }
    public String getCategoria() { return categoria; }
    public void setCategoria(String categoria) { this.categoria = categoria; }
    public double getPrecio() { return precio; }
    public void setPrecio(double precio) { this.precio = precio; }
    public int getStock() { return stock; }
    public void setStock(int stock) { this.stock = stock; }
}
```

### 3.10.3. Almacenamiento

El repositorio sigue en memoria, pero su interfaz es la primera que llevará Javadoc completo del proyecto.

```java
public interface RepositorioFunkos
{
    void add(Funko funko);

    List<Funko> findAll();

    List<Funko> porCategoria(String categoria);
}
```

### 3.10.4. Retos

1. **En papel primero:** enumera en una hoja los métodos que genera `@Data` sobre la clase `Producto` y compáralos con los ocho que están escritos a mano
2. Añade al proyecto el plugin `io.freefair.lombok` del apartado 3.2.2 y comprueba con `.\\gradlew.bat build` que compila sin errores
3. Reescribe la clase `Producto` con `@Data`, `@NoArgsConstructor` y `@AllArgsConstructor`, y borra los métodos manuales
4. Añade `@Builder` y crea en el `Main` un producto con el builder, dejando el `stock` sin fijar para ver su valor por defecto
5. Documenta la interfaz `RepositorioFunkos` con Javadoc: cabecera de clase y `@param` / `@return` en cada método
6. Escribe en el `Main` una llamada a cada método del repositorio y comprueba en el IDE que el tooltip de cada uno muestra tu documentación
7. Ejecuta `.\\gradlew.bat javadoc` y abre `build/docs/javadoc/index.html`; corrige cualquier aviso de parámetro sin documentar

**Puntos extra:**

- Cambia `@Data` por `@Getter` y `@Setter` solo donde haga falta y comprueba que la clase sigue funcionando igual
- Añade un `@throws` a un método que lance excepción y verifica que Javadoc lo pinta en su página

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Código repetitivo** | Getters, setters y constructores predecibles que Lombok genera |
| **`@Data`** | Atajo de getters, setters, `toString`, `equals` y `hashCode` |
| **`@Builder`** | Construcción paso a paso cuando hay muchos atributos |
| **Lombok o `record`** | Estado que cambia frente a datos que solo se transportan |
| **Tipos de comentario** | `//` para lo puntual, `/* */` para bloques, `/** */` para firmas |
| **Javadoc** | `@param`, `@return` y `@throws` en cada método público |
| **`gradlew javadoc`** | Genera la documentación HTML en `build/docs/javadoc` |

**¿Qué viene después?**

En el siguiente punto bajamos al disco con la API de ficheros de Java: leer y escribir de un golpe, cerrar recursos sin olvidarte y pasar de un CSV a un JSON sin romper nada.
