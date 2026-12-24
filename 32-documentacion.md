- [32. Documentación de APIs con springdoc](#32-documentaci%C3%B3n-de-apis-con-springdoc)
  - [32.1. Documentar es parte del contrato](#321-documentar-es-parte-del-contrato)
  - [32.2. Una dependencia: springdoc](#322-una-dependencia-springdoc)
  - [32.3. La información de la API](#323-la-informaci%C3%B3n-de-la-api)
  - [32.4. Anotaciones de documentación](#324-anotaciones-de-documentaci%C3%B3n)
  - [32.5. Grupos de endpoints](#325-grupos-de-endpoints)
  - [32.6. CORS: quién puede llamarte desde fuera](#326-cors-quién-puede-llamarte-desde-fuera)
  - [32.7. Swagger en una API protegida](#327-swagger-en-un-api-protegida)
  - [32.8. Buenas prácticas](#328-buenas-pr%C3%A1cticas)
  - [32.9. Reto: documenta tu API de FunkoApp](#329-reto-documenta-tu-api-de-funkoapp)
    - [32.9.1. Contexto](#3291-contexto)
    - [32.9.2. Modelo de datos](#3292-modelo-de-datos)
    - [32.9.3. Almacenamiento](#3293-almacenamiento)
    - [32.9.4. Retos](#3294-retos)



# 32. Documentación de APIs con springdoc

> 💡 **Punto de partida:** un compañero de equipo te pide "cómo se llama el endpoint de altas" y tú le pasas un enlace: se abre una interfaz con todas las rutas, sus parámetros, sus respuestas y un botón para probarlas en vivo. Nadie escribió esa documentación a mano: la genera el propio servicio. En este punto montas esa pieza con springdoc.

En este punto aprenderás a generar la documentación OpenAPI de tu API con una dependencia, a personalizarla con anotaciones, a agrupar endpoints, a abrir CORS con criterio y a exponer Swagger en una API protegida.

**Objetivos de aprendizaje:**

- Explicar qué es OpenAPI y qué aporta sobre un README
- Configurar springdoc con su starter y la versión compatible con Spring Boot 4
- Declarar la información de la API con el bean `OpenAPI`
- Documentar métodos y DTOs con `@Operation`, `@ApiResponses` y `@Schema`
- Agrupar endpoints con `GroupedOpenApi`
- Configurar CORS para permitir clientes externos
- Permitir Swagger en una API con seguridad

📌 **Ejemplo real:** la documentación interactiva de cualquier API pública (Stripe, Twilio, la de GitHub) es el primer contacto del equipo de integración; con springdoc, la tuya se genera sola a partir de tus controladores.

## 32.1. Documentar es parte del contrato

Una API sin documentación obliga a leer el código para saber qué pide y qué devuelve. Con OpenAPI, el contrato se publica en tres formatos desde el propio servicio:

- **JSON en `/v3/api-docs`**: la especificación completa, consumible por máquinas.
- **YAML en `/v3/api-docs.yaml`**: la misma especificación, más legible.
- **Interfaz en `/swagger-ui.html`**: la versión navegable y probable desde el navegador.

Y de esa especificación salen después clientes generados, contratos para tests y la documentación que lee el equipo de integración.

## 32.2. Una dependencia: springdoc

La integración entera cabe en una línea de dependencia:

```kotlin
dependencies {
    implementation("org.springdoc:springdoc-openapi-starter-webmvc-ui:3.3.1")
}
```

La versión importa: **springdoc 3.x es la de Spring Boot 4**; la 2.x del material antiguo (2.2.0) no arranca en Boot 4 porque cambió el paquete de configuración web. Con esa línea, el servicio publica la interfaz y la especificación sin más configuración.

> ⚠️ **Advertencia:** si tras subir de versión de Spring Boot Swagger devuelve `404` mientras el resto de la API funciona, revisa que no quede ninguna versión2.x de springdoc en el grafo de dependencias: es el síntoma clásico del desajuste.

## 32.3. La información de la API

El bean `OpenAPI` decora la especificación con los datos del proyecto:

```java
import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Contact;
import io.swagger.v3.oas.models.info.Info;
import io.swagger.v3.oas.models.info.License;

@Configuration
public class DocumentacionConfig
{
    @Bean
    public OpenAPI apiInfo()
    {
        return new OpenAPI()
                .info(new Info()
                        .title("API de FunkoApp")
                        .version("1.0.0")
                        .description("Catálogo y pedidos de FunkoApp")
                        .license(new License()
                                .name("CC BY-NC-SA 4.0")
                                .url("https://joseluisgs.dev/docs/license/"))
                        .contact(new Contact()
                                .name("José Luis González Sánchez")
                                .email("joseluisgs@iesluisvives.org")
                                .url("https://joseluisgs.dev")));
    }
}
```

Ese título, versión y contacto aparecen en la cabecera de la interfaz; la licencia documenta cómo puede usarse tu API.

## 32.4. Anotaciones de documentación

Las anotaciones añaden lo que el código no dice: intención, ejemplos y errores posibles.

```java
@Operation(summary = "Actualiza un producto", description = "Actualiza un producto existente por su id")
@ApiResponses(value = {
        @ApiResponse(responseCode = "200", description = "Producto actualizado"),
        @ApiResponse(responseCode = "400", description = "Producto no válido"),
        @ApiResponse(responseCode = "404", description = "Producto no encontrado")
})
@PutMapping("/{id}")
public ResponseEntity<ProductoResponseDto> update(
        @Parameter(name = "id", description = "Identificador del producto", example = "1")
        @PathVariable Long id,
        @Valid @RequestBody ProductoCreateDto producto)
{
    // ...
}
```

| Anotación | Qué documenta |
|-----------|--------------|
| **`@Operation`** | El método: resumen y descripción |
| **`@Parameter`** | Un parámetro de ruta o consulta, con ejemplo |
| **`@ApiResponses`** | Los códigos de estado que puede devolver |
| **`@RequestBody`** (de swagger) | El cuerpo de la petición |
| **`@Schema`** | Un modelo o un campo: descripción y ejemplo |

Y sobre los DTOs:

```java
@Schema(description = "Datos de alta de un producto")
public record ProductoCreateDto(
        @Schema(description = "Nombre del producto", example = "Teclado", requiredMode = Schema.RequiredMode.REQUIRED)
        @NotBlank
        String nombre,
        @Schema(description = "Precio en euros", example = "59.99")
        Double precio)
{
}
```

> 📝 **Nota:** la anotación `@RequestBody` de documentación es la de swagger (`io.swagger.v3.oas.annotations.parameters.RequestBody`); la de Spring (`org.springframework.web.bind.annotation.RequestBody`) es la que recoge el cuerpo de la petición. No confundir las dos: la de Spring no documenta nada.

📌 **Ejemplo real:** el `example` de un campo es lo que se ve en la interfaz y lo que usan los generadores de cliente como valor de prueba; un `example` real ahorra preguntas al equipo de integración.

## 32.5. Grupos de endpoints

En proyectos grandes conviene separar la documentación por secciones:

```java
@Configuration
public class DocumentacionConfig
{
    @Bean
    public GroupedOpenApi apiPublica()
    {
        return GroupedOpenApi.builder()
                .group("productos")
                .pathsToMatch("/productos/**")
                .displayName("API de productos")
                .build();
    }

    @Bean
    public GroupedOpenApi apiDeSesion()
    {
        return GroupedOpenApi.builder()
                .group("auth")
                .pathsToMatch("/auth/**")
                .displayName("API de sesión")
                .build();
    }
}
```

Cada grupo tiene su pestaña en la interfaz, y `pathsToMatch` decide qué rutas entran en cada una.

## 32.6. CORS: quién puede llamarte desde fuera

Por defecto, un navegador bloquea las peticiones de otro origen; para permitirlas se declara un bean de configuración CORS:

```java
@Configuration
public class ConfiguracionCors
{
    @Bean
    public WebMvcConfigurer corsConfigurer()
    {
        return new WebMvcConfigurer()
        {
            @Override
            public void addCorsMappings(CorsRegistry registry)
            {
                registry.addMapping("/productos/**")
                        .allowedOrigins("http://localhost:5173")
                        .allowedMethods("GET", "POST", "PUT", "DELETE")
                        .maxAge(3600);
            }
        };
    }
}
```

- **`allowedOrigins`** lista los orígenes autorizados; nunca `*` en una API con datos.
- **`allowedMethods`** acota los verbos permitidos.
- **`maxAge`** cachea la respuesta de la comprobación previa durante una hora.

> ⚠️ **Advertencia:** abrir CORS con `allowedOrigins("*")` junto a un token en cabecera es regalar la API: cualquier página podría llamarla con las credenciales del usuario.

## 32.7. Swagger en una API protegida

Si la seguridad del punto 26 está activa, Swagger queda fuera y la interfaz devuelve `401`. La solución es abrirlo en la cadena:

```java
.authorizeHttpRequests(auth -> auth
        .requestMatchers("/auth/**").permitAll()
        .requestMatchers("/swagger-ui/**", "/v3/api-docs/**").permitAll()
        .anyRequest().authenticated())
```

Solo las rutas de documentación quedan abiertas: el contenido de la API sigue protegido, y la especificación puede leerla quien la integra.

> 💡 **Consejo:** en producción, decide si la documentación es pública (API abierta a terceros) o interna; en el segundo caso, se deshabilita con `springdoc.api-docs.enabled=false` en el perfil `prod`.

## 32.8. Buenas prácticas

- **Versión de springdoc según tu Spring Boot**: 3.x para Boot 4.
- **Documenta la intención, no la obviedad**: `@Operation` aporta lo que el nombre del método no cuenta.
- **Los códigos de error también**: `@ApiResponses` con `400` y `404` evita preguntas.
- **Ejemplos reales en `@Schema`**: son los que usarán quienes te consuman.
- **Grupos por sección** en APIs medianas; sin ellos, una lista plana de rutas.
- **CORS acotado**: orígenes, verbos y tiempos concretos.
- **Swagger según el entorno**: abierto en desarrollo, decidido en producción.

## 32.9. Reto: documenta tu API de FunkoApp

### 32.9.1. Contexto

La API de FunkoApp crece y nadie sabe qué rutas tiene ni qué devuelven. El encargo: springdoc funcionando con la información del proyecto, los endpoints documentados con sus códigos, los DTOs con ejemplos, dos grupos separados y Swagger accesible desde el navegador con la seguridad activa.

### 32.9.2. Modelo de datos

Los DTOs del punto 18, ahora documentados:

```java
@Schema(description = "Datos de alta de una figura")
public record FunkoCreateDto(
        @Schema(description = "Nombre de la figura", example = "Spider-Man", requiredMode = Schema.RequiredMode.REQUIRED)
        @NotBlank
        String nombre,

        @Schema(description = "Categoría temática", example = "Marvel")
        @NotBlank
        String categoria,

        @Schema(description = "Precio de referencia", example = "24.99")
        @Min(0)
        Double precio)
{
}
```

### 32.9.3. Almacenamiento

La configuración del proyecto:

```kotlin
dependencies {
    implementation("org.springdoc:springdoc-openapi-starter-webmvc-ui:3.3.1")
}
```

```java
@Configuration
public class DocumentacionConfig
{
    @Bean
    public OpenAPI apiInfo()
    {
        return new OpenAPI().info(new Info()
                .title("API de FunkoApp")
                .version("1.0.0")
                .description("Catálogo y pedidos de FunkoApp"));
    }

    @Bean
    public GroupedOpenApi apiFunkos()
    {
        return GroupedOpenApi.builder()
                .group("funkos")
                .pathsToMatch("/funkos/**")
                .displayName("API de funkos")
                .build();
    }
}
```

### 32.9.4. Retos

1. **En papel primero:** escribe en una hoja la lista de endpoints de tu API y anota para cada uno el resumen y los códigos que documentarías
2. Añade el starter de springdoc con la versión 3.3.1 y comprueba con `.\\gradlew.bat dependencies` que no aparece ninguna 2.x
3. Declara el bean `OpenAPI` con título, versión y licencia; arranca y abre `http://localhost:5173/swagger-ui.html`
4. Añade `@Operation` y `@ApiResponses` al `POST` y al `PUT` de figuras y comprueba que aparecen en la interfaz
5. Documenta el `FunkoCreateDto` con `@Schema` y sus ejemplos, y verifica que se pintan en el esquema del cuerpo
6. Crea los dos grupos (`funkos` y `auth`) y comprueba que la interfaz muestra las dos pestañas
7. Con la seguridad activa, comprueba que `/swagger-ui/**` responde y que `/funkos` sigue pidiendo token

**Puntos extra:**

- Exporta el JSON de `/v3/api-docs` y guárdalo como contrato en el repositorio
- Deshabilita la documentación en el perfil `prod` y comprueba que desaparece

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **OpenAPI** | El contrato publicado en `/v3/api-docs` y `/swagger-ui.html` |
| **springdoc 3.x** | La versión para Spring Boot 4; la 2.x no arranca |
| **Bean `OpenAPI`** | Título, versión, licencia y contacto de la API |
| **`@Operation` / `@ApiResponses`** | Intención del método y códigos posibles |
| **`@Schema`** | Documentación de modelos y campos, con ejemplos |
| **`GroupedOpenApi`** | Pestañas por sección de rutas |
| **CORS** | Orígenes, verbos y tiempos permitidos |
| **Swagger protegido** | `/swagger-ui/**` abierto en la cadena de seguridad |

**¿Qué viene después?**

En el siguiente punto tu API sale del portátil: se empaqueta en una imagen de Docker y se despliega en cualquier servidor.
