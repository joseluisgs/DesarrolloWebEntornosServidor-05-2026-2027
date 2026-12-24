- [25. Transacciones, concurrencia e identificadores](#25-transacciones-concurrencia-e-identificadores)
  - [25.1. El problema de las operaciones a medias](#251-el-problema-de-las-operaciones-a-medias)
  - [25.2. ACID en una frase](#252-acid-en-una-frase)
  - [25.3. Transacciones en JDBC: commit y rollback](#253-transacciones-en-jdbc-commit-y-rollback)
  - [25.4. Transacciones declaradas en Spring](#254-transacciones-declaradas-en-spring)
  - [25.5. Dónde va la anotación y qué ajusta](#255-dónde-va-la-anotación-y-qué-ajusta)
  - [25.6. Dos usuarios, el mismo dato](#256-dos-usuarios-el-mismo-dato)
  - [25.7. Bloqueo optimista con @Version](#257-bloqueo-optimista-con-version)
  - [25.8. Bloqueo pesimista cuando el optimista no basta](#258-bloqueo-pesimista-cuando-el-optimista-no-basta)
  - [25.9. Identificadores: autoincremental, secuencia o UUID](#259-identificadores-autoincremental-secuencia-o-uuid)
  - [25.10. Buenas prácticas](#2510-buenas-prácticas)
  - [25.11. Reto: altas transaccionales de FunkoApp](#2511-reto-altas-transaccionales-de-funkoapp)
    - [25.11.1. Contexto](#25111-contexto)
    - [25.11.2. Modelo de datos](#25112-modelo-de-datos)
    - [25.11.3. Almacenamiento](#25113-almacenamiento)
    - [25.11.4. Retos](#25114-retos)



# 25. Transacciones, concurrencia e identificadores

> 💡 **Punto de partida:** pagas un pedido en una tienda: se descuenta el stock y se registra la venta. Si el disco falla entre las dos operaciones, el dinero se cobró y el stock no se movió. Ese "entre medias" es donde viven los problemas de integridad. En este punto aprendes a cerrar operaciones enteras, a protegerte de quien toca el mismo dato que tú y a elegir bien la clave de tus tablas.

En este punto aprenderás a agrupar escrituras con `@Transactional`, a entender la propagación y el rollback, a resolver la competencia entre usuarios con bloqueo optimista y pesimista, y a elegir entre identificador autoincremental, secuencia y UUID.

**Objetivos de aprendizaje:**

- Explicar qué garantiza una transacción con ACID
- Comparar el control manual en JDBC con la anotación de Spring
- Agrupar varias escrituras en un solo compromiso con `@Transactional`
- Ajustar `readOnly` y `rollbackFor` según el caso
- Detectar la condición de carrera y aplicar bloqueo optimista con `@Version`
- Conocer el bloqueo pesimista para cuando el optimista no basta
- Elegir la estrategia de identificador según el uso

📌 **Ejemplo real:** un banco nunca resta de una cuenta sin sumar en la otra: si el segundo paso falla, el primero se deshace. Ese "todo o nada" es exactamente lo que implementas aquí.

## 25.1. El problema de las operaciones a medias

Cuando un proceso de negocio toca la base de datos en varios puntos, puede fallar por el camino: una fila duplicada, un disco lleno, una conexión que se corta. Sin protección, la base queda a medias: datos a medio guardar que nadie puede explicar.

Las tres formas de encararlo:

- **Validar antes de escribir** evita algunos fallos, pero no todos.
- **Deshacer a mano** cada paso funciona, pero el código se llena de `rollback` repetidos.
- **Transacciones** agrupan las operaciones en una unidad: o se confirman todas o se deshacen todas.

## 25.2. ACID en una frase

Las garantías de una transacción se resumen en las cuatro letras de ACID:

| Propiedad | Significado | Ejemplo en tu servicio |
|-----------|-------------|------------------------|
| **Atomicidad** | Todo o nada | El alta se guarda entera o no se guarda |
| **Consistencia** | Nunca a medias entre reglas | No puede quedar un pedido sin línea |
| **Aislamiento** | Cada usuario ve lo suyo | Dos altas simultáneas no se pisan |
| **Durabilidad** | Confirmado, confirmado | Tras el commit, un reinicio no lo borra |

## 25.3. Transacciones en JDBC: commit y rollback

JDBC expone la transacción a mano, y es útil verla para entender lo que Spring hará por ti:

```java
// El patrón JDBC: control explícito de la conexión
private void beginTransaction() throws SQLException
{
    connection.setAutoCommit(false);
}

private void commit() throws SQLException
{
    connection.commit();
    connection.setAutoCommit(true);
}

private void rollback() throws SQLException
{
    connection.rollback();
    connection.setAutoCommit(true);
}
```

El ciclo es: desactivar el autocommit, ejecutar las operaciones, `commit` si todo fue bien o `rollback` si algo falló. Funciona, pero hay que acordarse de hacerlo en cada método y de cerrar bien los caminos de error.

## 25.4. Transacciones declaradas en Spring

Spring resuelve lo anterior con una anotación: `@Transactional` sobre el método abre la transacción al entrar y confirma al salir; si sale una excepción, deshace.

```java
import org.springframework.transaction.annotation.Transactional;

@Service
public class PedidosService
{
    private final LineasPedidoRepository lineas;
    private final StockRepository stock;

    public PedidosService(LineasPedidoRepository lineas, StockRepository stock)
    {
        this.lineas = lineas;
        this.stock = stock;
    }

    @Transactional
    public void confirmar(Pedido pedido)
    {
        // Si cualquiera de estas dos operaciones falla, no se guarda ninguna
        lineas.saveAll(pedido.lineas());
        stock.descontar(pedido.producto(), pedido.cantidad());
    }
}
```

La mecánica es la del apartado anterior, automática: al empezar el método se inicia la transacción, al terminar sin excepción se confirma, y al lanzar excepción se deshace.

> 📝 **Nota:** solo las excepciones que salen del método provocan el rollback. Si capturas la excepción dentro y sigues, la transacción puede confirmarse igualmente; si necesitas que ciertos errores deshagan, se indica con `rollbackFor`.

## 25.5. Dónde va la anotación y qué ajusta

La anotación vive en la capa de servicio, nunca en el controlador ni en el repositorio:

- **En el servicio**: agrupa las operaciones de un caso de uso completo.
- **En el repositorio**: Spring ya lo hace para sus métodos de escritura.
- **En el controlador**: no tiene sentido; el controlador no define el alcance del negocio.

Los ajustes que se usan a diario:

```java
public class ConsultasService
{
    // Solo lectura: Hibernate puede optimizar y no necesita bloqueos
    @Transactional(readOnly = true)
    public List<Informe> generarInforme()
    {
        return repositorio.informesDelMes();
    }
}
```

```java
public class ImportadorService
{
    // Solo deshace si el fallo es de ese tipo; el resto confirma
    @Transactional(rollbackFor = IOException.class)
    public void importar(Path fichero) throws IOException
    {
        // ...
    }
}
```

| Ajuste | Efecto |
|--------|--------|
| **`readOnly = true`** | La transacción solo lee: más rápida y segura |
| **`rollbackFor`** | Añade excepciones al rollback (por defecto, solo las no comprobadas) |
| **`propagation`** | Qué pasa si ya hay una transacción abierta (`REQUIRED` por defecto: se une) |

> ⚠️ **Advertencia:** `@Transactional` es interno al bean: si llamas al método desde la propia clase (`this.metodo()`), la anotación no se aplica, porque el gestor de transacciones está fuera. La llamada debe venir de otra clase.

## 25.6. Dos usuarios, el mismo dato

Cerrar la transacción no evita que dos personas toquen el mismo registro a la vez. El caso típico: dos vendedores actualizan el precio de la misma figura; cada uno lee, calcula y escribe sin enterarse del otro, y el último se lleva el crédito.

Eso ya lo viste en el punto 7 (condición de carrera); en la base de datos hay dos respuestas: esperar a que termine el otro (optimista no, pesimista sí) o detectar que el dato cambió (optimista).

## 25.7. Bloqueo optimista con @Version

El bloqueo optimista no bloquea nada: añade un número de versión a la entidad y lo comprueba al guardar. Si otro usuario cambió el registro mientras tú lo tenías, la actualización no afecta a ninguna fila y Spring lanza una excepción.

```java
import jakarta.persistence.Version;

@Entity
@Table(name = "funkos")
public class Funko
{
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;

    private double precio;

    // El motor incrementa este número en cada actualización
    @Version
    private Long version;

    // Constructores, getters y setters...
}
```

```java
@Transactional
public void actualizarPrecio(Funko funko)
{
    // Si otra persona cambió el funko mientras lo editabas,
    // save() no actualiza ninguna fila y lanza una excepción
    repositorio.save(funko);
}
```

Quien pierde la carrera recibe `ObjectOptimisticLockingFailureException` y debe releer el dato, volver a calcular y reintentar. Es la estrategia por defecto de JPA y la que usan la mayoría de aplicaciones.

📌 **Ejemplo real:** los calendarios de cita médica usan bloqueo optimista: si dos personas reservan el mismo hueco al mismo tiempo, la segunda recibe "el turno acaba de cambiar, elige otro".

## 25.8. Bloqueo pesimista cuando el optimista no basta

El bloqueo pesimista toma el candado en la base de datos antes de leer: nadie más puede tocar el registro hasta que termines. Se usa cuando reintentar es costoso o imposible.

```java
import org.springframework.data.jpa.repository.Lock;
import jakarta.persistence.LockModeType;

public interface FunkoRepository extends JpaRepository<Funko, Long>
{
    // Bloqueo pesimista de escritura: SELECT ... FOR UPDATE
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT f FROM Funko f WHERE f.id = :id")
    Optional<Funko> bloqueadoPorId(@Param("id") Long id);
}
```

| Estrategia | Mecanismo | Cuándo |
|------------|-----------|--------|
| **Optimista (`@Version`)** | Comprueba la versión al guardar | El caso general: poca contención |
| **Pesimista (`@Lock`)** | Candado en la fila mientras se trabaja | Operaciones largas o de dinero |

> 💡 **Consejo:** empieza siempre por el optimista; sube a pesimista solo cuando los reintentos se conviertan en un problema real, porque el candado retrasa a todos los demás.

## 25.9. Identificadores: autoincremental, secuencia o UUID

La clave de la tabla es la otra decisión de integridad. Las estrategias que acepta `@GeneratedValue`:

```java
// La habitual en la mayoría de tablas
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;
```

```java
// Alternativa con secuencia del servidor (PostgreSQL y similares)
@Id
@GeneratedValue(strategy = GenerationType.SEQUENCE)
private Long id;
```

| Estrategia | Cómo se genera | Uso típico |
|------------|----------------|------------|
| **`IDENTITY`** | Columna de identidad de la tabla | La mayoría de entidades |
| **`SEQUENCE`** | Secuencia del servidor | Tablas de mucha escritura |
| **`TABLE`** | Tabla auxiliar compartida | Servidores sin secuencias |
| **UUID en la aplicación** | `UUID.randomUUID()` | Claves expuestas por API |

La analogía del material de la UD: el autoincremental es el número de fila de una hoja de cálculo, ordenado y predecible; el UUID es un código de barras, único y no adivinable.

📌 **Ejemplo real:** los identificadores de las publicaciones de Instagram son alfanuméricos largos: no revelan cuántos post hay ni en qué orden llegaron.

## 25.10. Buenas prácticas

- **`@Transactional` en el servicio**, definiendo el alcance del caso de uso.
- **`readOnly = true`** en todo lo que solo consulte.
- **Excepciones que salen**: si capturas dentro de la transacción, el rollback no llega.
- **Cuidado con `this`**: la anotación no se aplica en llamadas internas de la misma clase.
- **`@Version` por defecto**: el optimista es la opción inicial ante la contención.
- **Identificador `IDENTITY`** salvo que haya un motivo concreto para secuencia o UUID.
- **Prueba los camines raros**: un fallo a mitad de transacción debe dejar la base como estaba.

## 25.11. Reto: altas transaccionales de FunkoApp

### 25.11.1. Contexto

FunkoApp va a importar catálogos completos: si un registro falla a mitad, no debe quedarse nada a medias. El encargo: un servicio transaccional que importe todas las figuras de una vez, una entidad con `@Version` para que dos administradores no se pisen al actualizar precios, y una prueba que compruebe el rollback.

### 25.11.2. Modelo de datos

La entidad con su clave y su versión:

```java
@Entity
@Table(name = "funkos")
public class Funko
{
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String nombre;

    @Column(nullable = false)
    private String categoria;

    @Column(nullable = false)
    private double precio;

    @Version
    private Long version;

    // Constructores, getters y setters...
}
```

### 25.11.3. Almacenamiento

El servicio agrupa la importación entera; el repositorio expone la consulta con bloqueo optimista:

```java
@Repository
public interface FunkoRepository extends JpaRepository<Funko, Long>
{
    boolean existsByNombre(String nombre);
}
```

```java
@Service
public class FunkosImportService
{
    private static final org.slf4j.Logger log =
            org.slf4j.LoggerFactory.getLogger(FunkosImportService.class);

    private final FunkoRepository repositorio;

    public FunkosImportService(FunkoRepository repositorio)
    {
        this.repositorio = repositorio;
    }

    // Todo o nada: si un registro falla, no se guarda ninguno
    @Transactional
    public void importar(List<Funko> catalogo)
    {
        for (Funko funko : catalogo)
        {
            if (repositorio.existsByNombre(funko.getNombre()))
            {
                // Lanza excepción: la transacción entera se deshace
                throw new IllegalArgumentException("Duplicado: " + funko.getNombre());
            }
            repositorio.save(funko);
        }
        log.info("Importadas {} figuras", catalogo.size());
    }
}
```

### 25.11.4. Retos

1. **En papel primero:** dibuja en una hoja el ciclo de la transacción del apartado 25.4 y anota qué pasa en cada flecha si falla la tercera figura
2. Añade `@Version` a la entidad y comprueba que la columna aparece en la consola con `spring.jpa.show-sql=true`
3. Escribe el servicio `importar` con `@Transactional` y comprueba en el SQL que todas las inserciones comparten el mismo `BEGIN`
4. Diseña un test que inserte un duplicado a mitad de la lista y compruebe que la tabla queda vacía tras el fallo
5. Añade un método con `@Transactional(readOnly = true)` para el informe y comprueba que no genera escrituras
6. Actualiza el precio desde dos sesiones a la vez (dos terminales) y observa la excepción de versión en la segunda
7. Escribe un método con `@Lock(PESSIMISTIC_WRITE)` para la venta y comprueba que la segunda espera a que la primera termine

**Puntos extra:**

- Prueba `propagation = Propagation.REQUIRES_NEW` en un método de auditoría y comprueba que su escritura sobrevive al rollback del principal
- Comprueba con un log el `rollbackFor` cambiando el tipo de excepción lanzada

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Transacción** | Unidad todo o nada sobre la base de datos |
| **ACID** | Atomicidad, consistencia, aislamiento y durabilidad |
| **JDBC manual** | `setAutoCommit(false)`, `commit` y `rollback` |
| **`@Transactional`** | Abre, confirma o deshace según salga el método |
| **`readOnly` / `rollbackFor`** | Lecturas optimizadas y errores que deshacen |
| **Optimista (`@Version`)** | Comprueba la versión al guardar; reintenta si hubo carrera |
| **Pesimista (`@Lock`)** | Candado en la fila mientras se trabaja |
| **Identificadores** | `IDENTITY` por defecto; secuencia o UUID según el caso |

**¿Qué viene después?**

En el siguiente punto la aplicación aprende a reconocer a quien pregunta: registro, contraseña cifrada y el token que acredita cada petición.
