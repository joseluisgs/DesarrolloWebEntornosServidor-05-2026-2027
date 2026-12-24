- [18. DTOs, validación y consultas](#18-dtos-validación-y-consultas)
  - [18.1. Por qué la forma de entrada no es el modelo](#181-por-qué-la-forma-de-entrada-no-es-el-modelo)
  - [18.2. El patrón DTO](#182-el-patrón-dto)
  - [18.3. Mapeadores: de un lado a otro](#183-mapeadores-de-un-lado-a-otro)
  - [18.4. Validación declarada con anotaciones](#184-validación-declarada-con-anotaciones)
  - [18.5. @Valid junto a @RequestBody](#185-valid-junto-a-requestbody)
  - [18.6. Consultas y filtros de los endpoints](#186-consultas-y-filtros-de-los-endpoints)
  - [18.7. Negociación de contenido: JSON y XML](#187-negociación-de-contenido-json-y-xml)
  - [18.8. Buenas prácticas](#188-buenas-prácticas)
  - [18.9. Reto: DTOs y validación del catálogo de FunkoApp](#189-reto-dtos-y-validación-del-catálogo-de-funkoapp)
    - [18.9.1. Contexto](#1891-contexto)
    - [18.9.2. Modelo de datos](#1892-modelo-de-datos)
    - [18.9.3. Almacenamiento](#1893-almacenamiento)
    - [18.9.4. Retos](#1894-retos)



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
    public static Producto toModel(ProductoCreateDto dto, long id)
    {
        return new Producto(id, dto.nombre(), dto.categoria(), dto.precio());
    }

    // Modelo -> DTO de salida
    public static ProductoResponseDto toResponse(Producto producto)
    {
        return new ProductoResponseDto(
                producto.Id(),
                producto.Nombre(),
                producto.Categoria(),
                producto.Precio());
    }

    // Varias de una vez, con el Stream del punto 5
    public static List<ProductoResponseDto> toResponse(List<Producto> productos)
    {
        return productos.stream()
                        .map(ProductoMapper::toResponse)
                        .toList();
    }
}
```

Para proyectos grandes existen MapStruct y ModelMapper, que generan el mapeo en compilación; en un servicio del tamaño del curso, el mapper manual se lee en cinco segundos y no añade dependencias. Si el proyecto crece, MapStruct es la opción habitual: anotas la interfaz y el generador escribe la implementación al compilar.

```kotlin
dependencies {
    implementation("org.mapstruct:mapstruct:1.6.3")
    annotationProcessor("org.mapstruct:mapstruct-processor:1.6.3")
}
```

```java
@Mapper(componentModel = "spring")
public interface ProductoMapperGenerado
{
    Producto toModel(ProductoCreateDto dto);

    ProductoResponseDto toResponse(Producto producto);

    List<ProductoResponseDto> toResponse(List<Producto> productos);
}
```

Con `componentModel = "spring"` el mapper es un bean más: se inyecta en el controlador como cualquier servicio, y los tres métodos los escribe el generador a partir de los nombres de los componentes.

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

### La validación propia: tu primera anotación

Cuando ninguna restricción encaja con la regla, se crea la tuya con su validador:

```java
import jakarta.validation.Constraint;
import jakarta.validation.Payload;
import java.lang.annotation.*;

@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = PrecioRangoValidator.class)
public @interface PrecioValido
{
    String message() default "El precio debe estar entre 0 y 999.99";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};
}
```

```java
public class PrecioRangoValidator implements ConstraintValidator<PrecioValido, Double>
{
    @Override
    public boolean isValid(Double precio, ConstraintValidatorContext contexto)
    {
        return precio != null && precio >= 0 && precio <= 999.99;
    }
}
```

```java
public record ProductoCreateDto(
        @NotBlank(message = "El nombre no puede estar vacío")
        String nombre,

        @PrecioValido
        Double precio)
{
}
```

La anotación lleva su mensaje, sus grupos y la clase que comprueba el valor; el validador implementa un solo método, `isValid`, que devuelve `true` si el dato pasa. Y como toda anotación de `jakarta.validation`, se activa con `@Valid` igual que las de la tabla.

### Grupos de validación: la misma anotación, momentos distintos

Los grupos permiten aplicar reglas distintas según la operación: la alta exige todos los campos, la actualización puede permitir que el id venga vacío.

```java
public interface Alta { }      // grupo de alta
public interface Edicion { }   // grupo de edición

public record ProductoCreateDto(
        @NotBlank(groups = Alta.class, message = "El nombre es obligatorio en el alta")
        String nombre,
        Double precio)
{
}
```

```java
// El controlador decide qué grupo aplica
@PostMapping
public ResponseEntity<ProductoResponseDto> create(
        @Validated(Alta.class) @RequestBody ProductoCreateDto dto)
{
    // ...
}
```

`@Validated` con el grupo sustituye a `@Valid` cuando hay grupos de por medio; sin grupos, los dos funcionan igual.

## 18.5. @Valid junto a @RequestBody

Las anotaciones no hacen nada solas: Spring solo las ejecuta si se lo pides en el controlador. La línea que activa todo es `@Valid`:

```java
import jakarta.validation.Valid;

@PostMapping
public ResponseEntity<ProductoResponseDto> create(@Valid @RequestBody ProductoCreateDto dto)
{
    Producto modelo = ProductoMapper.toModel(dto, siguienteId());
    repositorio.save(modelo);
    return ResponseEntity.status(201).body(ProductoMapper.toResponse(modelo));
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
public List<ProductoResponseDto> find(
        @RequestParam(required = false) String categoria,
        @RequestParam(required = false) Double precioMaximo)
{
    return repositorio.findAll().stream()
            .filter(p -> categoria == null || p.Categoria().equalsIgnoreCase(categoria))
            .filter(p -> precioMaximo == null || p.Precio() <= precioMaximo)
            .map(ProductoMapper::toResponse)
            .toList();
}
```

La consulta `GET /productos?categoria=Pantallas&precioMaximo=100` aplica los dos filtros, y la que no manda nada devuelve el catálogo completo. `required = false` es lo que permite que cada parámetro sea opcional.

📌 **Ejemplo real:** el buscador de Amazon añade filtros de precio, marca y valoración a la misma ruta: cada parámetro opcional estrecha el resultado; sin ninguno, muestra todo.

> 📝 **Nota:** con más de tres filtros, el filtrado a mano se vuelve frágil; el punto 22 trae Spring Data, que genera estas consultas a partir de los nombres de los métodos y las pagina con `Pageable`.

Además del filtrado, los endpoints serios soportan ordenación y patrones de búsqueda:

```java
@GetMapping
public List<ProductoResponseDto> find(
        @RequestParam(required = false) String categoria,
        @RequestParam(required = false) String orden,
        @RequestParam(required = false) String texto)
{
    var resultado = repositorio.findAll().stream()
            .filter(p -> categoria == null || p.Categoria().equalsIgnoreCase(categoria))
            .filter(p -> texto == null || p.Nombre().toLowerCase().contains(texto.toLowerCase()));

    // Ordenación opcional: precio ascendente o descendente
    if ("precio".equalsIgnoreCase(orden))
    {
        resultado = resultado.sorted(Comparator.comparingDouble(Producto::Precio));
    }

    return resultado.map(ProductoMapper::toResponse).toList();
}
```

Y una idea que conviene retener de la UD02: **la proyección**. Un listado casi nunca necesita todos los campos; si la respuesta solo lleva nombre y precio, el DTO de salida solo lleva nombre y precio. Menos bytes por respuesta y ningún dato interno expuesto por accidente.

📌 **Ejemplo real:** el buscador de cualquier comercio acepta texto libre, orden por precio o por nombre y filtros de categoría en la misma ruta; todos son parámetros opcionales, como los de arriba.

## 18.7. Negociación de contenido: JSON y XML

La misma URL puede responder en dos formatos, y quien decide es el cliente con la cabecera `Accept`. Spring Boot lo soporta sin código: si añades el convertidor de XML, basta con pedirlo.

```kotlin
dependencies {
    // Convertidor XML para las respuestas
    implementation("com.fasterxml.jackson.dataformat:jackson-dataformat-xml")
}
```

```properties
# application.properties: el formato se puede elegir también por parámetro
spring.mvc.contentnegotiation.favor-parameter=true
```

```bash
# El cliente pide JSON (lo habitual)
curl -H "Accept: application/json" http://localhost:5170/productos

# O pide XML: misma ruta, mismo controlador, otro formato
curl -H "Accept: application/xml" http://localhost:5170/productos
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<list>
  <producto>
    <id>1</id>
    <nombre>Teclado mecanico</nombre>
    <precio>59.99</precio>
  </producto>
</list>
```

- **`Accept`** es la cabecera con la que el cliente declara qué formatos entiende.
- **`favor-parameter=true`** permite elegir con `?format=xml`, que es cómodo para probar desde el navegador.
- **El controlador no cambia**: devuelve el objeto y el convertidor se ocupa de vestirlo.

> 📝 **Nota:** JSON sigue siendo el formato por defecto de las APIs modernas; el XML se mantiene por compatibilidad con clientes antiguos o con requisitos de intercambio de la administración.

## 18.8. Buenas prácticas

- **DTO por dirección**: uno para lo que entra, otro para lo que sale; el modelo no sale a la red.
- **Reglas en el DTO**: la validación declara las restricciones de la forma de entrada.
- **`@Valid` siempre junto a `@RequestBody`**: sin él, no se valida nada.
- **Mappers explícitos**: primero a mano; las librerías cuando el proyecto crezca.
- **Mensajes de error útiles**: quien reciba el `400` debe poder corregir sin preguntar.
- **Filtros opcionales con `required = false`**: una sola ruta para muchas consultas.
- **Prueba los casos malos**: un alta sin nombre debe responder `400`, no guardar basura.

## 18.9. Reto: DTOs y validación del catálogo de FunkoApp

### 18.9.1. Contexto

El alta de figuras de FunkoApp llega tal cual al repositorio y guarda lo que sea. El equipo pide separar la forma de entrada del modelo, validar cada campo con anotaciones y devolver los errores campo a campo con el manejador del punto 17.

### 18.9.2. Modelo de datos

El modelo interno sigue siendo el record de cinco campos; los DTOs son la nueva puerta de entrada.

```java
public record Funko(long Id, String Nombre, String Categoria, double Precio, boolean Activo) { }
```

### 18.9.3. Almacenamiento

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

    public void save(Funko funko) { almacen.put(funko.Id(), funko); }

    public List<Funko> findAll() { return List.copyOf(almacen.values()); }
}
```

### 18.9.4. Retos

1. **En papel primero:** enumera en una hoja qué campos debería llevar el DTO de alta y el de respuesta de FunkoApp, y justifica los que dejas fuera
2. Añade `spring-boot-starter-validation` al `build.gradle.kts` y comprueba con `.\\gradlew.bat dependencies` que aparece en el grafo
3. Crea `FunkoCreateDto` y `FunkoResponseDto` con sus anotaciones, y el mapper con `toModel` y `toResponse`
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
