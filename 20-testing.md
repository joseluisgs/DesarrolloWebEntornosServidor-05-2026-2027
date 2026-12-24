- [20. Pruebas de servicios: JUnit, Mockito y MockMvc](#20-pruebas-de-servicios-junit-mockito-y-mockmvc)
  - [20.1. La pirámide de pruebas](#201-la-pirámide-de-pruebas)
  - [20.2. Dependencias de test en Spring Boot](#202-dependencias-de-test-en-spring-boot)
  - [20.3. El contexto completo: @SpringBootTest](#203-el-contexto-completo-springboottest)
  - [20.4. Probar controladores con MockMvc](#204-probar-controladores-con-mockmvc)
  - [20.5. Pruebas aisladas de controlador: @WebMvcTest](#205-pruebas-aisladas-de-controlador-webmvctest)
  - [20.6. Dentro del contexto con @MockitoBean](#206-dentro-del-contexto-con-mockitobean)
  - [20.7. Ejecutar los tests y leer el informe](#207-ejecutar-los-tests-y-leer-el-informe)
  - [20.8. Buenas prácticas](#208-buenas-prácticas)
  - [20.9. Reto: batería de pruebas de FunkoApp](#209-reto-batería-de-pruebas-de-funkoapp)
    - [20.9.1. Contexto](#2091-contexto)
    - [20.9.2. Modelo de datos](#2092-modelo-de-datos)
    - [20.9.3. Almacenamiento](#2093-almacenamiento)
    - [20.9.4. Retos](#2094-retos)



# 20. Pruebas de servicios: JUnit, Mockito y MockMvc

> 💡 **Punto de partida:** acabas de añadir un filtro al pipeline y tu controlador deja de responder. Sin pruebas, lo descubrirías en la siguiente revisión; con pruebas, `gradlew.bat test` se pone en rojo en el mismo minuto. En este punto montas la batería de pruebas de un servicio Spring: contexto completo, peticiones simuladas y dobles en su sitio.

En este punto aprenderás a arrancar el contexto de la aplicación en un test con `@SpringBootTest`, a probar controladores sin red con MockMvc, a aislar el controlador con `@WebMvcTest` y a sustituir dependencias con `@MockitoBean`.

**Objetivos de aprendizaje:**

- Situar las pruebas de servicio en la pirámide de pruebas
- Declarar las dependencias de test de Spring Boot 4
- Arrancar el contexto con `@SpringBootTest` e inyectar beans
- Simular peticiones HTTP con MockMvc y comprobar estado y cuerpo
- Acotar el test a un controlador con `@WebMvcTest`
- Sustituir dependencias del contexto con `@MockitoBean`
- Ejecutar la batería con el Wrapper y leer el informe

📌 **Ejemplo real:** los equipos de Spotify ejecutan miles de pruebas en cada commit: si alguien toca un filtro y rompe el acceso, el build se pone en rojo antes de que el cambio llegue a ningún servidor.

## 20.1. La pirámide de pruebas

Las pruebas de un servicio se reparten en tres niveles, de más rápidas a más completas:

```mermaid
graph TD
    T[Pruebas de servicio] --> U[Unidad: servicio y lógica, con dobles]
    T --> I[Integración: contexto completo con @SpringBootTest]
    T --> C[Controladores: peticiones simuladas con MockMvc]
    U -->|milisegundos| N1[Nivel más rápido]
    I -->|segundos| N2[Nivel más lento]
    C -->|segundos| N2
    style T fill:#2196F3,color:#fff
    style U fill:#4CAF50,color:#fff
    style I fill:#FF9800,color:#fff
    style C fill:#9C27B0,color:#fff
    style N1 fill:#607D8B,color:#fff
    style N2 fill:#607D8B,color:#fff
```

- **Unidad**: la lógica del servicio aislada, con el repositorio doblado. Ya la viste en el punto 9; aquí no se repite.
- **Integración**: el contexto de Spring real se arranca dentro del test y se comprueba que las piezas encajan.
- **Controladores**: se simulan peticiones HTTP y se comprueba lo que sale por la red: estado, cuerpo y cabeceras.

La regla práctica: muchas pruebas de unidad, un puñado de controlador y las justas de integración, que son las que más tardan.

## 20.2. Dependencias de test en Spring Boot

Spring Boot 4 separa los starters de test según el área. El que trae JUnit, Mockito, AssertJ y MockMvc para aplicaciones web es este:

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-webmvc")

    // Tests: JUnit 5, Mockito, AssertJ y MockMvc
    testImplementation("org.springframework.boot:spring-boot-starter-webmvc-test")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.withType<Test> {
    useJUnitPlatform()
}
```

- **`spring-boot-starter-webmvc-test`** aporta el marco de pruebas de la web: MockMvc, `@WebMvcTest` y todo lo demás.
- **`junit-platform-launcher`** en ejecución de test es obligatorio para que Gradle lance JUnit 5.
- Las versiones las fija el BOM del plugin de Spring Boot: no se escriben números al lado.

> 📝 **Nota:** los proyectos generados por Spring Initializr ya traen estas tres líneas; si añades el starter de validación, de seguridad o de datos, no hace falta tocar nada más.

## 20.3. El contexto completo: @SpringBootTest

`@SpringBootTest` arranca la aplicación entera como si la hubieras lanzado con `bootRun`, y permite inyectar cualquier bean con `@Autowired`:

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

import static org.junit.jupiter.api.Assertions.*;

@SpringBootTest
class ProductosControllerTest
{
    @Autowired
    private ProductosController controller;   // el bean real, con sus dependencias

    @Test
    void listarDevuelveElCatalogo()
    {
        var todos = controller.findAll();

        assertNotNull(todos);
        assertFalse(todos.isEmpty());
    }
}
```

Lo que este test comprueba de verdad es que **el contexto se monta**: anotaciones, inyección, convertidores y configuración. Si algo del ensamblaje está mal, el test falla antes de ejecutar una sola línea de tu código.

> ⚠️ **Advertencia:** `@SpringBootTest` es el test más lento del proyecto: arranca servidores, conexiones y colas. Úsalo donde importe el ensamblaje; la lógica se prueba más rápido en unidad.

## 20.4. Probar controladores con MockMvc

MockMvc simula peticiones HTTP contra el controlador sin abrir un puerto: construye la petición, la pasa por la cadena y te devuelve la respuesta para comprobarla.

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@SpringBootTest
@AutoConfigureMockMvc
class ProductosMvcTest
{
    @Autowired
    private MockMvc mockMvc;

    @Test
    void listarRespondeOkConJson() throws Exception
    {
        mockMvc.perform(get("/productos").accept(MediaType.APPLICATION_JSON))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$").isArray());
    }

    @Test
    void porIdInexistenteResponde404() throws Exception
    {
        mockMvc.perform(get("/productos/9999"))
                .andExpect(status().isNotFound());
    }

    @Test
    void crearResponde201ConElCuerpo() throws Exception
    {
        String json = "{\"Nombre\":\"Raton\",\"Categoria\":\"Perifericos\",\"Precio\":29.9}";

        mockMvc.perform(post("/productos")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(json))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.Nombre").value("Raton"));
    }
}
```

Las tres piezas de cada aserción:

- **`perform(...)`** construye la petición (`get`, `post`, `put`, `delete`) con sus cabeceras y su cuerpo.
- **`andExpect(status().isOk())`** comprueba el código de estado, que es el contrato.
- **`andExpect(jsonPath("$.Nombre").value(...))`** recorre el JSON de respuesta y comprueba un valor concreto.

📌 **Ejemplo real:** la prueba del botón "añadir al carrito" de cualquier comercio es exactamente esto: un `POST` simulado que debe responder `201` sin que exista una sola conexión de red.

## 20.5. Pruebas aisladas de controlador: @WebMvcTest

Si solo te interesa el controlador, `@SpringBootTest` arranca demasiado. `@WebMvcTest` monta únicamente la infraestructura web y los controladores, y deja fuera servicios y repositorios:

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(ProductosController.class)
class ProductosControllerSoloTest
{
    @Autowired
    private MockMvc mockMvc;

    @Test
    void rutaRaizResponde() throws Exception
    {
        mockMvc.perform(get("/productos"))
                .andExpect(status().isOk());
    }
}
```

- **`@WebMvcTest(Producto.class)`** indica qué controladores se registran.
- **Solo se crean** controladores, filtros, convertidores y la infraestructura de MVC.
- **Los servicios y repositorios no existen**: si el controlador los necesita, hay que sustituirlos, que es el apartado siguiente.

> 📝 **Nota:** en Spring Boot 4 esta anotación vive en el módulo `spring-boot-webmvc-test`, con paquete propio; los proyectos de Initializr lo traen ya incluido.

## 20.6. Dentro del contexto con @MockitoBean

Cuando el controlador necesita un servicio pero tú quieres controlar qué responde, se sustituye el bean real por un doble de Mockito con `@MockitoBean`:

```java
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.test.context.bean.override.mockito.MockitoBean;

import static org.mockito.BDDMockito.given;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(ProductosController.class)
class ProductosControllerMockTest
{
    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private ProductosService servicio;   // en su lugar, un doble de Mockito

    @Test
    void porIdInexistenteResponde404() throws Exception
    {
        // Programamos lo que responde el doble
        given(servicio.findById(404L)).willReturn(null);

        mockMvc.perform(get("/productos/404"))
                .andExpect(status().isNotFound());
    }
}
```

- **`@MockitoBean`** crea el doble y lo registra en el contexto en lugar del bean real.
- **`given(...).willReturn(...)`** programa la respuesta, igual que el `when` del punto 9.
- **La anotación anterior era `@MockBean`**: en Spring Boot 4 se sustituyó por `@MockitoBean`, más genérica y explícita.

La combinación de las dos pruebas anteriores cubre el controlador entero: sus rutas con `@WebMvcTest` y sus dependencias con dobles, sin arrancar la base de datos.

## 20.7. Ejecutar los tests y leer el informe

La ejecución es la del Wrapper, con los mismos filtros de siempre:

```powershell
.\gradlew.bat test
.\gradlew.bat test --tests "ProductosMvcTest"
```

El resumen llega con el `BUILD SUCCESSFUL` o con el detalle del primer fallo:

```
ProductosMvcTest > porIdInexistenteResponde404 FAILED
    Status expected: <404> but was: <200>
```

Y el informe navegable queda en `build/reports/tests/test/index.html`, con la duración de cada prueba. Un `@SpringBootTest` que tarda mucho se nota aquí: es la señal de que conviene mover parte de esa prueba a unidad.

> 💡 **Consejo:** si el test falla con "context loading failed", el problema no es el test: es que la aplicación no arranca. Lee la primera excepción de la traza, que suele ser una dependencia sin inyectar o una clave de configuración que falta.

## 20.8. Buenas prácticas

- **Un nivel por test**: unidad para lógica, `@WebMvcTest` para controlador, `@SpringBootTest` para el ensamblaje.
- **`@MockitoBean` en lugar de dobles a mano** cuando el contexto ya está montado.
- **Comprueba siempre el código de estado**: el cuerpo sin el `200` o el `404` no prueba nada.
- **`jsonPath` para lo importante**: un campo concreto, no el JSON entero.
- **Los tests no dependen entre sí**: cada uno arranca limpio con su `@BeforeEach`.
- **Duración vigilada**: si una prueba de contexto pasa de unos segundos, busca por qué.
- **Todos los tests antes de cada commit**: `gradlew.bat test` en verde.

## 20.9. Reto: batería de pruebas de FunkoApp

### 20.9.1. Contexto

FunkoApp ya tiene su CRUD y su manejo de errores, pero nadie lo ha probado. El encargo: una batería que compruebe el controlador con peticiones simuladas (listado `200`, alta `201`, inexistente `404` y alta inválida `400`), con el servicio sustituido por un doble donde haga falta.

### 20.9.2. Modelo de datos

El modelo es el record de cinco campos que ya recorre la API desde el punto 15.

```java
public record Funko(long Id, String Nombre, String Categoria, double Precio, boolean Activo) { }
```

### 20.9.3. Almacenamiento

El controlador y el servicio son los del apartado 15.9 y del punto 16; las pruebas se apoyan en ellos sin tocarlos:

```java
@WebMvcTest(FunkosController.class)
class FunkosControllerTest
{
    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private FunkosService servicio;

    @Test
    void listarRespondeOk() throws Exception
    {
        mockMvc.perform(get("/funkos"))
                .andExpect(status().isOk());
    }
}
```

### 20.9.4. Retos

1. **En papel primero:** escribe en una hoja las cuatro comprobaciones del apartado 20.9.1 con su método de test, su petición y su aserción de estado
2. Comprueba con `.\\gradlew.bat dependencies --configuration testRuntimeClasspath` que el starter de test está en el grafo
3. Escribe el test de listado con `@WebMvcTest` y `@MockitoBean`, tal como en el apartado 20.9.3, y ejecútalo con `.\\gradlew.bat test`
4. Programa el doble con `given(servicio.findAll()).willReturn(List.of(...))` y comprueba con `jsonPath("$[0].Nombre")` que el primer elemento es el esperado
5. Añade el test de `404` para un id inexistente y el de `201` para un alta con `post` y su cuerpo JSON
6. Añade un test que envíe un alta sin nombre y compruebe el `400` con el mensaje de validación
7. Ejecuta la batería completa, abre `build/reports/tests/test/index.html` y verifica que todos pasan; rompe un código de estado a propósito y lee el fallo

**Puntos extra:**

- Escribe un test con `@SpringBootTest` y `@AutoConfigureMockMvc` que compruebe el mismo listado con el contexto entero y compara su duración con la del `@WebMvcTest`
- Añade un test de filtrado por categoría con `param("categoria", "Marvel")` en la petición

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Pirámide** | Mucha unidad, algo de controlador, poco contexto completo |
| **`starter-webmvc-test`** | Las dependencias de test de Spring Boot 4 |
| **`@SpringBootTest`** | Arranca la aplicación entera dentro del test |
| **`@AutoConfigureMockMvc`** | Añade MockMvc al contexto de prueba |
| **MockMvc** | Peticiones simuladas con `perform` y aserciones `andExpect` |
| **`@WebMvcTest`** | Solo controladores y la infraestructura web |
| **`@MockitoBean`** | Sustituye un bean del contexto por un doble (antes `@MockBean`) |
| **Informe** | `build/reports/tests/test/index.html` con duraciones |

**¿Qué viene después?**

Con esto cierras la primera mitad del apartado: en el siguiente punto pasamos a la persistencia, con Spring Data y las consultas generadas a partir de los nombres de los métodos.
