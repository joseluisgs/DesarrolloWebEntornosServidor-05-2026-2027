- [4. Ficheros y formatos de intercambio](#4-ficheros-y-formatos-de-intercambio)
  - [4.1. La API de ficheros de Java](#41-la-api-de-ficheros-de-java)
    - [4.1.1. Rutas y ficheros](#411-rutas-y-ficheros)
    - [4.1.2. Recursos con try-with-resources](#412-recursos-con-try-with-resources)
  - [4.2. Rutas del proyecto](#42-rutas-del-proyecto)
  - [4.3. CSV: datos tabulares](#43-csv-datos-tabulares)
    - [4.3.1. Leer un CSV](#431-leer-un-csv)
    - [4.3.2. Escribir un CSV](#432-escribir-un-csv)
  - [4.4. JSON: el formato por defecto de la web](#44-json-el-formato-por-defecto-de-la-web)
    - [4.4.1. Jackson en el proyecto](#441-jackson-en-el-proyecto)
    - [4.4.2. Leer JSON](#442-leer-json)
    - [4.4.3. Escribir JSON](#443-escribir-json)
  - [4.5. XML y otros formatos](#45-xml-y-otros-formatos)
  - [4.6. Buenas prácticas](#46-buenas-prácticas)
  - [4.7. Reto: importa y exporta tu catálogo de Funkos](#47-reto-importa-y-exporta-tu-catálogo-de-funkos)
    - [4.7.1. Contexto](#471-contexto)
    - [4.7.2. Modelo de datos](#472-modelo-de-datos)
    - [4.7.3. Almacenamiento](#473-almacenamiento)
    - [4.7.4. Retos](#474-retos)



# 4. Ficheros y formatos de intercambio

> 💡 **Punto de partida:** Abres la carpeta de tu práctica y ves tres ficheros: un `.txt` con notas sueltas, un `.csv` con el inventario que te pasó el profesor y un `.json` con los datos de ejemplo de la API. Los tres son texto plano, y los tres se leen con el mismo lenguaje de siempre: abrir, leer línea a línea y cerrar. En este punto aprendes a hacerlo en Java y a pasar de un formato a otro sin romper nada.

En este punto aprenderás a leer y escribir ficheros con la API de ficheros de Java, a cerrar recursos sin olvidarte de ellos con `try-with-resources`, a parsear un CSV a mano y a usar Jackson para convertir objetos en JSON y viceversa.

**Objetivos de aprendizaje:**

- Leer y escribir ficheros de texto con `Path` y `Files`
- Usar `try-with-resources` para cerrar recursos automáticamente
- Resolver las rutas relativas y absolutas del proyecto
- Convertir un CSV en una lista de objetos con Streams
- Serializar y deserializar objetos con Jackson
- Conocer el papel del XML y de otros formatos de intercambio

📌 **Ejemplo real:** Spotify te deja exportar tu biblioteca de canciones en un CSV con el botón de "Descargar datos". Ese fichero es exactamente el mismo que vas a leer y escribir en este punto, con la misma estructura de filas y columnas.

## 4.1. La API de ficheros de Java

La clase `File` de las primeras versiones de Java quedó obsoleta en la práctica: desde Java 7 se usa la API de ficheros de `java.nio.file`, que trabaja con rutas tipadas (`Path`) y métodos estáticos (`Files`).

### 4.1.1. Rutas y ficheros

`Path` representa una ruta y `Files` tiene los métodos para operar con ella. Leer un fichero entero y escribirlo de vuelta es una línea en cada caso:

```java
import java.nio.file.Files;
import java.nio.file.Path;

// Leer todo el fichero como una cadena
String contenido = Files.readString(Path.of("data/notas.txt"));

// Escribir una cadena entera, sobrescribiendo lo que hubiera
Files.writeString(Path.of("data/salida.txt"), "Primera línea\nSegunda línea");

// Escribir varias líneas a la vez
List<String> lineas = List.of("Primera línea", "Segunda línea", "Tercera línea");
Files.write(Path.of("data/salida.txt"), lineas);
```

Cuando el fichero es grande y no quieres cargarlo entero, se trabaja línea a línea con `Files.lines`, que devuelve un `Stream`:

```java
Path ruta = Path.of("data/notas.txt");

try (Stream<String> lineas = Files.lines(ruta)) {
    lineas.filter(l -> !l.isBlank())
          .forEach(System.out::println);
} catch (IOException e) {
    System.err.println("No se pudo leer el fichero: " + e.getMessage());
}
```

> 📝 **Nota:** `Files.lines` devuelve un flujo que hay que cerrar, igual que un `BufferedReader`. Por eso va dentro de un `try-with-resources`, que es el tema que viene ahora.

### 4.1.2. Recursos con try-with-resources

Un recurso es cualquier cosa que se abre y hay que cerrar: un fichero, una conexión de red, un stream. Java ofrece el mismo `try-with-resources` que C#, con la única diferencia de que el recurso debe implementar `AutoCloseable`.

```java
// El recurso se declara entre paréntesis: se cierra solo al salir del try
try (BufferedReader lector = Files.newBufferedReader(Path.of("data/notas.txt"))) {
    String linea;
    while ((linea = lector.readLine()) != null) {
        System.out.println(linea);
    }
} catch (IOException e) {
    System.err.println("Error de lectura: " + e.getMessage());
}
```

Las dos reglas de oro son las de siempre:

- **Todo lo que se abre, se cierra**: si olvidas el `try-with-resources`, el fichero queda abierto hasta que el recolector de basura se acuerde, que puede ser nunca.
- **`IOException` es comprobada**: el compilador exige que la captures o que la declares con `throws` en la firma del método. Es una diferencia con C#, que no lo hace.

📌 **Ejemplo real:** cuando descargas un fichero grande desde el navegador y ves la barra de progreso, el programa va escribiendo por trozos y cerrando el stream al terminar. Si no lo cerrara, el fichero quedaría incompleto.

## 4.2. Rutas del proyecto

La ruta que escribes a mano es relativa: se resuelve desde el directorio de trabajo del proceso, que no siempre es donde está el fichero `.java`.

- **Ruta relativa**: `Path.of("data/notas.txt")` busca `data/notas.txt` dentro del directorio de trabajo.
- **Ruta absoluta**: `Path.of("C:/usuarios/ana/data/notas.txt")` no depende de dónde estés ejecutando.
- **Directorio de trabajo**: `System.getProperty("user.dir")` te dice dónde está la raíz del proceso en ese momento.

```java
// Ver dónde se está ejecutando el programa
System.out.println("Directorio de trabajo: " + System.getProperty("user.dir"));

// Componer rutas sin concatenar cadenas a mano
Path base = Path.of(System.getProperty("user.dir"), "data");
Path fichero = base.resolve("notas.txt");
System.out.println("Fichero completo: " + fichero.toAbsolutePath());
```

> ⚠️ **Advertencia:** el directorio de trabajo de `gradlew run` es la raíz del proyecto, el de Rider puede ser la carpeta del módulo y el de un contenedor Docker es otra distinta. Antes de programar una ruta, mira `user.dir` y confirma dónde cae.

## 4.3. CSV: datos tabulares

Un CSV es un texto donde cada línea es una fila y cada campo está separado por una coma. Se abre en cualquier editor y en cualquier hoja de cálculo, por eso es el formato preferido para volcados de datos.

```csv
id,nombre,categoria,anio,precio
1,Spider-Man,Marvel,2023,24.99
2,Batman,DC,2022,19.99
3,Leo,Funko Original,2024,15.5
```

### 4.3.1. Leer un CSV

La idea es siempre la misma: leer línea a línea, separar cada línea por el delimitador y convertir cada trozo en el tipo que necesites. Con los Streams, el recorrido se lee de arriba abajo.

```java
public record Funko(int Id, String Nombre, String Categoria, int Anio, double Precio) { }

Path ruta = Path.of("data/funkos.csv");

try (Stream<String> lineas = Files.lines(ruta)) {
    List<Funko> funkos = lineas.skip(1)                                    // la cabecera no es un registro
                               .filter(l -> !l.isBlank())
                               .map(l -> l.split(","))
                               .map(v -> new Funko(
                                       Integer.parseInt(v[0].trim()),
                                       v[1].trim(),
                                       v[2].trim(),
                                       Integer.parseInt(v[3].trim()),
                                       Double.parseDouble(v[4].trim())))
                               .toList();

    funkos.forEach(System.out::println);
} catch (IOException e) {
    System.err.println("No se pudo leer el CSV: " + e.getMessage());
}
```

> ⚠️ **Advertencia:** el `split(",")` se rompe si un valor contiene comas o saltos de línea, por ejemplo un nombre con "Marvel, 2023". En un ejercicio de clase basta con evitar esas comas en los datos; en producción se usa una biblioteca de CSV como OpenCSV o Super CSV.

### 4.3.2. Escribir un CSV

La escritura es el proceso inverso: un `StringBuilder` por fila, unión de campos con comas y una línea por fichero.

```java
Path salida = Path.of("data/funkos-copia.csv");

StringBuilder sb = new StringBuilder("id,nombre,categoria,anio,precio\n");
funkos.forEach(f -> sb.append(f.Id()).append(',')
                      .append(f.Nombre()).append(',')
                      .append(f.Categoria()).append(',')
                      .append(f.Anio()).append(',')
                      .append(f.Precio()).append('\n'));

Files.writeString(salida, sb.toString());
```

## 4.4. JSON: el formato por defecto de la web

JSON es el lenguaje en el que hablan las APIs modernas: texto legible para personas y máquinas, con objetos entre llaves y pares clave-valor.

```json
[
  { "id": 1, "nombre": "Spider-Man", "categoria": "Marvel", "anio": 2023, "precio": 24.99 },
  { "id": 2, "nombre": "Batman", "categoria": "DC", "anio": 2022, "precio": 19.99 }
]
```

### 4.4.1. Jackson en el proyecto

Jackson es la biblioteca de JSON del mundo Java, y Spring Boot la trae ya incluida en cualquier proyecto web. Si el ejemplo es de consola, se añade a `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.fasterxml.jackson.core:jackson-databind:2.18.2")
}
```

La pieza central es `ObjectMapper`, una fábrica que convierte entre objetos y JSON en los dos sentidos.

### 4.4.2. Leer JSON

Leer consiste en decirle a `ObjectMapper` qué tipo de objeto espera encontrar. Si es una lista, el tipo completo se pasa en un `TypeReference` para que los genéricos no se pierdan en la traducción.

```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;

ObjectMapper mapper = new ObjectMapper();
String json = Files.readString(Path.of("data/funkos.json"));

// Un objeto suelto
Funko funko = mapper.readValue(json, Funko.class);

// Una lista: el tipo completo se pasa en un TypeReference
List<Funko> funkos = mapper.readValue(json, new TypeReference<List<Funko>>() { });

funkos.forEach(System.out::println);
```

> 📝 **Nota:** los `record` de Java se leen y escriben con Jackson sin configuración extra desde la versión 2.12. Los atributos deben llamarse igual en el objeto y en el JSON; si no coincide, se usa `@JsonProperty("otroNombre")` sobre el campo.

### 4.4.3. Escribir JSON

La escritura ofrece tres destinos: una cadena en memoria, una cadena con sangría legible o el fichero directamente. Elige según dónde vaya a acabar el JSON.

```java
// JSON compacto en una cadena
String salida = mapper.writeValueAsString(funkos);

// JSON legible, con sangría
String bonito = mapper.writerWithDefaultPrettyPrinter().writeValueAsString(funkos);

// Directamente al fichero
mapper.writerWithDefaultPrettyPrinter().writeValue(Path.of("data/funkos-copia.json"), funkos);
```

📌 **Ejemplo real:** cuando pides tus datos a Instagram, te llega un ZIP con un `json` enorme dentro. Ese fichero es el resultado de llamar a un `writeValue` sobre toda la base de datos de tu cuenta.

## 4.5. XML y otros formatos

XML fue el formato de intercambio dominante durante años y sigue vivo en configuraciones y en webs antiguas. La estructura es similar a la de HTML, con etiquetas anidadas y un esquema opcional que valida la forma.

```xml
<funkos>
  <funko id="1">
    <nombre>Spider-Man</nombre>
    <categoria>Marvel</categoria>
  </funko>
</funkos>
```

En Java se lee con JAXB o con parsers de SAX y DOM, pero en proyectos nuevos el XML solo aparece donde lo exige el entorno: configuraciones de Maven, respuestas de servicios antiguos o firmas digitales. El resto del tiempo, JSON manda.

| Formato | Estructura | Uso habitual |
|---------|-----------|--------------|
| **CSV** | Filas y columnas separadas por comas | Volcados, hojas de cálculo, informes |
| **JSON** | Objetos y arrays anidados | APIs, configuraciones, almacenamiento ligero |
| **XML** | Etiquetas anidadas con esquema | Configuraciones antiguas, documentos firmados |
| **TXT** | Texto libre, sin estructura | Notas, logs, ficheros de texto plano |

## 4.6. Buenas prácticas

- **Cierra siempre los recursos**: `try-with-resources` en cada fichero, stream o conexión que abras.
- **No pierdas las excepciones**: `catch (IOException)` con un `System.err.println` o con una excepción propia; nunca un catch vacío.
- **`Path` en vez de cadenas**: componer rutas con `resolve` evita las barras invertidas de Windows y los fallos en Linux.
- **El CSV se valida al leer**: si una línea no tiene el número de columnas esperado, se salta y se anota, no se intenta parsear a ciegas.
- **Jackson para JSON, sin manuales**: no escribas un parser a mano; la biblioteca ya resuelve los casos raros, incluidos los acentos y los emojis.
- **Mira `user.dir` antes de programar una ruta**: la mayoría de los errores de ficheros en clase son rutas que caen en otro sitio.

## 4.7. Reto: importa y exporta tu catálogo de Funkos

### 4.7.1. Contexto

El proveedor de tu tienda te pasa el catálogo completo en un CSV, y el equipo te pide que lo cargues en el repositorio, lo consultes con Streams y lo devuelvas en JSON para que la web lo consuma. Todo con el mismo modelo que ya tienes, sin base de datos todavía.

### 4.7.2. Modelo de datos

El modelo es el record de siempre, con los cinco campos que aparecen en el CSV del proveedor.

```java
public record Funko(int Id, String Nombre, String Categoria, int Anio, double Precio) { }
```

### 4.7.3. Almacenamiento

El repositorio ya no vive solo en memoria: carga desde un CSV al arrancar y guarda en JSON cuando se le pide.

```java
public class RepositorioFunkos
{
    private final List<Funko> funkos = new ArrayList<>();
    private final ObjectMapper mapper = new ObjectMapper();

    public void cargarDesdeCsv(Path ruta) throws IOException
    {
        try (Stream<String> lineas = Files.lines(ruta))
        {
            funkos.clear();
            funkos.addAll(lineas.skip(1)
                                .filter(l -> !l.isBlank())
                                .map(l -> l.split(","))
                                .map(v -> new Funko(
                                        Integer.parseInt(v[0].trim()),
                                        v[1].trim(),
                                        v[2].trim(),
                                        Integer.parseInt(v[3].trim()),
                                        Double.parseDouble(v[4].trim())))
                                .toList());
        }
    }

    public void guardarComoJson(Path ruta) throws IOException
    {
        mapper.writerWithDefaultPrettyPrinter().writeValue(ruta.toFile(), funkos);
    }

    public List<Funko> porCategoria(String categoria)
    {
        return funkos.stream()
                     .filter(f -> f.Categoria().equalsIgnoreCase(categoria))
                     .toList();
    }
}
```

### 4.7.4. Retos

1. **En papel primero:** dibuja en una hoja el recorrido de un dato desde el CSV del proveedor hasta el JSON de salida, y anota en qué punto se convierte de cadena a objeto y de objeto a cadena
2. Crea el fichero `data/funkos.csv` con la cabecera y cinco filas de datos de ejemplo
3. Implementa el repositorio del apartado 4.7.3 con su `cargarDesdeCsv` y su `guardarComoJson`
4. Escribe un `Main` que cargue el CSV, imprima el total de figuras y las agrupe por categoría con un `Collectors.groupingBy`
5. Añade al `Main` el volcado a `data/funkos-copia.json` y comprueba en el explorador que el fichero tiene sangría y los cinco registros
6. Ejecuta con `.\\gradlew.bat run` y verifica que no sale ninguna excepción de fichero en la consola

**Puntos extra:**

- Cambia el `split(",")` por un `split(";",`) y comprueba que el CSV del proveedor se lee igual con el otro delimitador
- Añade un control de líneas mal formadas: si una fila no tiene cinco campos, se salta y se imprime un aviso por consola
- Lee el JSON recién escrito con `mapper.readValue` y comprueba que la lista vuelve a estar completa

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **`Path` y `Files`** | La API moderna de ficheros, con métodos estáticos |
| **`try-with-resources`** | Cierra el recurso solo al salir del bloque |
| **CSV** | Texto tabular, se parsea con `split` y Streams |
| **JSON** | El formato de las APIs, con `ObjectMapper` de Jackson |
| **`user.dir`** | El directorio de trabajo decide dónde cae tu ruta |
| **Excepciones comprobadas** | `IOException` se captura o se declara con `throws` |

**¿Qué viene después?**

En el siguiente punto recorremos los Streams con calma: todas sus operaciones intermedias y terminales, la pereza por defecto y la comparativa directa con SQL y con LINQ.
