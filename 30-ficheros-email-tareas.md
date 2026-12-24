- [30. Almacenamiento de ficheros, email y tareas programadas](#30-almacenamiento-de-ficheros-email-y-tareas-programadas)
  - [30.1. Subir ficheros con MultipartFile](#301-subir-ficheros-con-multipartfile)
  - [30.2. El servicio de almacenamiento](#302-el-servicio-de-almacenamiento)
  - [30.3. Enviar email con JavaMailSender](#303-enviar-email-con-javamailsender)
  - [30.4. Desarrollo con Mailtrap y producción con Gmail](#304-desarrollo-con-mailtrap-y-producción-con-gmail)
  - [30.5. Emails sin frenar la respuesta](#305-emails-sin-frenar-la-respuesta)
  - [30.6. Tareas programadas con @Scheduled](#306-tareas-programadas-con-scheduled)
  - [30.7. Expresiones cron](#307-expresiones-cron)
  - [30.8. Buenas prácticas](#308-buenas-prácticas)
  - [30.9. Reto: ficheros, avisos y tareas de FunkoApp](#309-reto-ficheros-avisos-y-tareas-de-funkoapp)
    - [30.9.1. Contexto](#3091-contexto)
    - [30.9.2. Modelo de datos](#3092-modelo-de-datos)
    - [30.9.3. Almacenamiento](#3093-almacenamiento)
    - [30.9.4. Retos](#3094-retos)



# 30. Almacenamiento de ficheros, email y tareas programadas

> 💡 **Punto de partida:** subes la foto de perfil de una aplicación y aparece al instante; te registras y llega un correo de bienvenida; y cada madrugada, un informe se genera solo. Tres capacidades que un servicio necesita sin que nadie las pida a cada momento: guardar ficheros, enviar correos y ejecutar trabajos solos. En este punto montas las tres.

En este punto aprenderás a recibir ficheros con `MultipartFile` y guardarlos, a enviar correos con `JavaMailSender` en desarrollo y en producción, a no bloquear la respuesta mientras se envía un correo, y a programar tareas con `@Scheduled` y expresiones cron.

**Objetivos de aprendizaje:**

- Recibir y almacenar ficheros subidos con `MultipartFile`
- Configurar el servicio de almacenamiento con su ruta
- Enviar correos simples y en HTML con `JavaMailSender`
- Separar el entorno de desarrollo (Mailtrap) del de producción
- Enviar correos sin frenar la respuesta al usuario
- Programar tareas con `@EnableScheduling` y `@Scheduled`
- Escribir expresiones cron para horarios concretos

📌 **Ejemplo real:** cada vez que reservas un vuelo, la aplicación guarda la reserva en un fichero de respaldo, te envía la confirmación por correo y programa el recordatorio 24 horas antes del vuelo. Tres tareas distintas, ninguna pedida por ti.

## 30.1. Subir ficheros con MultipartFile

La subida de ficheros llega en un cuerpo `multipart/form-data`, y Spring la convierte en un objeto `MultipartFile`:

```java
import org.springframework.web.multipart.MultipartFile;

@PostMapping(value = "", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
public ResponseEntity<Map<String, Object>> subir(@RequestPart("file") MultipartFile file)
{
    if (file.isEmpty())
    {
        throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "No se puede subir un fichero vacío");
    }

    String nombre = almacenamiento.guardar(file);
    return ResponseEntity.status(201).body(Map.of("url", almacenamiento.urlDe(nombre)));
}
```

- **`consumes = MULTIPART_FORM_DATA`** declara el tipo de cuerpo que acepta la ruta.
- **`@RequestPart("file")`** recoge la parte del fichero; el nombre `"file"` es el del formulario.
- **`MultipartFile`** ofrece `getOriginalFilename()`, `getBytes()`, `transferTo(...)` y `isEmpty()`.

> 📝 **Nota:** el tamaño máximo se fija en configuración con `spring.servlet.multipart.max-file-size=10MB`; por encima, Spring responde `413` sin llegar a tu código.

## 30.2. El servicio de almacenamiento

La lógica de guardar vive en un servicio con su interfaz, con la ruta configurable:

```properties
# application.properties
upload.root-location=uploads
```

```java
@Service
public class AlmacenamientoFicheros implements StorageService
{
    private static final org.slf4j.Logger log =
            org.slf4j.LoggerFactory.getLogger(AlmacenamientoFicheros.class);

    private final Path raiz;

    public AlmacenamientoFicheros(@Value("${upload.root-location}") String ruta) throws IOException
    {
        this.raiz = Paths.get(ruta);
        Files.createDirectories(raiz);   // si no existe, se crea al arrancar
    }

    public String guardar(MultipartFile fichero) throws IOException
    {
        String nombre = System.currentTimeMillis() + "-" +
                Paths.get(fichero.getOriginalFilename()).getFileName();
        fichero.transferTo(raiz.resolve(nombre));
        log.info("Fichero guardado: {}", nombre);
        return nombre;
    }

    public Resource cargar(String nombre) throws MalformedURLException
    {
        Path fichero = raiz.resolve(nombre);
        if (!Files.exists(fichero) || !Files.isReadable(fichero))
        {
            throw new StorageNotFoundException("No se puede leer: " + nombre);
        }
        return new UrlResource(fichero.toUri());
    }

    public String urlDe(String nombre)
    {
        return MvcUriComponentsBuilder
                .fromMethodName(ProductosController.class, "verFichero", nombre, null)
                .build().toUriString();
    }
}
```

Y el controlador que lo sirve al cliente:

```java
@GetMapping("/{nombre:.+}")
public ResponseEntity<Resource> verFichero(@PathVariable String nombre, HttpServletRequest peticion)
{
    Resource fichero = almacenamiento.cargar(nombre);
    String tipo = peticion.getServletContext().getMimeType(fichero.getFile().getAbsolutePath());

    return ResponseEntity.ok()
            .contentType(MediaType.parseMediaType(tipo != null ? tipo : "application/octet-stream"))
            .body(fichero);
}
```

📌 **Ejemplo real:** cualquier red social guarda el avatar en un disco de objetos con nombre de fichero generado (timestamp + original), que es exactamente el patrón de `guardar`.

## 30.3. Enviar email con JavaMailSender

El starter de correo trae `JavaMailSender`, que Spring configura a partir de las propiedades `spring.mail.*`:

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-mail")
}
```

```java
@Service
public class EmailService
{
    private static final org.slf4j.Logger log =
            org.slf4j.LoggerFactory.getLogger(EmailService.class);

    private final JavaMailSender remitente;
    private final String origen;

    public EmailService(JavaMailSender remitente,
                        @Value("${app.mail.from:noreply@funkoapp.dev}") String origen)
    {
        this.remitente = remitente;
        this.origen = origen;
    }

    public void enviarSimple(String para, String asunto, String cuerpo)
    {
        SimpleMailMessage mensaje = new SimpleMailMessage();
        mensaje.setFrom(origen);
        mensaje.setTo(para);
        mensaje.setSubject(asunto);
        mensaje.setText(cuerpo);
        remitente.send(mensaje);
        log.info("Correo enviado a {}", para);
    }

    public void enviarHtml(String para, String asunto, String html) throws MessagingException
    {
        MimeMessage mensaje = remitente.createMimeMessage();
        MimeMessageHelper helper = new MimeMessageHelper(mensaje, true, "UTF-8");
        helper.setFrom(origen);
        helper.setTo(para);
        helper.setSubject(asunto);
        helper.setText(html, true);   // true: el cuerpo es HTML
        remitente.send(mensaje);
        log.info("Correo HTML enviado a {}", para);
    }
}
```

## 30.4. Desarrollo con Mailtrap y producción con Gmail

Los correos de desarrollo no deben salir de verdad: ahí entra Mailtrap, un buzón de pruebas que captura todo sin enviarlo. La separación se resuelve con perfiles, como en el punto 19:

```properties
# application-dev.properties
spring.mail.host=sandbox.smtp.mailtrap.io
spring.mail.port=2525
spring.mail.username=${MAIL_USERNAME:}
spring.mail.password=${MAIL_PASSWORD:}
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=false
app.mail.from=noreply@funkoapp.dev
logging.level.org.springframework.mail=DEBUG
```

```properties
# application-prod.properties
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=${MAIL_USERNAME:}
spring.mail.password=${MAIL_PASSWORD:}
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
app.mail.from=noreply@funkoapp.com
logging.level.org.springframework.mail=WARN
```

| Aspecto | Desarrollo (Mailtrap) | Producción |
|---------|----------------------|------------|
| **Host** | `sandbox.smtp.mailtrap.io` | `smtp.gmail.com` |
| **Puerto** | `2525` | `587` |
| **SSL/TLS** | No requerido | Requerido |
| **Registro** | `DEBUG` | `WARN` |
| **Correos reales** | No salen: van al buzón de pruebas | Se envían de verdad |

> ⚠️ **Advertencia:** las credenciales van por variable de entorno (`MAIL_USERNAME`, `MAIL_PASSWORD`), nunca en el repositorio. Un `.env` con credenciales subido a git es el incidente más común de los proyectos de clase.

## 30.5. Emails sin frenar la respuesta

El correo puede tardar (el servidor de destino puede no responder), y el usuario no debe esperarlo. La solución es mandarlo a un hilo aparte:

```java
private void enviarConfirmacionAsync(String email, String pedido)
{
    Thread hilo = new Thread(() ->
    {
        try
        {
            emailService.enviarHtml(email, "Pedido " + pedido,
                    "<h1>Tu pedido " + pedido + " está confirmado</h1>");
        }
        catch (Exception e)
        {
            // El pedido ya está guardado: el fallo del correo no lo revienta
            log.warn("No se pudo enviar el correo a {}: {}", email, e.getMessage());
        }
    });
    hilo.setName("correo-" + pedido);
    hilo.setDaemon(true);   // no impide que la aplicación se cierre
    hilo.start();
}
```

- **El hilo no propaga errores**: si el correo falla, el pedido sigue confirmado.
- **`setDaemon(true)`** evita que el hilo mantenga viva la aplicación al cerrar.
- **`@Async`** es la alternativa declarativa: anotas el método y un `@EnableAsync` en la configuración se ocupa de lanzarlo en un hilo del pool de la aplicación.

```java
@Configuration
@EnableAsync
public class ConfiguracionAsync { }
```

```java
@Async
public void enviarConfirmacion(String email, String pedido)
{
    // Este método se ejecuta en un hilo del pool, sin bloquear la llamada
}
```

La regla: el hilo a mano para control fino (nombre, política de errores); `@Async` para el caso normal, sin más código.

## 30.6. Tareas programadas con @Scheduled

Las tareas que se ejecutan solas se declaran con dos piezas: activar el planificador en la clase principal y marcar el método.

```java
import org.springframework.scheduling.annotation.EnableScheduling;
import org.springframework.scheduling.annotation.Scheduled;

@SpringBootApplication
@EnableScheduling   // activa el planificador de la aplicación
public class ProductosApplication
{
    public static void main(String[] args)
    {
        SpringApplication.run(ProductosApplication.class, args);
    }
}
```

```java
@Component
public class TareasProgramadas
{
    private static final org.slf4j.Logger log =
            org.slf4j.LoggerFactory.getLogger(TareasProgramadas.class);

    // Cada 10 segundos, sin importar cuándo terminó la anterior
    @Scheduled(fixedRate = 10000)
    public void latido()
    {
        log.info("Tarea recurrente: la aplicación sigue viva");
    }

    // Cada 10 segundos después de terminar la anterior
    @Scheduled(fixedDelay = 10000)
    public void sincronizar()
    {
        log.info("Sincronización completada, espero otros 10 segundos");
    }
}
```

La diferencia entre los dos atributos importa: `fixedRate` mide desde el inicio, `fixedDelay` espera a que termine. Para trabajos largos, `fixedDelay` evita que las ejecuciones se solapen.

## 30.7. Expresiones cron

Cuando la tarea tiene horario concreto (una vez al día, cada 15 minutos, los lunes a las ocho), se usa `cron` con seis campos: segundo, minuto, hora, día del mes, mes y día de la semana.

```java
// Todos los días a las 2:00 AM
@Scheduled(cron = "0 0 2 * * ?")
public void purgarTemporales()
{
    log.info("Purgando registros temporales");
}

// Cada 15 minutos
@Scheduled(cron = "0 */15 * * * ?")
public void refrescarCaché()
{
    log.info("Refrescando la caché");
}

// Lunes a viernes a las 8:00
@Scheduled(cron = "0 0 8 * * MON-FRI")
public void informeDiario()
{
    log.info("Generando el informe diario");
}
```

| Campo | Significado | Ejemplos |
|-------|-------------|----------|
| **Segundo** | 0-59 | `0`, `*/10` |
| **Minuto** | 0-59 | `0`, `*/15` |
| **Hora** | 0-23 | `8`, `0 2` |
| **Día del mes** | 1-31 o `?` | `1`, `?` |
| **Mes** | 1-12 o nombres | `*`, `JAN` |
| **Día de semana** | 1-7 o `MON-FRI` | `?`, `MON-FRI` |

> 📝 **Nota:** el `?` se usa en los dos últimos campos cuando el otro ya fija el día: no tiene sentido pedir "día 15 y además cualquier día de la semana".

📌 **Ejemplo real:** el resumen semanal que muchas aplicaciones envían el lunes a las nueve se ejecuta con un cron como el tercero de arriba; nadie lo lanza, la aplicación se acuerda.

## 30.8. Buenas prácticas

- **La ruta de subida va en configuración**, no en el código; crea el directorio al arrancar.
- **Nombre de fichero generado**: nunca conserves el nombre original sin sanitizar.
- **Credenciales de correo por variable de entorno**; Mailtrap en desarrollo.
- **Los correos salen sin bloquear**: hilo propio o `@Async`, con los errores registrados.
- **`fixedDelay` para trabajos largos**, `fixedRate` para latidos.
- **Cron con `?`** en el campo que no fija el día; revisa el horario en una tabla antes de escribirlo.
- **Una tarea, una responsabilidad**: métodos pequeños, fáciles de probar por separado.
- **Registra cada ejecución**: una tarea que falla en silencio no se entera nadie.

## 30.9. Reto: ficheros, avisos y tareas de FunkoApp

### 30.9.1. Contexto

FunkoApp necesita tres capacidades: subir la imagen de cada figura, avisar por correo cuando entra un pedido nuevo y generar cada madrugada un informe de stock. El encargo: el servicio de almacenamiento con su ruta, el envío de correos por perfil y las dos tareas programadas.

### 30.9.2. Modelo de datos

El modelo de figura con su imagen, más la forma del aviso:

```java
public record Funko(long Id, String Nombre, String Categoria, double Precio, boolean Activo, String Imagen) { }
```

### 30.9.3. Almacenamiento

La configuración de los tres frentes:

```properties
# application.properties
upload.root-location=uploads
app.mail.from=noreply@funkoapp.dev
```

```properties
# application-dev.properties
spring.mail.host=sandbox.smtp.mailtrap.io
spring.mail.port=2525
spring.mail.username=${MAIL_USERNAME:}
spring.mail.password=${MAIL_PASSWORD:}
logging.level.org.springframework.mail=DEBUG
```

```java
@Component
public class TareasFunkoApp
{
    private static final org.slf4j.Logger log =
            org.slf4j.LoggerFactory.getLogger(TareasFunkoApp.class);

    // El informe de stock, cada día a las 6:00
    @Scheduled(cron = "0 0 6 * * ?")
    public void informeStock()
    {
        log.info("Generando informe de stock");
    }

    // Limpieza de imágenes huérfanas, cada hora
    @Scheduled(fixedRate = 3600000)
    public void limpiarImagenes()
    {
        log.info("Revisando imágenes sin figura asociada");
    }
}
```

### 30.9.4. Retos

1. **En papel primero:** escribe en una hoja la tabla de los seis campos del cron y traduce "cada día a las 6:00" y "lunes a viernes a las 8:00" a expresión cron
2. Añade `starter-mail` y `starter-validation` al `build.gradle.kts` y comprueba el grafo
3. Escribe el servicio de almacenamiento con `upload.root-location` y comprueba que el directorio se crea al arrancar
4. Crea el endpoint de subida con `MultipartFile` y súbelo con un formulario o con `curl -F "file=@foto.png"`
5. Escribe el servicio de correo con `@Value` del remitente y envía un correo de prueba con Mailtrap, comprobándolo en su consola
6. Envía la confirmación de un pedido con el hilo `daemon` y comprueba que la respuesta no espera al correo
7. Añade las dos tareas del apartado 30.9.3, arranca y comprueba en el registro que se ejecutan a su hora

**Puntos extra:**

- Cambia `fixedRate` por `fixedDelay` en la limpieza y explica en qué cambia el comportamiento con una tarea que tarde más que el intervalo
- Añade `spring.servlet.multipart.max-file-size=1MB` e intenta subir un fichero mayor: comprueba el `413`

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **`MultipartFile`** | La parte del fichero que llega en un cuerpo multipart |
| **Servicio de almacenamiento** | Ruta configurable, nombre generado y carga como `Resource` |
| **`JavaMailSender`** | Envío de correos simples y en HTML |
| **Mailtrap** | Buzón de pruebas para desarrollo |
| **Hilo para el correo** | La respuesta no espera al servidor de correo |
| **`@Async`** | La alternativa declarativa, con `@EnableAsync` |
| **`@EnableScheduling`** | Activa el planificador de la aplicación |
| **`fixedRate` / `fixedDelay`** | Desde el inicio o desde el final de la anterior |
| **Cron** | Seis campos: segundo, minuto, hora, día, mes y día de la semana |

**¿Qué viene después?**

En el siguiente punto el servicio empieza a cuidar su rendimiento: paginar para no traer de más, comprimir respuestas y medir con las herramientas de Spring.
