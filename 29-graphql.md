- [29. APIs con GraphQL](#29-apis-con-graphql)
  - [29.1. GraphQL frente a REST](#291-graphql-frente-a-rest)
  - [29.2. Sintaxis: tipos, consultas y mutaciones](#292-sintaxis-tipos-consultas-y-mutaciones)
  - [29.3. Configurar el proyecto](#293-configurar-el-proyecto)
  - [29.4. El esquema: schema.graphqls](#294-el-esquema-schemagraphqls)
  - [29.5. El controlador GraphQL](#295-el-controlador-graphql)
  - [29.6. Consultas, mutaciones y suscripciones](#296-consultas-mutaciones-y-suscripciones)
  - [29.7. Probar con GraphiQL](#297-probar-con-graphiql)
  - [29.8. Buenas prácticas](#298-buenas-prácticas)
  - [29.9. Reto: API GraphQL de FunkoApp](#299-reto-api-graphql-de-funkoapp)
    - [29.9.1. Contexto](#2991-contexto)
    - [29.9.2. Modelo de datos](#2992-modelo-de-datos)
    - [29.9.3. Almacenamiento](#2993-almacenamiento)
    - [29.9.4. Retos](#2994-retos)



# 29. APIs con GraphQL

> 💡 **Punto de partida:** la lista de tu perfil de Netflix pide en una sola petición el título, el póster y el año de veinte series; en la siguiente pantalla pide solo título y duración. Con REST, cada pantalla es un endpoint distinto o un endpoint que devuelve de más. GraphQL da al cliente el detalle de pedir exactamente qué campos quiere. En este punto montas tu primera API con ese contrato.

En este punto aprenderás a distinguir GraphQL de REST, a escribir un esquema SDL, a exponer consultas y mutaciones con anotaciones de Spring GraphQL y a probar las peticiones con GraphiQL.

**Objetivos de aprendizaje:**

- Explicar en qué se diferencia GraphQL de REST y cuándo compensa
- Leer y escribir un esquema SDL con types, inputs, Query y Mutation
- Configurar el proyecto con `spring-boot-starter-graphql`
- Exponer métodos con `@QueryMapping`, `@MutationMapping` y `@Argument`
- Probar consultas con la interfaz GraphiQL

📌 **Ejemplo real:** la app de GitHub usa GraphQL en su interfaz moderna: cada pantalla pide solo los campos que pinta, y una sola petición trae repositorio, últimos commits y etiquetas, en vez de tres llamadas encadenadas.

## 29.1. GraphQL frente a REST

GraphQL es un lenguaje de consultas para APIs, creado por Facebook, donde el cliente decide qué datos pide y el servidor decide cómo los sirve. Las diferencias con REST se resumen así:

| Aspecto | REST | GraphQL |
|---------|------|---------|
| **Puntos finales** | Uno por recurso | Uno solo: `/graphql` |
| **El cliente pide** | La respuesta entera del endpoint | Exactamente los campos que necesita |
| **Sobrecarga** | Devuelve campos que quizá no se usan | Pide solo lo que pinta |
| **Sobrecarga de red** | Varias llamadas para pantallas con datos de varios recursos | Una petición con todo anidado |
| **Errores** | Estado HTTP por respuesta | `200` con errores dentro del cuerpo |
| **Caché** | Caché HTTP por URL | Más difícil: la respuesta cambia con la consulta |

La regla práctica: si tu cliente es tu propia interfaz y los datos cambian por pantalla, GraphQL compensa; si consumidores externos solo leen recursos concretos, REST sigue siendo más simple.

## 29.2. Sintaxis: tipos, consultas y mutaciones

El esquema se escribe en SDL (lenguaje de definición de esquema) con cuatro piezas:

```graphql
# Un tipo: tu modelo
type Producto {
    id: ID!
    nombre: String!
    precio: Float!
    categoria: Categoria!
}

# Un input: la forma de lo que entra en una mutación
input ProductoInput {
    nombre: String!
    precio: Float!
    categoriaId: ID!
}

# Las consultas: lo que se puede leer
type Query {
    productos: [Producto!]!
    productoById(id: ID!): Producto
}

# Las mutaciones: lo que se puede escribir
type Mutation {
    crearProducto(input: ProductoInput!): Producto!
    eliminarProducto(id: ID!): Boolean!
}
```

- **`!`** marca el campo obligatorio; sin él, puede ser nulo.
- **`[Producto!]!`** es una lista obligatoria de elementos obligatorios.
- **`ID`, `String`, `Float`, `Int`, `Boolean`** son los escalares por defecto.
- **`Query`** son las lecturas y **`Mutation`** las escrituras; las **`Subscription`** son las notificaciones en tiempo real.

> 📝 **Nota:** el esquema es el contrato: quien lo tiene puede escribir un cliente sin leer una línea de Java, y el servidor no puede cambiarlo sin que el cliente se entere.

## 29.3. Configurar el proyecto

Dos dependencias: el starter de GraphQL y el de web, que aporta el endpoint:

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-graphql")
    implementation("org.springframework.boot:spring-boot-starter-webmvc")
}
```

```properties
# application.properties
spring.graphql.graphiql.enabled=true
spring.graphql.graphiql.path=/graphiql
spring.graphql.http.path=/graphql
```

Con eso, Spring registra el endpoint `/graphql` y habilita la interfaz de pruebas en `/graphiql`.

## 29.4. El esquema: schema.graphqls

El esquema vive en `src/main/resources/graphql/schema.graphqls`. Este es el completo del catálogo, con sus relaciones:

```graphql
# ==== TIPOS ====
type Producto {
    id: ID!
    nombre: String!
    precio: Float!
    categoria: Categoria!
}

type Categoria {
    id: ID!
    nombre: String!
    productos: [Producto!]!
}

# ==== ENTRADAS DE LAS MUTACIONES ====
input ProductoInput {
    nombre: String!
    precio: Float!
    categoriaId: ID!
}

# ==== QUERIES ====
type Query {
    productos: [Producto!]!
    productoById(id: ID!): Producto
    categorias: [Categoria!]!
}

# ==== MUTACIONES ====
type Mutation {
    crearProducto(input: ProductoInput!): Producto!
    actualizarProducto(id: ID!, input: ProductoInput!): Producto!
    eliminarProducto(id: ID!): Boolean!
}
```

Dos detalles de la relación: `Categoria.productos` permite anidar la consulta desde la categoría, y `Producto.categoria` al revés; Spring resuelve esos saltos con los getters del modelo si los nombres coinciden.

## 29.5. El controlador GraphQL

El esquema lo implementa un controlador con anotaciones. Cada anotación de Spring GraphQL apunta a una sección del esquema:

```java
import org.springframework.graphql.data.method.annotation.Argument;
import org.springframework.graphql.data.method.annotation.MutationMapping;
import org.springframework.graphql.data.method.annotation.QueryMapping;
import org.springframework.stereotype.Controller;

@Controller
public class ProductosGraphqlController
{
    private final ProductosService servicio;

    public ProductosGraphqlController(ProductosService servicio)
    {
        this.servicio = servicio;
    }

    // === Query ===
    @QueryMapping
    public List<Producto> productos()
    {
        return servicio.findAll();
    }

    @QueryMapping
    public Producto productoById(@Argument Long id)
    {
        return servicio.findById(id).orElse(null);
    }

    // === Mutation ===
    @MutationMapping
    public Producto crearProducto(@Argument ProductoInput input)
    {
        return servicio.save(new Producto(null, input.nombre(), input.precio()));
    }

    @MutationMapping
    public Boolean eliminarProducto(@Argument Long id)
    {
        servicio.deleteById(id);
        return true;
    }
}
```

- **`@QueryMapping`** resuelve los campos de `type Query`.
- **`@MutationMapping`** resuelve los de `type Mutation`.
- **`@Argument`** enlaza el parámetro del esquema con el de Java; sin él, se usa el nombre del método.
- El `ProductoInput` es la clase Java del `input` del esquema, un record sin lógica:

```java
public record ProductoInput(String nombre, double precio, Long categoriaId) { }
```

> ⚠️ **Advertencia:** si el nombre del método no coincide con el del esquema, Spring falla al arrancar con un mensaje que dice exactamente qué campo del esquema no tiene implementación. Es un error ruidoso y fácil de corregir.

## 29.6. Consultas, mutaciones y suscripciones

Con el servicio corriendo, las peticiones se escriben así (desde GraphiQL o con `curl`):

```graphql
# Leer: pides solo los campos que necesitas
query {
  productos {
    id
    nombre
    precio
    categoria {
      nombre
    }
  }
}
```

```graphql
# Escribir: la mutación devuelve lo creado
mutation {
  crearProducto(input: { nombre: "Teclado", precio: 59.99, categoriaId: "1" }) {
    id
    nombre
  }
}
```

```graphql
# Consulta con argumento
query {
  productoById(id: "1") {
    nombre
    precio
  }
}
```

Las suscripciones permiten que el servidor empuje cambios, como en el punto 28; requieren el starter de webflux y un `Sinks` de Reactor por cada evento, y se consumen con `@SubscriptionMapping`. Para el alcance del curso, con WebSocket cubierto en el punto anterior, se dejan como ampliación.

📌 **Ejemplo real:** la interfaz de Apollo o de GraphiQL es la herramienta con la que el equipo de una API escribe y prueba sus consultas antes de tocar la interfaz; el esquema es, a la vez, documentación y validación.

## 29.7. Probar con GraphiQL

Con `spring.graphql.graphiql.enabled=true`, abre `http://localhost:5173/graphiql` en el navegador. A la izquierda se escribe la consulta, y al enviarla aparece el resultado con los errores, si los hay, en el panel inferior. La autocompletación conoce tu esquema: si escribes `produ`, ofrece `productos` y sus campos.

Para probarlo desde terminal:

```bash
curl -X POST http://localhost:5173/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ productos { id nombre precio } }"}'
```

## 29.8. Buenas prácticas

- **Un esquema versionado**: el SDL es el contrato con los clientes; cámbialo con cuidado.
- **Inputs para escrituras**: nunca expongas la entidad completa en una mutación.
- **Nullabilidad consciente**: el `!` del esquema debe coincidir con lo que el método garantiza.
- **Servicios detrás del controlador**: el resolver llama a lógica; no metas acceso a datos en el controlador.
- **GraphiQL solo en desarrollo**: en producción se deshabilita.
- **Errores tipados**: devuelve `null` con errores en el cuerpo, no excepciones sueltas.

## 29.9. Reto: API GraphQL de FunkoApp

### 29.9.1. Contexto

El panel de FunkoApp necesita pintar figuras con su categoría en una sola petición y dar de alta nuevas desde el mismo formulario. El encargo: montar la API GraphQL completa con su esquema, sus queries y sus mutaciones, probada con GraphiQL.

### 29.9.2. Modelo de datos

El modelo y su input para las escrituras:

```java
public record Funko(Long Id, String Nombre, String Categoria, double Precio, boolean Activo) { }

public record FunkoInput(String nombre, String categoria, double precio, boolean activo) { }
```

### 29.9.3. Almacenamiento

El esquema en `src/main/resources/graphql/schema.graphqls` y el controlador que lo implementa:

```graphql
type Funko {
    id: ID!
    nombre: String!
    categoria: String!
    precio: Float!
    activo: Boolean!
}

input FunkoInput {
    nombre: String!
    categoria: String!
    precio: Float!
    activo: Boolean!
}

type Query {
    funkos: [Funko!]!
    funkoById(id: ID!): Funko
}

type Mutation {
    crearFunko(input: FunkoInput!): Funko!
    eliminarFunko(id: ID!): Boolean!
}
```

```java
@Controller
public class FunkosGraphqlController
{
    private final FunkosService servicio;

    public FunkosGraphqlController(FunkosService servicio)
    {
        this.servicio = servicio;
    }

    @QueryMapping
    public List<Funko> funkos()
    {
        return servicio.findAll();
    }

    @QueryMapping
    public Funko funkoById(@Argument Long id)
    {
        return servicio.findById(id).orElse(null);
    }

    @MutationMapping
    public Funko crearFunko(@Argument FunkoInput input)
    {
        return servicio.save(new Funko(null, input.nombre(),
                input.categoria(), input.precio(), input.activo()));
    }

    @MutationMapping
    public Boolean eliminarFunko(@Argument Long id)
    {
        servicio.deleteById(id);
        return true;
    }
}
```

### 29.9.4. Retos

1. **En papel primero:** escribe en una hoja la consulta GraphQL que devolvería tres figuras con su categoría, y compárala con las tres peticiones REST que harían lo mismo
2. Añade `spring-boot-starter-graphql` y activa GraphiQL en `application.properties`
3. Escribe el esquema con sus types, input, Query y Mutation y arranca con `.\\gradlew.bat bootRun`
4. Escribe el controlador con los cuatro métodos y comprueba en la consola que Spring no reclama campos del esquema sin implementar
5. Abre `http://localhost:5173/graphiql` y ejecuta la consulta de listado; comprueba que solo aparecen los campos pedidos
6. Ejecuta la mutación de alta y verifica en el listado que la figura existe
7. Comprueba la autocompletación: escribe `fun` y observa que el esquema ofrece `funkos` y `funkoById`

**Puntos extra:**

- Añade al esquema una query `funkosPorCategoria(categoria: String!)` y su método en el controlador
- Envía la misma consulta con `curl` y compara la respuesta con la de GraphiQL

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **GraphQL** | Un solo endpoint donde el cliente pide los campos que necesita |
| **SDL** | El esquema en `schema.graphqls`: types, inputs, Query y Mutation |
| **`!` y listas** | Nullabilidad explícita en el contrato |
| **`starter-graphql`** | Endpoint `/graphql` y GraphiQL con una propiedad |
| **`@QueryMapping` / `@MutationMapping`** | Resuelven las secciones del esquema |
| **`@Argument`** | Enlaza el parámetro del esquema con el de Java |
| **`ProductoInput`** | El record de la entrada de una mutación |
| **GraphiQL** | Interfaz de pruebas con autocompletación del esquema |

**¿Qué viene después?**

En el siguiente punto el servicio deja de responder solo a peticiones: llegan ficheros que subir, correos que enviar y tareas que ejecutarse solas.
