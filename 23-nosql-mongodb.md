- [23. NoSQL: MongoDB y Cassandra](#23-nosql-mongodb-y-cassandra)
  - [23.1. Cuando las tablas se quedan cortas](#231-cuando-las-tablas-se-quedan-cortas)
  - [23.2. SQL frente a NoSQL](#232-sql-frente-a-nosql)
  - [23.3. MongoDB: documentos, colecciones y consulta](#233-mongodb-documentos-colecciones-y-consulta)
  - [23.4. Spring Data MongoDB](#234-spring-data-mongodb)
  - [23.5. El modelo: documentos con @Document](#235-el-modelo-documentos-con-document)
  - [23.6. El repositorio: MongoRepository](#236-el-repositorio-mongorepository)
  - [23.7. Referencias entre documentos](#237-referencias-entre-documentos)
  - [23.8. Probando contra un MongoDB real](#238-probando-contra-un-mongodb-real)
  - [23.9. Cassandra: el modelado por consultas](#239-cassandra-el-modelado-por-consultas)
    - [23.9.1. Consultas primero, tablas después](#2391-consultas-primero-tablas-después)
    - [23.9.2. Partition key y clustering key](#2392-partition-key-y-clustering-key)
    - [23.9.3. Una tabla por patrón de acceso](#2393-una-tabla-por-patrón-de-acceso)
    - [23.9.4. Desnormalización: quién mantiene las copias](#2394-desnormalización-quién-mantiene-las-copias)
    - [23.9.5. De un modelo relacional a Cassandra](#2395-de-un-modelo-relacional-a-cassandra)
    - [23.9.6. Errores comunes de diseño](#2396-errores-comunes-de-diseño)
  - [23.10. Cassandra en Spring: conexión y CQL](#2310-cassandra-en-spring-conexión-y-cql)
  - [23.11. Cuándo usar cada almacén](#2311-cuándo-usar-cada-almacén)
  - [23.12. Buenas prácticas](#2312-buenas-prácticas)
  - [23.13. Reto: catálogo de Funkos con dos motores](#2313-reto-catálogo-de-funkos-con-dos-motores)
    - [23.13.1. Contexto](#23131-contexto)
    - [23.13.2. Modelo de datos](#23132-modelo-de-datos)
    - [23.13.3. Almacenamiento](#23133-almacenamiento)
    - [23.13.4. Retos](#23134-retos)



# 23. NoSQL: MongoDB y Cassandra

> 💡 **Punto de partida:** el catálogo de figuras encaja en una tabla, pero el historial de un usuario no: decenas de direcciones, métodos de pago y preferencias que cambian sin avisar. Forzar eso en tablas produce columnas vacías y consultas imposibles. MongoDB guarda el documento tal cual llega. En este punto aprendes a trabajar con documentos y con su variante de Spring Data.

En este punto aprenderás a distinguir el modelo relacional del de documentos, a manipular MongoDB con su lenguaje de consulta, a mapear documentos con `@Document`, a declarar repositorios con `MongoRepository` y a probar contra una base real.

**Objetivos de aprendizaje:**

- Explicar las diferencias entre SQL y NoSQL con ejemplos
- Ejecutar operaciones básicas de consulta en MongoDB
- Configurar un proyecto con `spring-boot-starter-data-mongodb`
- Mapear una clase a una colección con `@Document`
- Declarar repositorios con `MongoRepository` y consultas derivadas
- Elegir entre `@DBRef` y `@DocumentReference` para las referencias
- Probar los repositorios con `@DataMongoTest`

📌 **Ejemplo real:** MongoDB nació en la era de las redes sociales, donde cada usuario tiene una estructura distinta: sus publicaciones, sus seguidores y sus ajustes son documentos que crecen sin que nadie toque un esquema.

## 23.1. Cuando las tablas se quedan cortas

El modelo relacional impone un esquema fijo antes de guardar el primer dato. Funciona de maravilla cuando la forma de los datos es estable, y se resiste cuando:

- **Los campos varían por registro**: unos productos llevan talla y otros peso.
- **Los datos llegan anidados**: un objeto con subobjetos que no siempre están.
- **Hay que escalar horizontalmente**: repartir la carga entre servidores.
- **Se evoluciona a diario**: añadir un atributo no debería exigir alterar la tabla.

Ahí entran las bases NoSQL, y MongoDB es la más extendida del tipo documento.

## 23.2. SQL frente a NoSQL

La comparación se resume en cuatro ejes:

| Aspecto | SQL (relacional) | NoSQL (documentos) |
|---------|------------------|---------------------|
| **Esquema** | Fijo antes de guardar | Flexible, por documento |
| **Modelo** | Tablas, filas, columnas | Colecciones de documentos JSON |
| **Consistencia** | ACID: todo o nada | BASE: consistencia eventual |
| **Escalado** | Vertical, servidor más potente | Horizontal, más servidores |
| **Relaciones** | Joins normalizados | Documentos embebidos o referencias |

```mermaid
graph TD
    subgraph Relacional
        T[Tablas con esquema fijo] --> J[Joins entre tablas]
        J --> A[ACID]
    end
    subgraph Documentos
        D[Colecciones de documentos] --> E[Documentos embebidos]
        E --> B[BASE]
    end
    Relacional -->|Seguridad y transacciones| U[Uso típico: finanzas, inventario]
    Documentos -->|Flexibilidad y escala| U2[Uso típico: catálogos, perfiles, eventos]
    style T fill:#607D8B,color:#fff
    style J fill:#607D8B,color:#fff
    style A fill:#607D8B,color:#fff
    style D fill:#607D8B,color:#fff
    style E fill:#607D8B,color:#fff
    style B fill:#607D8B,color:#fff
    style U fill:#FF9800,color:#fff
    style U2 fill:#FF9800,color:#fff
```

La elección no es de modas: si tus datos tienen forma fija y necesitas transacciones complejas, sigue siendo SQL; si cambian a menudo y necesitas escalar, los documentos ganan.

## 23.3. MongoDB: documentos, colecciones y consulta

Los conceptos se traducen así: una **colección** es una tabla, un **documento** es una fila en JSON y un **campo** es una columna. La consulta se escribe con operadores de documento:

```sql
-- SQL
SELECT * FROM productos WHERE precio <= 100;
```

```javascript
// MongoDB
db.productos.find({ precio: { $lte: 100 } });
```

```sql
-- SQL
UPDATE productos SET precio = 120 WHERE id = 1;
```

```javascript
// MongoDB
db.productos.update({ _id: 1 }, { $set: { precio: 120 } });
```

Los operadores de consulta más usados:

| Operador | Significado | Ejemplo |
|----------|-------------|---------|
| **`$gt` / `$lt`** | Mayor que / menor que | `{ precio: { $gt: 50 } }` |
| **`$eq`** | Igual a | `{ categoria: "Marvel" }` |
| **`$in`** | Está en una lista | `{ categoria: { $in: ["Marvel", "DC"] } }` |
| **`$set`** | Actualiza campos | `{ $set: { precio: 120 } }` |
| **`$push`** | Añade a un array | `{ $push: { etiquetas: "nuevo" } }` |

> 📝 **Nota:** el identificador de cada documento es `_id`; si no lo pones, MongoDB genera uno solo, un `ObjectId` con la fecha incorporada.

## 23.4. Spring Data MongoDB

Spring repite el patrón de JPA con otro starter y otra configuración:

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-data-mongodb")
}
```

```properties
# application.properties
spring.data.mongodb.uri=mongodb://localhost:27017/productos
```

Una sola línea de configuración: la URI lleva host, puerto y base de datos. Si hace falta usuario y contraseña: `mongodb://usuario:password@localhost:27017/productos`.

📌 **Ejemplo real:** cualquier API que sirva un catálogo grande con filtros cambiantes suele apoyarse en un motor de documentos; el esquema flexible permite añadir atributos por temporada sin planificar migraciones.

## 23.5. El modelo: documentos con @Document

La entidad de MongoDB se anota con `@Document` y su clave puede ser un `ObjectId` o un `String`:

```java
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;

@Document(collection = "productos")
public class Producto
{
    @Id
    private String id;

    private String nombre;

    private String categoria;

    private double precio;

    public Producto() { }

    public Producto(String nombre, String categoria, double precio)
    {
        this.nombre = nombre;
        this.categoria = categoria;
        this.precio = precio;
    }

    // Getters y setters...
}
```

- **`@Document(collection)`** fija el nombre de la colección; sin él, se usa el de la clase en plural.
- **`@Id`** es el de Spring Data (no el de JPA): acepta `String`, `ObjectId` o `Long`.
- **No hay `@Column`**: los campos guardan su nombre tal cual.

> ⚠️ **Advertencia:** MongoDB no valida tipos: si guardas `precio` como texto en un documento y como número en otro, las consultas numéricas fallarán solo en algunos. La disciplina de tipos la tienes que mantener tú.

## 23.6. El repositorio: MongoRepository

La interfaz repite el patrón de JPA con las operaciones propias de documentos:

```java
import org.springframework.data.mongodb.repository.MongoRepository;
import org.springframework.data.mongodb.repository.Query;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface ProductoRepository extends MongoRepository<Producto, String>
{
    // Consultas derivadas, igual que en JPA
    List<Producto> findByNombre(String nombre);

    List<Producto> findByCategoria(String categoria);

    // Consulta propia con el lenguaje de documentos de MongoDB
    @Query("{ 'precio': { $gt: ?0 } }")
    List<Producto> moreExpensiveThan(double precio);
}
```

`MongoRepository` aporta `save`, `findById`, `findAll`, `deleteById` y compañía, y las consultas derivadas funcionan con la misma gramática que en JPA. La diferencia está en `@Query`: ahí se escribe el lenguaje de documentos de MongoDB, no JPQL.

📌 **Ejemplo real:** el buscador de cualquier catálogo moderno combina filtros que varían por temporada; con documentos, añadir un filtro nuevo es añadir una consulta, no alterar una tabla.

## 23.7. Referencias entre documentos

Cuando un documento necesita a otro, hay dos caminos:

```java
// Opción 1: la referencia guardada como id (la habitual en documentos)
@Document(collection = "productos")
public class Producto
{
    @Id
    private String id;
    private String nombre;
    private String categoriaId;   // solo el identificador
}
```

```java
// Opción 2: referencia con @DocumentReference (Spring la resuelve al leer)
@Document(collection = "productos")
public class ProductoConCategoria
{
    @Id
    private String id;
    private String nombre;

    @DocumentReference(lazy = true)
    private Categoria categoria;   // se carga al acceder a ella
}
```

| Opción | Cómo funciona | Cuándo usarla |
|--------|---------------|---------------|
| **`@DBRef`** | Guarda colección y referencia; la carga pide otra consulta | Relaciones que necesitas cargar siempre |
| **`@DocumentReference`** | Spring resuelve la referencia al leer, con `lazy` opcional | La opción cómoda por defecto |
| **Solo el id** | Guardas el identificador y buscas cuando hace falta | Cuando casi nunca necesitas el objeto completo |

> 💡 **Consejo:** en documentos, la tentación es embeber todo dentro de un objeto gigante. Embebe lo que siempre viaja junto (la dirección en un pedido) y referencia lo que cambia o se comparte (el producto en ese pedido).

## 23.8. Probando contra un MongoDB real

Los repositorios se prueban con `@DataMongoTest`, que monta solo la capa de documentos. Para no depender de un MongoDB instalado, hay dos caminos:

```kotlin
dependencies {
    testImplementation("org.springframework.boot:spring-boot-starter-data-mongodb")

    // Opción A: MongoDB embebido en el test (Flapdoodle)
    testImplementation("de.flapdoodle.embed:de.flapdoodle.embed.mongo:4.7.2")

    // Opción B: MongoDB real en contenedor (Testcontainers)
    testImplementation(platform("org.testcontainers:testcontainers-bom:1.19.1"))
    testImplementation("org.testcontainers:mongodb")
    testImplementation("org.testcontainers:junit-jupiter")
}
```

```java
@DataMongoTest
class ProductoRepositoryTest
{
    @Autowired
    private ProductoRepository repository;

    @BeforeEach
    void setUp()
    {
        repository.deleteAll();
        repository.save(new Producto("Teclado", "Perifericos", 59.99));
    }

    @Test
    void buscarPorCategoria()
    {
        var encontrados = repository.findByCategoria("Perifericos");

        org.junit.jupiter.api.Assertions.assertEquals(1, encontrados.size());
    }
}
```

Con Flapdoodle el test arranca su propio MongoDB dentro de la JVM; con Testcontainers levanta un contenedor `mongo:6` y lo destruye al terminar. Los dos evitan la dependencia de una instalación local.

## 23.9. Cassandra: el modelado por consultas

MongoDB te deja modelar con flexibilidad y consultar después; **Cassandra invierte el orden: primero la lista de consultas, después las tablas**. Es una base de datos distribuida pensada para escrituras masivas y alta disponibilidad (Discord guardó ahí el historial de mensajes, Instagram su bandeja de entrada), y su regla de oro es que no existen los joins: los datos se copian de forma redundante en cada tabla porque lo que importa es que la lectura salga rapidísima.

### 23.9.1. Consultas primero, tablas después

El diseño empieza en una pizarra, no en un modelador de entidades. Para la tienda, las consultas serían:

| Consulta | Cómo se atiende |
|----------|-----------------|
| `Q1`: productos de la categoría 3 | Leer la partición `categoria_id = 3` entera |
| `Q2`: detalle de un producto | Tabla auxiliar indexada por el id |
| `Q3`: listado de categorías | Tabla simple de categorías |

Y las tablas que responden a esas consultas, escritas en CQL:

```sql
-- Q1: la partición es la categoría; dentro, orden por producto
CREATE TABLE productos_por_categoria (
    categoria_id      bigint,
    producto_id       bigint,
    nombre            text,
    precio            decimal,
    categoria_nombre  text,   -- denormalización: el nombre se copia en cada fila
    PRIMARY KEY (categoria_id, producto_id)
);

-- Q2: el producto suelto
CREATE TABLE productos_por_id (
    id                bigint PRIMARY KEY,
    nombre            text,
    precio            decimal,
    categoria_id      bigint,
    categoria_nombre  text
);
```

Fíjate en lo que no aparece: ninguna clave foránea, ningún `JOIN`, ninguna vista materializada. El nombre de la categoría está escrito en cada fila (`categoria_nombre`) porque leer la tabla de categorías y cruzarla no es su forma de trabajar: en Cassandra se paga de memoria lo que en un relacional se paga en tiempo de consulta.

```mermaid
flowchart TB
    Q[Consulta: productos de la categoría 3] --> P[Partición 3<br/>categoria_id = 3]
    P --> R1[Fila 101: Teclado]
    P --> R2[Fila 102: Ratón]
    P --> R3[Fila 103: Monitor]
    style Q fill:#607D8B,color:#fff
    style P fill:#2196F3,color:#fff
    style R1 fill:#4CAF50,color:#fff
    style R2 fill:#4CAF50,color:#fff
    style R3 fill:#4CAF50,color:#fff
```

### 23.9.2. Partition key y clustering key

La tabla `PRIMARY KEY (categoria_id, producto_id)` esconde dos decisiones distintas:

- **Partition key** (`categoria_id`): decide dónde vive el dato y qué lectura es barata. Todo lo de una categoría está junto en la misma partición; leerla es una sola llamada y toca un solo nodo.
- **Clustering key** (`producto_id`): el orden dentro de la partición. Los productos de la categoría salen ordenados por esa clave sin ningún `ORDER BY`.

```sql
INSERT INTO productos_por_categoria (categoria_id, producto_id, nombre, precio, categoria_nombre)
VALUES (3, 101, 'Teclado Mecánico', 89.99, 'Periféricos');

-- Q1: lee una partición entera, ordenada de serie
SELECT * FROM productos_por_categoria WHERE categoria_id = 3;
```

> ⚠️ **Advertencia:** "todos los productos con precio mayor que 50" no es una consulta de Cassandra: tocaría todas las particiones y exigiría `ALLOW FILTERING`, que es la señal de que la consulta y el diseño no encajan. Para preguntas ad-hoc, MongoDB o un relacional son mejores opciones.

> 📝 **Nota:** Cassandra tiene TTL nativo por fila: `INSERT ... USING TTL 86400` caduca el dato solo, sin trabajos de limpieza programados. Ideal para sesiones o tokens.

📌 **Ejemplo real:** Discord movió el historial de mensajes de MongoDB a Cassandra con exactamente este patrón: leer "los mensajes del canal 42" es leer una partición, y las escrituras son un torrente imposible de planificar.

### 23.9.3. Una tabla por patrón de acceso

Un patrón de acceso es más que un filtro: describe cómo pregunta la aplicación, qué valores conoce al preguntar, qué rango necesita, en qué orden quiere los resultados y cuántas filas espera traer. De esa descripción sale la tabla, y también su nombre: en Cassandra la tabla se llama por su consulta (`productos_por_categoria`, `historial_precios_por_producto`). Si por el nombre no adivinas qué pregunta responde, la tabla está mal presentada y probablemente mal pensada.

Para la tienda, con sus preguntas de siempre:

| Consulta | Patrón de acceso | Tabla que la atiende |
|----------|------------------|----------------------|
| Productos de una categoría | Categoría + orden por producto | `productos_por_categoria` |
| Detalle de un producto | Id suelto | `productos_por_id` |
| Histórico de precios de un producto | Producto + orden temporal | `historial_precios_por_producto` |
| Qué precios cambiaron hoy, para el informe | El día como clave, con techo | `cambios_precio_por_fecha` |
| Los últimos productos que vio un usuario | Usuario + orden temporal con tope | `vistas_por_usuario` |

```mermaid
flowchart LR
    Q[Las consultas de la tienda] --> T1[Una tabla general productos]
    Q --> T2[Una tabla por patrón]
    T1 --> R1[Se filtra de más<br/>acceso impredecible]
    T2 --> R2[Acceso directo<br/>partición + orden]
    style Q fill:#FF9800,color:#fff
    style T1 fill:#f44336,color:#fff
    style T2 fill:#4CAF50,color:#fff
    style R1 fill:#f44336,color:#fff
    style R2 fill:#4CAF50,color:#fff
```

"Una tabla por patrón de acceso" no significa una tabla por cada consulta: si dos consultas comparten la misma localización y el mismo orden, comparten tabla. El error opuesto es el de siempre: una sola tabla general y mil filtros encima, confiando en que el motor arreglará el desorden.

Y antes del primer `CREATE TABLE`, cinco preguntas que se contestan en este orden:

- ¿Qué valores conoce la aplicación cuando lanza la consulta?
- ¿Qué valor debería llevarnos directamente a una partición?
- ¿Necesitamos ordenar o recorrer un rango dentro de esa partición?
- ¿Puede repetirse una fila? Si puede, ¿qué atributo completa la unicidad?
- ¿Puede crecer esa partición sin techo?

> 💡 **Consejo:** si una consulta necesita `ALLOW FILTERING` para funcionar, el problema casi nunca está en la consulta: está en el diseño de la tabla que la atiende.

### 23.9.4. Desnormalización: quién mantiene las copias

Cassandra no usa joins como mecanismo habitual de consulta, así que la misma información se guarda en varias tablas, una por cada patrón de acceso. Es la continuación directa de lo que viste en las referencias del apartado 23.7: desnormalizar en Cassandra es embeber, con dos diferencias. No hay techo de 16 MB por documento, y la organización no la decide el tamaño del documento, sino la partition key que tú diseñas.

Se escribe de más para leer de menos: si una consulta no puede esperar a una unión, los datos van duplicados por diseño. Registrar una visita de producto muestra el patrón en su forma más simple, la misma escritura en dos tablas:

```sql
-- Un solo momento de negocio: el usuario 42 visita el producto 101
CREATE TABLE vistas_por_usuario (
    usuario_id  bigint,
    fecha       timestamp,
    producto_id bigint,
    nombre      text,   -- denormalizado: el feed se pinta sin joins
    PRIMARY KEY (usuario_id, fecha)
) WITH CLUSTERING ORDER BY (fecha DESC);

CREATE TABLE vistas_por_dia (
    fecha_dia   date,   -- el día manda: la partición tiene techo
    fecha       timestamp,
    usuario_id  bigint,
    producto_id bigint,
    PRIMARY KEY (fecha_dia, fecha, usuario_id)
);

INSERT INTO vistas_por_usuario (usuario_id, fecha, producto_id, nombre)
VALUES (42, '2026-10-28T10:07:00Z', 101, 'Teclado Mecánico');

INSERT INTO vistas_por_dia (fecha_dia, fecha, usuario_id, producto_id)
VALUES ('2026-10-28', '2026-10-28T10:07:00Z', 42, 101);
```

Y ahí aparece la pregunta que nadie se hace en un relacional: si la segunda escritura falla, el feed del usuario 42 ya responde bien y "lo que se vio hoy" queda desfasado. Duplicar datos es una decisión de diseño válida; lo anormal es duplicar sin saber quién mantiene las copias al día.

| Camino | Cómo funciona | Cuándo usarlo |
|--------|---------------|---------------|
| La aplicación escribe en todas las tablas | Cada alta genera tantas escrituras como tablas desnormalizadas | El recomendado: la coherencia depende de código que puedes leer y probar |
| Vistas materializadas | Cassandra deriva y mantiene una vista a partir de la tabla base | Casos concretos; tienen limitaciones y la escritura explícita es más predecible |
| Triggers | Una escritura dispara código que escribe en otra tabla | Evitar: ocultan lógica en el servidor y son difíciles de operar |

> ⚠️ **Advertencia:** CQL permite agrupar escrituras con `BATCH`, pero un batch no convierte varias escrituras en una transacción SQL, y los batches que abarcan muchas particiones son costosos. No es un recurso automático para mantener las copias al día.

### 23.9.5. De un modelo relacional a Cassandra

La mejor manera de comprobar que el método funciona es coger un modelo entidad-relación de toda la vida y traducirlo entero. Tomemos la parte de la tienda con su precio incluido: en SQL, la pregunta "¿a cuánto estuvo el producto 3 hace tres semanas?" es una tabla log con índice, `ORDER BY` y un trabajo programado para purgar lo viejo.

```sql
-- a) ¿a cuánto estuvo el producto 3 hace tres semanas? WHERE + ORDER BY + índice
SELECT precio FROM historial_precio WHERE producto_id = 3
ORDER BY fecha DESC LIMIT 5;

-- b) GROUP BY + HAVING: categorías con precio medio alto
SELECT categoria_id, AVG(precio) FROM producto
GROUP BY categoria_id HAVING AVG(precio) > 100;
```

Las dos funcionan en SQL porque el motor se busca la vida en cada consulta. La pregunta de Cassandra para este modelo no es de sintaxis: ¿cuántas de estas dos consultas podemos llevarnos?

**La consulta (a) sí se traduce**, porque conoce al producto y pide orden temporal: esa es la casa de las series temporales.

```sql
CREATE TABLE historial_precios_por_producto (
    producto_id     bigint,
    fecha           timestamp,
    precio          double,
    precio_anterior double,
    PRIMARY KEY (producto_id, fecha)  -- partition key = producto; clustering = fecha
) WITH CLUSTERING ORDER BY (fecha DESC);
-- el ORDER BY que pedías en SQL aquí está GUARDADO en la tabla

-- La consulta (a), traducida: una sola lectura de la partición, sin índice
SELECT fecha, precio, precio_anterior
FROM historial_precios_por_producto
WHERE producto_id = 3
LIMIT 5;
```

Dos detalles que pagan el diseño: la fila ya sabe cuánto cambió (`precio_anterior`), así que la comparación que en SQL harías con una función de ventana se resuelve leyendo; y si el histórico no es para siempre, `INSERT ... USING TTL` caduca las filas viejas dentro del propio motor.

**Lo que no se traduce es el `GROUP BY`**: CQL no lo tiene. La traducción no es de sintaxis, sino de momento: el cálculo se hace al escribir, no al consultar.

```sql
CREATE TABLE categoria_resumen (
    categoria_id bigint PRIMARY KEY,  -- la consulta es POR categoría: una fila por categoría
    n_productos int,
    precio_medio double               -- la aplicación lo recalcula al insertar o actualizar
);

-- La consulta (b), traducida: la tabla es diminuta, una lectura directa
SELECT n_productos, precio_medio FROM categoria_resumen WHERE categoria_id = 3;
```

Quién lo paga: la misma aplicación que inserta el producto actualiza `categoria_resumen`, y ese es el coste de no poder usar `AVG`.

**Y el crecimiento**: el histórico de un producto vendido durante años no tiene techo natural, así que se aplican cubos temporales, o bucketing:

```sql
CREATE TABLE cambios_precio_por_fecha (
    fecha       date,   -- el día manda: la partición tiene techo
    producto_id bigint,
    precio      double,
    PRIMARY KEY (fecha, producto_id)
);

-- La consulta del informe, traducida: qué precios cambiaron hoy
SELECT producto_id, precio FROM cambios_precio_por_fecha WHERE fecha = '2026-10-28';
```

Consultar el mes completo implica tocar unas treinta particiones de un día cada una, y ese es el canje del bucketing: reduce el tamaño y reparte la carga, pero varias particiones en el mismo informe son varias lecturas. Si el histórico por producto creciera demasiado, se aplica el mismo truco encima: `PRIMARY KEY ((producto_id, anio), fecha)`.

📌 **Ejemplo real:** Netflix publicó que particiones sobredimensionadas en series temporales hacían pasar sus lecturas de milisegundos a segundos, y construyó un mecanismo de división dinámica de particiones para corregirlo. El crecimiento descontrolado no es un problema teórico.

El balance del viaje entero:

| Frente a SQL | Qué ganas | Qué pagas |
|--------------|-----------|-----------|
| **Consultas frecuentes** | Lectura directa en la partición: sin índice que elegir ni plan que calcular | Solo responden las consultas que diseñaste |
| **Series temporales** | Orden temporal guardado en la tabla y TTL nativo para purgar | El informe por periodo necesita su propia tabla |
| **Agregaciones** | Ya vienen calculadas en la tabla-resumen: lectura instantánea | Alguien debe mantenerlas al escribir |
| **Escala** | El mismo esquema crece añadiendo nodos al clúster | Una consulta nueva obliga a replantear el modelo |

La traducción de SQL a Cassandra no es de sintaxis, sino de responsabilidad: en SQL el motor decide en cada consulta; en Cassandra lo decides tú una vez, en el modelo.

### 23.9.6. Errores comunes de diseño

Los mismos errores aparecen una y otra vez, y detectarlos a tiempo ahorra migraciones completas de datos:

| Diseño | Síntoma | Corrección |
|--------|---------|------------|
| **Tabla general única** | Se crea una tabla "para todo" y después se filtra por columnas que no son clave | Una tabla por patrón de acceso; duplicar datos es aceptable |
| **Partition key con pocos valores** | Claves como `estado` o `pais`: unas pocas particiones gigantes se llevan toda la carga | Incluir alta cardinalidad en la clave (cliente, producto, fecha) |
| **Orden no soportado** | La consulta pide ordenar por un campo que no es clustering column, o en el orden contrario al definido | Alinear el `CLUSTERING ORDER BY` con el patrón de acceso, o crear otra tabla |
| **Unicidad olvidada** | Dos escrituras con la misma clave primaria se solapan: la segunda sobrescribe a la primera | Completar la clave con algo que distinga filas (id, fecha, timeuuid) |
| **Partición sin techo** | El histórico crece durante años dentro de la misma clave | Bucket temporal y asumir el coste de leer varios buckets |
| **`ALLOW FILTERING` como parche** | La consulta "funciona" pero escanea muchos más datos de los que devuelve | Señal de diseño fallido: rediseñar la tabla |

> 📝 **Nota:** en Cassandra casi todos los problemas de rendimiento son problemas de diseño de tablas, no de hardware. Antes de añadir nodos o índices, revisa la PRIMARY KEY.

## 23.10. Cassandra en Spring: conexión y CQL

Para hablar con Cassandra desde Spring hace falta el starter, que trae el driver y la autoconfiguración de la sesión:

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-cassandra")
}
```

```properties
# application.properties
spring.cassandra.keyspace-name=funkos
spring.cassandra.contact-points=localhost:9042
spring.cassandra.local-datacenter=datacenter1
```

La sesión (`CqlSession`) la crea y la inyecta el propio Spring, y con ella se ejecuta CQL directamente:

```java
@Service
public class CatalogoCassandra
{
    private final CqlSession sesion;

    public CatalogoCassandra(CqlSession sesion)
    {
        this.sesion = sesion;
    }

    public List<Funko> porCategoria(long categoriaId)
    {
        // La consulta de la Q1 del apartado 23.9.1, ejecutada tal cual
        ResultSet resultado = sesion.execute(
                "SELECT producto_id, nombre, precio FROM productos_por_categoria WHERE categoria_id = ?",
                categoriaId);

        return resultado.all().stream()
                .map(fila -> new Funko(
                        fila.getLong("producto_id"),
                        fila.getString("nombre"),
                        fila.getDouble("precio")))
                .toList();
    }
}
```

Para levantar un clúster de prueba:

```bash
docker run -d -p 9042:9042 --name funkoscassandra cassandra:4.1
```

> 💡 **Consejo:** en Cassandra el `keyspace` cumple el papel de la base de datos y el `datacenter` es obligatorio en la configuración: sin él, la sesión no arranca. En el desarrollo local suele ser `datacenter1`.

## 23.11. Cuándo usar cada almacén

Con los cuatro almacenes sobre la mesa (el relacional del punto 22, el documento de los apartados 23.4 a 23.8, el de este bloque y la caché del punto 24), la pregunta que decide no es cuál es mejor, sino **qué preguntas le vas a hacer y cuántas veces por segundo**:

| Almacén | Modelo | Brilla cuando... | Se queda corto cuando... | En la tienda |
|---------|--------|------------------|---------------------------|--------------|
| **SQL (H2/PostgreSQL)** | Tablas con relaciones y transacciones | Hay relaciones, transacciones y consultas ad-hoc | Escrituras masivas y escalado horizontal | Pedidos, facturación, stock |
| **MongoDB** | Documentos flexibles | El esquema cambia o se anida; las consultas varían | Joins entre colecciones y escrituras a volumen | Catálogo con fichas variables |
| **Cassandra** | Tablas por consulta, denormalizadas | Consultas conocidas de antemano y escrituras masivas | Consultas ad-hoc y actualizaciones arbitrarias | Histórico de precios, feed de actividad por usuario |
| **Redis** | Clave-valor en memoria | Latencia y caducidad: caché, colas, contadores | Durabilidad de verdad | Caché de catálogo y sesiones (punto 24) |

> 💡 **Consejo:** si la lista de consultas de tu aplicación no cabe en una pizarra, ninguna base de datos te va a salvar: modelar primero es lo que separa un diseño que escala de un diseño que se paga con noches.

## 23.12. Buenas prácticas

- **Elige el modelo por la forma de los datos**, no por la novedad: SQL si son tablas, documentos si cambian.
- **`@Document` con nombre explícito de colección**: que el esquema se vea en el código.
- **Valida en la aplicación**: MongoDB no impone tipos ni obligatoriedad.
- **Referencia con solo el id** cuando el objeto completo casi nunca se necesita.
- **`@DataMongoTest` para repositorios**: pruebas aisladas de la capa de documentos.
- **Cuidado con los duplicados**: sin joins, la actualización de un dato compartido se propaga a mano.
- **Índices en los campos de consulta**: un `findBy` sobre millones de documentos sin índice es lento.

## 23.13. Reto: catálogo de Funkos con dos motores

### 23.13.1. Contexto

FunkoApp necesita dos cosas que encajan con dos motores distintos: el catálogo con fichas que cambian (MongoDB) y el histórico de precios por figura, que se consulta siempre por figura y en orden temporal (Cassandra). El encargo: modelar los dos lados con sus reglas y conectarlos desde Spring.

### 23.13.2. Modelo de datos

El modelo de MongoDB del apartado 23.5 sigue vigente para el catálogo:

```java
@Document(collection = "funkos")
public class Funko
{
    @Id
    private String id;

    private String nombre;

    private String categoria;

    private double precio;

    private boolean activo;

    public Funko() { }

    public Funko(String nombre, String categoria, double precio, boolean activo)
    {
        this.nombre = nombre;
        this.categoria = categoria;
        this.precio = precio;
        this.activo = activo;
    }

    // Getters y setters...
}
```

Y para el histórico, el modelo lo decide Cassandra: una tabla por consulta, con la figura como partition key y el momento como clustering key.

```sql
-- La consulta: precios de una figura, del más reciente al más antiguo
CREATE TABLE historial_precios_por_funko (
    funko_id   bigint,
    fecha      timestamp,
    precio     double,
    precio_anterior double,
    PRIMARY KEY (funko_id, fecha)
) WITH CLUSTERING ORDER BY (fecha DESC);
```

### 23.13.3. Almacenamiento

Los dos motores conviven en el mismo servicio: cada uno con su starter y su configuración.

```properties
# application.properties: MongoDB para el catálogo
spring.data.mongodb.uri=mongodb://localhost:27017/funkos

# Cassandra para el histórico
spring.cassandra.keyspace-name=funkos
spring.cassandra.contact-points=localhost:9042
spring.cassandra.local-datacenter=datacenter1
```

```java
@Service
public class HistorialPreciosService
{
    private final CqlSession sesion;

    public HistorialPreciosService(CqlSession sesion)
    {
        this.sesion = sesion;
    }

    /** Registra un cambio de precio en las dos tablas que dependen de él. */
    public void registrarCambio(long funkoId, double precio, double precioAnterior)
    {
        LocalDateTime ahora = LocalDateTime.now();
        sesion.execute("INSERT INTO historial_precios_por_funko " +
                       "(funko_id, fecha, precio, precio_anterior) VALUES (?, ?, ?, ?)",
                funkoId, ahora, precio, precioAnterior);
        sesion.execute("INSERT INTO cambios_precio_por_fecha " +
                       "(fecha_dia, fecha, funko_id, precio) VALUES (?, ?, ?, ?)",
                ahora.toLocalDate(), ahora, funkoId, precio);
    }

    /** Los últimos precios de una figura: una sola lectura de la partición. */
    public List<String> preciosDe(long funkoId, int limite)
    {
        ResultSet resultado = sesion.execute(
                "SELECT fecha, precio FROM historial_precios_por_funko " +
                "WHERE funko_id = ? LIMIT ?", funkoId, limite);
        return resultado.all().stream()
                .map(fila -> fila.getInstant("fecha") + " -> " + fila.getDouble("precio"))
                .toList();
    }
}
```

### 23.13.4. Retos

1. **En papel primero:** escribe en una pizarra las tres consultas que hará FunkoApp sobre el histórico y, para cada una, la partición que la atendería
2. Diseña en CQL las dos tablas del apartado 23.13.2 y comprueba con `cqlsh` que el `ORDER BY` guardado devuelve el histórico en el orden esperado
3. Levanta MongoDB y Cassandra con Docker y arranca el servicio con los dos starters; comprueba que el catálogo responde aunque el clúster de Cassandra esté parado
4. Registra tres cambios de precio con `registrarCambio` y consulta los últimos cinco con `preciosDe`, verificando que salen ordenados de más reciente a más antiguo
5. Aplica el bucketing a la tabla `cambios_precio_por_fecha` y comprueba que el informe de un día toca una sola partición
6. Diseña a mano la tabla que atendería "los últimos diez funkos vistos por un usuario" y justifica su partition key
7. Comprueba el error clásico: lanza una consulta con `ALLOW FILTERING` sobre el histórico y observa el aviso en la consola de Cassandra

**Puntos extra:**

- Añade `INSERT ... USING TTL` a un token de prueba y comprueba que la fila desaparece sin que nadie la borre
- Escribe la tabla `categoria_resumen` y un método que la recalcule al insertar un funko

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **NoSQL** | Modelos sin esquema fijo; consistencia eventual y escalado horizontal |
| **Colección / documento** | La tabla y la fila, en formato JSON |
| **Operadores** | `$gt`, `$lt`, `$in`, `$set` para consultar y modificar |
| **`starter-data-mongodb`** | Spring Data sobre MongoDB con una sola propiedad de URI |
| **`@Document`** | Mapea la clase a su colección |
| **`MongoRepository`** | CRUD y consultas derivadas, como `JpaRepository` |
| **`@DocumentReference`** | Referencias entre documentos con carga opcional |
| **`@DataMongoTest`** | Pruebas contra un MongoDB real o embebido |
| **Cassandra** | Primero las consultas, después las tablas; sin joins ni `ALLOW FILTERING` |
| **Partition / clustering key** | La clave que decide dónde vive el dato y el orden dentro de la partición |
| **Desnormalización** | Duplicar por diseño y decidir quién mantiene las copias |
| **`starter-cassandra`** | Sesión `CqlSession` inyectada y CQL ejecutado desde Spring |

**¿Qué viene después?**

En el siguiente punto atacamos el rendimiento: si consultar la base de datos cuesta lo mismo cada vez, la caché de Redis devuelve el resultado sin volver a preguntar.
