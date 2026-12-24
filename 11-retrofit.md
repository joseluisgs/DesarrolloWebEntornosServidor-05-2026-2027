- [11. Consumo de APIs con Retrofit](#11-consumo-de-apis-con-retrofit)
  - [11.1. HTTP y REST: el repaso mínimo](#111-http-y-rest-el-repaso-mínimo)
  - [11.2. Qué es Retrofit](#112-qué-es-retrofit)
  - [11.3. Configurar el proyecto](#113-configurar-el-proyecto)
  - [11.4. La interfaz de la API](#114-la-interfaz-de-la-api)
  - [11.5. El cliente Retrofit](#115-el-cliente-retrofit)
  - [11.6. Lanzar peticiones](#116-lanzar-peticiones)
  - [11.7. Leer la respuesta](#117-leer-la-respuesta)
  - [11.8. Errores y excepciones propias](#118-errores-y-excepciones-propias)
  - [11.9. Buenas prácticas](#119-buenas-prácticas)
  - [11.10. Reto: cliente del catálogo de FunkoApp](#1110-reto-cliente-del-catálogo-de-funkoapp)
    - [11.10.1. Contexto](#11101-contexto)
    - [11.10.2. Modelo de datos](#11102-modelo-de-datos)
    - [11.10.3. Almacenamiento](#11103-almacenamiento)
    - [11.10.4. Retos](#11104-retos)



# 11. Consumo de APIs con Retrofit

> 💡 **Punto de partida:** Abres Glovo y, en tres segundos, la pantalla se llena de restaurantes con su precio mínimo y su tiempo de entrega. Ninguno de esos datos vive en tu móvil: vienen de una API por HTTP, pedidas por la aplicación. En este punto aprendes a ser el que pide: declarar una API en Java y hablar con ella desde tu programa con Retrofit.

En este punto aprenderás a resumir un servicio REST en una interfaz Java con anotaciones, a montar el cliente con su convertidor de JSON, a lanzar peticiones síncronas y asíncronas, y a traducir los códigos de estado en mensajes de error claros.

**Objetivos de aprendizaje:**

- Recordar los verbos HTTP y los códigos de estado que importan
- Configurar un proyecto con Retrofit y el convertidor de Jackson
- Declarar rutas con `@GET`, `@POST`, `@PUT` y `@DELETE`
- Vincular parámetros de ruta, consulta, cuerpo y cabeceras
- Lanzar peticiones con `Call` y con `CompletableFuture`
- Comprobar el estado de la respuesta antes de usar el cuerpo
- Convertir los errores de la API en excepciones de tu dominio

📌 **Ejemplo real:** la aplicación de Netflix, en el arranque, pide de golpe las listas de recomendaciones, los últimos capítulos vistos y el catálogo de tu región. Cada petición es un método declarado en una interfaz, como el que vas a escribir aquí.

## 11.1. HTTP y REST: el repaso mínimo

Antes de programar el cliente, conviene tener claras cuatro cosas del protocolo:

| Verbo | Acción | Ejemplo |
|-------|--------|---------|
| **`GET`** | Leer datos | `GET /products` devuelve el catálogo |
| **`POST`** | Crear un recurso | `POST /products` añade un producto |
| **`PUT`** | Actualizar completo | `PUT /products/1` reemplaza el producto 1 |
| **`DELETE`** | Eliminar | `DELETE /products/1` lo borra |

Y los códigos de estado, que son la respuesta del servidor sobre cómo ha ido:

- **`200`** todo bien, con cuerpo.
- **`201`** creado, con la nueva dirección del recurso.
- **`400`** la petición estaba mal (datos inválidos).
- **`404`** no existe lo que pides.
- **`500`** se ha roto del lado del servidor.

La respuesta viaja casi siempre en JSON, que es el formato que Jackson ya sabe leer desde el punto 4.

> 📝 **Nota:** una API REST no guarda estado entre peticiones: cada llamada lleva lo que necesita (ruta, parámetros y, si hace falta, un token en la cabecera). Por eso un cliente debe poder reintentarse sin miedo.

## 11.2. Qué es Retrofit

Retrofit es un cliente HTTP declarativo: en vez de construir peticiones a mano (`URL`, conexión, cabeceras, lectura), escribes una interfaz Java con las rutas anotadas y Retrofit monta la petición real por ti.

```mermaid
graph LR
    I[Interfaz con anotaciones] --> R[Retrofit la traduce a HTTP]
    R --> S[Servidor de la API]
    S --> J[Respuesta JSON]
    J --> C[Convertidor de Jackson]
    C --> O[Objetos de tu modelo]
    style I fill:#2196F3,color:#fff
    style R fill:#4CAF50,color:#fff
    style S fill:#607D8B,color:#fff
    style J fill:#607D8B,color:#fff
    style C fill:#FF9800,color:#fff
    style O fill:#9C27B0,color:#fff
```

La promesa de Retrofit es que la interfaz que escribes es también la documentación: miras la clase y sabes exactamente qué servicios ofrece la API remota.

## 11.3. Configurar el proyecto

Se añaden dos dependencias: el cliente y el convertidor de Jackson, que transforma el JSON en tus objetos:

```kotlin
dependencies {
    // Cliente HTTP declarativo
    implementation("com.squareup.retrofit2:retrofit:2.11.0")

    // Convertidor: JSON <-> objetos con Jackson
    implementation("com.squareup.retrofit2:converter-jackson:2.11.0")

    implementation("com.fasterxml.jackson.core:jackson-databind:2.18.2")
}
```

> 💡 **Consejo:** el convertidor y el cliente se publican con la misma versión de Retrofit; mantenerlos a la misma altura evita incompatibilidades raras en las respuestas.

## 11.4. La interfaz de la API

La interfaz declara cada endpoint con su verbo y su ruta. Los parámetros se vinculan con anotaciones distintas según dónde van:

```java
import retrofit2.http.Body;
import retrofit2.http.GET;
import retrofit2.http.Header;
import retrofit2.http.POST;
import retrofit2.http.Path;

import java.util.List;
import java.util.concurrent.CompletableFuture;

public interface ProductosApi
{
    String BASE_URL = "https://fakestoreapi.com/";

    // GET /products: catálogo completo
    @GET("products")
    CompletableFuture<List<Producto>> getAll();

    // GET /products/{id}: un producto concreto, el id viaja en la ruta
    @GET("products/{id}")
    CompletableFuture<Producto> getById(@Path("id") int id);

    // POST /products: el objeto entero viaja como cuerpo de la petición
    @POST("products")
    CompletableFuture<Producto> create(@Header("Authorization") String token,
                                       @Body Producto producto);
}
```

Las cuatro anotaciones de parámetro y lo que significan:

| Anotación | Dónde va el valor | Ejemplo |
|-----------|-------------------|---------|
| **`@Path`** | En la propia URL, sustituyendo al hueco | `/products/{id}` con `id = 3` |
| **`@Query`** | Como parámetro de consulta | `/products?limit=5` |
| **`@Body`** | En el cuerpo, convertido a JSON | El producto a crear |
| **`@Header`** | En una cabecera HTTP | `Authorization: Bearer ...` |

📌 **Ejemplo real:** la API de Spotify declara docenas de métodos así: `@GET("me/tracks")` para tus canciones favoritas y `@PUT` para añadirlas; el código de la aplicación los llama como si fueran métodos normales.

## 11.5. El cliente Retrofit

El cliente se construye una sola vez con la URL base y el convertidor. La fábrica `create` devuelve una implementación de tu interfaz:

```java
import retrofit2.Retrofit;
import retrofit2.converter.jackson.JacksonConverterFactory;

public class RetrofitClient
{
    private static Retrofit retrofit = null;

    public static ProductosApi getProductosApi()
    {
        if (retrofit == null)
        {
            retrofit = new Retrofit.Builder()
                    .baseUrl(ProductosApi.BASE_URL)
                    .addConverterFactory(JacksonConverterFactory.create())
                    .build();
        }
        return retrofit.create(ProductosApi.class);
    }
}
```

Dos reglas del `baseUrl` que conviene recordar:

- **Debe terminar en barra**: `https://fakestoreapi.com/`, sin ella Retrofit lanza excepción al construir.
- **Las rutas de la interfaz no la repiten**: si la base ya lleva `/api/`, el método es `@GET("products")` y no `@GET("/api/products")`.

> ⚠️ **Advertencia:** el patrón de cliente único (una instancia de `retrofit` guardada en estático) evita abrir una conexión nueva por cada llamada. Si creas un `Retrofit` por petición, malgastas tiempo y sockets.

## 11.6. Lanzar peticiones

Retrofit ofrece dos formas de lanzar la petición, y la elección depende de si quieres esperar o seguir:

```java
// Asíncrono: la petición corre en su propio hilo y devuelve un futuro
CompletableFuture<List<Producto>> futuro = client.getAll();

futuro.thenAccept(productos ->
        System.out.println("Catálogo con " + productos.size() + " productos"))
      .exceptionally(e ->
      {
          System.err.println("Falló la consulta: " + e.getMessage());
          return null;
      })
      .join();
```

```java
// Síncrono: bloquea el hilo hasta tener la respuesta; útil en scripts de consola
var llamada = client.getAllSync();   // Call<List<Producto>>
try
{
    var respuesta = llamada.execute();   // Response<List<Producto>>
    ...
}
catch (IOException e)
{
    System.err.println("Sin conexión: " + e.getMessage());
}
```

| Forma | Devuelve | Cuándo usarla |
|-------|----------|---------------|
| **`CompletableFuture`** | Un futuro encadenable | Servicios, pantallas y cualquier código asíncrono |
| **`Call.execute()`** | La respuesta, bloqueando | Scripts de consola y pruebas puntuales |
| **`Call.enqueue()`** | Nada; avisa por callback | Código con callbacks a mano, poco habitual hoy |

Para el 99% de los casos modernos, `CompletableFuture` es la opción: se encadena con lo que viste en el punto 7 y no bloquea el hilo principal.

## 11.7. Leer la respuesta

La respuesta de Retrofit envuelve el cuerpo en un objeto `Response` que lleva el código de estado. Antes de usar los datos, se comprueba que todo fue bien:

```java
var futuro = client.getById(3);

futuro.thenAccept(producto ->
{
    if (producto == null)
    {
        System.err.println("La respuesta vino vacía");
        return;
    }
    System.out.println(producto.Nombre() + ": " + producto.Precio() + " EUR");
})
.exceptionally(e ->
{
    System.err.println("No se pudo leer el producto: " + e.getMessage());
    return null;
})
.join();
```

Cuando se usa la forma con `Call`, el `Response` da más detalle:

```java
var respuesta = client.getByIdSync(3).execute();

if (respuesta.isSuccessful())
{
    Producto producto = respuesta.body();
    System.out.println("Precio: " + producto.Precio());
}
else
{
    // El código permite distinguir el 404 de un 500
    System.err.println("Fallo " + respuesta.code() + ": " + respuesta.message());
}
```

> 📝 **Nota:** `isSuccessful()` devuelve `true` para los códigos entre 200 y 299. Los `4xx` y `5xx` son fallos que se deben tratar, no excepciones inesperadas: el servidor te está diciendo que tu petición estaba mal o que él no puede responder.

## 11.8. Errores y excepciones propias

La respuesta errónea debe traducirse a un error de tu dominio, con un mensaje que tu aplicación sepa manejar:

```java
public class ProductoNoEncontradoException extends RuntimeException
{
    public ProductoNoEncontradoException(int id)
    {
        super("No existe ningún producto con id " + id);
    }
}

// Traducción del código de estado al error del dominio
futuro.exceptionally(e ->
{
    if (e.getCause() instanceof HttpException http && http.code() == 404)
    {
        return new ProductoNoEncontradoException(3);
    }
    throw new IllegalStateException("Error consultando la API", e);
});
```

El patrón es siempre el mismo: si la API devuelve un `404`, tu código lanza o devuelve tu excepción de "producto no encontrado"; si devuelve un `500` o la red cae, el error es de conexión y se propaga con su causa. Quien llame al cliente no debería enterarse de que hay Retrofit por medio.

📌 **Ejemplo real:** cuando Glovo te dice "este restaurante ya no está disponible", ha traducido un `404` de su API en un mensaje propio; y cuando la red falla, en "revisa tu conexión". Dos casos, dos respuestas, ningún volcado técnico.

## 11.9. Buenas prácticas

- **Una interfaz por API remota**: `ProductosApi`, `UsuariosApi`; nada de mezclar rutas en una clase sola.
- **Cliente singleton**: un `Retrofit` compartido, construido una vez.
- **Comprueba siempre el estado**: `isSuccessful()` antes de tocar el cuerpo.
- **Traduce los códigos a tu dominio**: `404` → excepción de "no encontrado", no un `int` suelto.
- **`CompletableFuture` como valor por defecto**: encadena y no bloquees.
- **Prueba con dobles**: en los tests, el `@Mock` de la interfaz de la API sustituye a la red, como viste en el punto 9.
- **Los tokens van en cabeceras**: nunca en la URL, que se guarda en historiales.

## 11.10. Reto: cliente del catálogo de FunkoApp

### 11.10.1. Contexto

FunkoApp quiere mostrar el catálogo de una API externa sin instalar nada más: un cliente con Retrofit, el modelo mapeado a los campos del JSON y un manejo de errores que distinga entre "no encontrado" y "sin conexión". Todo encadenado con futuros, como en el punto 7.

### 11.10.2. Modelo de datos

El modelo se adapta a los campos que devuelve la API de ejemplo (`id`, `title`, `price`, `category`), manteniendo los nombres del curso con `@JsonProperty`.

```java
public record Producto(
        @JsonProperty("id") int Id,
        @JsonProperty("title") String Nombre,
        @JsonProperty("price") double Precio,
        @JsonProperty("category") String Categoria)
{
}
```

### 11.10.3. Almacenamiento

No hay base de datos: el repositorio es la interfaz de la API y el gestor que la convierte en un cliente vivo.

```java
public interface ProductosApi
{
    @GET("products")
    CompletableFuture<List<Producto>> getAll();

    @GET("products/{id}")
    CompletableFuture<Producto> getById(@Path("id") int id);
}

public class RepositorioRemoto
{
    private final ProductosApi api;

    public RepositorioRemoto(ProductosApi api)
    {
        this.api = api;
    }

    public CompletableFuture<List<Producto>> todos()
    {
        return api.getAll();
    }

    public CompletableFuture<Producto> findById(int id)
    {
        return api.getById(id);
    }
}
```

### 11.10.4. Retos

1. **En papel primero:** dibuja en una hoja el viaje de una petición `GET /products/3`: desde la anotación hasta el record `Producto`, anotando en qué punto el JSON se convierte en objeto
2. Añade las dependencias del apartado 11.3 y comprueba con `.\\gradlew.bat build` que compilan
3. Crea el record `Producto` con sus `@JsonProperty` y la interfaz `ProductosApi` con sus dos `@GET`
4. Escribe `RetrofitClient` con su patrón de cliente único y su `JacksonConverterFactory`
5. En el `Main`, pide el catálogo completo con `getAll()`, filtra los productos de menos de 50 EUR con un Stream e imprime los nombres con `joining`
6. Pide un producto por su id con `getById` y añade `exceptionally` para el caso de id inexistente; comprueba qué mensaje sale
7. Cambia temporalmente la URL base a una que no exista y comprueba que el aviso de fallo de conexión aparece con su causa, no con una traza entera

**Puntos extra:**

- Añade a la interfaz un `@POST` que reciba un `@Header("Authorization")` y un `@Body`, y llámalo con un token inventado
- Cronometra la petición con `System.nanoTime()` y compara el tiempo del `getAll` con el de un `getById`

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Verbos y códigos** | `GET`, `POST`, `PUT`, `DELETE`; `200`, `404`, `500` y compañía |
| **Retrofit** | Cliente declarativo: la interfaz Java es la API |
| **`@Path` / `@Query`** | Parámetros en la URL: hueco de ruta o consulta |
| **`@Body` / `@Header`** | Cuerpo de la petición y cabeceras como token |
| **Cliente singleton** | Un `Retrofit` compartido con su convertidor de Jackson |
| **`CompletableFuture`** | La forma por defecto de lanzar y encadenar peticiones |
| **`Response` y `isSuccessful`** | Estado primero, cuerpo después |
| **Errores de dominio** | Los códigos HTTP se traducen en tus propias excepciones |

**¿Qué viene después?**

Con este punto cierras el apartado de bases de Java: en el resumen encontrarás el mapa completo de los doce temas y las preguntas de repaso antes de dar el salto a Spring Boot.
