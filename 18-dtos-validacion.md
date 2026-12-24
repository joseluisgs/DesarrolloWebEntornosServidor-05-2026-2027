- [18. DTOs, validación y consultas](#18-dtos-validación-y-consultas)
  - [18.1. Por qué la forma de entrada no es el modelo](#181-por-qué-la-forma-de-entrada-no-es-el-modelo)
  - [18.2. El patrón DTO](#182-el-patrón-dto)
  - [18.3. Mapeadores: de un lado a otro](#183-mapeadores-de-un-lado-a-otro)
  - [18.4. Validación declarada con anotaciones](#184-validación-declarada-con-anotaciones)
  - [18.5. @Valid junto a @RequestBody](#185-valid-junto-a-requestbody)
  - [18.6. Consultas y filtros de los endpoints](#186-consultas-y-filtros-de-los-endpoints)
  - [18.7. Buenas prácticas](#187-buenas-prácticas)
  - [18.8. Reto: DTOs y validación del catálogo de FunkoApp](#188-reto-dtos-y-validación-del-catálogo-de-funkoapp)
    - [18.8.1. Contexto](#1881-contexto)
    - [18.8.2. Modelo de datos](#1882-modelo-de-datos)
    - [18.8.3. Almacenamiento](#1883-almacenamiento)
    - [18.8.4. Retos](#1884-retos)



# 18. DTOs, validación y consultas

> 💡 **Punto de partida:** el formulario de alta de Netflix te deja escribir un nombre de usuario de tres letras, pero en su servidor no llega: lo primero que hace la API es rechazar la petición con un mensaje campo a campo. Entre lo que escribes y lo que se guarda hay una frontera con sus propias reglas. En este punto montas esa frontera en tu API.

En este punto aprenderás a separar lo que entra de lo que se guarda con DTOs, a mapear de un lado a otro, a declarar la validación con anotaciones de `jakarta.validation` y a atender consultas con filtros parametrizados.

**Objetivos de aprendizaje:**

- Explicar por qué un modelo interno no sirve como forma de entrada
- Crear DTOs de petición y de respuesta
- Mapear entre DTOs y modelo con un mapper propio
- Declarar reglas de validación con anotaciones
- Activar la validación con `@Valid` y recibir el error campo a campo
- Atender consultas con parámetros de filtro

📌 **Ejemplo real:** la API de GitHub recibe tus datos con un DTO de creación que solo acepta los campos editables, y responde con otro distinto que añade id, urls y fechas; el modelo interno jamás sale a la red.

## 18.1. Por qué la forma de entrada no es el modelo

Usar el modelo de negocio como objeto de entrada tiene tres problemas:

- **Se cuelan campos**: si tu objeto de dominio tiene `Id`, `CreadoEn` o `Activo`, quien envía la petición puede intentar mandarlos y modificar lo que no debe.
- **No expresa las reglas**: el modelo no sabe que el nombre es obligatorio o que el precio no puede ser negativo; esas reglas son del formulario, no del almacén.
- **Acopla a los consumidores**: cualquier cambio interno rompe a los clientes de la API.

La solución es doble: un objeto para cada dirección de la frontera (el DTO) y reglas declaradas sobre él (la validación).

```mermaid
graph LR
    P[Petición JSON] --> R[DTO de request]
    R -->|mapea| M[Modelo de negocio]
    M -->|mapea| S[DTO de response]
    S -->|JSON| C[Cliente]
    style P fill:#607D8B,color:#fff
    style R fill:#2196F3,color:#fff
    style M fill:#4CAF50,color:#fff
    style S fill:#9C27B0,color:#fff
    style C fill:#607D8B,color:#fff
```

## 18.2. El patrón DTO

Un DTO (objeto de transferencia de datos) es una clase sin lógica, con los campos exactos que viajan en una dirección concreta. Se escriben dos por operación relevante: uno que entra y otro que sale.

```java
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;

// Lo que acepta el alta: solo lo editable y con sus reglas
public record ProductoCreateDto(
        @NotBlank(message = "El nombre no puede estar vacío")
        String nombre,

        @NotBlank(message = "La categoría no puede estar vacía")
        String categoria,

        @NotNull(message = "El precio es obligatorio")
        @Min(value = 0, message = "El precio no puede ser negativo")
        Double precio)
{
}

// Lo que devuelve la API: añade lo que solo decide el servidor
public record ProductoResponseDto(
        long id,
        String nombre,
        String categoria,
        double precio)
{
}
```

Las dos convenciones del patrón:

- **Sufijo habitual**: `CreateDto` / `UpdateDto` para lo que entra, `ResponseDto` para lo que sale.
- **Sin lógica**: solo campos y anotaciones; las reglas de negocio no viven aquí.

> 📝 **Nota:** los `record` son ideales para DTOs: inmutables, con `@Valid` funcionando sobre sus componentes y sin setters que mantener.

## 18.3. Mapeadores: de un lado a otro

Entre el DTO y el modelo hay que traducir. La forma explícita es un mapper con métodos estáticos o de instancia; entenderlo a mano es lo que permite luego usar librerías sin misterio.

```java
public final class ProductoMapper
{
    private ProductoMapper() { }

    // DTO de entrada -> modelo
    public static Producto aModelo(ProductoCreateDto dto, long id)
    {
        return new Producto(id, dto.nombre(), dto.categoria(), dto.precio());
    }

    // Modelo -> DTO de salida
    public static ProductoResponseDto aResponse(Producto producto)
    {
        return new ProductoResponseDto(
                producto.Id(),
                producto.Nombre(),
                producto.Categoria(),
                producto.Precio());
    }

    // Varias de una vez, con el Stream del punto 5
    public static List<ProductoResponseDto> aResponse(List<Producto> productos)
    {
        return productos.stream()
                        .map(ProductoMapper::aResponse)
                        .toList();
    }
}
```

Para proyectos grandes existen MapStruct y ModelMapper, que generan el mapeo en compilación; en un servicio del tamaño del curso, el mapper manual se lee en cinco segundos y no añade dependencias.

📌 **Ejemplo real:** en las APIs bancarias, el objeto que pide una transferencia (origen, destino, importe) y el que muestra el extracto (fecha, concepto, saldo) son DTOs distintos mapeados desde el mismo movimiento interno.

## 18.4. Validación declarada con anotaciones

La validación se declara sobre el DTO con las anotaciones de `jakarta.validation`. En Gradle hace falta un starter, porque Spring Boot no incluye el motor por defecto:

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-webmvc")
    implementation("org.springframework.boot:spring-boot-starter-validation")
}
```

Las restricciones que se usan a diario:

| Anotación | Comprueba | Ejemplo de mensaje |
|-----------|-----------|-------------------|
| **`@NotNull`** | Que no sea `null` | "El precio es obligatorio" |
| **`@NotBlank`** | Que no sea `null` ni solo espacios (cadenas) | "El nombre no puede estar vacío" |
| **`@NotEmpty`** | Que no esté vacío (colecciones y cadenas) | "Debe añadir al menos un producto" |
| **`@Size(min, max)`** | La longitud o el número de elementos | "Entre 3 y 50 caracteres" |
| **`@Min` / `@Max`** | El valor mínimo o máximo numérico | "El precio no puede ser negativo" |
| **`@Email`** | Formato de correo | "El email debe ser válido" |
| **`@Pattern`** | Expresión regular | "El NIF no tiene un formato válido" |
| **`@Past` / `@Future`** | Fechas anteriores o posteriores | "La fecha debe ser futura" |

```java
public record UsuarioCreateDto(
        @NotBlank(message = "El nombre es obligatorio")
        @Size(min = 3, max = 50, message = "El nombre debe tener entre 3 y 50 caracteres")
        String nombre,

        @NotBlank(message = "El email es obligatorio")
        @Email(message = "El email no tiene un formato válido")
        String email)
{
}
```

> 💡 **Consejo:** `@NotBlank` para cadenas y `@NotEmpty` para colecciones; `@NotBlank` cubre además el caso de una cadena de espacios en blanco, que `@NotEmpty` dejaría pasar.

## 18.5. @Valid junto a @RequestBody

Las anotaciones no hacen nada solas: Spring solo las ejecuta si se lo pides en el controlador. La línea que activa todo es `@Valid`:

```java
import jakarta.validation.Valid;

@PostMapping
public ResponseEntity<ProductoResponseDto> crear(@Valid @RequestBody ProductoCreateDto dto)
{
    Producto modelo = ProductoMapper.aModelo(dto, siguienteId());
    repositorio.guardar(modelo);
    return ResponseEntity.status(201).body(ProductoMapper.aResponse(modelo));
}
```

- **Sin `@Valid`**, Spring ignora por completo las anotaciones: entra lo que sea.
- **Con `@Valid`**, si algo falla, se lanza `MethodArgumentNotValidException` y el manejador global del punto 17 la traduce en un `400` con el mapa campo a mensaje.

La respuesta de una petición con dos campos mal sería:

```json
{
  "nombre": "El nombre es obligatorio",
  "precio": "El precio no puede ser negativo"
}
```

> ⚠️ **Advertencia:** `@Valid` va siempre pegado a `@RequestBody` (o al parámetro que quieras validar). Olvidarlo es el error más frecuente de este punto: el código compila, la petición entra y las reglas no se aplican nunca.

## 18.6. Consultas y filtros de los endpoints

Las consultas de un endpoint se resuelven con parámetros de consulta opcionales, que el controlador combina como filtros:

```java
@GetMapping
public List<ProductoResponseDto> buscar(
        @RequestParam(required = false) String categoria,
        @RequestParam(required = false) Double precioMaximo)
{
    return repositorio.obtenerTodos().stream()
            .filter(p -> categoria == null || p.Categoria().equalsIgnoreCase(categoria))
            .filter(p -> precioMaximo == null || p.Precio() <= precioMaximo)
            .map(ProductoMapper::aResponse)
            .toList();
}
```

La consulta `GET /productos?categoria=Pantallas&precioMaximo=100` aplica los dos filtros, y la que no manda nada devuelve el catálogo completo. `required = false` es lo que permite que cada parámetro sea opcional.

📌 **Ejemplo real:** el buscador de Amazon añade filtros de precio, marca y valoración a la misma ruta: cada parámetro opcional estrecha el resultado; sin ninguno, muestra todo.

> 📝 **Nota:** con más de tres filtros, el filtrado a mano se vuelve frágil; el punto 22 trae Spring Data, que genera estas consultas a partir de los nombres de los métodos y las pagina con `Pageable`.

## 18.7. Buenas prácticas

- **DTO por dirección**: uno para lo que entra, otro para lo que sale; el modelo no sale a la red.
- **Reglas en el DTO**: la validación declara las restricciones de la forma de entrada.
- **`@Valid` siempre junto a `@RequestBody`**: sin él, no se valida nada.
- **Mappers explícitos**: primero a mano; las librerías cuando el proyecto crezca.
- **Mensajes de error útiles**: quien reciba el `400` debe poder corregir sin preguntar.
- **Filtros opcionales con `required = false`**: una sola ruta para muchas consultas.
- **Prueba los casos malos**: un alta sin nombre debe responder `400`, no guardar basura.

## 18.8. Reto: DTOs y validación del catálogo de FunkoApp

### 18.8.1. Contexto

El alta de figuras de FunkoApp llega tal cual al repositorio y guarda lo que sea. El equipo pide separar la forma de entrada del modelo, validar cada campo con anotaciones y devolver los errores campo a campo con el manejador del punto 17.

### 18.8.2. Modelo de datos

El modelo interno sigue siendo el record de cinco campos; los DTOs son la nueva puerta de entrada.

```java
public record Funko(long Id, String Nombre, String Categoria, double Precio, boolean Activo) { }
```

### 18.8.3. Almacenamiento

El repositorio guarda el modelo ya validado y mapeado; el DTO nunca llega hasta él:

```java
public record FunkoCreateDto(
        @NotBlank(message = "El nombre es obligatorio")
        String nombre,

        @NotBlank(message = "La categoría es obligatoria")
        String categoria,

        @NotNull(message = "El precio es obligatorio")
        @Min(value = 0, message = "El precio no puede ser negativo")
        Double precio)
{
}
```

```java
@Repository
public class RepositorioFunkos
{
    private final Map<Long, Funko> almacen = new ConcurrentHashMap<>();

    public void guardar(Funko funko) { almacen.put(funko.Id(), funko); }

    public List<Funko> obtenerTodos() { return List.copyOf(almacen.values()); }
}
```

### 18.8.4. Retos

1. **En papel primero:** enumera en una hoja qué campos debería llevar el DTO de alta y el de respuesta de FunkoApp, y justifica los que dejas fuera
2. Añade `spring-boot-starter-validation` al `build.gradle.kts` y comprueba con `.\\gradlew.bat dependencies` que aparece en el grafo
3. Crea `FunkoCreateDto` y `FunkoResponseDto` con sus anotaciones, y el mapper con `aModelo` y `aResponse`
4. Modifica el `POST /funkos` para que reciba `@Valid @RequestBody FunkoCreateDto` y devuelva el `201` con el `ResponseDto`
5. Arranca con `.\\gradlew.bat bootRun` y envía un alta sin nombre: comprueba que la respuesta es `400` con el mensaje del campo
6. Envía un alta con precio negativo y verifica que el mensaje cambia al de `@Min`
7. Comprueba que sin `@Valid` el mismo alta malformada entra igual (y vuelve a ponerlo)

**Puntos extra:**

- Añade `@Pattern` con una expresión regular para el nombre de archivo de la figura
- Crea un `FunkoUpdateDto` con todos los campos opcionales para el `PUT`

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **DTO** | Objeto sin lógica con los campos que viajan en una dirección |
| **Request / Response** | Dos DTOs por operación: lo que entra y lo que sale |
| **Mapper** | Traducción explícita entre DTO y modelo |
| **`jakarta.validation`** | Anotaciones `@NotBlank`, `@Min`, `@Email`… sobre el DTO |
| **`starter-validation`** | El motor que Spring no trae por defecto |
| **`@Valid`** | El interruptor que activa la validación en el controlador |
| **`400` campo a campo** | El manejador del punto 17 convierte la excepción en mensajes |
| **Filtros opcionales** | `@RequestParam(required = false)` para consultas variables |

**¿Qué viene después?**

En el siguiente punto la aplicación aprende a hablar de su entorno: configuración por ficheros, perfiles por despliegue y un registro de eventos que se puede leer y filtrar.
