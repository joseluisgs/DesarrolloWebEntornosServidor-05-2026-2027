- [2. POO y records en Java](#2-poo-y-records-en-java)
  - [2.1. Clases, objetos, atributos y métodos](#21-clases-objetos-atributos-y-métodos)
  - [2.2. Constructores, getters y setters](#22-constructores-getters-y-setters)
  - [2.3. Los cuatro pilares de la POO](#23-los-cuatro-pilares-de-la-poo)
    - [2.3.1. Encapsulamiento](#231-encapsulamiento)
    - [2.3.2. Herencia](#232-herencia)
    - [2.3.3. Polimorfismo](#233-polimorfismo)
    - [2.3.4. Abstracción](#234-abstracción)
  - [2.4. Interfaces y clases abstractas](#24-interfaces-y-clases-abstractas)
  - [2.5. Clases sealed](#25-clases-sealed)
  - [2.6. Records: las clases de datos de Java](#26-records-las-clases-de-datos-de-java)
  - [2.7. Buenas prácticas](#27-buenas-prácticas)
  - [2.8. Reto: el modelo de Funkos con POO y records](#28-reto-el-modelo-de-funkos-con-poo-y-records)
    - [2.8.1. Contexto](#281-contexto)
    - [2.8.2. Modelo de datos](#282-modelo-de-datos)
    - [2.8.3. Almacenamiento](#283-almacenamiento)
    - [2.8.4. Retos](#284-retos)



# 2. POO y records en Java

> 💡 **Punto de partida:** Abres el repositorio que te han entregado y ves clases, interfaces y un `record` con siete parámetros. Suena a C#, y en gran parte lo es: los mismos cuatro pilares, los mismos modificadores de acceso. Lo que cambia es dónde se escribe cada cosa, porque en Java no hay propiedades ni azúcar sintáctico. En este punto montas el modelo completo de una aplicación con Java moderno.

En este punto aprenderás a escribir clases con constructores y sobrecarga, a aplicar los cuatro pilares de la POO con la sintaxis de Java, a distinguir las interfaces de las clases abstractas, a controlar jerarquías con `sealed` y a elegir entre una clase clásica y un `record`.

**Objetivos de aprendizaje:**

- Declarar clases con atributos, constructores y métodos de acceso
- Aplicar encapsulamiento, herencia, polimorfismo y abstracción en Java
- Diferenciar una interfaz de una clase abstracta y cuándo usar cada una
- Restriccionar jerarquías con clases `sealed` y `permits`
- Declarar `record` y saber cuándo sustituyen a una clase de datos
- Detectar los errores típicos al pasar de las propiedades de C# a los métodos de Java

📌 **Ejemplo real:** Spotify construye sus servicios sobre un modelo de datos rico en Java, y allí conviven las dos formas que verás en este punto: clases con lógica de negocio y `record` inmutables para transportar datos de un lado a otro de la red.

## 2.1. Clases, objetos, atributos y métodos

Los conceptos de partida son los mismos que ya manejas. La clase es el plano, el objeto es la instancia que se crea a partir de él, el atributo es el dato que guarda y el método es lo que hace.

- **Clase**: la plantilla que define la estructura de los objetos, con sus atributos y sus métodos. No se puede usar directamente: hay que crear una instancia.
- **Objeto**: una instancia concreta de la clase, con su propia copia de los atributos.
- **Atributo**: la variable que pertenece a la clase y describe una de sus características.
- **Método**: la función que pertenece a la clase y define su comportamiento.

Este es un ejemplo completo de una clase con su constructor, sus métodos y su uso:

```java
public class Producto
{
    // Atributos
    private String nombre;
    private double precio;
    private int stock;

    // Constructor
    public Producto(String nombre, double precio, int stock)
    {
        this.nombre = nombre;
        this.precio = precio;
        this.stock = stock;
    }

    // Métodos
    public void reponer(int cantidad)
    {
        this.stock += cantidad;
    }

    public void aplicarDescuento(double porcentaje)
    {
        this.precio -= this.precio * porcentaje / 100;
    }

    public int getStock()
    {
        return this.stock;
    }
}

// Uso
Producto auriculares = new Producto("Auriculares Pro", 79.99, 10);
auriculares.reponer(5);
System.out.println(auriculares.getStock()); // 15
```

> 📝 **Nota:** fíjate en `this.nombre = nombre`: en Java no existe la distinción `this.` opcional de C# para desambiguar, pero se usa siempre porque el parámetro y el atributo llevan el mismo nombre. Es la convención de la casa.

## 2.2. Constructores, getters y setters

El constructor inicializa el objeto al crearlo, los getters leen y los setters escriben. En Java no hay propiedades, así que esta tripulación es obligatoria en lugar de opcional.

- **Constructores**: se ejecutan al crear el objeto. Una clase puede tener varios con distintos parámetros, lo que se llama sobrecarga. Si no escribes ninguno, Java crea uno por defecto sin parámetros.
- **Getters**: métodos de lectura llamados `getNombreDelAtributo()`. Permiten acceder a los atributos `private` de forma controlada.
- **Setters**: métodos de escritura llamados `setNombreDelAtributo(...)`. Son la puerta donde se pone la validación, para que el objeto nunca quede en un estado inválido.

```java
public class Producto
{
    private String nombre;
    private double precio;
    private int stock;

    // Constructor con parámetros
    public Producto(String nombre, double precio, int stock)
    {
        this.nombre = nombre;
        this.precio = precio;
        this.stock = stock;
    }

    // Sobrecarga: el mismo nombre con otra firma
    public Producto()
    {
        this("Sin nombre", 0.0, 0);
    }

    // Getters
    public String getNombre() { return this.nombre; }
    public double getPrecio() { return this.precio; }
    public int getStock() { return this.stock; }

    // Setter con validación: el precio nunca baja de cero
    public void setPrecio(double nuevoPrecio)
    {
        if (nuevoPrecio >= 0)
        {
            this.precio = nuevoPrecio;
        }
    }

    public void reponer(int cantidad)
    {
        setStock(this.stock + cantidad);
    }

    private void setStock(int nuevoStock)
    {
        if (nuevoStock >= 0)
        {
            this.stock = nuevoStock;
        }
    }
}
```

> ⚠️ **Advertencia:** los IDE generan getters y setters para todos los atributos con un clic, pero un setter para todo es casi tan abierto como un atributo `public`. Antes de crear uno, pregúntate si de verdad se necesita modificar ese dato desde fuera.

📌 **Ejemplo real:** en el panel de administración de Amazon, el precio de un producto no se cambia escribiéndolo a mano en cualquier sitio: pasa por un método que valida el valor antes de guardarlo. Eso es exactamente lo que hace el `setPrecio` de arriba.

## 2.3. Los cuatro pilares de la POO

Los cuatro principios que ya conoces se implementan en Java con palabras clave distintas, pero resuelven los mismos problemas de siempre.

```mermaid
graph TD
    POO[Programación orientada a objetos] --> E[Encapsulamiento]
    POO --> H[Herencia]
    POO --> P[Polimorfismo]
    POO --> A[Abstracción]
    E -->|Ocultar datos| EC["private + getters y setters"]
    H -->|Reutilizar código| HC["extends"]
    P -->|Muchas formas| PC["@Override"]
    A -->|Mostrar lo esencial| AC["abstract + interfaces"]
    style POO fill:#2196F3,color:#fff
    style E fill:#4CAF50,color:#fff
    style H fill:#4CAF50,color:#fff
    style P fill:#4CAF50,color:#fff
    style A fill:#4CAF50,color:#fff
    style EC fill:#607D8B,color:#fff
    style HC fill:#607D8B,color:#fff
    style PC fill:#607D8B,color:#fff
    style AC fill:#607D8B,color:#fff
```

### 2.3.1. Encapsulamiento

Es agrupar datos y métodos en una sola unidad ocultando la implementación. Los modificadores de acceso son los mismos que en C#: `public`, `protected` y `private`; a ellos se añade que una clase sin modificador es visible solo dentro de su paquete.

```java
public class CuentaBancaria
{
    private double saldo;   // Privado: no se toca desde fuera

    public CuentaBancaria(double saldoInicial)
    {
        this.saldo = saldoInicial;
    }

    public double getSaldo()
    {
        return this.saldo;
    }

    // La única puerta de entrada, con su validación
    public void depositar(double monto)
    {
        if (monto > 0)
        {
            this.saldo += monto;
        }
    }
}
```

Desde fuera no puedes sumar al saldo directamente: tienes que pasar por `depositar()`, que comprueba que el monto tiene sentido.

### 2.3.2. Herencia

Una clase hija hereda atributos y métodos de su superclase con `extends`. En Java solo hay herencia simple: una clase puede extender de una sola superclase, aunque implemente todas las interfaces que quiera.

```java
public class Producto
{
    protected String nombre;

    public void mostrar()
    {
        System.out.println("Producto: " + nombre);
    }
}

// La subclase hereda todo lo de Producto
public class ProductoDigital extends Producto
{
    private double tamanoMb;

    public ProductoDigital(String nombre, double tamanoMb)
    {
        this.nombre = nombre;
        this.tamanoMb = tamanoMb;
    }

    public void descargar()
    {
        System.out.println("Descargando " + nombre + " (" + tamanoMb + " MB)");
    }
}
```

### 2.3.3. Polimorfismo

Permite tratar objetos de distintas clases como si fueran de una superclase común. La sobrescritura se marca con `@Override`, y la sobrecarga sigue funcionando igual que en C#: mismo nombre, firma distinta.

```java
public class Notificacion
{
    public void enviar(String destino)
    {
        System.out.println("Enviando a " + destino);
    }
}

public class NotificacionEmail extends Notificacion
{
    @Override
    public void enviar(String destino)
    {
        System.out.println("Email para " + destino);
    }
}

public class NotificacionSms extends Notificacion
{
    @Override
    public void enviar(String destino)
    {
        System.out.println("SMS para " + destino);
    }
}

// Uso polimórfico
Notificacion aviso = new NotificacionEmail();
aviso.enviar("ana@correo.es");   // Email para ana@correo.es

aviso = new NotificacionSms();
aviso.enviar("600123123");       // SMS para 600123123
```

> 💡 **Consejo:** `@Override` no es decorativo: si te equivocas en el nombre o en los parámetros, el compilador se queja. En C# el `override` hace la misma comprobación; la anotación es la versión Java de ese control.

### 2.3.4. Abstracción

Mostrar solo lo esencial y ocultar la implementación. Se consigue con clases abstractas e interfaces, que son el tema que viene a continuación.

## 2.4. Interfaces y clases abstractas

Ambos mecanismos sirven para definir contratos, pero responden a preguntas distintas. La clase abstracta es para cuando hay estado o código común que compartir; la interfaz es para cuando solo hay comportamiento que prometer.

```java
// Clase abstracta: puede guardar estado y traer métodos ya hechos
public abstract class Figura
{
    protected String nombre;

    public Figura(String nombre)
    {
        this.nombre = nombre;
    }

    // Método que toda figura cumplirá
    public abstract double calcularArea();

    // Método concreto que comparten todas
    public void mostrar()
    {
        System.out.println(nombre + ": " + calcularArea());
    }
}

public class Circulo extends Figura
{
    private double radio;

    public Circulo(double radio)
    {
        super("Círculo");
        this.radio = radio;
    }

    @Override
    public double calcularArea()
    {
        return Math.PI * radio * radio;
    }
}

// Interfaz: solo el contrato, sin estado ni constructor
public interface Volador
{
    void despegar();
    void aterrizar();

    // Método default desde Java 8: se puede ampliar sin romper a nadie
    default void mantenimiento()
    {
        System.out.println("Revisión general de " + getClass().getSimpleName());
    }
}

public class Avion implements Volador
{
    @Override
    public void despegar() { System.out.println("El avión despega"); }

    @Override
    public void aterrizar() { System.out.println("El avión aterriza"); }
}
```

La comparativa entre ambos, que es lo que de verdad conviene retener:

| Aspecto | Clase abstracta | Interfaz |
|---------|-----------------|----------|
| **Herencia** | Simple, con `extends` | Múltiple, con `implements` |
| **Métodos** | Abstractos y concretos | Abstractos, `default` y `static` |
| **Atributos** | Cualquier visibilidad | Solo constantes `public static final` |
| **Constructor** | Sí tiene | No tiene |
| **Cuándo usarla** | Cuando hay estado o código común | Cuando solo hay comportamiento que prometer |

> 📝 **Nota:** desde Java 8 las interfaces pueden llevar métodos `default` con implementación propia, y desde Java 9 también métodos `privados` de apoyo. Eso acerca las interfaces a las clases abstractas, pero el estado sigue sin estar permitido.

## 2.5. Clases sealed

Las clases `sealed`, disponibles desde Java 17, controlan quién puede heredar de ellas. Se declara la clase, se enumera con `permits` quién tiene permiso, y las hijas se marcan `final`, `sealed` o `non-sealed`.

```java
public sealed class Forma permits Circulo, Cuadrado
{
    public abstract double calcularArea();
}

public final class Circulo extends Forma
{
    private final double radio;

    public Circulo(double radio) { this.radio = radio; }

    @Override
    public double calcularArea() { return Math.PI * radio * radio; }
}

public final class Cuadrado extends Forma
{
    private final double lado;

    public Cuadrado(double lado) { this.lado = lado; }

    @Override
    public double calcularArea() { return lado * lado; }
}

// Esta línea no compila: Triangulo no está en el permits
// public class Triangulo extends Forma { }
```

📌 **Ejemplo real:** el ecosistema de Spring usa `sealed` por todos lados en sus tipos de configuración, para que el compilador sepa qué ramas existen y pueda avisarte si te falta una en un `switch`. Es el mismo espíritu que los `sealed` de C#, llegado a Java en la versión 17.

## 2.6. Records: las clases de datos de Java

Desde Java 16 existe el `record`, la contraparte exacta de los records de C#: inmutables, con constructor, métodos de acceso, `equals`, `hashCode` y `toString` generados por el compilador.

```java
// La misma clase de datos en las dos versiones de Java

// Clase tradicional: mucho código repetido
public class ProductoClasico
{
    private final String nombre;
    private final double precio;

    public ProductoClasico(String nombre, double precio)
    {
        this.nombre = nombre;
        this.precio = precio;
    }

    public String getNombre() { return nombre; }
    public double getPrecio() { return precio; }
    // y además equals, hashCode y toString...
}

// Record: el compilador lo escribe todo
public record Producto(String nombre, double precio)
{
    // Se añade validación si hace falta, en el compact constructor
    public Producto
    {
        if (precio < 0)
        {
            throw new IllegalArgumentException("El precio no puede ser negativo");
        }
    }
}

// Uso
Producto altavoz = new Producto("Altavoz Mini", 49.99);
System.out.println(altavoz.nombre());   // Accesor por nombre, sin get delante
System.out.println(altavoz);            // toString generado
```

Hay cuatro diferencias con las clases de datos de C# que conviene tener claras:

- **Los accessors no llevan `get`**: se llama `altavoz.nombre()`, no `altavoz.getNombre()`.
- **No se pueden mutar**: si necesitas cambiar un campo, se crea un record nuevo con `with`... en Java no existe `with`, así que se crea una instancia nueva a mano.
- **No pueden extender clases**: sí pueden implementar interfaces, igual que en C#.
- **Son ideales para DTO**: transportar datos de una capa a otra, que es exactamente para lo que se usan en los servicios del punto 13.

> ⚠️ **Advertencia:** un `record` es inmutable por definición. Meter un `List` dentro de un record no lo hace inmutable del todo: la lista se puede modificar desde fuera. Para eso se devuelve una copia con `List.copyOf(...)` en el compact constructor.

## 2.7. Buenas prácticas

- **Encapsula de verdad**: atributos `private` y setters solo donde la validación aporte algo.
- **Sobrecarga con cuidado**: si dos constructores se confunden en la llamada, el compilador elige mal y tú no te enteras.
- **`@Override` siempre**: obliga al compilador a comprobar que sobrescribes lo que crees que sobrescribes.
- **Clase abstracta para el estado, interfaz para el contrato**: si la duda persiste, mira si necesitas guardar un atributo.
- **`record` para los datos, clase para la lógica**: cuando un tipo solo transporta información, un record ahorra decenas de líneas.
- **`sealed` en las jerarquías cerradas**: si sabes de antemano qué subclases existen, díselo al compilador.

## 2.8. Reto: el modelo de Funkos con POO y records

### 2.8.1. Contexto

El repositorio de tu práctica ya tiene el `record` de Funko funcionando, pero el equipo quiere separar responsabilidades: el modelo se queda como record, y la lógica de negocio pasa a una clase con sus constructores, sus getters y sus validaciones. Además, el catálogo tiene dos tipos de figura con comportamiento común: las físicas y las digitales, que se envían de forma distinta.

### 2.8.2. Modelo de datos

El modelo actual es el record que creaste en el punto anterior, con los siete campos de siempre.

```java
public record Funko(
    int Id,
    String Nombre,
    String Categoria,
    int Anio,
    double PrecioReferencia,
    boolean Activo,
    boolean EsNovedad
) { }
```

Para la lógica de negocio se añade una clase con validación, que es donde va el `set` con control:

```java
public class Carrito
{
    private final List<Funko> figuras = new ArrayList<>();
    private double total;

    public Carrito()
    {
        this.total = 0.0;
    }

    public void anadir(Funko funko)
    {
        if (funko == null)
        {
            throw new IllegalArgumentException("La figura no puede ser nula");
        }
        this.figuras.add(funko);
        this.total += funko.PrecioReferencia();
    }

    public double getTotal()
    {
        return this.total;
    }

    public int getCantidad()
    {
        return this.figuras.size();
    }
}
```

### 2.8.3. Almacenamiento

El repositorio sigue en memoria, pero ahora guarda `Funko` y expone un método que filtra por categoría. La base de datos llega en la segunda mitad de la unidad; aquí lo que importa es que el modelo aguante el diseño.

```java
public class RepositorioFunkos
{
    private final List<Funko> funkos = new ArrayList<>();

    public void anadir(Funko funko)
    {
        funkos.add(funko);
    }

    public List<Funko> porCategoria(String categoria)
    {
        return funkos.stream()
                     .filter(f -> f.Categoria().equalsIgnoreCase(categoria))
                     .toList();
    }
}
```

### 2.8.4. Retos

1. **En papel primero:** dibuja en una hoja la jerarquía `Forma` con sus dos hijas y la interfaz `Volador`, y anota qué línea de cada clase va en el `permits`
2. Crea el `record` de `Funko` tal como está en el apartado 2.8.2 y comprila con `.\gradlew.bat build`
3. Crea la clase `Carrito` con su atributo `total`, su constructor y su método `anadir` con la validación de nulos
4. Crea una interfaz `Enviable` con un método `enviar(String destino)` y haz que las figuras físicas y las digitales la implementen de forma distinta: una imprime dirección de reparto y la otra imprime correo electrónico
5. Escribe una clase `Main` que añada tres figuras al carrito, compruebe con `getTotal()` que la suma es correcta e imprima el resultado
6. Ejecuta con `.\gradlew.bat run` y comprueba en la consola que el total cuadra; después intenta añadir una figura nula y comprueba que salta la excepción con su mensaje

**Puntos extra:**

- Añade al `record` de `Funko` un compact constructor que rechace un `Anio` menor que 1970
- Declara `Forma` como `sealed` y comprueba que el compilador rechaza una tercera hija que no esté en `permits`

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Clase y objeto** | La plantilla y la instancia; atributos `private` y métodos públicos |
| **Constructores** | Inicializan el objeto; la sobrecarga admite varias firmas |
| **Cuatro pilares** | Encapsulamiento, herencia, polimorfismo y abstracción |
| **Interfaz vs abstracta** | Contrato sin estado frente a contrato con estado y código común |
| **`sealed`** | Cierra la jerarquía con `permits` y obliga a listar las hijas |
| **`record`** | Clase de datos inmutables generada por el compilador |
| **Fórmula de elección** | Si guarda estado, clase; si solo promete, interfaz; si solo transporta, record |

**¿Qué viene después?**

En el siguiente punto bajamos al disco: leer y escribir ficheros de texto con la API de ficheros de Java, los recursos con `try-with-resources` y los formatos de intercambio como CSV y JSON.
