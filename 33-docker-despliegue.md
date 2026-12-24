- [33. Docker y despliegue](#33-docker-y-despliegue)
  - [33.1. De tu máquina al servidor](#331-de-tu-m%C3%A1quina-al-servidor)
  - [33.2. Imágenes y contenedores](#332-im%C3%A1genes-y-contenedores)
  - [33.3. El JAR ejecutable](#333-el-jar-ejecutable)
  - [33.4. El Dockerfile multi-stage](#334-el-dockerfile-multi-stage)
  - [33.5. Construir y ejecutar la imagen](#335-construir-y-ejecutar-la-imagen)
  - [33.6. Docker Compose](#336-docker-compose)
  - [33.7. Perfiles dentro del contenedor](#337-perfiles-dentro-del-contenedor)
  - [33.8. Buenas prácticas](#338-buenas-pr%C3%A1cticas)
  - [33.9. Reto: contenedoriza tu FunkoApp](#339-reto-contenedoriza-tu-funkoapp)
    - [33.9.1. Contexto](#3391-contexto)
    - [33.9.2. Modelo de datos](#3392-modelo-de-datos)
    - [33.9.3. Almacenamiento](#3393-almacenamiento)
    - [33.9.4. Retos](#3394-retos)



# 33. Docker y despliegue

> 💡 **Punto de partida:** tu aplicación funciona en tu portátil con el JDK 25 que tienes instalado; en el servidor del centro hay otra versión de Java y otra configuración, y no arranca. Docker resuelve eso empaquetando tu aplicación con su runtime dentro de una imagen: la misma pieza corre en cualquier sitio. En este punto construyes esa imagen y la despliegas.

En este punto aprenderás la diferencia entre imagen y contenedor, a generar el JAR ejecutable, a escribir un Dockerfile multi-stage que compile dentro de Docker, a construir y ejecutar la imagen, y a orquestar todo con Docker Compose y perfiles.

**Objetivos de aprendizaje:**

- Distinguir imagen, contenedor y registro
- Generar el JAR ejecutable con `bootRun` y `bootJar`
- Escribir un Dockerfile multi-stage con la etapa de build y la de ejecución
- Construir y ejecutar la imagen con `docker build` y `docker run`
- Levantar servicios con Docker Compose y variables de entorno
- Activar perfiles dentro del contenedor

📌 **Ejemplo real:** cuando una empresa despliega una actualización de su web, no instala nada en el servidor: sustituye la imagen por la nueva. Si algo sale mal, vuelve a la anterior en un comando.

## 33.1. De tu máquina al servidor

"En mi equipo funciona" es la frase más famosa del desarrollo, y se resuelve empaquetando el entorno:

- **Sin contenedor**: instalas Java, copias el JAR, configuras el servidor y esperas que las versiones coincidan.
- **Con contenedor**: la imagen lleva el runtime, la aplicación y su configuración; el servidor solo necesita Docker.

La diferencia no es técnica, es de reproducibilidad: la misma imagen que probaste en clase es la que corre en producción.

## 33.2. Imágenes y contenedores

Los tres conceptos del universo Docker:

| Concepto | Qué es | Análogo |
|----------|--------|---------|
| **Imagen** | Plantilla inmutable con el sistema, el runtime y tu aplicación | El .iso de siempre instalar |
| **Contenedor** | Una instancia ejecutándose de esa imagen | La instalación que estás usando ahora |
| **Registro** | Almacén de imágenes (Docker Hub, el tuyo) | La tienda de aplicaciones |

La imagen se construye por capas: cada instrucción del Dockerfile añade una capa, y Docker reutiliza las que no cambian. Por eso ordenar bien el Dockerfile hace el build mucho más rápido.

## 33.3. El JAR ejecutable

Antes de la imagen, el artefacto: Spring Boot genera un JAR ejecutable con todo dentro (tu código y las dependencias).

```bash
# Genera el JAR en build/libs
./gradlew bootRun          # para desarrollo: compila y lanza
./gradlew bootJar          # para despliegue: solo empaqueta
```

```bash
# El JAR se ejecuta con cualquier JDK, sin Gradle
java -jar build/libs/ProductosServicio-0.0.1-SNAPSHOT.jar
```

- **`bootRun`** es para desarrollo: arranca directo, sin pasar por el JAR.
- **`bootJar`** produce el fichero de despliegue; el plugin de Spring Boot lo genera también al hacer `build`.
- El nombre lleva la versión: `ProductosServicio-0.0.1-SNAPSHOT.jar`.

## 33.4. El Dockerfile multi-stage

El Dockerfile multi-stage compila dentro de Docker en una primera etapa y copia solo lo necesario a una segunda, con la imagen de ejecución más ligera:

```dockerfile
# Etapa de compilación: JDK completo para Gradle
FROM eclipse-temurin:25-jdk AS build

WORKDIR /app

# Primero las dependencias: si no cambian, esta capa se reutiliza
COPY gradlew .
COPY gradle gradle
COPY build.gradle.kts .
COPY settings.gradle.kts .
RUN chmod +x gradlew && ./gradlew dependencies --no-daemon

# Después el código
COPY src src
RUN ./gradlew bootJar --no-daemon

# Etapa de ejecución: solo el JRE y el JAR
FROM eclipse-temurin:25-jre

WORKDIR /app
COPY --from=build /app/build/libs/*.jar app.jar

EXPOSE 5170
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

Los cuatro detalles que marcan la diferencia con el Dockerfile básico del material:

- **`chmod +x gradlew`**: sin permiso de ejecución, la compilación falla.
- **`settings.gradle.kts` copiado**: sin él, Gradle no fija el nombre del proyecto.
- **Dependencias antes que código**: la capa de `dependencies` se reutiliza mientras no cambien.
- **Imágenes de Eclipse Temurin con Java 25**, la misma versión del curso, en la etapa de build (JDK) y en la de ejecución (JRE, más ligera).

> 📝 **Nota:** el aviso clásico del material ("la imagen es de Maven") no aplica: el proyecto es Gradle y las tareas son de Gradle. Comprobar qué gestor usa tu proyecto es el primer paso antes de escribir un Dockerfile.

## 33.5. Construir y ejecutar la imagen

Con el Dockerfile escrito, el ciclo de vida es este:

```bash
# Construir la imagen con etiqueta y versión
docker build -t productos-servicio:1.0 .

# Ejecutarla mapeando el puerto del contenedor al del host
docker run -p 5170:5170 --name productos productos-servicio:1.0

# Comprobar que responde desde fuera
curl http://localhost:5170/productos
```

- **`docker build -t`** construye y etiqueta la imagen.
- **`-p 5170:5170`** abre el puerto: el primero es el host, el segundo el contenedor.
- **`--name`** pone nombre al contenedor para gestionarlo después (`docker stop`, `docker logs`).

```bash
# Ver los registros del contenedor (el log de Spring Boot)
docker logs -f productos

# Detener y eliminar
docker stop productos && docker rm productos
```

## 33.6. Docker Compose

Con varios servicios (la aplicación, la base de datos, Redis), Compose los levanta de una vez con un fichero:

```yaml
services:
  productos-servicio:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "5170:5170"
    restart: always
    env_file: .env
    depends_on:
      - postgres

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: productos
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
```

```bash
# Levantar todo (construye y arranca)
docker compose up --build

# En segundo plano
docker compose up -d

# Parar todo
docker compose down
```

- **`depends_on`** ordena el arranque: la base antes que el servicio.
- **`volumes`** persiste los datos fuera del contenedor.
- **`env_file`** aporta las variables (credenciales) sin subirlas al repositorio.

> ⚠️ **Advertencia:** el campo `version:` del compose es historia desde la versión 2 del formato: ya no se escribe, y los navegadores y linters lo marcan como obsoleto.

## 33.7. Perfiles dentro del contenedor

Los perfiles del punto 19 también viajan al contenedor, y se activan de dos formas:

```bash
# Como argumento al arrancar el contenedor
docker run -e SPRING_PROFILES_ACTIVE=prod productos-servicio:1.0

# O dentro del Dockerfile, para la imagen de producción
ENTRYPOINT ["java", "-jar", "-Dspring.profiles.active=prod", "/app/app.jar"]
```

La variable de entorno `SPRING_PROFILES_ACTIVE` es la más cómoda en Compose, porque no hay que reconstruir la imagen para cambiar de entorno: la misma imagen corre en desarrollo con `dev` y en producción con `prod`.

📌 **Ejemplo real:** las imágenes de las aplicaciones en la nube son idénticas en todos los entornos; lo único que cambia entre staging y producción es un juego de variables de entorno.

## 33.8. Buenas prácticas

- **Multi-stage siempre**: la imagen de ejecución no lleva JDK ni código fuente.
- **Capas en orden**: dependencias antes que código, para reutilizar la caché.
- **Etiqueta con versión**: `:1.0`, nunca solo `latest` en producción.
- **Puertos coherentes**: el `EXPOSE` y el mapeo de `-p` con el `server.port` de la aplicación.
- **Datos en volúmenes**: nada de bases de datos dentro del contenedor.
- **Secretos por variable de entorno**, nunca en la imagen ni en el repositorio.
- **`docker logs`** es tu consola: el registro de la aplicación vive ahí.

## 33.9. Reto: contenedoriza tu FunkoApp

### 33.9.1. Contexto

FunkoApp funciona en local y el equipo la quiere en el servidor del centro. El encargo: JAR ejecutable, Dockerfile multi-stage con Java 25, imagen construida y ejecutada con el puerto correcto, y un compose que levante el servicio con su base de datos.

### 33.9.2. Modelo de datos

El modelo es la entidad del punto 22, que ahora viaja dentro de la imagen:

```java
@Entity
@Table(name = "funkos")
public class Funko
{
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;

    private String categoria;

    private double precio;

    // Constructores, getters y setters...
}
```

### 33.9.3. Almacenamiento

La configuración que viaja al contenedor:

```properties
# application.properties
server.port=5170
spring.datasource.url=jdbc:postgresql://postgres:5432/productos
spring.datasource.username=app
spring.datasource.password=${DB_PASSWORD:}
spring.profiles.active=prod
```

```bash
# .env (no se sube al repositorio)
DB_PASSWORD=cambiar-en-produccion
```

### 33.9.4. Retos

1. **En papel primero:** dibuja en una hoja las dos etapas del Dockerfile del apartado 33.4 y anota qué lleva cada imagen y por qué
2. Genera el JAR con `.\\gradlew.bat bootJar` y ejecútalo con `java -jar` fuera de Gradle
3. Escribe el Dockerfile multi-stage con `chmod +x gradlew` y `settings.gradle.kts`
4. Construye la imagen con `docker build -t funkoapp:1.0 .` y comprueba el tiempo del build; vuelve a ejecutarlo sin tocar nada y verifica que la caché de capas lo hace instantáneo
5. Ejecuta el contenedor con `-p 5170:5170` y prueba `GET /funkos` desde el host
6. Escribe el `docker-compose.yml` con la base de datos y el volumen, y levanta todo con `docker compose up --build`
7. Cambia el perfil con `-e SPRING_PROFILES_ACTIVE=dev` y comprueba en `docker logs` que cambian los niveles de registro

**Puntos extra:**

- Añade un `HEALTHCHECK` al Dockerfile que compruebe `/actuator/health` y observa cómo lo reporta `docker ps`
- Etiqueta la imagen con la fecha del build y compara el peso de la etapa de build frente a la de ejecución

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Imagen / contenedor / registro** | Plantilla, instancia y almacén |
| **`bootJar`** | El JAR ejecutable con todo dentro |
| **Multi-stage** | Compila en una etapa, ejecuta en otra más ligera |
| **Capas y caché** | Dependencias antes que código para no recompilar de más |
| **`docker build` / `docker run`** | Construir la imagen y levantarla con puertos mapeados |
| **Compose** | Varios servicios con un solo fichero y volúmenes |
| **Perfiles en contenedor** | `SPRING_PROFILES_ACTIVE` cambia el entorno sin reconstruir |

**¿Qué viene después?**

En el siguiente punto cerramos el temario con el resumen de la unidad: el mapa completo de la UD05 y las preguntas de repaso antes del examen.
