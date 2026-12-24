- [15. Spring Web: controladores REST](#15-spring-web-controladores-rest)
  - [15.1. De la teoría al controlador](#151-de-la-teoría-al-controlador)
  - [15.2. @Controller frente a @RestController](#152-controller-frente-a-restcontroller)
  - [15.3. Rutas: @RequestMapping y los cinco mapeos](#153-rutas-requestmapping-y-los-cinco-mapeos)
  - [15.4. Entradas: ruta, consulta y cuerpo](#154-entradas-ruta-consulta-y-cuerpo)
  - [15.5. Salidas: ResponseEntity y los códigos](#155-salidas-responseentity-y-los-códigos)
  - [15.6. Un CRUD completo](#156-un-crud-completo)
  - [15.7. Probar las peticiones a mano](#157-probar-las-peticiones-a-mano)
  - [15.8. Buenas prácticas](#158-buenas-prácticas)
  - [15.9. Reto: CRUD completo de FunkoApp](#159-reto-crud-completo-de-funkoapp)
    - [15.9.1. Contexto](#1591-contexto)
    - [15.9.2. Modelo de datos](#1592-modelo-de-datos)
    - [15.9.3. Almacenamiento](#1593-almacenamiento)
    - [15.9.4. Retos](#1594-retos)



# 15. Spring Web: controladores REST

> 💡 **Punto de partida:** la lista de "Seguir viendo" de Netflix se pide con un `GET`, la valoración de una serie se guarda con un `POST` y el capítulo visto se marca con un `PUT`. Detrás de cada botón hay una ruta, un verbo y un controlador. En este punto escribes tú el que atenderá todas las peticiones de tu API.

En este punto aprenderás a declarar rutas con `@RequestMapping` y sus cinco mapeos, a recibir datos de la ruta, la consulta y el cuerpo, a devolver respuestas con `ResponseEntity` y sus códigos, y a montar un CRUD completo con pruebas a mano.

**Objetivos de aprendizaje:**

- Diferenciar `@Controller` de `@RestController` y cuándo usar cada uno
- Declarar rutas de clase y de método con `@RequestMapping`
- Recibir datos con `@PathVariable`, `@RequestParam` y `@RequestBody`
- Devolver respuestas tipadas con `ResponseEntity` y sus códigos
- Escribir los cinco endpoints de un CRUD
- Probar cada endpoint con peticiones reales

📌 **Ejemplo real:** la API de Spotify declara cientos de métodos así: `GET /v1/me/tracks` para tus favoritas y `PUT` para añadirlas; cada método de su controlador es exactamente la traducción de una fila de su documentación.

## 15.1. De la teoría al controlador

El tema anterior terminó en el despachador; ahora toca la pieza que él despacha. Un controlador REST es una clase que recibe peticiones HTTP y devuelve datos, sin vistas ni HTML:

```java
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class SaludoController
{
    @GetMapping("/saludo")
    public String decirHola()
    {
        return "Hola desde el servidor";
    }
}
```

Tres cosas en cuatro líneas: la clase se registra como controlador, el método se asocia a `GET /saludo` y el valor devuelto sale convertido a la respuesta HTTP (texto plano o JSON, según lo que pidas).

> 📝 **Nota:** el método puede devolver cualquier cosa que el convertidor sepa serializar: un `String`, un `record`, una lista, un `ResponseEntity`. Spring se encarga del resto.

## 15.2. @Controller frente a @RestController

Las dos anotaciones conviven, y elegir mal es un error típico:

| Anotación | Qué es | Devuelve |
|-----------|--------|----------|
| **`@Controller`** | Controlador de Spring MVC clásico | Vistas (HTML, plantillas) |
| **`@RestController`** | `@Controller` + `@ResponseBody` | Datos serializados (JSON, texto) |

`@RestController` combina dos cosas: que la clase atienda peticiones y que el resultado de cada método se convierta directamente en el cuerpo de la respuesta, sin pasar por un motor de vistas. Como los proyectos de la unidad responden JSON, el 99% de las veces usarás `@RestController`.

```java
// ❌ MALO: devolvería la vista "saludo", no el texto
@Controller
public class SaludoController
{
    @GetMapping("/saludo")
    public String decirHola()
    {
        return "Hola";   // Spring buscaría una plantilla llamada "saludo"
    }
}

// ✅ BUENO: el texto sale tal cual en la respuesta
@RestController
public class SaludoController
{
    @GetMapping("/saludo")
    public String decirHola()
    {
        return "Hola";
    }
}
```

## 15.3. Rutas: @RequestMapping y los cinco mapeos

`@RequestMapping` declara la ruta. Puesto en la clase, fija el prefijo común; puesto en el método, añade el suyo. Los cinco verbos tienen su anotación abreviada:

```java
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/productos")   // prefijo de la clase
public class ProductosController
{
    @GetMapping            // GET /productos
    public List<Producto> findAll() { ... }

    @GetMapping("/{id}")   // GET /productos/3
    public Producto findById(long id) { ... }

    @PostMapping           // POST /productos
    public Producto create(Producto producto) { ... }

    @PutMapping("/{id}")   // PUT /productos/3
    public Producto update(long id, Producto producto) { ... }

    @PatchMapping("/{id}") // PATCH /productos/3
    public Producto actualizarParcial(long id, Producto parcial) { ... }

    @DeleteMapping("/{id}")// DELETE /productos/3
    public void delete(long id) { ... }
}
```

La convención es la del apartado 13.3: rutas en plural, sin verbos dentro de la URL y con el identificador al final. El verbo va en la anotación, no en la ruta.

> 💡 **Consejo:** `@RequestMapping` acepta más de una ruta a la vez (`{"/v1/productos", "/productos"}`), que es la base del versionado; pero si solo hay una, las anotaciones abreviadas se leen mejor.

## 15.4. Entradas: ruta, consulta y cuerpo

Los datos llegan por tres sitios distintos, y cada uno tiene su anotación:

```java
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestParam;

@RestController
@RequestMapping("/productos")
public class ProductosController
{
    // 1) Parámetro de ruta: el hueco de la URL
    @GetMapping("/{id}")
    public Producto findById(@PathVariable long id)
    {
        return find(id);
    }

    // 2) Parámetro de consulta: ?nombre=teclado
    @GetMapping
    public List<Producto> find(@RequestParam(required = false) String nombre,
                                 @RequestParam(defaultValue = "0") int pagina)
    {
        return filtrar(nombre, pagina);
    }

    // 3) Cuerpo de la petición: el JSON convertido a objeto
    @PostMapping
    public Producto create(@RequestBody Producto producto)
    {
        return save(producto);
    }
}
```

Las tres reglas que conviene recordar:

- **`@PathVariable`** extrae de la URL; si falta el hueco, la ruta ni se reconoce.
- **`@RequestParam`** extrae de la consulta; con `required = false` es opcional y con `defaultValue` trae valor por defecto. Si falta y es obligatorio, Spring responde `400`.
- **`@RequestBody`** convierte el cuerpo JSON en el objeto que declares, con el convertidor de Jackson del punto 4.

> ⚠️ **Advertencia:** si el JSON no cuadra con el objeto (un campo desconocido o un tipo mal), el resultado es un error de lectura que Spring traduce en `400`. Por eso los DTOs del punto 18 existen: para que la forma de entrada no dependa del modelo interno.

## 15.5. Salidas: ResponseEntity y los códigos

Devolver el objeto directamente vale para el caso feliz (`200`), pero el contrato de una API necesita códigos distintos. `ResponseEntity` te da el control total sobre estado, cabeceras y cuerpo:

```java
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;

@GetMapping("/{id}")
public ResponseEntity<Producto> findById(@PathVariable long id)
{
    return find(id)
            .map(ResponseEntity::ok)                                  // 200 con cuerpo
            .orElseGet(() -> ResponseEntity.notFound().build());      // 404 sin cuerpo
}

@PostMapping
public ResponseEntity<Producto> create(@RequestBody Producto producto)
{
    Producto guardado = save(producto);
    return ResponseEntity.status(HttpStatus.CREATED).body(guardado);  // 201 con el creado
}

@DeleteMapping("/{id}")
public ResponseEntity<Void> delete(@PathVariable long id)
{
    borrarPorId(id);
    return ResponseEntity.noContent().build();                        // 204 sin contenido
}
```

La tabla de estados que se usa una y otra vez:

| Verbo | Éxito | Devolver con |
|-------|-------|--------------|
| **`GET`** | `200` | `ResponseEntity.ok(...)` |
| **`POST`** | `201` | `ResponseEntity.status(HttpStatus.CREATED)` |
| **`PUT` / `PATCH`** | `200` | `ResponseEntity.ok(...)` |
| **`DELETE`** | `204` | `ResponseEntity.noContent().build()` |
| **Cualquiera, sin encontrar** | `404` | `ResponseEntity.notFound().build()` |

## 15.6. Un CRUD completo

Con todo lo anterior, el controlador de un catálogo en memoria queda así, con sus seis endpoints y sus códigos:

```java
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

@RestController
@RequestMapping("/productos")
public class ProductosController
{
    private final Map<Long, Producto> almacen = new ConcurrentHashMap<>();
    private long siguienteId = 1;

    @GetMapping
    public List<Producto> findAll()
    {
        return new ArrayList<>(almacen.values());
    }

    @GetMapping("/{id}")
    public ResponseEntity<Producto> findById(@PathVariable long id)
    {
        return ResponseEntity.of(almacen.get(id));   // vacío → 404
    }

    @PostMapping
    public ResponseEntity<Producto> create(@RequestBody Producto producto)
    {
        long id = siguienteId++;
        Producto nuevo = new Producto(id, producto.Nombre(), producto.Categoria(), producto.Precio());
        almacen.put(id, nuevo);
        return ResponseEntity.status(201).body(nuevo);
    }

    @PutMapping("/{id}")
    public ResponseEntity<Producto> update(@PathVariable long id, @RequestBody Producto producto)
    {
        if (!almacen.containsKey(id))
        {
            return ResponseEntity.notFound().build();
        }
        Producto actualizado = new Producto(id, producto.Nombre(), producto.Categoria(), producto.Precio());
        almacen.put(id, actualizado);
        return ResponseEntity.ok(actualizado);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable long id)
    {
        return almacen.remove(id) != null
                ? ResponseEntity.noContent().build()
                : ResponseEntity.notFound().build();
    }
}
```

📌 **Ejemplo real:** el carrito de Amazon es un CRUD: leer los artículos (`GET`), añadir uno (`POST`), cambiar la cantidad (`PUT`) y quitarlo (`DELETE`); cada botón de la pantalla es una de estas cinco líneas.

## 15.7. Probar las peticiones a mano

Antes de conectar ningún cliente, las cinco operaciones se prueban a mano. Con PowerShell:

```powershell
# Listar
Invoke-WebRequest -Uri http://localhost:5165/productos -UseBasicParsing

# Crear (el cuerpo viaja en JSON)
$body = '{"Nombre":"Raton ergonomico","Categoria":"Perifericos","Precio":29.9}'
Invoke-WebRequest -Uri http://localhost:5165/productos -Method Post `
                  -ContentType "application/json" -Body $body -UseBasicParsing

# Leer uno, actualizarlo y borrarlo
Invoke-WebRequest -Uri http://localhost:5165/productos/1 -UseBasicParsing
Invoke-WebRequest -Uri http://localhost:5165/productos/1 -Method Put `
                  -ContentType "application/json" -Body $body -UseBasicParsing
Invoke-WebRequest -Uri http://localhost:5165/productos/1 -Method Delete -UseBasicParsing
```

O con Postman, que da la misma petición con botones y guarda la colección para repetirla. Lo importante es comprobar en cada paso el código de estado, no solo el cuerpo: `201` al crear, `204` al borrar y `404` sobre un id inexistente.

> 📝 **Nota:** con un `404` de PowerShell, la herramienta lanza excepción porque la respuesta no es `2xx`; es normal. El código está bien: míralo en la pestaña de respuesta, no en el error del cliente.

## 15.8. Buenas prácticas

- **Prefijo en la clase**: `@RequestMapping("/productos")` en la clase y solo el resto en cada método.
- **Verbo en la anotación, nunca en la ruta**: `/productos/3` con `@PutMapping`, no `/productos/actualizar/3`.
- **`ResponseEntity` cuando haya código que elegir**: `201`, `204` y `404` no salen solos.
- **Los controladores no guardan estado de negocio**: el mapa de ejemplo es didáctico; en un proyecto real, esa lógica vive en un servicio (punto 16).
- **Prueba los cinco verbos** antes de dar por bueno un controlador.
- **Nombres de método expresivos**: `findAll`, `findById`, `create`, `update`, `delete`.

## 15.9. Reto: CRUD completo de FunkoApp

### 15.9.1. Contexto

FunkoApp necesita su catálogo completo por red: listar figuras, consultar una por id, dar de alta, actualizar y borrar, con los códigos de estado correctos en cada caso y un almacén en memoria que aguante varias peticiones a la vez.

### 15.9.2. Modelo de datos

El modelo es el record de cinco campos que ya conoces, con el `Activo` incluido.

```java
public record Funko(long Id, String Nombre, String Categoria, double Precio, boolean Activo) { }
```

### 15.9.3. Almacenamiento

El almacén es un mapa concurrente en memoria, del mismo estilo que el controlador del apartado 15.6:

```java
@RestController
@RequestMapping("/funkos")
public class FunkosController
{
    private final Map<Long, Funko> almacen = new ConcurrentHashMap<>();
    private long siguienteId = 1;

    @GetMapping
    public List<Funko> findAll()
    {
        return new ArrayList<>(almacen.values());
    }
}
```

### 15.9.4. Retos

1. **En papel primero:** dibuja la tabla de endpoints del apartado 15.5 adaptada a `funkos` y anota el código de estado de cada operación
2. Escribe el controlador completo con los cinco verbos: `findAll`, `findById`, `create`, `update` y `delete`
3. Añade `@RequestBody` al alta y al alta masiva, y comprueba que un JSON mal formado responde `400`
4. Arranca con `.\\gradlew.bat bootRun` y prueba las cinco operaciones con `Invoke-WebRequest`, anotando el código de cada una
5. Comprueba que `DELETE` sobre un id inexistente devuelve `404` y no `204`
6. Añade un `@RequestParam(required = false) String categoria` al listado que filtre por categoría cuando venga
7. Lanza cinco peticiones de alta en paralelo con `Invoke-WebRequest -AsJob` y verifica que los ids no se repiten

**Puntos extra:**

- Añade un `@PatchMapping("/{id}")` que solo cambie el precio
- Devuelve en la cabecera `Location` la dirección del recurso creado en el `201`

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **`@RestController`** | `@Controller` + `@ResponseBody`: la clase atiende y devuelve datos |
| **`@RequestMapping`** | Prefijo de clase y rutas de método; verbos con sus anotaciones |
| **`@PathVariable`** | Datos de la URL; **`@RequestParam`** de la consulta |
| **`@RequestBody`** | Cuerpo JSON convertido en objeto |
| **`ResponseEntity`** | Control de estado, cabeceras y cuerpo |
| **Códigos** | `200`, `201`, `204` y `404` como contrato del CRUD |
| **Prueba a mano** | Cinco peticiones reales antes de conectar un cliente |

**¿Qué viene después?**

En el siguiente punto separamos responsabilidades: los controladores delegan en servicios, los servicios usan repositorios, y Spring monta y enlaza todas esas piezas por ti.
