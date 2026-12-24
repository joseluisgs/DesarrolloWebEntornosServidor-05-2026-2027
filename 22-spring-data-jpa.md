- [22. Spring Data con JPA y SQL](#22-spring-data-con-jpa-y-sql)
  - [22.1. De JDBC a JPA](#221-de-jdbc-a-jpa)
  - [22.2. Dependencias y conexión](#222-dependencias-y-conexión)
  - [22.3. La entidad: mapear un objeto a una tabla](#223-la-entidad-mapear-un-objeto-a-una-tabla)
  - [22.4. Identificadores: autoincremental o UUID](#224-identificadores-autoincremental-o-uuid)
  - [22.5. El repositorio: interfaces que trabajan solas](#225-el-repositorio-interfaces-que-trabajan-solas)
  - [22.6. Consultas derivadas del nombre del método](#226-consultas-derivadas-del-nombre-del-método)
  - [22.7. Consultas propias con @Query](#227-consultas-propias-con-query)
  - [22.8. Modificar datos: save, delete y @Modifying](#228-modificar-datos-save-delete-y-modifying)
  - [22.9. Relaciones entre entidades](#229-relaciones-entre-entidades)
  - [22.10. Carga de datos: eager y lazy](#2210-carga-de-datos-eager-y-lazy)
  - [22.11. Borrado lógico](#2211-borrado-lógico)
  - [22.12. Auditoría de entidades](#2212-auditoría-de-entidades)
  - [22.13. Buenas prácticas](#2213-buenas-prácticas)
  - [22.14. Reto: catálogo de Funkos con JPA](#2214-reto-catálogo-de-funkos-con-jpa)
    - [22.14.1. Contexto](#22141-contexto)
    - [22.14.2. Modelo de datos](#22142-modelo-de-datos)
    - [22.14.3. Almacenamiento](#22143-almacenamiento)
    - [22.14.4. Retos](#22144-retos)



# 22. Spring Data con JPA y SQL

> 💡 **Punto de partida:** hasta ahora tus datos vivían en un mapa dentro del proceso: al reiniciar, el catálogo desaparecía. Las bases de datos relacionales llevan veinte años resolviendo eso con transacciones, índices y consultas. Spring Data JPA te deja usarlas escribiendo interfaces, no SQL. En este punto conectas tu servicio a una base de datos de verdad.

En este punto aprenderás a configurar la conexión con un starter, a mapear una clase a una tabla con `@Entity`, a elegir la estrategia de identificador, a declarar repositorios con consultas derivadas y propias, y a modificar datos de forma segura.

**Objetivos de aprendizaje:**

- Explicar qué resuelve JPA sobre el JDBC puro
- Configurar un proyecto con `spring-boot-starter-data-jpa` y una base embebida
- Mapear una clase a una tabla con las anotaciones de `jakarta.persistence`
- Elegir entre identificador autoincremental y UUID
- Declarar repositorios con `JpaRepository` y consultas derivadas
- Escribir consultas propias con `@Query` en JPQL y en SQL nativo
- Modificar datos con `save`, `delete` y `@Modifying`

📌 **Ejemplo real:** Netflix guarda millones de perfiles en bases de datos relacionales; sus servicios no escriben `SELECT` a mano: piden "todos los de una categoría" y la capa de persistencia se ocupa del resto, como harás aquí.

## 22.1. De JDBC a JPA

JDBC (punto 10) funciona, pero obliga a hacer siempre lo mismo: abrir conexión, preparar sentencia, vincular parámetros, recorrer el `ResultSet` campo a campo y cerrar. JPA (Java Persistence API) es la especificación que resuelve eso con **mapeo objeto-relacional**: tus clases son las tablas, tus atributos son las columnas y la traducción la hace el motor.

- **`@Entity`** dice que una clase es una tabla.
- **`@Id`** marca la clave primaria.
- **El repositorio** traduce métodos de Java en consultas SQL.
- **El motor** (Hibernate, incluido en el starter) genera y ejecuta el SQL.

Spring Data JPA es la capa de Spring sobre esa especificación: tú declaras interfaces y él implementa las consultas.

## 22.2. Dependencias y conexión

Un arranque mínimo necesita el starter y una base de datos. Para practicar, H2 embebida; en producción, MySQL o PostgreSQL con el mismo código:

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    implementation("org.springframework.boot:spring-boot-starter-webmvc")

    // H2 embebida: no hay servidor que instalar
    runtimeOnly("com.h2database:h2")
}
```

La conexión vive en la configuración del punto 19:

```properties
# application.properties
spring.datasource.url=jdbc:h2:mem:productos;DB_CLOSE_DELAY=-1
spring.datasource.username=sa
spring.datasource.password=

# Cómo se crea el esquema a partir de las entidades
spring.jpa.hibernate.ddl-auto=update

# El SQL que Hibernate ejecuta, para verlo en desarrollo
spring.jpa.show-sql=true
```

Los valores de `ddl-auto` y su uso:

| Valor | Qué hace | Cuándo |
|-------|----------|--------|
| **`none`** | No toca el esquema | Cuando lo gestionas tú |
| **`validate`** | Comprueba que el esquema cuadra con las entidades | Producción |
| **`update`** | Añade lo que falta, sin borrar | Desarrollo |
| **`create`** | Crea el esquema al arrancar | Pruebas |
| **`create-drop`** | Crea al arrancar y borra al cerrar | Tests |

> ⚠️ **Advertencia:** `update` y `create` son comodas en desarrollo, pero borran datos en cuanto cambias una entidad. En producción, `validate` o `none` con un plan de migración explícito.

## 22.3. La entidad: mapear un objeto a una tabla

La entidad es la clase que representa una fila. Las anotaciones van en `jakarta.persistence` (desde Spring Boot 3, el antiguo `javax` ya no compila):

```java
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "productos")
public class Producto
{
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "nombre", nullable = false, length = 50)
    private String nombre;

    @Column(name = "categoria", nullable = false)
    private String categoria;

    @Column(nullable = false)
    private double precio;

    // JPA necesita un constructor sin argumentos
    protected Producto() { }

    public Producto(String nombre, String categoria, double precio)
    {
        this.nombre = nombre;
        this.categoria = categoria;
        this.precio = precio;
    }

    // Getters y setters...
}
```

Las anotaciones que se usan a diario:

| Anotación | Significado |
|-----------|-------------|
| **`@Entity`** | La clase es una tabla |
| **`@Table(name)`** | Nombre de la tabla si no coincide con el de la clase |
| **`@Id`** | Clave primaria |
| **`@GeneratedValue`** | Cómo se genera esa clave |
| **`@Column`** | Nombre, si admite nulos y longitud |
| **`@Transient`** | El atributo no va a la tabla |

> 📝 **Nota:** el constructor sin argumentos es obligatorio por la especificación de JPA; el protegido evita que se use directamente desde fuera. Los getters y setters son necesarios porque el motor los invoca por reflexión.

## 22.4. Identificadores: autoincremental o UUID

La clave es la decisión de diseño con más consecuencias. Las dos familias:

```java
// Opción 1: autoincremental, la más habitual en SQL
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;
```

```java
// Opción 2: UUID generado en la aplicación
@Id
private String id = UUID.randomUUID().toString();
```

| Estrategia | Cómo se genera | Uso típico |
|------------|----------------|------------|
| **`IDENTITY`** | Columna de identidad de la base de datos | La mayoría de tablas internas |
| **`SEQUENCE`** | Secuencia del servidor (PostgreSQL, Oracle) | Tablas de mucho escritura |
| **`UUID`** | La aplicación, con `UUID.randomUUID()` | Claves expuestas por API o distribuidas |

La analogía que se usa siempre: el autoincremental es el número de fila de una hoja de cálculo, ordenado y predecible; el UUID es un código de barras, único y no adivinable.

📌 **Ejemplo real:** los identificadores de las publicaciones de Instagram son alfanuméricos largos: no revelan cuántos post hay ni en qué orden se crearon, algo que un `1, 2, 3...` sí delata.

## 22.5. El repositorio: interfaces que trabajan solas

La pieza central de Spring Data es una interfaz que extiende `JpaRepository`; Spring implementa sus métodos en tiempo de ejecución:

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public interface ProductoRepository extends JpaRepository<Producto, Long>
{
    // Los métodos de JpaRepository: save, findById, findAll, deleteById, count...
    Optional<Producto> findByNombre(String nombre);
}
```

Los dos parámetros son la entidad y el tipo de su clave. De la interfaz gratis recibes las operaciones completas de CRUD y, con el nombre del método, las consultas que declares.

## 22.6. Consultas derivadas del nombre del método

Spring lee el nombre del método y construye la consulta. Es la función más productiva de la librería:

```java
@Repository
public interface ProductoRepository extends JpaRepository<Producto, Long>
{
    Optional<Producto> findByNombre(String nombre);

    List<Producto> findByCategoria(String categoria);

    List<Producto> findByPrecioLessThan(double precioMaximo);

    List<Producto> findByCategoriaAndPrecioGreaterThan(String categoria, double precioMinimo);

    List<Producto> findByNombreContainingIgnoreCase(String texto);

    boolean existsByNombre(String nombre);

    long countByCategoria(String categoria);
}
```

La gramática es composicional: `findBy` + campo + operador (`LessThan`, `GreaterThan`, `Containing`, `StartingWith`) unidos con `And` y `Or`, y el tipo de retorno decide si devuelve un objeto, un `Optional`, una lista o un booleano.

> 💡 **Consejo:** si el nombre no se puede interpretar, Spring falla al arrancar con un error que dice exactamente qué parte del método no entiende. Es un fallo ruidoso y fácil de corregir.

## 22.7. Consultas propias con @Query

Cuando el nombre no basta, se escribe la consulta. En JPQL (sobre el modelo de objetos) o en SQL nativo (sobre las tablas):

```java
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

@Repository
public interface ProductoRepository extends JpaRepository<Producto, Long>
{
    // JPQL: se escribe sobre la entidad, no sobre la tabla
    @Query("SELECT p FROM Producto p WHERE p.categoria = :categoria ORDER BY p.precio DESC")
    List<Producto> porCategoriaOrdenado(@Param("categoria") String categoria);

    // SQL nativo: cuando hace falta algo específico del motor
    @Query(value = "SELECT * FROM productos WHERE precio > :precio", nativeQuery = true)
    List<Producto> caros(@Param("precio") double precio);
}
```

- **JPQL** usa los nombres de clase y de atributos: sobrevive a renombrar columnas.
- **SQL nativo** es el recurso para funciones del motor o consultas ya optimizadas.
- **`@Param`** enlaza cada `:nombre` con el parámetro de Java.

> ⚠️ **Advertencia:** en JPQL, el comodín de `LIKE` se escribe con `CONCAT`: `LIKE CONCAT('%', :texto, '%')`. Poner los porcentajes sueltos alrededor del parámetro falla en tiempo de arranque.

## 22.8. Modificar datos: save, delete y @Modifying

Las escrituras normales pasan por `save` y `delete`; las consultas de modificación necesitan un aviso extra:

```java
@Repository
public interface ProductoRepository extends JpaRepository<Producto, Long>
{
    // Escritura normal: save y delete, de JpaRepository
    // Producto guardado = repository.save(producto);

    // Modificación en masa: requiere @Modifying y transacción
    @Modifying
    @Query("UPDATE Producto p SET p.precio = :precio WHERE p.categoria = :categoria")
    int actualizarPrecioDeCategoria(@Param("categoria") String categoria, @Param("precio") double precio);

    @Modifying
    @Query("DELETE FROM Producto p WHERE p.stock = 0")
    int borrarAgotados();
}
```

La regla que el material antiguo se saltaba: **`@Modifying` siempre va con `@Transactional`** en el método que lo llama. Las consultas de actualización no abren transacción por sí solas; sin la anotación, Spring lanza una excepción en ejecución. La transacción es el tema 25.

📌 **Ejemplo real:** cuando un comercio aplica un descuento masivo a una categoría, ejecuta una sola sentencia de actualización sobre miles de filas: eso es un `@Modifying`, y debe confirmarse como una unidad.

## 22.9. Relaciones entre entidades

Las tablas se relacionan y JPA lo expresa con anotaciones. Las dos más habituales:

```java
@Entity
public class Categoria
{
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;

    // Una categoría tiene muchos productos
    @OneToMany(mappedBy = "categoria")
    private List<Producto> productos = new ArrayList<>();
}
```

```java
@Entity
public class Producto
{
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // Muchos productos pertenecen a una categoría
    @ManyToOne
    @JoinColumn(name = "categoria_id")
    private Categoria categoria;
}
```

| Relación | Anotación | Equivalente SQL |
|----------|-----------|-----------------|
| **Muchos a uno** | `@ManyToOne` + `@JoinColumn` | Columna foránea |
| **Uno a muchos** | `@OneToMany(mappedBy)` | La misma, vista desde el otro lado |
| **Uno a uno** | `@OneToOne` | Clave foránea única |
| **Muchos a muchos** | `@ManyToMany` + `@JoinTable` | Tabla intermedia |

> 📝 **Nota:** `mappedBy` indica quién es el dueño de la relación; sin él, JPA crea una tabla intermedia donde no la pediste. En proyectos con mucha carga se evita el `@ManyToMany` directo y se modela la tabla intermedia a mano.

Las dos que faltan por ver, con su código:

```java
// Uno a uno: el producto tiene una única ficha técnica
@Entity
public class Producto
{
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;

    @OneToOne(cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "ficha_id")
    private FichaTecnica ficha;
}
```

```java
// Muchos a muchos: un funko pertenece a varias categorías temáticas
@Entity
public class Funko
{
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToMany
    @JoinTable(
            name = "funko_etiquetas",
            joinColumns = @JoinColumn(name = "funko_id"),
            inverseJoinColumns = @JoinColumn(name = "etiqueta_id"))
    private List<Etiqueta> etiquetas = new ArrayList<>();
}
```

Y las decisiones que acompañan a cualquier relación:

| Decisión | Opciones | Cuándo |
|----------|----------|--------|
| **Borrado** | `cascade = CascadeType.ALL` propaga el borrado al hijo | Uno a uno y colecciones pequeñas |
| **Huérfanos** | `orphanRemoval = true` borra al hijo si lo quitas de la lista | Cuando la lista es la dueña de la vida del hijo |
| **Nulabilidad** | `@JoinColumn(nullable = false)` | Si la relación es obligatoria |
| **Dirección** | `mappedBy` (dueño inverso) o `@JoinColumn` (dueño directo) | El dueño guarda la clave |

📌 **Ejemplo real:** en la ficha de un producto de Amazon, la descripción técnica es un uno a uno que viaja siempre con el producto (borrado en cascada), y las etiquetas de búsqueda son un muchos a muchos que también se comparten entre productos.

## 22.10. Carga de datos: eager y lazy

JPA puede traer las relaciones de dos formas, y la diferencia se nota en el rendimiento:

```java
@Entity
public class Categoria
{
    // Por defecto en @OneToMany: lazy, se carga cuando la pidas
    @OneToMany(mappedBy = "categoria", fetch = FetchType.LAZY)
    private List<Producto> productos = new ArrayList<>();
}
```

| Estrategia | Comportamiento | Cuándo |
|------------|----------------|--------|
| **`FetchType.LAZY`** | Carga la relación solo cuando se accede a ella | El valor por defecto en `@OneToMany`; el recomendado |
| **`FetchType.EAGER`** | Trae la relación junto con la entidad | Útil en relaciones pequeñas y siempre necesarias |

El peligro del lazy mal usado es el problema N+1: una consulta para la lista y otra por cada elemento para su relación.

```java
// ❌ MALO: 1 consulta + N consultas (una por categoría)
List<Categoria> categorias = repositorio.findAll();
for (Categoria c : categorias)
{
    System.out.println(c.getProductos().size());   // cada acceso dispara una consulta
}

// ✅ BUENO: una sola consulta con join explícito
@Query("SELECT c FROM Categoria c JOIN FETCH c.productos")
List<Categoria> categoriasConProductos();
```

> 💡 **Consejo:** si ves en el registro del SQL dos líneas por cada fila de tu listado, tienes un problema N+1. La solución es `JOIN FETCH` en la consulta o `@EntityGraph` sobre el método.

## 22.11. Borrado lógico

Borrar de verdad destruye datos que quizá necesites para un informe o una auditoría. El borrado lógico marca la fila como eliminada y la esconde de las consultas normales:

```java
@Entity
@Table(name = "productos")
public class Producto
{
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;

    private boolean deleted = false;

    // Constructores, getters y setters...
}
```

```java
@Repository
public interface ProductoRepository extends JpaRepository<Producto, Long>
{
    // El borrado es una actualización, no un DELETE
    @Modifying
    @Query("UPDATE Producto p SET p.deleted = true WHERE p.id = :id")
    void softDeleteById(@Param("id") Long id);

    // Y las consultas normales filtran los borrados
    List<Producto> findByDeletedFalse();

    Optional<Producto> findByIdAndDeletedFalse(Long id);
}
```

El patrón completo: `softDeleteById` para dar de baja, `findByDeletedFalse` para listar y, si hace falta recuperar, una consulta que incluya los borrados. El coste es que cada consulta debe acordarse del filtro; a cambio, nada se pierde nunca.

> ⚠️ **Advertencia:** si olvidas el filtro en alguna consulta, el borrado lógico te muestra datos que el usuario ya no debería ver. En proyectos grandes se resuelve con un filtro global de consulta de Spring Data.

## 22.12. Auditoría de entidades

Quién creó un registro y cuándo se modificó son datos que casi toda tabla necesita. Spring Data JPA los rellena solo si se habilita la auditoría:

```java
@Configuration
@EnableJpaAuditing
public class ConfiguracionJpa
{
}
```

```java
@Entity
@Table(name = "productos")
@EntityListeners(AuditingEntityListener.class)
public class Producto
{
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;

    @CreatedBy
    private String creadoPor;

    @CreatedDate
    private LocalDateTime creadoEn;

    @LastModifiedBy
    private String modificadoPor;

    @LastModifiedDate
    private LocalDateTime modificadoEn;

    // Constructores, getters y setters...
}
```

| Anotación | Qué rellena |
|-----------|-------------|
| **`@CreatedBy`** | Quién creó el registro (de un `AuditorAware` que tú defines) |
| **`@CreatedDate`** | La fecha de creación, al persistir |
| **`@LastModifiedBy`** | Quién hizo el último cambio |
| **`@LastModifiedDate`** | La fecha del último cambio, en cada `save` |

📌 **Ejemplo real:** cualquier panel de administración que muestre "modificado por Ana, ayer a las 17:42" está leyendo estas cuatro columnas, que nadie escribió a mano.

## 22.13. Buenas prácticas

- **`jakarta.*` desde el primer import**: el `javax` de antes de Spring Boot 3 no compila.
- **Entidad para persistencia, `record` para la red**: no envíes la entidad por la API (punto 18).
- **Identificador autoincremental por defecto**: UUID solo cuando la clave se expone o se reparte.
- **Consultas derivadas mientras el nombre se entienda**: `@Query` cuando deje de ser legible.
- **`@Modifying` con `@Transactional`**: sin transacción, la modificación no se ejecuta.
- **`show-sql` solo en desarrollo**: en producción, `validate` y migraciones.
- **Prueba los repositorios con `@DataJpaTest`**, que usa base de datos y revierte cada test.

## 22.14. Reto: catálogo de Funkos con JPA

### 22.14.1. Contexto

FunkoApp ha dejado el mapa en memoria: el catálogo debe sobrevivir a los reinicios. El encargo es una entidad `Funko` con su tabla, un repositorio con consultas derivadas y propias, y un servicio transaccional que dé de alta, consulte por categoría y aplique un descuento masivo.

### 22.14.2. Modelo de datos

El modelo deja de ser un `record` y pasa a entidad con su clave generada:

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

    private boolean activo = true;

    protected Funko() { }

    public Funko(String nombre, String categoria, double precio)
    {
        this.nombre = nombre;
        this.categoria = categoria;
        this.precio = precio;
    }

    // Getters y setters...
}
```

### 22.14.3. Almacenamiento

El repositorio declara las consultas del catálogo; la configuración apunta a H2 embebida:

```java
@Repository
public interface FunkoRepository extends JpaRepository<Funko, Long>
{
    List<Funko> findByCategoria(String categoria);

    List<Funko> findByActivoTrue();

    boolean existsByNombre(String nombre);

    @Query("SELECT f FROM Funko f WHERE f.precio > :precio ORDER BY f.precio DESC")
    List<Funko> moreExpensiveThan(@Param("precio") double precio);

    @Modifying
    @Query("UPDATE Funko f SET f.precio = f.precio * :factor WHERE f.categoria = :categoria")
    int applyDiscount(@Param("categoria") String categoria, @Param("factor") double factor);
}
```

```properties
# application.properties
spring.datasource.url=jdbc:h2:mem:funkos;DB_CLOSE_DELAY=-1
spring.datasource.username=sa
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### 22.14.4. Retos

1. **En papel primero:** dibuja en una hoja la tabla `funkos` que generará la entidad y anota qué columna corresponde a cada atributo
2. Añade `spring-boot-starter-data-jpa` y H2 al `build.gradle.kts` y comprueba con `.\\gradlew.bat dependencies` que Hibernate aparece en el grafo
3. Escribe la entidad `Funko` con `@Entity`, `@Id` y `@GeneratedValue`, y arranca con `.\\gradlew.bat bootRun` para ver cómo se crea la tabla en la consola
4. Declara el repositorio con `findByCategoria`, `findByActivoTrue` y `existsByNombre`, y llámalos desde un controlador temporal
5. Añade la consulta con `@Query` de `moreExpensiveThan` y comprueba el SQL que aparece en la consola con `show-sql`
6. Escribe el método de descuento con `@Modifying`, marca el servicio con `@Transactional` y comprueba que la actualización masiva funciona
7. Reinicia la aplicación y verifica con una consulta que los datos siguen ahí: la diferencia con el mapa del punto 15

**Puntos extra:**

- Cambia el identificador a `UUID` y comprueba que las altas siguen funcionando
- Añade la relación `Categoria` con `@OneToMany` y lista los funkos agrupados por su categoría

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **JPA** | Mapeo objeto-relacional: clases a tablas, atributos a columnas |
| **`starter-data-jpa`** | Trae Hibernate, Spring Data y la autoconfiguración |
| **`ddl-auto`** | Qué hace el motor con el esquema: `update`, `validate`, `create` |
| **`@Entity` / `@Id`** | La clase es tabla y la clave se genera con `@GeneratedValue` |
| **`JpaRepository`** | Interfaz con el CRUD implementado por Spring |
| **Consultas derivadas** | El nombre del método es la consulta |
| **`@Query`** | JPQL sobre objetos o SQL nativo sobre tablas |
| **`@Modifying`** | Actualizaciones en masa, siempre con `@Transactional` |

**¿Qué viene después?**

En el siguiente punto cambiamos de modelo: cuando los datos no encajan en tablas, llega MongoDB y sus documentos.
