- [21. Arquitectura limpia en JVM](#21-arquitectura-limpia-en-jvm)
  - [21.1. El problema de tenerlo todo mezclado](#211-el-problema-de-tenerlo-todo-mezclado)
  - [21.2. Los principios que la sostienen](#212-los-principios-que-la-sostienen)
  - [21.3. Las capas de una aplicación limpia](#213-las-capas-de-una-aplicación-limpia)
  - [21.4. La regla de las dependencias: hacia dentro](#214-la-regla-de-las-dependencias-hacia-dentro)
  - [21.5. Estructura de paquetes en un proyecto Spring](#215-estructura-de-paquetes-en-un-proyecto-spring)
  - [21.6. El repositorio como contrato del dominio](#216-el-repositorio-como-contrato-del-dominio)
  - [21.7. La frontera: DTOs, mappers y errores](#217-la-frontera-dtos-mappers-y-errores)
  - [21.8. Qué se gana al probar](#218-qué-se-gana-al-probar)
  - [21.9. Buenas prácticas](#219-buenas-prácticas)
  - [21.10. Reto: reorganizar FunkoApp en capas](#2110-reto-reorganizar-funkoapp-en-capas)
    - [21.10.1. Contexto](#21101-contexto)
    - [21.10.2. Modelo de datos](#21102-modelo-de-datos)
    - [21.10.3. Almacenamiento](#21103-almacenamiento)
    - [21.10.4. Retos](#21104-retos)



# 21. Arquitectura limpia en JVM

> 💡 **Punto de partida:** tu servicio de pedidos funciona, pero para cambiar la base de datos tienes que tocar los controladores, y para probar la lógica necesitas levantar el servidor entero. El código crece y cada cambio se propaga. Ese síntoma se cura organizando la aplicación en capas cuyas dependencias apuntan siempre hacia dentro. En este punto reorganizas tu proyecto con arquitectura limpia.

En este punto aprenderás a separar dominio, casos de uso e infraestructura, a aplicar la regla de dependencias hacia dentro, a declarar los repositorios como contratos del dominio y a comprobar qué gana el proyecto al probar cada capa por separado.

**Objetivos de aprendizaje:**

- Diagnosticar una aplicación con las responsabilidades mezcladas
- Recordar los principios SOLID que sostienen el diseño, con el DIP en primer plano
- Distinguir dominio, casos de uso e infraestructura
- Explicar la regla de dependencias hacia dentro con un diagrama
- Organizar los paquetes de un proyecto Spring por capas
- Declarar interfaces de repositorio en el dominio e implementarlas fuera
- Combinar la arquitectura con los DTOs y los errores de los puntos anteriores

📌 **Ejemplo real:** Amazon no tiene "el carrito" en la pantalla: el carrito es una pieza de dominio con sus reglas, y la web, la app y la API del televisor son solo formas distintas de hablar con él. Cambiar el almacén no toca esas reglas.

## 21.1. El problema de tenerlo todo mezclado

En los puntos anteriores el controlador crecía poco a poco: primero respondía, después validaba, luego llamaba a la base de datos y al final gestionaba errores. Ese código funciona, pero acumula tres problemas:

- **Cambios que se propagan**: tocar el formato de la base de datos obliga a revisar controladores.
- **Pruebas pesadas**: para probar una regla de negocio hace falta arrancar el servidor.
- **Responsabilidades superpuestas**: la misma clase decide, valida, persiste y responde.

La arquitectura limpia es el nombre de la solución: separar por responsabilidades y fijar reglas claras sobre quién puede depender de quién.

## 21.2. Los principios que la sostienen

No es una técnica nueva: son los principios SOLID que ya conoces, aplicados con rigor. Los cuatro que de verdad se notan:

- **Responsabilidad única (SRP)**: cada clase hace una cosa; el controlador resuelve peticiones y nada más.
- **Abstracción frente a detalle (DIP)**: el código de negocio depende de interfaces, no de clases concretas de persistencia.
- **Abierto/cerrado (OCP)**: cambiar el almacén no modifica los casos de uso: se añade otra implementación.
- **Segregación de interfaces (ISP)**: interfaces pequeñas; el dominio solo pide lo que usa.

El DIP es la pieza central: si el servicio pide `IProductoRepository` (una interfaz) en vez de una clase concreta, la dependencia apunta hacia el concepto, y la implementación se sustituye sin tocar nada.

```java
// repositories declara QUÉ necesita, no CÓMO se hace
public interface IProductoRepository
{
    List<Producto> findAll();
    Optional<Producto> findById(long id);
    void save(Producto producto);
}
```

## 21.3. Las capas de una aplicación limpia

La organización clásica separa tres anillos, de lo más estable a lo más volátil:

```mermaid
graph TD
    I[Infraestructura: JPA, ficheros, HTTP] --> A[Aplicacion: casos de uso]
    A --> D[Dominio: entidades y reglas]
    style I fill:#607D8B,color:#fff
    style A fill:#FF9800,color:#fff
    style D fill:#4CAF50,color:#fff
```

- **Dominio**: las entidades (`Producto`), sus reglas y las interfaces que necesita. No depende de nadie: ni de Spring, ni de la base de datos.
- **Aplicación (casos de uso)**: las operaciones que la aplicación sabe hacer: `CrearProducto`, `ListarCatalogo`. Orquestan el dominio y las interfaces.
- **Infraestructura**: todo lo concreto: repositorios JPA, clientes HTTP, controladores REST, convertidores de fichero.

Y una cuarta pieza, la que queda fuera de los anillos: **los controladores**, que traducen peticiones en casos de uso y resultados en respuestas.

📌 **Ejemplo real:** en una aplicación bancaria, "transferir dinero" es un caso de uso: valida reglas del dominio y llama al repositorio de cuentas; si mañana la persistencia cambia de banco, el caso de uso no se entera.

## 21.4. La regla de las dependencias: hacia dentro

La regla que da nombre a la arquitectura: **las dependencias siempre apuntan hacia el centro**. La infraestructura conoce a la aplicación, la aplicación conoce al dominio, y el dominio no conoce a nadie.

| Capa | Conoce a | Nunca conoce a |
|------|----------|----------------|
| **Dominio** | Sí misma | Spring, la base de datos, los controladores |
| **Aplicación** | Dominio | JPA, Retrofit, el `HttpServletRequest` |
| **Infraestructura** | Aplicación y dominio | (es la más externa) |
| **Controladores** | Aplicación | El repositorio concreto |

En la práctica, el síntoma de incumplimiento es un `import` sospechoso: si una clase de dominio importa algo de `org.springframework` o de `jakarta.persistence`, la flecha se está yendo al revés.

> 📝 **Nota:** en el modelo de la UD02 la Clean Architecture tenía los mismos anillos con otros nombres (entidades, casos de uso, adaptadores); el esquema mental es el mismo y en la JVM del curso se implementa con las carpetas del apartado 21.5.

## 21.5. Estructura de paquetes en un proyecto Spring

La teoría se traduce en carpetas. Como en la UD02, en el curso no separamos proyectos por capas: **organizamos por carpetas dentro de un solo proyecto**, y cada carpeta es un paquete de Java.

```
src/main/java/dev/joseluisgs/productos/
├── controllers/ProductosController.java        # Endpoints HTTP
├── services/
│   ├── IProductoService.java                   # Interfaz del servicio
│   └── ProductoService.java                    # Lógica de negocio
├── repositories/
│   ├── IProductoRepository.java                # Interfaz del contrato
│   └── ProductoRepositoryMemoria.java          # Implementación concreta
├── models/Producto.java                        # Modelo de dominio
├── dtos/                                       # DTOs de entrada y salida
├── mappers/ProductoMapper.java                 # Traducción DTO <-> modelo
├── exceptions/ProductoNotFoundException.java   # Excepción de dominio
├── config/                                     # Config classes de DI
└── ProductosApplication.java
```

La implementación concreta de `repositories` cambia según lo que tengas: en este punto, un mapa en memoria; en el punto 22, una clase JPA; en el punto 30, un fichero. La interfaz y el servicio no se enteran.

La interfaz del repositorio vive en `repositories`, y la implementación concreta en la misma carpeta, detrás de ella:

```java
// repositories: la interfaz del contrato
public interface IProductoRepository
{
    List<Producto> findAll();
    void save(Producto producto);
}
```

```java
// repositories: la implementación concreta, detrás de la interfaz
@Repository
public class ProductoRepositoryMemoria implements IProductoRepository
{
    private final Map<Long, Producto> almacen = new ConcurrentHashMap<>();
    private long nextId = 1;

    @Override
    public List<Producto> findAll()
    {
        return List.copyOf(almacen.values());
    }

    @Override
    public void save(Producto producto)
    {
        long id = producto.Id() > 0 ? producto.Id() : nextId++;
        almacen.put(id, new Producto(id, producto.Nombre(), producto.Categoria(), producto.Precio()));
    }
}
```

El servicio vive en `services` y solo ve la interfaz del repositorio:

```java
// services: interfaz + implementación
public interface IProductoService
{
    List<Producto> findAll();
}
```

```java
@Service
public class ProductoService implements IProductoService
{
    private final IProductoRepository repositorio;   // la interfaz, no la clase

    public ProductoService(IProductoRepository repositorio)
    {
        this.repositorio = repositorio;
    }

    @Override
    public List<Producto> findAll()
    {
        return repositorio.findAll();
    }
}
```

Y Spring resuelve qué implementación inyectar en cuanto hay una sola candidata. Si mañana aparece una segunda, se elige con `@Qualifier`, sin tocar el servicio.

## 21.6. El repositorio como contrato del dominio

La pieza que más se repite en los proyectos reales es el repositorio, y la arquitectura limpia le da un papel doble: es la puerta de datos del dominio y el contrato que la infraestructura debe cumplir.

- **En `repositories`**: la interfaz con los métodos que el negocio necesita, en su lenguaje (`findAll`, `porCategoria`).
- **En la misma carpeta**: la implementación con JPA, con JDBC o con un fichero JSON.
- **En los tests**: un doble en memoria que no toca nada, como el de los puntos 9 y 20.

```java
// Doble de prueba en memoria: el servicio no se entera
public class ProductoRepositoryFalso implements IProductoRepository
{
    private final List<Producto> datos = new ArrayList<>();

    @Override
    public List<Producto> findAll() { return datos; }

    @Override
    public Optional<Producto> findById(long id)
    {
        return datos.stream().filter(p -> p.Id() == id).findFirst();
    }

    @Override
    public void save(Producto producto) { datos.add(producto); }
}
```

Con este doble, los casos de uso se prueban en milisegundos, sin base de datos ni servidor.

## 21.7. La frontera: DTOs, mappers y errores

La arquitectura limpia no cambia lo que ya construiste: lo coloca. Los elementos de los puntos 17 y 18 son la frontera entre anillos:

- **DTOs**: la forma que entra y sale; nunca exponen la entidad interna.
- **Mappers**: traducción en el borde, entre DTO y modelo.
- **Excepciones de dominio**: los errores con nombre que el manejador global traduce a HTTP.
- **Controladores**: delgados; reciben, delegan en el caso de uso y responden.

📌 **Ejemplo real:** la API de Netflix expone `title` y `duration`, mientras su modelo interno maneja cientos de metadatos; el DTO es la pared que permite cambiar el modelo sin romper a los clientes.

## 21.8. Qué se gana al probar

La recompensa se ve en el punto 20: cada capa se prueba con lo que tiene.

| Capa | Cómo se prueba | Velocidad |
|------|----------------|-----------|
| **Models** | Tests puros, sin dependencias | Milisegundos |
| **Services** | Con el repositorio doblado | Milisegundos |
| **Repositories** | Con `@DataJpaTest` o la base real | Segundos |
| **Controllers** | Con MockMvc (`@WebMvcTest`) | Segundos |

Y el cambio más visible: cambiar el repositorio JPA por uno de ficheros mueve una carpeta, no quince clases.

> ⚠️ **Advertencia:** la arquitectura limpia no es ceremonia: en un proyecto de un fichero es excesiva. Se aplica cuando el dominio tiene reglas que merecen vivir protegidas; para un CRUD de una tabla, las capas del punto 16 bastan.

## 21.9. Buenas prácticas

- **Los modelos no importan de Spring**: si tu entidad lleva `@Entity`, es persistencia; si es un `record` puro, es modelo de dominio.
- **Interfaces en `repositories`, implementaciones detrás**: el servicio inyecta `IProductoRepository`, nunca la clase concreta; la flecha siempre hacia la interfaz.
- **Un caso de uso por operación de negocio**: `CrearProducto` se lee mejor que un servicio con veinte métodos.
- **Controladores delgados**: si validan, calculan y guardan, están haciendo de servicio.
- **DTOs en la frontera**: la entidad no cruza hacia afuera.
- **Prueba la capa que cambia**: reglas en unidad, persistencia con base real, controladores con MockMvc.
- **Empieza por lo pequeño**: mover el repositorio detrás de una interfaz ya es un primer paso.

## 21.10. Reto: reorganizar FunkoApp en capas

### 21.10.1. Contexto

FunkoApp tiene el CRUD del punto 15 con el mapa dentro del controlador. El equipo pide reorganizarlo con las carpetas del curso: `models` con el modelo, `repositories` con la interfaz del repositorio y su implementación en memoria, `services` con el caso de uso, `controllers` con el controlador, y los tests de cada carpeta en su sitio.

### 21.10.2. Modelo de datos

El modelo es el record de cinco campos, ahora en la carpeta `models`.

```java
package dev.joseluisgs.productos.models;

public record Funko(long Id, String Nombre, String Categoria, double Precio, boolean Activo) { }
```

### 21.10.3. Almacenamiento

El contrato vive en `repositories` y la implementación en memoria en la misma carpeta:

```java
package dev.joseluisgs.productos.repositories;

public interface IFunkoRepository
{
    List<Funko> findAll();
    Optional<Funko> findById(long id);
    Funko save(Funko funko);
    boolean delete(long id);
}
```

```java
package dev.joseluisgs.productos.repositories;

@Repository
public class FunkoRepositoryMemoria implements IFunkoRepository
{
    private final Map<Long, Funko> almacen = new ConcurrentHashMap<>();
    private long nextId = 1;

    @Override
    public List<Funko> findAll() { return List.copyOf(almacen.values()); }

    @Override
    public Optional<Funko> findById(long id) { return Optional.ofNullable(almacen.get(id)); }

    @Override
    public Funko save(Funko funko)
    {
        long id = funko.Id() > 0 ? funko.Id() : nextId++;
        Funko guardado = new Funko(id, funko.Nombre(), funko.Categoria(), funko.Precio(), funko.Activo());
        almacen.put(id, guardado);
        return guardado;
    }

    @Override
    public boolean delete(long id) { return almacen.remove(id) != null; }
}
```

### 21.10.4. Retos

1. **En papel primero:** dibuja en una hoja los tres anillos del apartado 21.3 y coloca cada clase que ya tienes de FunkoApp en el suyo; anota los imports que se quedarían fuera
2. Crea la estructura de carpetas `models`, `repositories`, `services` y `controllers` y mueve el record a `models`
3. Declara `IFunkoRepository` como interfaz en `repositories` e implementa `FunkoRepositoryMemoria` en la misma carpeta
4. Escribe el caso de uso `IFunkoService` con su implementación `FunkoService` en `services`, inyectando solo la interfaz, y comprueba que no tiene ningún import de JPA ni de controladores
5. Deja el controlador en `controllers`, delgado, llamando al caso de uso
6. Arranca con `.\\gradlew.bat bootRun` y verifica que el `GET /funkos` sigue respondiendo igual que antes
7. Escribe un test unitario del caso de uso con un `FunkoRepositoryFalso` en memoria, sin `@SpringBootTest`, y comprueba que corre en milisegundos

**Puntos extra:**

- Añade una segunda implementación del repositorio que lea de JSON y elige con `@Qualifier` en la configuración
- Rompe a propósito la regla: importa `jakarta.persistence` en `models` y localiza el error antes de que lo cuente el compilador

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Capas** | `models`, `repositories`, `services` y `controllers`, con el controlador en el borde |
| **Regla de dependencias** | Las flechas siempre apuntan hacia el centro |
| **DIP** | El negocio depende de interfaces, no de implementaciones |
| **Repositorio como contrato** | Interfaz e implementación en `repositories`, el servicio solo ve la interfaz |
| **Casos de uso** | Operaciones de negocio con nombre propio |
| **DTOs y mappers** | La frontera que protege el modelo interno |
| **Pruebas por capa** | Unidad para reglas, base real para persistencia, MockMvc para web |

**¿Qué viene después?**

En el siguiente punto la infraestructura se pone seria: Spring Data JPA convierte tus interfaces de repositorio en consultas reales contra una base de datos SQL.
