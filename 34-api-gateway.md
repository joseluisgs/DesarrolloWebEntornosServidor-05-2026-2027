- [34. API Gateway](#34-api-gateway)
  - [34.1. La puerta de entrada](#341-la-puerta-de-entrada)
  - [34.2. Spring Cloud Gateway](#342-spring-cloud-gateway)
  - [34.3. Configurar el proyecto](#343-configurar-el-proyecto)
  - [34.4. Rutas declaradas](#344-rutas-declaradas)
  - [34.5. Filtros del gateway](#345-filtros-del-gateway)
  - [34.6. Balanceo de carga](#346-balanceo-de-carga)
  - [34.7. El gateway y la seguridad](#347-el-gateway-y-la-seguridad)
  - [34.8. Buenas prácticas](#348-buenas-pr%C3%A1cticas)
  - [34.9. Reto: el gateway de FunkoApp](#349-reto-el-gateway-de-funkoapp)
    - [34.9.1. Contexto](#3491-contexto)
    - [34.9.2. Modelo de datos](#3492-modelo-de-datos)
    - [34.9.3. Almacenamiento](#3493-almacenamiento)
    - [34.9.4. Retos](#3494-retos)



# 34. API Gateway

> 💡 **Punto de partida:** tu equipo ya no tiene una API: tiene cuatro servicios (catálogo, pedidos, usuarios, notificaciones) y el cliente no puede saber sus direcciones ni sus puertos. Hace falta una única puerta que reciba todas las peticiones y las reparta. En este punto montas esa puerta con Spring Cloud Gateway.

En este punto aprenderás qué hace un API Gateway, a declarar rutas con predicados y filtros, a reescribir las rutas hacia los servicios de atrás, a añadir filtros propios y a balancear la carga entre varias instancias.

**Objetivos de aprendizaje:**

- Explicar qué resuelve un API Gateway en una arquitectura de servicios
- Distinguir Spring Cloud Gateway de YARP (.NET) y de un proxy convencional
- Configurar el proyecto con el starter de gateway
- Declarar rutas con predicados `Path` y filtros `StripPrefix`
- Escribir un filtro propio que añada cabeceras
- Entender el balanceo con `lb://`
- Decidir dónde vive la autenticación

📌 **Ejemplo real:** cuando abres la app de cualquier gran comercio, todas sus peticiones van a la misma dirección; detrás de ella, el gateway reparte: una a los pedidos, otra al catálogo y otra a los pagos, y el móvil no sabe que existen.

## 34.1. La puerta de entrada

Un API Gateway es un servidor único que está delante de todos los servicios y hace de puerta:

- **Enruta**: cada petición va al servicio que corresponde, según su ruta.
- **Reescribe**: la URL que llega no es la que sale; se ajusta para el servicio de atrás.
- **Filtra**: puede añadir cabeceras, limitar peticiones o cortar accesos antes de que el servicio las vea.
- **Balancea**: si hay varias instancias del mismo servicio, elige a cuál mandarla.

Sin gateway, el cliente debería conocer cada servicio y su puerto; con él, solo conoce una dirección.

```mermaid
graph LR
    C[Cliente] --> G[API Gateway<br/>:5173]
    G -->|/api/productos/**| P[ProductosServicio<br/>:5174]
    G -->|/api/pedidos/**| PD[PedidosServicio<br/>:5175]
    style C fill:#2196F3,color:#fff
    style G fill:#FF9800,color:#fff
    style P fill:#4CAF50,color:#fff
    style PD fill:#4CAF50,color:#fff
```

## 34.2. Spring Cloud Gateway

En .NET, YARP es el reverse proxy de referencia; en el ecosistema JVM, el equivalente es **Spring Cloud Gateway**. Las diferencias con un servidor proxy convencional:

| Característica | Proxy convencional | Spring Cloud Gateway |
|----------------|-------------------|----------------------|
| **Configuración** | Fichero del servidor | Rutas en tu aplicación |
| **Lógica de rutas** | Patrones fijos | Predicados y filtros expresivos |
| **Programación** | Extensión externa | Filtros Java como cualquier bean |
| **Balanceo** | Configuración aparte | `lb://` integrado |

Se apoya en Spring WebFlux (reactivo, no bloqueante), por lo que su proyecto **no lleva `spring-boot-starter-webmvc`**: el gateway es su propio servidor.

> 📝 **Nota:** el nombre completo es Spring Cloud Gateway, porque forma parte de Spring Cloud; su versión se elige con el BOM de Spring Cloud compatible con tu Spring Boot, según el mapa de compatibilidad de Spring Cloud.

## 34.3. Configurar el proyecto

El build es el de cualquier servicio, con la única salvedad de la dependencia:

```kotlin
plugins {
    java
    id("org.springframework.boot") version "4.2.1"
    id("io.spring.dependency-management") version "1.1.7"
}

group = "dev.joseluisgs"
version = "0.0.1-SNAPSHOT"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    // El gateway (reactivo): NO llevar starter-webmvc
    implementation("org.springframework.cloud:spring-cloud-starter-gateway")
}
```

Y la clase principal, igual que cualquier otra aplicación Spring Boot:

```java
@SpringBootApplication
public class GatewayApplication
{
    public static void main(String[] args)
    {
        SpringApplication.run(GatewayApplication.class, args);
    }
}
```

## 34.4. Rutas declaradas

Las rutas viven en `src/main/resources/application.yml`. Cada ruta tiene identidad, destino, predicado (cuándo aplica) y filtros (qué se le hace):

```yaml
server:
  port: 5173

spring:
  application:
    name: api-gateway
  cloud:
    gateway:
      routes:
        - id: productos
          uri: http://localhost:5174
          predicates:
            - Path=/api/productos/**
          filters:
            - StripPrefix=1

        - id: pedidos
          uri: http://localhost:5175
          predicates:
            - Path=/api/pedidos/**
          filters:
            - StripPrefix=1
```

El viaje de `GET http://localhost:5173/api/productos/3`:

1. **Predicado `Path=/api/productos/**`** reconoce la ruta y elige la ruta `productos`.
2. **Filtro `StripPrefix=1`** quita el primer segmento (`/api`), dejando `/productos/3`.
3. **Reenvío** a `http://localhost:5174/productos/3`.

Los predicados más usados:

| Predicado | Cuándo aplica |
|-----------|---------------|
| **`Path=/ruta/**`** | Por la forma de la URL |
| **`Method=GET`** | Por el verbo HTTP |
| **`Header=X-Tipo, valor`** | Por una cabecera |
| **`After=2027-01-01T00:00:00.000+01:00`** | Por la hora (útil para despliegues por fases) |

## 34.5. Filtros del gateway

Los filtros ajustan la petición en tránsito. Además de los que trae (`StripPrefix`, `AddRequestParameter`, `SetStatus`), escribir el tuyo es crear un bean:

```java
@Component
public class CabeceraGatewayFilter implements GatewayFilterFactory
{
    @Override
    public Config newConfig()
    {
        return new Config();
    }

    @Override
    public GatewayFilter apply(Config config)
    {
        return (exchange, chain) ->
        {
            ServerHttpRequest peticion = exchange.getRequest().mutate()
                    .header("X-Gateway", "funkoapp")
                    .build();
            return chain.filter(exchange.mutate().request(peticion).build());
        };
    }
}
```

Con él, cada servicio de atrás recibe la cabecera `X-Gateway` y puede comprobar que la petición llegó por la puerta correcta. El patrón es el mismo de los filtros del punto 14, ahora sobre el flujo reactivo del gateway.

## 34.6. Balanceo de carga

Cuando un servicio corre en varias instancias, el prefijo `lb://` activa el balanceo:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: productos
          uri: lb://productos-servicio    # el nombre del servicio, no la dirección
          predicates:
            - Path=/api/productos/**
          filters:
            - StripPrefix=1
```

El prefijo `lb` pide al balanceador que elija instancia (round-robin por defecto). Para que funcione, las instancias se registran en un catálogo: en desarrollo, la propia lista de instancias; en producción, un servidor de descubrimiento como Eureka o el resolución directa por DNS.

> 💡 **Consejo:** en el mapa de puertos de la unidad, las instancias de un mismo servicio ocupan puertos consecutivos (5174, 5175…); el gateway apunta al nombre y el balanceador reparte.

## 34.7. El gateway y la seguridad

El gateway es el lugar natural para la autenticación: se verifica el token una sola vez, antes de repartir, y los servicios de atrás confían en esa decisión.

- **Verificación en el gateway**: valida el JWT con el `JwtService` del punto 26 y añade el usuario como cabecera.
- **Servicios detrás**: reciben peticiones ya autenticadas y solo comprueban permisos (punto 27).
- **Rutas públicas**: `/auth/**` queda abierta en el propio gateway.

La alternativa es que cada servicio verifique su token; es más trabajo repetido, pero aguanta que alguien acceda a un servicio saltándose el gateway. La decisión la toma el equipo: en la unidad, el token se verifica en el gateway y los servicios se quedan con la autorización.

📌 **Ejemplo real:** las APIs de Netflix terminan en un único dominio; detrás, el gateway reparte entre decenas de microservicios y añade el identificador de la sesión a cada petición antes de reenviarla.

## 34.8. Buenas prácticas

- **Una sola puerta para el exterior**: los servicios detrás no exponen puertos públicos.
- **Rutas con `StripPrefix` limpio**: evita duplicar prefijos entre el gateway y el servicio.
- **Predicados específicos antes que genéricos**, como en la cadena de seguridad.
- **Filtros para lo transversal**: cabeceras de trazado, límites y auditoría.
- **`lb://` para producción**, dirección directa solo en desarrollo.
- **El gateway no contiene lógica de negocio**: enruta, filtra y reescribe; nada más.
- **Versiones alineadas**: el BOM de Spring Cloud debe corresponder a tu Spring Boot.

## 34.9. Reto: el gateway de FunkoApp

### 34.9.1. Contexto

FunkoApp ya tiene dos servicios: el catálogo (puerto 5174) y los pedidos (puerto 5175), y el equipo quiere exponer una única dirección al exterior. El encargo: el gateway en el puerto 5173 con las dos rutas, un filtro propio que marque las peticiones y el balanceo preparado para una segunda instancia del catálogo.

### 34.9.2. Modelo de datos

Los modelos siguen siendo los de los servicios de atrás; el gateway no tiene modelo propio, solo rutas:

```java
public record Funko(long Id, String Nombre, String Categoria, double Precio, boolean Activo) { }
```

### 34.9.3. Almacenamiento

La configuración completa del gateway:

```yaml
# application.yml
server:
  port: 5173

spring:
  application:
    name: api-gateway
  cloud:
    gateway:
      routes:
        - id: funkos
          uri: lb://productos-servicio
          predicates:
            - Path=/api/funkos/**
          filters:
            - StripPrefix=1
            - AddRequestHeader=X-Gateway, funkoapp

        - id: pedidos
          uri: lb://pedidos-servicio
          predicates:
            - Path=/api/pedidos/**
          filters:
            - StripPrefix=1
```

### 34.9.4. Retos

1. **En papel primero:** dibuja en una hoja el viaje de `GET http://localhost:5173/api/funkos/3` por el gateway, anotando el predicado, el filtro y la URL final
2. Crea el proyecto del apartado 34.3 con el starter de gateway y comprueba que **no** lleva `starter-webmvc`
3. Declara las dos rutas con `StripPrefix` y arranca el gateway en el 5173
4. Arranca el catálogo en el 5174 y prueba `GET http://localhost:5173/api/funkos` desde el gateway
5. Comprueba con un log en el servicio de atrás que la cabecera `X-Gateway` llega con el valor puesto en la ruta
6. Lanza una segunda instancia del catálogo en el 5175 y comprueba que el gateway reparte peticiones entre las dos
7. Para un servicio detrás y verifica que el gateway responde `503` en lugar de colgarse

**Puntos extra:**

- Añade un predicado `Method=DELETE` que devuelva `405` desde el propio gateway sin llegar al servicio
- Escribe un filtro que registre el tiempo total de la petición, como el del punto 14

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **API Gateway** | Puerta única que enruta, reescribe, filtra y balancea |
| **Spring Cloud Gateway** | El gateway reactivo del ecosistema JVM (equivalente a YARP) |
| **Rutas YAML** | `id`, `uri`, `predicates` y `filters` por cada destino |
| **`StripPrefix`** | Reescribe la URL quitando el prefijo del exterior |
| **Predicados** | `Path`, `Method`, `Header`: cuándo aplica la ruta |
| **Filtros propios** | Bean `GatewayFilterFactory` para lógica transversal |
| **`lb://`** | Balanceo de carga entre instancias del servicio |
| **Seguridad en el gateway** | Verificación del token una sola vez, antes de repartir |

**¿Qué viene después?**

En el siguiente punto cerramos la unidad con el resumen: el mapa completo de la UD05, desde los comandos hasta el despliegue.
