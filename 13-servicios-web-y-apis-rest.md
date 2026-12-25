- [13. Servicios web y APIs REST](#13-servicios-web-y-apis-rest)
  - [13.1. Qué es un servicio web](#131-qué-es-un-servicio-web)
  - [13.2. REST: cómo se organizan los servicios modernos](#132-rest-cómo-se-organizan-los-servicios-modernos)
  - [13.3. Recursos, rutas y códigos de estado](#133-recursos-rutas-y-códigos-de-estado)
  - [13.4. Spring y Spring Boot: el marco](#134-spring-y-spring-boot-el-marco)
    - [13.4.1. Qué es Spring](#1341-qu%C3%A9-es-spring)
    - [13.4.2. Módulos y proyectos](#1342-m%C3%B3dulos-y-proyectos)
    - [13.4.3. Qué añade Spring Boot](#1343-qu%C3%A9-a%C3%B1ade-spring-boot)
    - [13.4.4. Starters y BOM: por qué no llevan versión](#1344-starters-y-bom-por-qu%C3%A9-no-llevan-versi%C3%B3n)
  - [13.5. El primer servicio: estructura y punto de entrada](#135-el-primer-servicio-estructura-y-punto-de-entrada)
  - [13.6. El primer controlador REST](#136-el-primer-controlador-rest)
  - [13.7. Arrancar y probar el servicio](#137-arrancar-y-probar-el-servicio)
  - [13.8. Buenas prácticas](#138-buenas-prácticas)
  - [13.9. Reto: primer servicio REST de FunkoApp](#139-reto-primer-servicio-rest-de-funkoapp)
    - [13.9.1. Contexto](#1391-contexto)
    - [13.9.2. Modelo de datos](#1392-modelo-de-datos)
    - [13.9.3. Almacenamiento](#1393-almacenamiento)
    - [13.9.4. Retos](#1394-retos)



# 13. Servicios web y APIs REST

> 💡 **Punto de partida:** Abres Netflix en la tele y, en dos segundos, ya ves tu fila de "Seguir viendo". Esa fila no vive en la tele: la pide por HTTP a un servicio que está en otro país, que la calcula con lo que sabe de ti y la devuelve en JSON. Tú vas a escribir ese otro lado: el servicio que responde. En este punto arrancas tu primer API con Spring Boot.

En este punto aprenderás qué es un servicio web y qué implica que sea REST, a reconocer recursos, verbos y códigos de estado desde el lado del servidor, y a montar, arrancar y probar tu primera API con Spring Boot.

**Objetivos de aprendizaje:**

- Explicar qué es un servicio web y por qué la web moderna se apoya en ellos
- Describir los principios de REST y su relación con HTTP
- Designar recursos con rutas limpias y responder con los códigos adecuados
- Reconocer las piezas de un proyecto Spring Boot y su punto de entrada
- Escribir un controlador con `@RestController` y `@GetMapping`
- Arrancar el servicio con `bootRun` y probarlo con una petición real

📌 **Ejemplo real:** cuando reservas un vuelo en una web de viajes, la pantalla pide al menos cuatro servicios distintos: disponibilidad, precios, pasajeros y pago. Cada uno es un recurso con su URL, y juntos forman el API que acaba de cerrar tu reserva.

## 13.1. Qué es un servicio web

Un servicio web es un programa que corre en un servidor y ofrece funcionalidad a otros programas a través de la red, hablando HTTP. Quien lo usa no necesita saber cómo está hecho: solo necesita saber qué direcciones tiene y qué responde.

Los servicios web modernos comparten tres características:

- **Se comunican por HTTP**: las mismas peticiones y respuestas que usa el navegador.
- **No guardan estado entre peticiones**: cada llamada lleva lo que necesita; el servidor no recuerda la anterior.
- **Devuelven datos, no pantallas**: JSON en lugar de HTML, para que consuma quien quiera (una web, un móvil, un televisor).

> 📝 **Nota:** antes de REST, la mayoría de servicios hablaban SOAP, un protocolo más pesado con XML y sus propias reglas. Hoy REST domina por simple: HTTP puro, JSON y poco inventario.

📌 **Ejemplo real:** la aplicación del móvil de Glovo y su web hacen exactamente las mismas peticiones a los mismos servicios; la única diferencia es quién las lanza y cómo pinta la respuesta.

## 13.2. REST: cómo se organizan los servicios modernos

REST (transferencia de estado representacional) es un estilo de arquitectura, no un protocolo. Se resume en cinco ideas:

- **Todo es un recurso**: productos, usuarios, pedidos. Cada uno tiene su identificador.
- **Cada recurso tiene una URL**: `https://api.tienda.es/productos/3`.
- **Se usan los verbos HTTP**: `GET` para leer, `POST` para crear, `PUT` para actualizar y `DELETE` para borrar.
- **Sin estado**: el servidor no recuerda la petición anterior; si hace falta contexto, viaja en la propia petición.
- **Representaciones intercambiables**: el mismo recurso puede viajar en JSON o en XML; aquí, JSON.

La traducción a código es directa: un recurso es una ruta, un verbo es un método y la respuesta es un objeto convertido a JSON.

```mermaid
graph LR
    C[Cliente: web, móvil, tele] -->|GET /productos| S[Servicio REST]
    S -->|JSON| C
    S --> B[Base de datos]
    style C fill:#2196F3,color:#fff
    style S fill:#4CAF50,color:#fff
    style B fill:#607D8B,color:#fff
```

## 13.3. Recursos, rutas y códigos de estado

El diseño de las rutas es la primera decisión de cualquier API. Se resuelve con nombres en plural, sin verbos y con jerarquía:

| Ruta | Verbo | Significado | Respuesta típica |
|------|-------|-------------|------------------|
| **`GET /productos`** | `GET` | Listar el catálogo | `200` con la lista |
| **`GET /productos/3`** | `GET` | Leer el producto 3 | `200` o `404` |
| **`POST /productos`** | `POST` | Crear uno nuevo | `201` con el creado |
| **`PUT /productos/3`** | `PUT` | Actualizar el 3 | `200` o `404` |
| **`DELETE /productos/3`** | `DELETE` | Borrar el 3 | `204` sin contenido |

Los códigos de estado son el contrato con quien consume:

- **`200`** todo bien; **`201`** creado; **`204`** hecho, sin cuerpo.
- **`400`** la petición estaba mal; **`401`** sin autenticar; **`403`** sin permiso; **`404`** no existe.
- **`500`** ha fallado el servidor: nunca debe ser tu respuesta habitual.

> ⚠️ **Advertencia:** responder siempre `200` con un JSON que contiene el error es la forma más rápida de romper a los clientes: ellos solo miran el código. El error va en el código de estado y el detalle en el cuerpo.

📌 **Ejemplo real:** la API de GitHub devuelve `404` cuando un repositorio no existe y `403` cuando no tienes permiso para verlo; cualquier cliente puede reaccionar sin leer una sola línea del cuerpo.

## 13.4. Spring y Spring Boot: el marco

El apartado entero se escribe sobre dos nombres que conviene tener claros desde el principio, porque todo lo que viene después es código de Spring ejecutado con Spring Boot.

### 13.4.1. Qué es Spring

[Spring](https://spring.io/) es un marco de trabajo (framework) de código abierto para el desarrollo de aplicaciones en la plataforma JVM. Nació para reducir la complejidad del desarrollo en servidor y se apoya en seis capacidades:

| Capacidad | Qué aporta |
|-----------|-----------|
| **Inversión de Control (IoC)** | Spring crea y gestiona los objetos; tus clases no las instancian unas a otras |
| **AOP** | Funcionalidad transversal (registro, transacciones, seguridad) declarativa, sin meterla en cada método |
| **Integración de base de datos** | Abstracción sobre JDBC y ORM para no atarse a un motor |
| **Transacciones** | Gestión declarada con una anotación, como verás en el punto 25 |
| **Middleware** | Integración con JMS y otras tecnologías de mensajería |
| **Testing** | Soporte de pruebas de unidad y de integración desde el primer día |

La primera de ellas, la IoC, es la que sostiene todo lo demás: en vez de que tu código cree lo que necesita (`new Repositorio()`), el contenedor se lo da cuando lo pide. Ese principio es exactamente el que estudiaste en el punto 16.

> 💡 **Analogía:** antes de Spring, cada clase fabricaba sus propias herramientas; Spring es el taller que las tiene y las entrega a quien las pide, con la herramienta adecuada para cada oficio.

### 13.4.2. Módulos y proyectos

Spring está diseñado de forma modular: eliges solo lo que necesitas. Los módulos del núcleo y los proyectos que lo extienden:

| Módulo | Para qué |
|--------|----------|
| **Spring Core** | El corazón: IoC y DI. Sin él, no hay nada más |
| **Spring AOP** | Aspectos: ejecutar código antes, después o alrededor de un método |
| **Spring JDBC / DAO** | Abstracción sobre las operaciones de bajo nivel de JDBC |
| **Spring ORM** | Integración con JPA y Hibernate |
| **Spring Web MVC** | Aplicaciones web y APIs con el patrón Modelo-Vista-Controlador |
| **Spring WebFlux** | Versión reactiva, no bloqueante, para alta concurrencia |

Y sobre esos módulos, los proyectos que usarás en la unidad:

| Proyecto | Qué aporta | Dónde se ve |
|----------|-----------|-------------|
| **Spring Boot** | Creación y ejecución de aplicaciones sin fricción | Este apartado entero |
| **Spring Security** | Autenticación y autorización | Puntos 26 y 27 |
| **Spring Data** | Persistencia y repositorios | Puntos 22, 23 y 24 |
| **Spring Cloud** | Configuración, descubrimiento y enrutado en la nube | Punto 34 |

### 13.4.3. Qué añade Spring Boot

Spring Boot es el proyecto que se construye sobre Spring Framework y simplifica su configuración y ejecución. Donde antes había que declarar XMLs, montar un servidor aparte y copiar veinte dependencias compatibles entre sí, Boot deduce la configuración a partir de lo que llevas en el proyecto:

- **Autoconfiguración**: si añades el starter web, configura MVC, el convertidor JSON y Tomcat por ti; con `--debug` puedes ver qué se ha autoconfigurado.
- **Servidor embebido**: Tomcat viaja dentro de tu aplicación; se acabó el WAR desplegado en un servidor externo.
- **Opinión predefinida**: una configuración razonable por defecto, que siempre puedes cambiar.
- **Starters**: dependencias con nombre de tarea; `spring-boot-starter-webmvc` trae todo lo necesario para responder HTTP.
- **Actuator**: funcionalidades de producción listas para usar, como monitorización y salud del servicio.
- **Testing**: el starter de pruebas monta el contexto completo con una anotación.

```mermaid
graph LR
    S[Spring Framework<br/>IoC, AOP, MVC, Data] --> B[Spring Boot<br/>autoconfig, starters, embebido]
    B --> A[Tu aplicación]
    style S fill:#607D8B,color:#fff
    style B fill:#2196F3,color:#fff
    style A fill:#4CAF50,color:#fff
```

En resumen: **Spring es el motor y Spring Boot es la forma cómoda de arrancarlo**. Todo lo que hagas en los puntos siguientes usa Spring por debajo, y todo se ejecuta gracias a Boot.

> 📝 **Nota:** el proyecto nace en Spring Initializr, tal como viste en el punto 0: tipo Gradle (Kotlin DSL), Java 25, paquete propio y el starter de web.

### 13.4.4. Starters y BOM: por qué no llevan versión

Un **starter** es una dependencia con nombre de tarea que agrupa las librerías necesarias para una capacidad, todas en versiones que encajan entre sí: `spring-boot-starter-webmvc` trae Spring MVC, la validación, Jackson y Tomcat; `spring-boot-starter-data-jpa` trae Spring Data JPA, Hibernate y el pool de conexiones. Su otra mitad es la autoconfiguración: al detectar el starter, Boot monta esas piezas con valores razonables. Añadir un starter es pedir una capacidad, no una librería suelta.

Detrás de los starters está el **BOM** (*Bill of Materials*): un POM que no lleva código, solo una tabla de versiones. Declara qué versión de cada librería del ecosistema es compatible con las demás, y Gradle la aplica en bloque para que tú no escribas el número en cada dependencia. Spring Boot publica el suyo (`spring-boot-dependencies`) y el plugin lo aplica al proyecto; por eso los starters van sin versión:

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-webmvc")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
}
```

Si escribieras las versiones a mano, acabarías emparejando Spring MVC 7.0 con Spring Data 3.9 y el desajuste saldría en ejecución.

Cuando una librería no la gestiona Boot, se importa su BOM. Hay dos formas de hacerlo:

| Dónde | Cómo | Cuándo |
|-------|------|--------|
| En una dependencia | `implementation(platform("org.junit:junit-bom:5.10.0"))` | Gradle puro, sin gestor de dependencias de Spring |
| Para todo el proyecto | `dependencyManagement { imports { mavenBom("org.springframework.cloud:spring-cloud-dependencies:2026.0.1") } }` | Ecosistemas con su propia tabla de versiones, como Spring Cloud |

Con el BOM de Spring Cloud importado, las dependencias del gateway o de Eureka se escriben sin versión y toman la del BOM. La versión del BOM tiene que ir alineada con Spring Boot: Spring Cloud 2026.0.1 corresponde a Boot 4.2.1, según la tabla de compatibilidad de Spring Cloud.

| Pieza | Qué es | Qué te evita |
|-------|--------|--------------|
| **Starter** | Conjunto de dependencias curadas para una capacidad | Elegir y emparejar librerías a mano |
| **BOM** | POM con la tabla de versiones compatibles | Escribir versiones y que se desalineen |
| **Autoconfiguración** | Configuración por defecto que detecta los starters | Montar a mano el contexto, el servidor y los beans |

## 13.5. El primer servicio: estructura y punto de entrada

Una aplicación Spring Boot mínima tiene dos piezas: el punto de entrada anotado y el fichero de configuración.

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ProductosApplication
{
    public static void main(String[] args)
    {
        SpringApplication.run(ProductosApplication.class, args);
    }
}
```

`@SpringBootApplication` hace tres cosas de una vez: declara la clase de configuración, activa la autoconfiguración y fija el paquete desde el que se buscan los componentes. Todo lo que esté en ese paquete o debajo se detecta solo.

La configuración vive en `src/main/resources/application.properties`. El cambio que más se usa al empezar es el puerto:

```properties
# Puerto del servicio; el por defecto es 8080
server.port=5165
```

```mermaid
graph TD
    A[ProductosApplication] -->|lee| P[application.properties]
    A -->|escanea| C[Paquete del proyecto]
    C --> K[Controladores]
    C --> S[Servicios]
    C --> R[Repositorios]
    K --> T[Tomcat embebido]
    style A fill:#2196F3,color:#fff
    style P fill:#607D8B,color:#fff
    style C fill:#4CAF50,color:#fff
    style K fill:#FF9800,color:#fff
    style S fill:#FF9800,color:#fff
    style R fill:#FF9800,color:#fff
    style T fill:#9C27B0,color:#fff
```

> 📝 **Nota:** el paquete raíz del proyecto es el que lleva `@SpringBootApplication`; por eso se dice que debe ser el más alto de todos. Si lo pones en una subcarpeta, Spring no verá los componentes que quedan fuera de su escaneo.

## 13.6. El primer controlador REST

Un controlador es la clase que traduce peticiones HTTP en llamadas a tu código. `@RestController` combina dos anotaciones: dice que la clase atiende peticiones y que sus métodos devuelven datos, no vistas.

```java
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
public class ProductosController
{
    private static final List<Producto> CATALOGO = List.of(
            new Producto(1, "Teclado mecanico", "Perifericos", 59.99),
            new Producto(2, "Monitor 27 pulgadas", "Pantallas", 249.00),
            new Producto(3, "Webcam Full HD", "Pantallas", 39.90));

    @GetMapping("/productos")
    public List<Producto> findAll()
    {
        return CATALOGO;
    }

    @GetMapping("/productos/saludo")
    public String saludar()
    {
        return "Hola desde el servidor";
    }
}
```

La anotación `@GetMapping("/productos")` declara que cualquier `GET` a esa ruta ejecuta `findAll()`. El valor devuelto se convierte automáticamente en JSON gracias al convertidor que Spring incluye por defecto.

La pieza que viaja por la red es el `record` de siempre: el mismo modelo que ya serializabas con Jackson en el punto 4, ahora devuelto por el controlador.

```java
public record Producto(int Id, String Nombre, String Categoria, double Precio)
{
}
```

> 💡 **Consejo:** el controlador solo recibe y responde: si empiezas a meter lógica de negocio dentro, estás construyendo el mismo desorden que resolviste con los servicios en C#. La lógica vivirá en el punto 16.

## 13.7. Arrancar y probar el servicio

El servicio se arranca con la tarea del Wrapper y se queda esperando peticiones:

```powershell
.\gradlew.bat bootRun
```

Tras unos segundos, el banner de Spring Boot termina con una línea que confirma que está escuchando. En paralelo, desde otra terminal, se le hace una petición:

```powershell
Invoke-WebRequest -Uri http://localhost:5165/productos -UseBasicParsing
```

O con `curl` desde cualquier sistema:

```bash
curl http://localhost:5165/productos
```

La respuesta debe ser un `200` con el catálogo en JSON:

```json
[
  { "Id": 1, "Nombre": "Teclado mecanico", "Categoria": "Perifericos", "Precio": 59.99 },
  { "Id": 2, "Nombre": "Monitor 27 pulgadas", "Categoria": "Pantallas", "Precio": 249.00 },
  { "Id": 3, "Nombre": "Webcam Full HD", "Categoria": "Pantallas", "Precio": 39.90 }
]
```

Los tres comprobaciones de un primer arranque:

1. **La consola termina con `Started ProductosApplication`** y no muestra excepción de arranque.
2. **La petición responde `200`** con el JSON esperado, no un `404`.
3. **`Ctrl+C` detiene el servicio** limpiamente, sin procesos colgados en el puerto.

> ⚠️ **Advertencia:** si la petición devuelve `404`, la ruta no existe o el controlador está fuera del paquete escaneado; si devuelve `401`, hay algo de seguridad por medio; y si la conexión se rechaza, el servicio no está arrancado o estás apuntando al puerto equivocado.

📌 **Ejemplo real:** el botón de "actualizar" de cualquier panel web lanza una petición exactamente igual a esta; la única diferencia es que va con un verbo `PUT` y un cuerpo JSON.

## 13.8. Buenas prácticas

- **Rutas en plural y sin verbos**: `/productos/3`, no `/obtenerProducto?id=3`.
- **El controlador es delgado**: recibe, delega y responde; la lógica vive en los servicios.
- **Códigos de estado honestos**: `201` al crear, `404` si no existe, `500` solo cuando algo se rompe.
- **Puerto en `application.properties`**, nunca en el código.
- **`@SpringBootApplication` en el paquete raíz**, para que el escaneo alcance a todo.
- **Prueba con una petición real** antes de dar por bueno cualquier cambio: consola, petición y respuesta.
- **Arranca y para con `bootRun` y `Ctrl+C`**, y comprueba que el puerto queda libre.

## 13.9. Reto: primer servicio REST de FunkoApp

### 13.9.1. Contexto

FunkoApp quiere enseñar su catálogo por red antes de montar la base de datos. El encargo es un servicio mínimo con Spring Boot: una ruta que devuelva todas las figuras en JSON y otra que devuelva una por su id, con los códigos de estado correctos y el puerto fijado en la configuración.

### 13.9.2. Modelo de datos

El modelo es el record de cinco campos que viajará por la red en JSON.

```java
public record Funko(long Id, String Nombre, String Categoria, double Precio, boolean Activo)
{
}
```

### 13.9.3. Almacenamiento

De momento no hay base de datos: el catálogo vive en una lista de ejemplo dentro del propio controlador, que es lo suficiente para comprobar el viaje de ida y vuelta.

```java
@RestController
@RequestMapping("/funkos")
public class FunkosController
{
    private static final List<Funko> CATALOGO = List.of(
            new Funko(1, "Spider-Man", "Marvel", 24.99, true),
            new Funko(2, "Batman", "DC", 19.99, true),
            new Funko(3, "Leia", "Star Wars", 15.50, false));

    @GetMapping
    public List<Funko> findAll()
    {
        return CATALOGO;
    }
}
```

### 13.9.4. Retos

1. **En papel primero:** dibuja en una hoja la tabla de rutas del apartado 13.3 adaptada a `funkos` y anota qué código de estado corresponde a cada respuesta
2. Genera el proyecto en Spring Initializr con Gradle (Kotlin DSL), Java 25, el paquete que elijas y `spring-boot-starter-webmvc`
3. Crea el record `Funko` y el controlador del apartado 13.9.3 con su `@RequestMapping("/funkos")`
4. Fija el puerto `5165` en `application.properties` y arranca con `.\\gradlew.bat bootRun`
5. Pide la lista con `Invoke-WebRequest -Uri http://localhost:5165/funkos -UseBasicParsing` y comprueba que el código de respuesta es `200`
6. Añade un `@GetMapping("/{id}")` que devuelva la figura con ese id; comprueba que un id existente responde `200` y que uno inexistente responde `404`
7. Detiene el servicio con `Ctrl+C`, verifica con `netstat -ano | findstr 5165` que el puerto queda libre y vuelve a arrancarlo

**Puntos extra:**

- Añade una ruta `/funkos/saludo` que devuelva una cadena y comprueba que sale sin comillas dobles en la respuesta
- Cambia temporalmente el controlador a `@Controller` y observa qué falla; vuelve a `@RestController` y explica la diferencia

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Servicio web** | Programa que ofrece funcionalidad por HTTP a otros programas |
| **REST** | Recursos con URL, verbos HTTP, sin estado y representaciones en JSON |
| **Rutas** | En plural, sin verbos, con jerarquía: `/productos/3` |
| **Códigos de estado** | `200`, `201`, `204`, `404`, `500`: el contrato con el cliente |
| **Spring Boot** | Convención sobre configuración, Tomcat embebido y starters |
| **`@SpringBootApplication`** | Punto de entrada que activa el escaneo y la autoconfiguración |
| **`@RestController`** | Clase que atiende peticiones y devuelve datos en JSON |
| **`bootRun`** | Arranca el servicio con el Wrapper y lo deja escuchando |

**¿Qué viene después?**

En el siguiente punto abrimos el motor: qué hace Spring por dentro cuando llega una petición, desde el servidor embebido hasta el filtro que la envuelve.
