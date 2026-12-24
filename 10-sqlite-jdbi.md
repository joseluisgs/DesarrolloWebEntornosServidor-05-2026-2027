- [10. Acceso a bases de datos: SQLite con JDBI](#10-acceso-a-bases-de-datos-sqlite-con-jdbi)
  - [10.1. De JDBC a JDBI](#101-de-jdbc-a-jdbi)
  - [10.2. Configurar el proyecto](#102-configurar-el-proyecto)
  - [10.3. La conexión y el esquema](#103-la-conexión-y-el-esquema)
  - [10.4. Consultas declaradas sobre interfaces](#104-consultas-declaradas-sobre-interfaces)
  - [10.5. Parámetros y mapeo de resultados](#105-parámetros-y-mapeo-de-resultados)
  - [10.6. Claves generadas y agregados](#106-claves-generadas-y-agregados)
  - [10.7. Transacciones](#107-transacciones)
  - [10.8. JDBI frente a JDBC](#108-jdbi-frente-a-jdbc)
  - [10.9. Buenas prácticas](#109-buenas-prácticas)
  - [10.10. Reto: repositorio de Funkos con JDBI sobre SQLite](#1010-reto-repositorio-de-funkos-con-jdbi-sobre-sqlite)
    - [10.10.1. Contexto](#10101-contexto)
    - [10.10.2. Modelo de datos](#10102-modelo-de-datos)
    - [10.10.3. Almacenamiento](#10103-almacenamiento)
    - [10.10.4. Retos](#10104-retos)



# 10. Acceso a bases de datos: SQLite con JDBI

> 💡 **Punto de partida:** El catálogo de tu tienda ya no cabe en un JSON: necesitas buscar por categoría, actualizar precios sin perder nada y que dos procesos no pisen el mismo fichero. Eso es una base de datos. En Java, la capa que la usa sin volverse loca con `ResultSet` se llama JDBI. En este punto montas tu primera consulta declarada sobre un fichero SQLite.

En este punto aprenderás a abrir una conexión con JDBI, a declarar las consultas SQL sobre los métodos de una interfaz, a mapear los resultados a objetos, a usar claves generadas y transacciones, y a comparar JDBI con el JDBC puro que ya has visto.

**Objetivos de aprendizaje:**

- Explicar qué aporta JDBI sobre el JDBC puro
- Configurar un proyecto con JDBI, SQL Object y el driver de SQLite
- Abrir la conexión y crear el esquema con scripts
- Declarar consultas y actualizaciones con `@SqlQuery` y `@SqlUpdate`
- Vincular parámetros con `@Bind` y `@BindBean` y mapear resultados con constructores
- Recuperar claves generadas y hacer agregaciones
- Agrupar escrituras en una transacción con `inTransaction`

📌 **Ejemplo real:** la ficha de un producto de Amazon se reconstruye en milisegundos desde decenas de tablas; detrás hay una capa de acceso que traduce consultas SQL en objetos. JDBI hace exactamente esa traducción sin escribir el bucle de `ResultSet` a mano.

## 10.1. De JDBC a JDBI

JDBC es la API estándar de Java para bases de datos, y ya la has usado: `Connection`, `PreparedStatement`, el bucle de `ResultSet` y el `try-with-resources` de rigor. Funciona, pero repite siempre el mismo esquema: preparar, vincular, ejecutar, recorrer, mapear y cerrar.

JDBI se coloca encima de JDBC y elimina ese repertorio:

- **SQL declarado en anotaciones**: la consulta vive en el método, no escondida en una cadena.
- **Sin bucle de `ResultSet`**: los resultados llegan como listas de objetos ya mapeados.
- **Parámetros con nombre**: `:id` en lugar de interrogantes que hay que contar.
- **Transacciones de una línea**: `inTransaction` agrupa las escrituras.

```mermaid
graph TD
    T[Tu servicio] --> D[DAO con @SqlQuery]
    D --> J[JDBI: convierte SQL en objetos]
    J --> C[JDBC: conexión y sentencias]
    C --> B[SQLite en data/productos.db]
    style T fill:#2196F3,color:#fff
    style D fill:#4CAF50,color:#fff
    style J fill:#4CAF50,color:#fff
    style C fill:#FF9800,color:#fff
    style B fill:#607D8B,color:#fff
```

JDBI sigue siendo JDBC por debajo: la URL, el driver y el SQL son los mismos. Lo que cambia es cuántas líneas tienes que escribir para usarlos.

## 10.2. Configurar el proyecto

JDBI se reparte en dos artefactos: el núcleo, con la conexión y las consultas, y SQL Object, que añade las anotaciones sobre interfaces. A ellos se suma el driver de SQLite, que embebe la base de datos en un único fichero:

```kotlin
dependencies {
    // JDBI: núcleo y SQL Object para las interfaces con anotaciones
    implementation("org.jdbi:jdbi3-core:3.49.5")
    implementation("org.jdbi:jdbi3-sqlobject:3.49.5")

    // SQLite: base de datos embebida en un fichero
    runtimeOnly("org.xerial:sqlite-jdbc:3.47.1.0")

    implementation("ch.qos.logback:logback-classic:1.5.13")
}
```

> 📝 **Nota:** SQLite no necesita servidor ni instalación: al abrir `jdbc:sqlite:data/productos.db`, si el fichero no existe se crea. Por eso es la base de datos ideal para practicar y para aplicaciones de escritorio.

## 10.3. La conexión y el esquema

La pieza central es `Jdbi`, que envuelve la URL y los plugins. Se crea una vez y desde ahí se obtienen los DAO:

```java
import org.jdbi.v3.core.Jdbi;
import org.jdbi.v3.sqlobject.SqlObjectPlugin;

public class JdbiManager
{
    private static final String URL = "jdbc:sqlite:data/productos.db";

    private final Jdbi jdbi;

    public JdbiManager()
    {
        this.jdbi = Jdbi.create(URL);

        // Necesario para usar interfaces con anotaciones (SQL Object)
        jdbi.installPlugin(new SqlObjectPlugin());
    }

    public <T> T onDemand(Class<T> tipoDao)
    {
        return jdbi.onDemand(tipoDao);
    }

    // Un script completo en una sola ejecución: crear la tabla si no existe
    public void crearEsquema()
    {
        jdbi.useHandle(handle -> handle.createScript("""
                CREATE TABLE IF NOT EXISTS productos (
                    id        INTEGER PRIMARY KEY AUTOINCREMENT,
                    nombre    TEXT    NOT NULL,
                    categoria TEXT    NOT NULL,
                    precio    REAL    NOT NULL,
                    stock     INTEGER NOT NULL
                )
                """).execute());
    }
}
```

Los dos métodos de JDBI que se usan todo el rato son `useHandle`, para ejecutar algo sin devolver resultado, y `onDemand`, que crea un proxy de la interfaz del DAO y traduce cada anotación en su consulta.

## 10.4. Consultas declaradas sobre interfaces

El DAO es una interfaz: cada método lleva su SQL escrito encima. JDBI se encarga de abrir la conexión, preparar la sentencia, vincular los parámetros y devolver el resultado tipado.

```java
import org.jdbi.v3.sqlobject.statement.SqlQuery;
import org.jdbi.v3.sqlobject.statement.SqlUpdate;

import java.util.List;
import java.util.Optional;

public interface ProductosDao
{
    @SqlQuery("SELECT id, nombre, categoria, precio, stock FROM productos ORDER BY id")
    List<Producto> findAll();

    @SqlQuery("SELECT id, nombre, categoria, precio, stock FROM productos WHERE id = :id")
    Optional<Producto> findById(@Bind("id") long id);

    @SqlQuery("SELECT * FROM productos WHERE categoria = :categoria")
    List<Producto> findByCategoria(@Bind("categoria") String categoria);

    @SqlUpdate("UPDATE productos SET precio = :precio WHERE id = :id")
    int actualizarPrecio(@Bind("id") long id, @Bind("precio") double precio);

    @SqlUpdate("DELETE FROM productos WHERE id = :id")
    int delete(@Bind("id") long id);
}
```

Las convenciones de la interfaz son tres y no fallan:

- **`@SqlQuery` devuelve**: una lista, un `Optional` o un valor simple.
- **`@SqlUpdate` ejecuta**: devuelve el número de filas afectadas (`int`) o nada.
- **`@Bind("nombre")` vincula** el parámetro de Java al `:nombre` de la consulta.

📌 **Ejemplo real:** el buscador de Netflix ejecuta consultas de filtro y de orden constantemente; cada una de ellas vive declarada sobre un método, igual que el `ProductosDao` de arriba, en vez de repartirse por cadenas escondidas en el código.

## 10.5. Parámetros y mapeo de resultados

Para que los resultados se conviertan en tu modelo, se registra el mapeo por constructor con `@RegisterConstructorMapper` sobre la interfaz, y `@ColumnName` traduce cada columna cuando su nombre no coincide con el del componente:

```java
import org.jdbi.v3.core.mapper.reflect.ColumnName;
import org.jdbi.v3.sqlobject.config.RegisterConstructorMapper;

public record Producto(
        @ColumnName("id") long Id,
        @ColumnName("nombre") String Nombre,
        @ColumnName("categoria") String Categoria,
        @ColumnName("precio") double Precio,
        @ColumnName("stock") int Stock)
{
}

@RegisterConstructorMapper(Producto.class) // JDBI usa el constructor del record
public interface ProductosDao
{
    @SqlUpdate("INSERT INTO productos (nombre, categoria, precio, stock) " +
               "VALUES (:nombre, :categoria, :precio, :stock)")
    long guardar(@Bind("nombre") String nombre,
                 @Bind("categoria") String categoria,
                 @Bind("precio") double precio,
                 @Bind("stock") int stock);

    @SqlQuery("SELECT AVG(precio) FROM productos")
    double precioMedio();
}
```

Con el mapper registrado, JDBI mira las columnas del resultado y rellena el record por su constructor canónico; `@ColumnName` hace explícita la traducción de cada una. Si en vez de un `record` usas una clase con getters, `@BindBean` vincula de una vez todos los campos del objeto al `INSERT`.

> ⚠️ **Advertencia:** el orden de los parámetros del constructor debe coincidir con el de las columnas del `SELECT`. Si reordenas una cosa y no la otra, el resultado se llena con los valores cambiados y el error no salta hasta que alguien ve un precio con el nombre de la categoría.

## 10.6. Claves generadas y agregados

Las inserciones que necesitan saber la clave recién creada usan `@GetGeneratedKeys`, y las consultas de resumen devuelven un valor simple sin envolver:

```java
public interface ProductosDao
{
    @SqlUpdate("INSERT INTO productos (nombre, categoria, precio, stock) " +
               "VALUES (:nombre, :categoria, :precio, :stock)")
    @GetGeneratedKeys
    long guardar(@Bind("nombre") String nombre,
                 @Bind("categoria") String categoria,
                 @Bind("precio") double precio,
                 @Bind("stock") int stock);

    @SqlQuery("SELECT COUNT(*) FROM productos")
    long contar();

    @SqlQuery("SELECT AVG(precio) FROM productos")
    double precioMedio();

    @SqlQuery("SELECT * FROM productos ORDER BY precio DESC LIMIT :limit OFFSET :offset")
    List<Producto> pagina(@Bind("limit") int limit, @Bind("offset") int offset);
}
```

Los agregados (`COUNT`, `AVG`, `MAX`, `MIN`) se devuelven como primitivas, y la paginación se resuelve con `LIMIT` y `OFFSET`, que es como se paginan las tablas de cualquier aplicación real.

## 10.7. Transacciones

Si un proceso graba dos tablas y falla en la segunda, la base de datos debe quedar como estaba. `inTransaction` envuelve las operaciones y confirma solo si todo ha ido bien:

```java
public void importarYActualizar(List<Producto> productos)
{
    jdbi.useHandle(handle -> {
        handle.useTransaction(transaction -> {
            var dao = transaction.attach(ProductosDao.class);

            productos.forEach(dao::guardar);
            dao.actualizarPrecio(1, 59.99);

            // Si algo lanza excepción aquí, no se confirma nada
        });
    });
}
```

- **`useHandle`**: una operación aislada, sin transacción explícita.
- **`useTransaction`** o **`inTransaction`**: varias operaciones que se confirman juntas o se deshacen juntas.
- **Una sola conexión por transacción**: los hilos no comparten la transacción; cada uno abre la suya.

📌 **Ejemplo real:** al transferir dinero, el banco resta de una cuenta y suma en otra; si el segundo paso falla, el primero se deshace. Eso es exactamente lo que garantiza `inTransaction`.

## 10.8. JDBI frente a JDBC

La misma consulta en las dos capas, para ver cuánto código ahorra JDBI:

| JDBC puro | JDBI |
|-----------|------|
| `Connection`, `PreparedStatement`, `ResultSet` | `Jdbi` + interfaz con anotaciones |
| `try (var conn = ...)` en cada método | `useHandle` o `onDemand` una sola vez |
| `setLong(1, id)` por posición | `@Bind("id")` por nombre |
| `while (rs.next())` para recorrer | `List<Producto>` ya devuelta |
| `rs.getString("nombre")` campo a campo | `@RegisterConstructorMapper` mapea el record |
| `conn.setAutoCommit(false)` + `commit` | `inTransaction` |

JDBC sigue siendo útil para entender qué hace JDBI por debajo y para diagnósticos puntuales; para el día a día, la interfaz declarativa es más corta y más difícil de romper.

## 10.9. Buenas prácticas

- **Una interfaz de DAO por dominio**: `ProductosDao`, con sus consultas y sus actualizaciones juntas.
- **SQL con `:nombre`**, nunca interrogantes por posición: el nombre del parámetro viaja con la consulta.
- **`@BindBean` para objetos enteros** y `@Bind` suelto cuando solo pasa un valor.
- **`Optional` en los `@SqlQuery` de búsqueda por clave**: si no hay fila, no hay valor, y eso se dice en el tipo.
- **Transacciones en las escrituras múltiples**: lo que se graba junto, se confirma junto.
- **El fichero de base de datos fuera del código**: la URL vive en la configuración, no en la clase.
- **Pruebas con base de datos real**: JDBI se prueba contra un SQLite de prueba, no con mocks.

## 10.10. Reto: repositorio de Funkos con JDBI sobre SQLite

### 10.10.1. Contexto

El repositorio en memoria de FunkoApp se queda corto: el gerente quiere persistencia real sin instalar servidores. La propuesta es un fichero SQLite con su tabla de figuras, un DAO declarado con JDBI y las consultas del informe del punto anterior traducidas a SQL.

### 10.10.2. Modelo de datos

El modelo es el record de seis campos de siempre, ahora con las anotaciones de mapeo que pide JDBI.

```java
public record Funko(
        @ColumnName("id") long Id,
        @ColumnName("nombre") String Nombre,
        @ColumnName("categoria") String Categoria,
        @ColumnName("anio") int Anio,
        @ColumnName("precio") double Precio,
        @ColumnName("activo") boolean Activo)
{
}
```

### 10.10.3. Almacenamiento

El DAO declara las operaciones del catálogo y el gestor de conexión abre SQLite y crea la tabla al arrancar.

```java
@RegisterConstructorMapper(Funko.class)
public interface FunkosDao
{
    @SqlQuery("SELECT * FROM funkos ORDER BY id")
    List<Funko> findAll();

    @SqlQuery("SELECT * FROM funkos WHERE id = :id")
    Optional<Funko> findById(@Bind("id") long id);

    @SqlUpdate("INSERT INTO funkos (nombre, categoria, anio, precio, activo) " +
               "VALUES (:nombre, :categoria, :anio, :precio, :activo)")
    @GetGeneratedKeys
    long guardar(@Bind("nombre") String nombre,
                 @Bind("categoria") String categoria,
                 @Bind("anio") int anio,
                 @Bind("precio") double precio,
                 @Bind("activo") boolean activo);

    @SqlQuery("SELECT COUNT(*) FROM funkos WHERE activo = 1")
    long contarActivos();
}
```

```java
public class JdbiManager
{
    private static final String URL = "jdbc:sqlite:data/funkos.db";

    private final Jdbi jdbi;

    public JdbiManager()
    {
        this.jdbi = Jdbi.create(URL);
        jdbi.installPlugin(new SqlObjectPlugin());
    }

    public FunkosDao funkosDao()
    {
        return jdbi.onDemand(FunkosDao.class);
    }
}
```

### 10.10.4. Retos

1. **En papel primero:** dibuja en una hoja la tabla `funkos` con sus columnas y anota qué tipo SQL corresponde a cada campo del record
2. Añade al proyecto las tres dependencias del apartado 10.2 y comprueba con `.\\gradlew.bat build` que compilan
3. Crea `JdbiManager` con su URL de SQLite, su `SqlObjectPlugin` y el método que devuelve el DAO
4. Crea el record `Funko` con `@ColumnName` y el DAO con `@RegisterConstructorMapper` y las cuatro consultas del apartado 10.10.3
5. Escribe un `Main` que cree la tabla con un `useHandle` y un script `CREATE TABLE IF NOT EXISTS`, dé de alta tres figuras e imprima el recuento
6. Consulta una figura por su id con `findById` y comprueba que el `Optional` llega vacío cuando el id no existe
7. Ejecuta con `.\\gradlew.bat run` dos veces seguidas y comprueba que la segunda conserva los datos: el fichero `data/funkos.db` persiste entre ejecuciones

**Puntos extra:**

- Añade una consulta `AVG(precio)` y una `GROUP BY categoria` con `Collectors.groupingBy` en Java
- Envuelve el alta de tres figuras en `inTransaction` y comprueba que, si falla la segunda, no queda ninguna grabada

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **JDBI** | Capa declarativa sobre JDBC: SQL en anotaciones y objetos como resultado |
| **SQL Object** | Interfaz con `@SqlQuery` y `@SqlUpdate`; se instala con `SqlObjectPlugin` |
| **`Jdbi.create`** | Abre la URL de la base de datos y registra los plugins |
| **`@Bind` / `@BindBean`** | Parámetros por nombre, sueltos o de un objeto entero |
| **`@RegisterConstructorMapper`** | Mapea las columnas del resultado al constructor del record |
| **`@GetGeneratedKeys`** | Devuelve la clave creada por un `INSERT` |
| **`inTransaction`** | Confirma o deshace varias escrituras como una sola |

**¿Qué viene después?**

En el siguiente punto montas el cliente de una API real: declarar las rutas con Retrofit, lanzar peticiones y traducir las respuestas JSON en objetos.
