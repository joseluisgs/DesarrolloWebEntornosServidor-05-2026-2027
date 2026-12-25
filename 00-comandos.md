- [00. Guía de supervivencia: JDK, JVM y Gradle](#00-guía-de-supervivencia-jdk-jvm-y-gradle)
  - [1. Comprobar el entorno: JDK y JVM](#1-comprobar-el-entorno-jdk-y-jvm)
  - [2. Crear un proyecto](#2-crear-un-proyecto)
  - [3. Compilar y ejecutar](#3-compilar-y-ejecutar)
  - [4. Dependencias: Gradle y Maven](#4-dependencias-gradle-y-maven)
  - [5. Tests](#5-tests)
  - [6. Docker](#6-docker)
  - [7. Git](#7-git)



# 00. Guía de supervivencia: JDK, JVM y Gradle

> 💡 **Punto de partida:** Clonas el repositorio de un compañero en tu portátil, abres la terminal dentro de la carpeta y tienes que compilar, ejecutar y testear sin instalar nada raro. Esta guía recopila los comandos que necesitas para crear proyectos Java, compilarlos, gestionar sus dependencias, correr los tests desde la terminal y encerrarlos en Docker. Guárdala como referencia rápida; el día del examen, esta página te saca de más de un aprieto.

En este punto aprenderás a comprobar que el entorno está bien montado, a bajar un proyecto Spring Boot con Gradle, a compilarlo y ejecutarlo desde la terminal, a añadirle librerías y a pasarte los tests sin abrir el IDE.

**Objetivos de aprendizaje:**

- Comprobar el JDK, la JVM y la versión de Java que usa cada proyecto
- Crear proyectos con Spring Initializr y con `gradle init`, usando el Gradle Wrapper
- Compilar, ejecutar, empaquetar y limpiar con los comandos de Gradle
- Gestionar dependencias en `build.gradle.kts` y ejecutar tests con JUnit 5
- Construir imágenes con Docker y controlar el código con Git

📌 **Ejemplo real:** Spring Initializr. Es la web de Spring que acaba de generar este mismo proyecto: eliges Gradle, Java 25 y las librerías que necesitas, y te descargas el ZIP con el Gradle Wrapper ya dentro, listo para compilar en cualquier equipo.

## 1. Comprobar el entorno: JDK y JVM

Antes de tocar nada, mira qué tienes instalado. En .NET mirabas el SDK con `dotnet --info`; aquí el equivalente es mirar el JDK, que es el conjunto de herramientas con el que compilas, y la JVM, que es la máquina virtual que ejecuta el resultado.

```bash
# Versión del compilador de Java
javac -version

# Versión de la máquina virtual que ejecuta el código
java -version

# Carpeta donde está instalado el JDK
echo $JAVA_HOME
```

> 📝 **Nota:** En Windows, PowerShell escribe `$env:JAVA_HOME` y la consola de comandos `%JAVA_HOME%`. En esta unidad trabajamos con un JDK 25 LTS; si tu equipo tiene otra versión, no pasa nada mientras sea la 21 o superior.

> 💡 **Analogía:** El JVM es el horno y el JDK es la cocina entera. El horno hornea cualquier cosa en su formato (el bytecode, los ficheros `.class`), pero para preparar la masa necesitas la cocina completa: el compilador `javac`, las herramientas de depuración y el resto de utilidades. En .NET el papel de la JVM lo hacía la CLR y el bytecode era el IL de tus DLL; aquí el proceso es el mismo con otro nombre.

> 💡 **Consejo:** un mismo equipo puede tener varios JDK instalados. Gradle no usa el que esté en el PATH, sino el que le digas en la sección `toolchain` del `build.gradle.kts`, y con el comando `gradlew.bat javaToolchains` ves cuáles detecta.

## 2. Crear un proyecto

Hay dos caminos para empezar: bajarte un proyecto ya montado desde Spring Initializr o generarlo desde cero con Gradle. El primero es el que usarás en todos los ejemplos de la unidad.

### Bajar el proyecto desde Spring Initializr

Spring Initializr es un generador de proyectos que te devuelve un ZIP con la estructura, el fichero de compilación y el Gradle Wrapper incluidos. Se puede usar desde el navegador o desde la terminal.

```bash
# Bajar un proyecto Spring Boot con Gradle y su fichero en Kotlin DSL (Linux y macOS)
curl https://start.spring.io/starter.zip \
  -d type=gradle-project-kotlin \
  -d groupId=dev.joseluisgs \
  -d artifactId=ProductosRest \
  -d name=ProductosRest \
  -d packageName=dev.joseluisgs.productos \
  -d baseDir=ProductosRest \
  -d dependencies=web,data-jpa,validation,security,h2 \
  -d javaVersion=25 \
  -o productos.zip

# Descomprimirlo
unzip productos.zip
```

```powershell
# El mismo proyecto desde PowerShell en Windows
Invoke-WebRequest "https://start.spring.io/starter.zip?type=gradle-project-kotlin&groupId=dev.joseluisgs&artifactId=ProductosRest&name=ProductosRest&packageName=dev.joseluisgs.productos&baseDir=ProductosRest&dependencies=web,data-jpa,validation,security,h2&javaVersion=25" -OutFile productos.zip
Expand-Archive productos.zip
```

> 📝 **Nota:** `artifactId` es el nombre del proyecto y el que sale en el nombre del jar; `packageName` es la raíz de paquetes del código, que en el curso es `dev.joseluisgs.productos`; `baseDir` es la carpeta donde se descomprime; `dependencies` es la lista de librerías separada por comas; `javaVersion` fija la versión de Java de la que compila.

### Generar el proyecto con gradle init

Si ya tienes Gradle instalado en el equipo, `init` crea un proyecto de cero y te pregunta por el tipo, el lenguaje del fichero de compilación y el framework de tests.

```bash
# Proyecto de aplicación Java con tests JUnit 5 y ficheros en Kotlin DSL
gradle init --type java-application --dsl kotlin --test-framework junit-jupiter --package dev.joseluisgs.productos --project-name my-app
```

> ⚠️ **Advertencia:** `gradle init` necesita Gradle instalado en el equipo. El proyecto que bajamos de Initializr ya trae el wrapper, así que en clase no hace falta instalar nada más que el JDK.

### El Gradle Wrapper

Cada proyecto lleva dentro tres piezas: `gradlew` para Linux y macOS, `gradlew.bat` para Windows y la carpeta `gradle/wrapper/` con la versión exacta de Gradle que usa el proyecto. Esa versión se descarga sola en la primera ejecución.

```bash
# Desde la carpeta del proyecto, en Windows
.\gradlew.bat build

# Desde la carpeta del proyecto, en Linux y macOS
./gradlew build

# Regenerar el wrapper si el proyecto no lo tiene (con Gradle instalado)
gradle :wrapper
```

> 💡 **Consejo:** el wrapper es lo que hace reproducible un proyecto: el mismo `gradlew.bat build` compila igual en tu portátil, en el del compañero y en el servidor de integración continua, porque todos usan la misma versión de Gradle.

### Estructura del proyecto

El ZIP que bajamos se organiza así, y es la misma idea que en un proyecto .NET con sus carpetas de código y de tests:

```text
ProductosRest/
├── build.gradle.kts         # Reglas de compilación, plugins y dependencias (Kotlin DSL)
├── settings.gradle.kts      # Nombre y carpetas del proyecto
├── gradlew / gradlew.bat    # El Gradle Wrapper para Linux/macOS y para Windows
├── gradle/wrapper/          # La versión exacta de Gradle que usa el proyecto
└── src/
    ├── main/java/dev/joseluisgs/productos/   # El código de la aplicación
    ├── main/resources/       # application.properties y los recursos
    └── test/java/            # Los tests
```

### Paquetes del proyecto

El código se reparte por paquetes según su responsabilidad, igual que en un proyecto .NET con sus carpetas `Models`, `Services` y `Repositories`. Es la organización que usan todos los proyectos de la unidad.

```text
dev.joseluisgs.productos/
├── ProductosRestApplication.java   # El punto de entrada, el equivalente a Program.cs
├── controllers/                    # Los controladores REST
├── models/                         # Las entidades y los registros
├── services/                       # La lógica de negocio
├── repositories/                   # El acceso a datos
├── config/                         # La configuración de la aplicación
└── security/                       # Autenticación y autorización
```

> ⚠️ **Advertencia:** los proyectos de esta unidad son APIs REST, así que no llevan motor de plantillas ni vistas server-side: la respuesta de cada endpoint es JSON. Las páginas dinámicas de la JVM quedan fuera del temario.

📌 **Ejemplo real:** Netflix. Sus servicios están escritos en Java y sus equipos construyen los proyectos con Gradle; de hecho publican sus propias extensiones de Gradle para el resto de la comunidad. El mismo `gradlew.bat build` que usas en clase es el que pasa por su integración continua.

## 3. Compilar y ejecutar

Estos comandos compilan el proyecto para verificar errores, lo ejecutan en local, lo empaquetan como jar y lo dejan limpio para la siguiente tanda. En Windows se escriben con `.\gradlew.bat`; en Linux y macOS, con `./gradlew`.

```bash
# Compilar y pasar los tests (el gran comprobador de errores)
.\gradlew.bat build

# Compilar sin ejecutar los tests
.\gradlew.bat build -x test

# Limpiar la carpeta de compilación build/
.\gradlew.bat clean

# Ver todas las tareas disponibles del proyecto
.\gradlew.bat tasks

# Ejecutar la aplicación en local (Spring Boot)
.\gradlew.bat bootRun

# Empaquetar el jar ejecutable
.\gradlew.bat bootJar
java -jar build\libs\ProductosRest-0.0.1-SNAPSHOT.jar

# Compilar sin conexión, usando la caché local de dependencias
.\gradlew.bat build --offline

# Volver a compilar ante cada cambio (se detiene con Ctrl+C)
.\gradlew.bat test --continuous
```

> 💡 **Consejo:** el primer `build` tarda un poco porque descarga Gradle y todas las dependencias; a partir de ahí las siguientes compilaciones se cuentan en segundos gracias al demonio de Gradle, que se queda vivo entre ejecuciones.

> 📝 **Nota:** `bootRun` arranca la aplicación en el puerto 8080, que es el que trae Spring Boot por defecto. Si necesitas otra cosa, se cambia con `server.port` en `src/main/resources/application.properties`. Los ejemplos de esta unidad usan los puertos de la 5165 a la 5179 para no pisar los de las demás unidades.

📌 **Ejemplo real:** cuando le pasas memoria extra a la aplicación antes de arrancar, en Linux y macOS se hace con `export JAVA_OPTS=-Xmx1024m` y en Windows con `$env:JAVA_OPTS="-Xmx1024m"`; Gradle la reenvía a la JVM que arranca el proyecto.

## 4. Dependencias: Gradle y Maven

Las librerías externas no se añaden con un comando: en Gradle se declaran en `build.gradle.kts` y en Maven en el `pom.xml` (la explicación de ambos gestores está en el punto 3). Cada bloque `dependencies` usa una configuración que dice para qué se necesita la librería. Este es el `build.gradle.kts` que genera Initializr con los parámetros de la sección anterior:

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
    implementation("org.springframework.boot:spring-boot-starter-webmvc")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    implementation("org.springframework.boot:spring-boot-starter-security")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    developmentOnly("org.springframework.boot:spring-boot-devtools")
    runtimeOnly("com.h2database:h2")
    testImplementation("org.springframework.boot:spring-boot-starter-webmvc-test")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.withType<JavaCompile> {
    options.encoding = "UTF-8"
}

tasks.withType<Test> {
    useJUnitPlatform()
}
```

- `implementation`: librerías de las que depende tu código, tanto al compilar como al ejecutar
- `testImplementation`: librerías que solo usan los tests, como JUnit y Mockito
- `runtimeOnly`: necesarias al ejecutar, pero no al compilar, como el driver de H2
- `developmentOnly`: solo en desarrollo, como el recargado en vivo de DevTools
- `testRuntimeOnly`: necesarias solo para arrancar los tests

Para mirar qué ha resuelto Gradle por debajo, se usan estos comandos:

```bash
# Árbol completo de dependencias de ejecución
.\gradlew.bat dependencies --configuration runtimeClasspath

# De dónde viene una dependencia concreta y qué versión se ha usado
.\gradlew.bat dependencyInsight --dependency spring-boot-starter-webmvc --configuration runtimeClasspath

# Versiones de Java que detecta Gradle en el equipo
.\gradlew.bat javaToolchains
```

### Maven

```bash
# Compilar, pasar los tests y empaquetar en target/
mvn clean package

# Solo los tests
mvn test

# Arrancar la aplicación de Spring Boot
mvn spring-boot:run

# Árbol de dependencias y descarga de todas ellas
mvn dependency:tree
mvn dependency:resolve

# Compilar sin red o forzando la comprobación de versiones nuevas
mvn -o package
mvn -U clean package

# Generar el wrapper si el proyecto no lo trae
mvn wrapper:wrapper
```

> 📝 **Nota:** Spring Boot trae su propio gestor de versiones y fija la versión de todo el ecosistema que acompaña a cada release. Por eso en el bloque `dependencies` no aparece ningún número al lado de los starters: la versión la pone el plugin de Spring Boot y así no se te desajusta ninguna librería.

> ⚠️ **Advertencia:** si añades una dependencia nueva, guarda el `build.gradle.kts` y vuelve a lanzar `.\gradlew.bat build`: hasta que no lo hagas, el proyecto sigue compilando con el árbol de dependencias anterior.

## 5. Tests

Los tests se escriben en `src/test/java` y se ejecutan con JUnit 5, que es el mismo motor de tests que ya conoces de .NET con NUnit. El bloque `tasks.withType<Test>` del `build.gradle.kts` generado activa la plataforma de JUnit.

```bash
# Ejecutar todos los tests
.\gradlew.bat test

# Solo los de una clase o de un paquete concreto
.\gradlew.bat test --tests "dev.joseluisgs.productos.*"

# El informe de resultados se genera en HTML
# build/reports/tests/test/index.html
```

> 💡 **Consejo:** cuando un test falle, no te limites a leer el resumen de la terminal: abre `build/reports/tests/test/index.html` en el navegador y verás la traza completa, el tiempo de cada test y la diferencia entre lo esperado y lo obtenido.

Si además quieres medir la cobertura de código, se añade el plugin de JaCoCo al bloque `plugins` y se pide el informe:

```kotlin
plugins {
    java
    id("jacoco")
}
```

```bash
# Generar el informe de cobertura
.\gradlew.bat jacocoTestReport
```

El resultado queda en `build/reports/jacoco/test/html/index.html`, con el porcentaje de líneas cubiertas por cada clase.

> 📝 **Nota:** `testRuntimeOnly("org.junit.platform:junit-platform-launcher")` es la línea que arranca los tests desde Gradle; si la borras, `gradlew.bat test` termina sin ejecutar nada y sin avisar de que algo falta.

## 6. Docker

La imagen de un servicio Java lleva dentro el jar empaquetado y una JVM ligera para ejecutarlo. Primero se empaqueta en local, y después se construye la imagen.

```dockerfile
FROM eclipse-temurin:25-jre
COPY build/libs/ProductosRest-0.0.1-SNAPSHOT.jar /app/app.jar
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

```bash
# Construir la imagen
docker build -t productos-rest .

# Levantarla
docker run -p 8080:8080 --rm productos-rest

# Ver qué está corriendo y sus logs
docker ps
docker logs <id-del-contenedor>

# Con docker-compose
docker compose up -d --build
docker compose logs -f
docker compose down
```

Spring Boot sabe construir la imagen él solo, sin necesidad de escribir el Dockerfile, usando los buildpacks:

```bash
# Construir la imagen con los buildpacks de Spring Boot
.\gradlew.bat bootBuildImage
```

> 💡 **Consejo:** antes de tocar Docker, comprueba que `.\gradlew.bat bootJar` funciona en local: el contenedor repite exactamente esos mismos pasos y un error de compilación se ve igual dentro que fuera.

## 7. Git

Estos comandos de Git son los que usarás a diario para controlar versiones de tu código.

```bash
# Estado del repositorio
git status
git status --short

# Añadir cambios
git add -A                  # Todo
git add build.gradle.kts      # Un archivo concreto

# Commitear (los mensajes van en español)
git commit -m "feat: descripción del cambio"
git commit -m "fix: corrección"
git commit -m "docs: documentación"

# Subir y bajar
git push
git pull

# Historial
git log --oneline -10

# Diferencias
git diff
git diff --staged

# Ramas
git checkout -b feature/nueva-funcionalidad
git checkout main
git branch -d feature/nueva-funcionalidad
```

> ⚠️ **Advertencia:** antes de un `git commit`, borra la carpeta `build/` con `.\gradlew.bat clean`. Gradle ya la ignora por defecto, pero si el `.gitignore` del proyecto se toca, los ficheros compilados son el tipo de ruido que más pesa en un repositorio.

> 📝 **Nota:** Esta guía se irá ampliando con los comandos nuevos que aparezcan a medida que avancemos por la unidad.
