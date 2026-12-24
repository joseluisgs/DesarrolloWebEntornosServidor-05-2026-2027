- [17. Excepciones y errores en servicios](#17-excepciones-y-errores-en-servicios)
  - [17.1. Los errores también son el contrato](#171-los-errores-también-son-el-contrato)
  - [17.2. ResponseStatusException: error con estado](#172-responsestatusexception-error-con-estado)
  - [17.3. Excepciones de dominio con @ResponseStatus](#173-excepciones-de-dominio-con-responsestatus)
  - [17.4. El manejador global: @ControllerAdvice](#174-el-manejador-global-controlleradvice)
  - [17.5. Errores de validación campo a campo](#175-errores-de-validación-campo-a-campo)
  - [17.6. ProblemDetails: el formato oficial del error](#176-problemdetails-el-formato-oficial-del-error)
  - [17.7. Cuánto detalle dar en producción](#177-cuánto-detalle-dar-en-producción)
  - [17.8. Buenas prácticas](#178-buenas-prácticas)
  - [17.9. Reto: manejo de errores del catálogo de FunkoApp](#179-reto-manejo-de-errores-del-catálogo-de-funkoapp)
    - [17.9.1. Contexto](#1791-contexto)
    - [17.9.2. Modelo de datos](#1792-modelo-de-datos)
    - [17.9.3. Almacenamiento](#1793-almacenamiento)
    - [17.9.4. Retos](#1794-retos)



# 17. Excepciones y errores en servicios

> 💡 **Punto de partida:** pruebas la API de un comercio con un id inventado y recibes un `500` con una pila de llamadas entera de Java. Ni idea de qué hacer con eso. Pruebas la de Netflix y recibes un `404` con un mensaje que dice exactamente qué buscaron y por qué no estaba. Los dos fallaron; solo uno sabe comunicarlo. En este punto aprendes a que tu servicio falle con elegancia.

En este punto aprenderás a traducir errores de negocio en códigos HTTP correctos con `ResponseStatusException`, a declarar excepciones de dominio con `@ResponseStatus`, a centralizar el manejo con `@ControllerAdvice` y `@ExceptionHandler`, y a responder con el formato estándar ProblemDetails.

**Objetivos de aprendizaje:**

- Relacionar cada error de negocio con su código de estado HTTP
- Lanzar `ResponseStatusException` con el estado y el mensaje adecuados
- Crear excepciones de dominio anotadas con `@ResponseStatus`
- Centralizar los errores de todos los controladores con `@ControllerAdvice`
- Convertir los fallos de validación en un mapa campo a mensaje con `400`
- Activar ProblemDetails (RFC 9457) para responder errores con formato estándar
- Decidir cuánto detalle del error se muestra fuera del entorno de desarrollo

📌 **Ejemplo real:** la API de GitHub devuelve `404` con un cuerpo que dice "Not Found" y `403` cuando el token no tiene permisos; cada código lleva a una acción distinta del cliente, y nunca verás una pila de Java en su respuesta.

## 17.1. Los errores también son el contrato

Cualquier cliente de tu API reacciona leyendo el código de estado. Si devuelves `200` con un JSON de error, el cliente creerá que todo fue bien y procesará basura. La regla es: el código de estado cuenta cómo fue y el cuerpo explica qué pasó.

| Ruta | Éxito | Error típico |
|------|-------|--------------|
| **`POST /productos`** | `201` con el creado | `400` si la petición no es válida |
| **`GET /productos/{id}`** | `200` con el producto | `404` si no existe |
| **`PUT /productos/{id}`** | `200` actualizado | `400` o `404` |
| **`DELETE /productos/{id}`** | `204` sin cuerpo | `404` si no existe |

Los dos grandes grupos de error:

- **`4xx`**: algo falló en la petición. `400` mal formada, `401` sin autenticar, `403` sin permiso, `404` inexistente, `409` conflicto.
- **`5xx`**: algo falló en el servidor. `500` error interno, `503` servicio no disponible.

> ⚠️ **Advertencia:** el `500` nunca debe llevar los detalles de la excepción al cliente: una pila de llamadas revela rutas internas, nombres de clases y versiones. El `500` es para el registro del servidor; el cliente recibe un mensaje genérico.

## 17.2. ResponseStatusException: error con estado

La forma más directa de fallar desde cualquier capa del servicio es lanzar `ResponseStatusException`: lleva el estado HTTP y el mensaje, y Spring lo convierte en la respuesta.

```java
import org.springframework.http.HttpStatus;
import org.springframework.web.server.ResponseStatusException;

@Service
public class ProductosService
{
    public Producto buscarPorId(long id)
    {
        return repositorio.findById(id)
                .orElseThrow(() -> new ResponseStatusException(
                        HttpStatus.NOT_FOUND,
                        "No existe ningún producto con id " + id));
    }
}
```

Quien llame al servicio no necesita capturar nada: la excepción sube hasta que Spring la traduce en un `404` con el mensaje en el cuerpo. La misma anotación sirve para un error de petición:

```java
if (producto.Precio() < 0)
{
    throw new ResponseStatusException(
            HttpStatus.BAD_REQUEST,
            "El precio no puede ser negativo");
}
```

> 📝 **Nota:** `ResponseStatusException` es comodida para errores puntuales, pero si el mismo error aparece en cinco sitios, el mensaje se repite cinco veces. En ese momento toca una excepción propia, que es el siguiente apartado.

📌 **Ejemplo real:** el servicio de reservas de cualquier aerolínea lanza un equivalente a esto cuando pides una fecha pasada: el error es del negocio, no del servidor, y se responde `400` con un mensaje que el usuario puede leer.

## 17.3. Excepciones de dominio con @ResponseStatus

Cuando un error pertenece al dominio (figura inexistente, precio inválido), se crea su propia clase de excepción. Con `@ResponseStatus` encima, Spring sabe qué código devolver sin que el servicio tenga que acordarse de él.

```java
@ResponseStatus(HttpStatus.NOT_FOUND)
public class ProductoNoEncontradoException extends RuntimeException
{
    public ProductoNoEncontradoException(long id)
    {
        super("No existe ningún producto con id " + id);
    }
}

@ResponseStatus(HttpStatus.BAD_REQUEST)
public class PrecioInvalidoException extends RuntimeException
{
    public PrecioInvalidoException(double precio)
    {
        super("El precio no puede ser negativo: " + precio);
    }
}
```

El servicio queda más limpio, porque solo lanza errores con nombre propio:

```java
public Producto buscarPorId(long id)
{
    return repositorio.findById(id)
            .orElseThrow(() -> new ProductoNoEncontradoException(id));
}
```

Las excepciones de dominio son no comprobadas (`extends RuntimeException`) a propósito: son errores de negocio esperados, no fallos de E/S que el compilador deba obligarte a capturar. Esa decisión ya la tomaste en el punto 8.

📌 **Ejemplo real:** en el panel de Netflix, cada error posible de la API de perfiles tiene su tipo con su código; el equipo de soporte ve "PerfilNoEncontrado" en los registros y sabe al instante de qué hablamos.

## 17.4. El manejador global: @ControllerAdvice

Si cada servicio lanza excepciones, alguien tiene que traducirlas a respuestas. Ese papel lo juega una clase única con `@ControllerAdvice`, que intercepta las excepciones de todos los controladores y devuelve un cuerpo consistente.

```java
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice
public class GlobalExceptionHandler
{
    @ExceptionHandler(ProductoNoEncontradoException.class)
    public ResponseEntity<Map<String, Object>> noEncontrado(ProductoNoEncontradoException e)
    {
        return ResponseEntity.status(404).body(Map.of(
                "estado", 404,
                "mensaje", e.getMessage()));
    }

    @ExceptionHandler(PrecioInvalidoException.class)
    public ResponseEntity<Map<String, Object>> precioInvalido(PrecioInvalidoException e)
    {
        return ResponseEntity.status(400).body(Map.of(
                "estado", 400,
                "mensaje", e.getMessage()));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<Map<String, Object>> inesperado(Exception e)
    {
        // El detalle se registra en el servidor; el cliente ve poco
        return ResponseEntity.status(500).body(Map.of(
                "estado", 500,
                "mensaje", "Error interno; el equipo ya está avisado"));
    }
}
```

Con esta clase, los servicios se limitan a lanzar y los controladores a llamar: la traducción a HTTP vive en un solo sitio y se cambia sin tocar la lógica de negocio.

- **`@RestControllerAdvice`** combina `@ControllerAdvice` (vale para todos los controladores) y `@ResponseBody` (el resultado se convierte en JSON).
- **`@ExceptionHandler(Excepcion.class)`** declara qué excepción gestiona cada método.
- **El orden importa**: las más específicas primero; el `Exception.class` es la red de seguridad final.

> 💡 **Consejo:** nómbralos por el error que atienden (`noEncontrado`, `precioInvalido`); un `handle1` gigante se vuelve ilegible a la tercera excepción.

## 17.5. Errores de validación campo a campo

Cuando la entrada lleva anotaciones de validación (tema 18), un fallo lanza `MethodArgumentNotValidException`. El manejador global la captura y devuelve el mapa campo a mensaje que cualquier formulario necesita:

```java
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<Map<String, String>> validacion(MethodArgumentNotValidException ex)
{
    Map<String, String> errores = new HashMap<>();
    ex.getBindingResult().getAllErrors().forEach(error ->
    {
        String campo = ((FieldError) error).getField();
        String mensaje = error.getDefaultMessage();
        errores.put(campo, mensaje);
    });
    return ResponseEntity.status(400).body(errores);
}
```

La respuesta de un `POST` con dos campos mal sería:

```json
{ "nombre": "El nombre no puede estar vacío", "precio": "El precio no puede ser negativo" }
```

Es el mismo patrón que usabas con `ModelState` en los controladores de la UD03: solo cambia el nombre de las clases.

## 17.6. ProblemDetails: el formato oficial del error

Para que los errores de tu API sean legibles por cualquier cliente (y por tus propios tests), Spring soporta el formato estándar **Problem Details** (RFC 9457). Se activa con una propiedad:

```properties
spring.mvc.problemdetails.enabled=true
```

Y la respuesta de un `404` pasa a tener esta forma canónica:

```json
{
  "type": "https://api.tienda.es/errors/no-encontrado",
  "title": "Producto no encontrado",
  "status": 404,
  "detail": "No existe ningún producto con id 99",
  "instance": "/productos/99"
}
```

Los cinco campos significan: `type` es la dirección del tipo de problema, `title` un resumen legible, `status` el código HTTP, `detail` el detalle concreto y `instance` la ruta que lo provocó. Cualquier cliente que conozca la RFC sabe interpretar el error sin leer tu documentación.

> 📝 **Nota:** `ProblemDetail` es una clase de Spring que puedes construir tú mismo dentro de un `@ExceptionHandler` cuando necesites campos extra del dominio; el formato general se mantiene.

## 17.7. Cuánto detalle dar en producción

Spring oculta por defecto el mensaje de las excepciones en las respuestas. Para verlo en desarrollo se añade:

```properties
# Solo entorno de desarrollo: en producción, cuidado con el detalle
server.error.include-message=always
```

La frontera entre entornos es la de siempre:

| Aspecto | Desarrollo | Producción |
|---------|-----------|------------|
| **Mensaje de la excepción** | Visible (`include-message=always`) | Oculto |
| **Pila de llamadas** | Visible si se pide | Nunca |
| **`500` al cliente** | Detalle del fallo | Mensaje genérico |
| **Registro del servidor** | Completo | Completo, con alertas |

📌 **Ejemplo real:** cuando un banco te dice "ha habido un error, inténtalo más tarde" en lugar de mostrarte el volcado técnico, está haciendo exactamente esto: detalle en sus registros, tranquilidad en tu pantalla.

## 17.8. Buenas prácticas

- **Un código de estado honesto**: `404` cuando no existe, `400` cuando la petición está mal, `500` solo para lo inesperado.
- **Excepciones de dominio con nombre**: `ProductoNoEncontradoException` se entiende en un registro sin contexto.
- **Un único manejador global**: la traducción a HTTP no se dispersa por los controladores.
- **El detalle se registra, no se envía**: el cliente recibe lo justo; el servidor guarda todo.
- **ProblemDetails como formato**: un error estándar se interpreta sin leer tu documentación.
- **`server.error.include-message=always` solo en desarrollo**: en producción, fuera.
- **Prueba los errores**: un `404` y un `400` también se comprueban en los tests del punto 20.

## 17.9. Reto: manejo de errores del catálogo de FunkoApp

### 17.9.1. Contexto

El catálogo de FunkoApp ya responde, pero todos los errores salen como `500`. El equipo pide que cada error de negocio tenga su código: figura inexistente (`404`), precio inválido (`400`) y campos vacíos en el alta (`400` con el detalle campo a campo), todo centralizado en un manejador global y con el formato ProblemDetails activado.

### 17.9.2. Modelo de datos

El modelo es el record de seis campos de siempre, con su `Activo` para las altas.

```java
public record Funko(long Id, String Nombre, String Categoria, int Anio, double Precio, boolean Activo) { }
```

### 17.9.3. Almacenamiento

El repositorio lanza las excepciones de dominio y el manejador global las traduce; el servicio no se entera de los códigos HTTP.

```java
@ResponseStatus(HttpStatus.NOT_FOUND)
public class FiguraNoEncontradaException extends RuntimeException
{
    public FiguraNoEncontradaException(long id)
    {
        super("No existe ninguna figura con id " + id);
    }
}

@RestControllerAdvice
public class FunkoExceptionHandler
{
    @ExceptionHandler(FiguraNoEncontradaException.class)
    public ResponseEntity<ProblemDetail> noEncontrada(FiguraNoEncontradaException e)
    {
        ProblemDetail detalle = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
        detalle.setTitle("Figura no encontrada");
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(detalle);
    }
}
```

### 17.9.4. Retos

1. **En papel primero:** dibuja en una hoja la tabla recurso → éxito → error adaptada a `funkos` y anota qué excepción lanzaría cada caso incorrecto
2. Añade al manejador del apartado 17.9.3 los métodos para `PrecioInvalidoException` (`400`) y para `Exception` genérica (`500` sin detalle)
3. Lanza `ProductoNoEncontradoException` desde el servicio de búsqueda y comprueba con `Invoke-WebRequest` que la respuesta es `404` y no `500`
4. Activa `spring.mvc.problemdetails.enabled=true` y comprueba que el cuerpo del `404` lleva `type`, `title`, `status`, `detail` e `instance`
5. Crea una excepción `CamposInvalidosException` con `@ResponseStatus(HttpStatus.BAD_REQUEST)` y lánzala desde la validación del alta
6. Registra en consola el mensaje completo de un `500` con `server.error.include-message=always` y comprueba que, sin esa propiedad, el mensaje llega vacío al cliente
7. Escribe un test con MockMvc que compruebe el `404` de una figura inexistente (aprovecha el método del punto 20 cuando llegues a él)

**Puntos extra:**

- Añade al `ProblemDetail` un campo extra con el id de la figura fallida
- Desactiva `include-message` y comprueba que el `500` sigue llegando con su `status`, pero sin el texto interno

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Códigos `4xx` / `5xx`** | El `4xx` culpa a la petición; el `5xx` al servidor |
| **`ResponseStatusException`** | Lanza un error con estado HTTP desde cualquier capa |
| **`@ResponseStatus`** | Da el código a una excepción de dominio sin repetirlo |
| **`@ControllerAdvice`** | Manejador global: traduce excepciones en respuestas |
| **`@ExceptionHandler`** | Qué excepción gestiona cada método del manejador |
| **Validación** | `MethodArgumentNotValidException` → mapa campo a mensaje con `400` |
| **ProblemDetails** | Formato RFC 9457: `type`, `title`, `status`, `detail`, `instance` |
| **Detalle en producción** | El mensaje se registra; al cliente, lo justo |

**¿Qué viene después?**

En el siguiente punto protegemos la entrada: DTOs que separan lo que llega de lo que se guarda, validación declarada con anotaciones y consultas parametrizadas.
