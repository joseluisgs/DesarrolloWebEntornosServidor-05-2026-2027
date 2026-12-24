- [28. Tiempo real con WebSockets](#28-tiempo-real-con-websockets)
  - [28.1. Por qué HTTP no basta para el tiempo real](#281-por-qu%C3%A9-http-no-basta-para-el-tiempo-real)
  - [28.2. Configurar el proyecto](#282-configurar-el-proyecto)
  - [28.3. Registrar rutas con WebSocketConfig](#283-registrar-rutas-con-websocketconfig)
  - [28.4. El handler: atender y notificar](#284-el-handler-atender-y-notificar)
  - [28.5. Notificar desde el servicio](#285-notificar-desde-el-servicio)
  - [28.6. Probar la conexión](#286-probar-la-conexi%C3%B3n)
  - [28.7. Buenas prácticas](#287-buenas-pr%C3%A1cticas)
  - [28.8. Reto: notificaciones en tiempo real de FunkoApp](#288-reto-notificaciones-en-tiempo-real-de-funkoapp)
    - [28.8.1. Contexto](#2881-contexto)
    - [28.8.2. Modelo de datos](#2882-modelo-de-datos)
    - [28.8.3. Almacenamiento](#2883-almacenamiento)
    - [28.8.4. Retos](#2884-retos)



# 28. Tiempo real con WebSockets

> 💡 **Punto de partida:** estás viendo la lista de "en directo ahora" de Netflix y los contadores de espectadores suben sin recargar nada. Si la página tuviera que preguntar cada segundo "¿ha cambiado algo?", el servidor se ahogaría en peticiones. WebSocket resuelve eso con una conexión que permanece abierta: el servidor habla cuando tiene algo que decir. En este punto montas esa conexión.

En este punto aprenderás a configurar WebSockets en Spring Boot, a escribir un handler que gestione las sesiones conectadas, a notificar desde un servicio a todos los clientes y a probar el circuito con un cliente real.

**Objetivos de aprendizaje:**

- Explicar la diferencia entre el sondeo de HTTP y la conexión persistente de WebSocket
- Configurar el proyecto con `spring-boot-starter-websocket`
- Registrar rutas de WebSocket con `WebSocketConfigurer`
- Escribir un handler sobre `TextWebSocketHandler` con su conjunto de sesiones
- Enviar notificaciones JSON desde un servicio a todos los conectados
- Probar la conexión y el mensaje con un cliente

📌 **Ejemplo real:** la tabla de clasificación de un partido en directo se actualiza sola en tu pantalla; detrás hay una conexión abierta por la que el servidor empuja cada cambio, sin que la interfaz pregunte nada.

## 28.1. Por qué HTTP no basta para el tiempo real

HTTP es de ida y vuelta: el cliente pregunta y el servidor responde. Para simular tiempo real hay dos alternativas, y las dos se quedan cortas:

- **Sondeo**: el cliente pregunta cada N segundos. Si N es pequeño, el servidor recibe una avalancha de preguntas que contestan "nada nuevo"; si N es grande, la información llega tarde.
- **Long polling**: el cliente pregunta y el servidor mantiene la respuesta abierta hasta que hay algo. Mejora el retraso, pero sigue siendo una conexión por cada actualización.

WebSocket cierra el ciclo: una vez establecida la conexión con el handshaking, el canal queda abierto en ambos sentidos y cualquiera de los dos lados puede enviar un mensaje en cualquier momento.

```mermaid
graph LR
    subgraph HTTP
        P1[Pregunta] --> R1[Respuesta]
        P2[Pregunta] --> R2[Respuesta]
    end
    subgraph WebSocket
        C[Conexión abierta] <-->|mensajes en ambos sentidos| S[Servidor]
    end
    style P1 fill:#607D8B,color:#fff
    style R1 fill:#607D8B,color:#fff
    style P2 fill:#607D8B,color:#fff
    style R2 fill:#607D8B,color:#fff
    style C fill:#2196F3,color:#fff
    style S fill:#2196F3,color:#fff
```

## 28.2. Configurar el proyecto

Una sola dependencia, la que trae el soporte de WebSockets sobre Tomcat embebido:

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-webmvc")

    // WebSockets sobre el servidor embebido
    implementation("org.springframework.boot:spring-boot-starter-websocket")
}
```

Spring Boot detecta el starter y prepara el contenedor de WebSockets de Tomcat; en aplicaciones embebidas no hace falta nada más.

## 28.3. Registrar rutas con WebSocketConfig

La configuración declara qué rutas atiende qué handler. La convención de ruta es `ws://host:puerto/ruta`:

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.socket.config.annotation.EnableWebSocket;
import org.springframework.web.socket.config.annotation.WebSocketConfigurer;
import org.springframework.web.socket.config.annotation.WebSocketHandlerRegistry;

@Configuration
@EnableWebSocket
public class WebSocketConfig implements WebSocketConfigurer
{
    private final NotificacionesHandler notificacionesHandler;

    public WebSocketConfig(NotificacionesHandler notificacionesHandler)
    {
        this.notificacionesHandler = notificacionesHandler;
    }

    @Override
    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry)
    {
        // Los clientes se conectan con ws://localhost:5173/notificaciones
        registry.addHandler(notificacionesHandler, "/notificaciones");
    }
}
```

- **`@EnableWebSocket`** activa la infraestructura.
- **`registerWebSocketHandlers`** empareja cada ruta con su handler.
- El handler es un bean más, inyectado en la configuración; no se crea con `new`.

> 📝 **Nota:** la ruta no lleva el prefijo `ws://` en la configuración: eso lo añade el cliente al conectar. En el servidor solo declaras el camino.

## 28.4. El handler: atender y notificar

El handler es el corazón del punto: mantiene el conjunto de sesiones conectadas y envía mensajes a todas ellas. Extiende `TextWebSocketHandler`, que se ocupa del protocolo:

```java
import org.springframework.web.socket.CloseStatus;
import org.springframework.web.socket.TextMessage;
import org.springframework.web.socket.WebSocketSession;
import org.springframework.web.socket.handler.TextWebSocketHandler;

import java.io.IOException;
import java.util.Set;
import java.util.concurrent.CopyOnWriteArraySet;

public class NotificacionesHandler extends TextWebSocketHandler
{
    private static final org.slf4j.Logger log =
            org.slf4j.LoggerFactory.getLogger(NotificacionesHandler.class);

    // Concurrente: varios hilos de conexión pueden tocarla a la vez
    private final Set<WebSocketSession> sesiones = new CopyOnWriteArraySet<>();

    @Override
    public void afterConnectionEstablished(WebSocketSession session)
    {
        sesiones.add(session);
        log.info("Cliente conectado: {} (conectados: {})", session.getId(), sesiones.size());
    }

    @Override
    public void afterConnectionClosed(WebSocketSession session, CloseStatus status)
    {
        sesiones.remove(session);
        log.info("Cliente desconectado: {} (conectados: {})", session.getId(), sesiones.size());
    }

    @Override
    protected void handleTextMessage(WebSocketSession session, TextMessage message)
    {
        // En este servicio el servidor solo empuja; si hubiera chat, aquí se leería
        log.info("Mensaje recibido de {}: {}", session.getId(), message.getPayload());
    }

    @Override
    public void handleTransportError(WebSocketSession session, Throwable exception)
    {
        log.warn("Error de transporte con {}: {}", session.getId(), exception.getMessage());
        sesiones.remove(session);
    }

    /** Envía el mismo mensaje a todos los clientes conectados. */
    public void enviarATodos(String mensaje)
    {
        TextMessage texto = new TextMessage(mensaje);
        for (WebSocketSession sesion : sesiones)
        {
            if (sesion.isOpen())
            {
                try
                {
                    sesion.sendMessage(texto);
                }
                catch (IOException e)
                {
                    log.error("No se pudo enviar a {}", sesion.getId(), e);
                }
            }
        }
    }
}
```

Las cuatro reglas del ciclo de vida:

| Método | Momento | Trabajo |
|--------|---------|---------|
| **`afterConnectionEstablished`** | Cliente entra | Guardar la sesión |
| **`afterConnectionClosed`** | Cliente sale | Quitar la sesión |
| **`handleTextMessage`** | Llega un mensaje | Procesarlo (o ignorarlo) |
| **`handleTransportError`** | La conexión se rompe | Limpiar la sesión |

El conjunto usa `CopyOnWriteArraySet` porque se lee mientras otros hilos conectan y desconectan; el coste de copia es irrelevante con pocos clientes y se evita el bloqueo.

📌 **Ejemplo real:** el chat de cualquier plataforma de streaming mantiene un conjunto de sesiones exactamente igual: el mensaje de "alguien ha entrado" se empuja a todos los conectados con un `enviarATodos`.

## 28.5. Notificar desde el servicio

Quien empuja mensajes es el negocio: cuando algo cambia, el servicio serializa la notificación y la despacha. El patrón es el de `onChange` del material, simplificado a lo esencial:

```java
@Service
public class ProductosService
{
    private static final org.slf4j.Logger log =
            org.slf4j.LoggerFactory.getLogger(ProductosService.class);

    private final RepositorioProductos repositorio;
    private final NotificacionesHandler handler;
    private final ObjectMapper mapper = new ObjectMapper();

    public ProductosService(RepositorioProductos repositorio, NotificacionesHandler handler)
    {
        this.repositorio = repositorio;
        this.handler = handler;
    }

    public Producto create(Producto producto)
    {
        Producto guardado = repositorio.save(producto);

        // La notificación viaja como JSON, como todo lo demás
        try
        {
            String json = mapper.writeValueAsString(Map.of(
                    "tipo", "CREATE",
                    "recurso", "productos",
                    "datos", guardado,
                    "fecha", LocalDateTime.now().toString()));
            handler.enviarATodos(json);
        }
        catch (JsonProcessingException e)
        {
            log.error("No se pudo serializar la notificación", e);
        }

        return guardado;
    }
}
```

> ⚠️ **Advertencia:** el envío no debe bloquear la respuesta del endpoint: con pocos clientes no se nota, pero con cientos, un `sendMessage` lento retrasa el alta. En servicios con mucho tráfico se despacha en un hilo aparte o con un pool, como viste en el punto 7.

## 28.6. Probar la conexión

La forma más rápida de probarlo es un cliente mínimo en el navegador, desde la consola de `F12`:

```javascript
const ws = new WebSocket("ws://localhost:5173/notificaciones");

ws.onopen = () => console.log("Conectado");
ws.onmessage = (evento) => console.log("Mensaje:", evento.data);
ws.onclose = () => console.log("Desconectado");

// Para probar el envío del servidor, lanza un alta en otra terminal
```

Con el cliente conectado, lanza un `POST /productos` en otra terminal y verás llegar el JSON de notificación a la consola del navegador sin recargar nada. Si el navegador no está a mano, cualquier cliente de WebSocket sirve, apuntando a la misma dirección.

## 28.7. Buenas prácticas

- **Un handler por tipo de notificación**, con su ruta propia y su conjunto de sesiones.
- **Sesiones concurrentes**: `CopyOnWriteArraySet` o `ConcurrentHashMap` de sesiones, nunca un `ArrayList` plano.
- **Comprueba `isOpen()`** antes de enviar: una sesión cerrada medio segundo antes revienta el bucle.
- **Limpia en `afterConnectionClosed` y en `handleTransportError`**: la memoria de las sesiones muertas se acumula rápido.
- **El mensaje es JSON**, igual que el resto de la API: mismo mapeador, misma forma.
- **El envío no bloquea el negocio**: si crece, se despacha aparte.
- **Prueba con cliente real** antes de tocar la interfaz: consola del navegador o cliente dedicado.

## 28.8. Reto: notificaciones en tiempo real de FunkoApp

### 28.8.1. Contexto

El panel de FunkoApp refresca el catálogo a mano. El encargo: que cada alta, actualización y baja empuje una notificación a todos los paneles abiertos, con la misma estructura JSON que el resto de la API y sin frenar las respuestas.

### 28.8.2. Modelo de datos

El modelo es el record de cinco campos que ya viaja por la red desde el punto 15; la notificación lo envuelve:

```java
public record Funko(long Id, String Nombre, String Categoria, double Precio, boolean Activo) { }
```

```java
// La forma del mensaje que llega a los clientes
public record NotificacionFunko(String tipo, String recurso, Funko datos, String fecha) { }
```

### 28.8.3. Almacenamiento

El handler y la configuración son los del apartado 28.3 y 28.4, con su ruta:

```java
@Configuration
@EnableWebSocket
public class WebSocketConfig implements WebSocketConfigurer
{
    private final NotificacionesHandler handler;

    public WebSocketConfig(NotificacionesHandler handler)
    {
        this.handler = handler;
    }

    @Override
    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry)
    {
        registry.addHandler(handler, "/notificaciones");
    }
}
```

### 28.8.4. Retos

1. **En papel primero:** dibuja en una hoja el recorrido de una notificación: desde el `POST /funkos` hasta la consola del navegador, con el handler y las sesiones en medio
2. Añade `spring-boot-starter-websocket` al `build.gradle.kts` y comprueba con `.\\gradlew.bat dependencies` que aparece
3. Escribe `NotificacionesHandler` con sus cuatro métodos de ciclo de vida y `enviarATodos`
4. Escribe la `WebSocketConfig` con la ruta `/notificaciones` y arranca con `.\\gradlew.bat bootRun`
5. Abre la consola del navegador, conecta el cliente de JavaScript y comprueba el `onopen`
6. Lanza un alta de figura desde otra terminal y comprueba que el JSON de notificación llega sin recargar
7. Desconecta el cliente, repite el alta y comprueba en el registro del servidor que el conjunto de sesiones queda vacío

**Puntos extra:**

- Añade un mensaje de "latido" cada diez segundos desde el servidor para comprobar que la conexión sigue viva
- Serializa la notificación con el `ObjectMapper` configurado del punto 18 en vez de crear uno nuevo

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Sondeo frente a WebSocket** | Preguntar a intervalos frente a mantener el canal abierto |
| **`starter-websocket`** | Trae el soporte sobre Tomcat embebido |
| **`WebSocketConfig`** | Registra rutas con `registerWebSocketHandlers` |
| **`TextWebSocketHandler`** | Ciclo de vida: conectar, mensajes, desconectar, error |
| **Conjunto de sesiones** | `CopyOnWriteArraySet` para lecturas y escrituras concurrentes |
| **`enviarATodos`** | El patrón de empuje: comprobar `isOpen` y enviar |
| **Notificación JSON** | Mismo formato que el resto de la API |

**¿Qué viene después?**

En el siguiente punto cambiamos de contrato: GraphQL deja que el cliente pida exactamente los campos que necesita, en una sola petición.
