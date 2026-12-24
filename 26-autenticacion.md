- [26. Autenticación con JWT y Spring Security](#26-autenticación-con-jwt-y-spring-security)
  - [26.1. Autenticación frente a autorización](#261-autenticación-frente-a-autorización)
  - [26.2. Spring Security: qué trae al proyecto](#262-spring-security-qué-trae-al-proyecto)
  - [26.3. Usuarios y contraseñas cifradas](#263-usuarios-y-contraseñas-cifradas)
  - [26.4. Registro y sesión: el servicio de autenticación](#264-registro-y-sesión-el-servicio-de-autenticación)
  - [26.5. El token JWT](#265-el-token-jwt)
  - [26.6. JwtService: generar, extraer y verificar](#266-jwtservice-generar-extraer-y-verificar)
  - [26.7. El filtro de autenticación](#267-el-filtro-de-autenticación)
  - [26.8. La cadena de seguridad](#268-la-cadena-de-seguridad)
  - [26.9. El controlador de sesión](#269-el-controlador-de-sesión)
  - [26.10. Buenas prácticas](#2610-buenas-prácticas)
  - [26.11. Reto: API de Funkos con JWT](#2611-reto-api-de-funkos-con-jwt)
    - [26.11.1. Contexto](#26111-contexto)
    - [26.11.2. Modelo de datos](#26112-modelo-de-datos)
    - [26.11.3. Almacenamiento](#26113-almacenamiento)
    - [26.11.4. Retos](#26114-retos)



# 26. Autenticación con JWT y Spring Security

> 💡 **Punto de partida:** abres Netflix en la tele y en dos segundos estás dentro con tu cuenta; abres la API que hay detrás y no te pide nada. Entre medias hubo un registro, una contraseña que nadie vio en claro y un token que acompaña cada petición. En este punto montas ese circuito completo con Spring Security y JWT.

En este punto aprenderás a distinguir autenticación de autorización, a cifrar contraseñas, a generar y verificar tokens JWT, a interceptar cada petición con un filtro y a declarar qué rutas piden sesión.

**Objetivos de aprendizaje:**

- Diferenciar autenticación y autorización con tus palabras
- Configurar Spring Security con una cadena de seguridad
- Registrar usuarios con contraseñas cifradas con `PasswordEncoder`
- Explicar la estructura de un token JWT
- Generar, extraer y verificar tokens con `JwtService`
- Interceptar las peticiones con un filtro de autenticación
- Exponer el registro y el inicio de sesión en un controlador

📌 **Ejemplo real:** cuando inicias sesión en Spotify desde el móvil, el servidor te devuelve un token; a partir de ahí, cada petición lo lleva sin volver a pedirte la contraseña. Ese token es exactamente el que vas a construir.

## 26.1. Autenticación frente a autorización

Los dos conceptos se confunden siempre, y la distinción es sencilla:

- **Autenticación**: quién eres. Usuario y contraseña en el login, y después el token que lo acredita.
- **Autorización**: qué puedes hacer. Que un usuario vea su perfil y un administrador gestione el catálogo.

Primero se autentica (punto 26) y después se autoriza (punto 27). En Spring Security las dos piezas conviven en la misma cadena de filtros.

## 26.2. Spring Security: qué trae al proyecto

Una sola dependencia y el comportamiento cambia:

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-security")

    // Tokens JWT (Auth0 java-jwt)
    implementation("com.auth0:java-jwt:4.4.0")

    // Para probar la seguridad
    testImplementation("org.springframework.security:spring-security-test")
}
```

Al añadirlo, Spring Security activa por defecto:

- **Todas las peticiones piden autenticación**, con un login generado en `/login`.
- **Contraseñas cifradas** con un codificador por defecto.
- **CSRF habilitado**, que para APIs con token se desactiva.

Esas reglas por defecto existen para no empezar de cero; en un servicio con JWT se sustituyen por tu propia cadena de seguridad, que es el apartado 26.8.

> 📝 **Nota:** el starter trae también la parrilla de pruebas (`spring-security-test`) con las anotaciones `@WithMockUser` que usarás en el punto 27.

## 26.3. Usuarios y contraseñas cifradas

La entidad de usuario implementa la interfaz `UserDetails`, que Spring Security necesita para trabajar con ella:

```java
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import java.util.Collection;
import java.util.List;

@Entity
@Table(name = "usuarios")
public class Usuario implements UserDetails
{
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String email;

    @Column(nullable = false)
    private String password;

    @Enumerated(EnumType.STRING)
    private Rol rol;

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities()
    {
        return List.of(new SimpleGrantedAuthority("ROLE_" + rol.name()));
    }

    @Override
    public String getUsername()
    {
        return email;   // en esta API, el usuario es el email
    }

    @Override
    public boolean isAccountNonExpired() { return true; }

    @Override
    public boolean isAccountNonLocked() { return true; }

    @Override
    public boolean isCredentialsNonExpired() { return true; }

    @Override
    public boolean isEnabled() { return true; }

    // Getters y setters...
}

public enum Rol
{
    USER,
    ADMIN
}
```

Dos detalles que deciden que la autorización funcione:

- **La contraseña viaja cifrada**: `passwordEncoder.encode(...)` en el registro; nunca en claro.
- **El prefijo `ROLE_`**: `hasRole("ADMIN")` busca exactamente la autoridad `ROLE_ADMIN`; sin el prefijo, la comprobación falla siempre.

Y el servicio que busca al usuario por su nombre:

```java
@Service
public class UsuarioService implements UserDetailsService
{
    private final UsuarioRepository repositorio;

    public UsuarioService(UsuarioRepository repositorio)
    {
        this.repositorio = repositorio;
    }

    @Override
    public UserDetails loadUserByUsername(String username)
    {
        return repositorio.findByEmail(username)
                .orElseThrow(() -> new UsernameNotFoundException("No existe el usuario " + username));
    }
}
```

## 26.4. Registro y sesión: el servicio de autenticación

El circuito de registro y de inicio de sesión vive en un servicio propio. El registro cifra la contraseña y devuelve el primer token; la sesión comprueba las credenciales con el `AuthenticationManager` y emite el suyo:

```java
public interface AutenticacionService
{
    RespuestaToken registrar(SolicitudRegistro solicitud);

    RespuestaToken iniciarSesion(SolicitudInicioSesion solicitud);
}
```

```java
@Service
public class AutenticacionServiceImpl implements AutenticacionService
{
    private final UsuarioRepository repositorio;
    private final PasswordEncoder codificador;
    private final JwtService jwtService;
    private final AuthenticationManager gestor;

    public AutenticacionServiceImpl(UsuarioRepository repositorio,
                                    PasswordEncoder codificador,
                                    JwtService jwtService,
                                    AuthenticationManager gestor)
    {
        this.repositorio = repositorio;
        this.codificador = codificador;
        this.jwtService = jwtService;
        this.gestor = gestor;
    }

    @Override
    public RespuestaToken registrar(SolicitudRegistro solicitud)
    {
        Usuario usuario = new Usuario();
        usuario.setEmail(solicitud.email());
        usuario.setPassword(codificador.encode(solicitud.password()));
        usuario.setRol(Rol.USER);
        repositorio.save(usuario);

        return new RespuestaToken(jwtService.generarToken(usuario));
    }

    @Override
    public RespuestaToken iniciarSesion(SolicitudInicioSesion solicitud)
    {
        // Lanza excepción si las credenciales no son válidas
        gestor.authenticate(
                new UsernamePasswordAuthenticationToken(solicitud.email(), solicitud.password()));

        Usuario usuario = repositorio.findByEmail(solicitud.email())
                .orElseThrow(() -> new UsernameNotFoundException("No existe el usuario"));

        return new RespuestaToken(jwtService.generarToken(usuario));
    }
}
```

Los tres tipos de datos son records sin lógica, como los del punto 18:

```java
public record SolicitudRegistro(String email, String password) { }

public record SolicitudInicioSesion(String email, String password) { }

public record RespuestaToken(String token) { }
```

## 26.5. El token JWT

Un JWT es una cadena de tres partes separadas por puntos: `cabecera.cuerpo.firma`.

| Parte | Qué contiene |
|-------|--------------|
| **Cabecera** | El algoritmo y el tipo de token |
| **Cuerpo** | Las claims: quién (`sub`), cuándo se emitió, cuándo caduca y datos propios |
| **Firma** | El sello calculado con la clave secreta: garantiza que nadie lo ha modificado |

La firma es lo que hace confiable el token: cualquiera puede leerlo, pero solo quien tiene la clave puede crear uno válido o alterarlo sin que se note.

📌 **Ejemplo real:** el billete de una entrada lleva datos que cualquiera lee (fecha, sala) y un sello que solo la taquilla sabe reproducir; copiar el billete sin el sello no sirve para entrar.

## 26.6. JwtService: generar, extraer y verificar

El servicio de tokens es el corazón del punto. Con Auth0 `java-jwt`, generar y verificar son pocas líneas:

```java
import com.auth0.jwt.JWT;
import com.auth0.jwt.algorithms.Algorithm;
import com.auth0.jwt.interfaces.DecodedJWT;

@Service
public class JwtService
{
    @Value("${jwt.secret}")
    private String claveSecreta;

    @Value("${jwt.expiration}")
    private long caducidadSegundos;

    /** Genera el token para un usuario. */
    public String generarToken(UserDetails usuario)
    {
        Date ahora = new Date();
        Date caduca = new Date(ahora.getTime() + caducidadSegundos * 1000);

        return JWT.create()
                .withSubject(usuario.getUsername())
                .withIssuedAt(ahora)
                .withExpiresAt(caduca)
                .sign(Algorithm.HMAC512(claveSecreta));
    }

    /** Extrae el usuario del token, VERIFICANDO la firma y la caducidad. */
    public String extraerUsuario(String token)
    {
        DecodedJWT verificado = JWT.require(Algorithm.HMAC512(claveSecreta))
                .build()
                .verify(token);
        return verificado.getSubject();
    }

    /** Comprueba si el token sigue siendo válido para ese usuario. */
    public boolean esValido(String token, UserDetails usuario)
    {
        try
        {
            String emisor = extraerUsuario(token);
            return emisor.equals(usuario.getUsername());
        }
        catch (Exception e)
        {
            return false;   // firma inválida o caducado
        }
    }
}
```

Y la configuración que alimenta al servicio, con las mismas claves en fichero y en código:

```properties
# application.properties
jwt.secret=clave-secreta-muy-larga-para-hmac512
jwt.expiration=86400
```

> ⚠️ **Advertencia:** el error clásico es decodificar sin verificar: `JWT.decode(token)` solo lee el contenido, y cualquier persona podría mandar un token inventado. Siempre `JWT.require(algorithm).build().verify(token)`, que comprueba firma y caducidad.

## 26.7. El filtro de autenticación

Spring Security es una cadena de filtros; el tuyo se coloca al principio y convierte el token de la cabecera en un usuario autenticado en el contexto:

```java
@Component
public class JwtFiltroAutenticacion extends OncePerRequestFilter
{
    private final JwtService jwtService;
    private final UsuarioService usuarioService;

    public JwtFiltroAutenticacion(JwtService jwtService, UsuarioService usuarioService)
    {
        this.jwtService = jwtService;
        this.usuarioService = usuarioService;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException
    {
        String cabecera = request.getHeader("Authorization");

        // Sin cabecera o sin "Bearer ": pasamos al resto de la cadena
        if (cabecera == null || !cabecera.startsWith("Bearer "))
        {
            filterChain.doFilter(request, response);
            return;
        }

        String token = cabecera.substring(7);

        try
        {
            String email = jwtService.extraerUsuario(token);

            // Solo montamos el contexto si nadie está autenticado ya
            if (SecurityContextHolder.getContext().getAuthentication() == null)
            {
                UserDetails usuario = usuarioService.loadUserByUsername(email);

                if (jwtService.esValido(token, usuario))
                {
                    var autenticacion = new UsernamePasswordAuthenticationToken(
                            usuario, null, usuario.getAuthorities());
                    SecurityContextHolder.getContext().setAuthentication(autenticacion);
                }
            }
        }
        catch (Exception e)
        {
            // Token inválido o caducado: seguimos sin autenticar
            SecurityContextHolder.clearContext();
        }

        filterChain.doFilter(request, response);
    }
}
```

El patrón es el de cualquier filtro del punto 14: leer, decidir, y pasar la petición con `filterChain.doFilter`. La diferencia es que aquí el filtro rellena el contexto de seguridad, que es lo que la autorización leerá después.

## 26.8. La cadena de seguridad

La configuración reemplaza las reglas por defecto: qué rutas quedan abiertas, qué filtro se coloca y que no haya sesiones de servidor:

```java
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
import org.springframework.session.web.http.CookieSerializer;

@Configuration
@EnableWebSecurity
public class SeguridadConfig
{
    private final JwtFiltroAutenticacion jwtFiltro;

    public SeguridadConfig(JwtFiltroAutenticacion jwtFiltro)
    {
        this.jwtFiltro = jwtFiltro;
    }

    @Bean
    public SecurityFilterChain seguridadFilterChain(HttpSecurity http) throws Exception
    {
        http
                // Sin CSRF: las APIs con token no usan cookies de formulario
                .csrf(csrf -> csrf.disable())
                // Registro y sesión abiertos; el resto pide token
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/auth/**").permitAll()
                        .anyRequest().authenticated())
                // Sin sesión en el servidor: cada petición lleva su token
                .sessionManagement(session -> session
                        .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                // El filtro JWT corre antes del de autenticación estándar
                .addFilterBefore(jwtFiltro, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }

    @Bean
    public PasswordEncoder codificador()
    {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public AuthenticationManager gestorAutenticacion(AuthenticationConfiguration configuracion)
            throws Exception
    {
        return configuracion.getAuthenticationManager();
    }
}
```

Las cuatro piezas y su papel:

| Pieza | Papel |
|-------|-------|
| **`permitAll` en `/auth/**`** | El registro y el login no piden token |
| **`STATELESS`** | No hay sesión en servidor: el token es todo el estado |
| **`addFilterBefore`** | Tu filtro JWT se ejecuta antes del estándar |
| **`PasswordEncoder` / `AuthenticationManager`** | Los bean que usan el registro y la sesión |

> 📝 **Nota:** definir esta cadena sustituye la configuración por defecto de Spring Boot: a partir de aquí, las reglas son las tuyas.

## 26.9. El controlador de sesión

El último eslabón: las dos rutas que hablan con el navegador o con el cliente:

```java
@RestController
@RequestMapping("/auth")
public class AutenticacionController
{
    private final AutenticacionService servicio;

    public AutenticacionController(AutenticacionService servicio)
    {
        this.servicio = servicio;
    }

    @PostMapping("/registrar")
    public ResponseEntity<RespuestaToken> registrar(@Valid @RequestBody SolicitudRegistro solicitud)
    {
        return ResponseEntity.status(201).body(servicio.registrar(solicitud));
    }

    @PostMapping("/sesion")
    public ResponseEntity<RespuestaToken> iniciarSesion(
            @Valid @RequestBody SolicitudInicioSesion solicitud)
    {
        return ResponseEntity.ok(servicio.iniciarSesion(solicitud));
    }
}
```

La prueba del circuito completo, con `curl` o PowerShell:

```powershell
# Registrar y guardarse el token
$body = '{"email":"ana@correo.es","password":"Password1!"}'
$respuesta = Invoke-WebRequest -Uri http://localhost:8080/auth/registrar -Method Post `
    -ContentType "application/json" -Body $body -UseBasicParsing
$token = ($respuesta.Content | ConvertFrom-Json).token

# Usarlo en una petición protegida
Invoke-WebRequest -Uri http://localhost:8080/productos -UseBasicParsing `
    -Headers @{ Authorization = "Bearer $token" }
```

📌 **Ejemplo real:** el flujo de "registrar" y "entrar" de cualquier aplicación con cuenta propia es literalmente este: dos rutas abiertas que devuelven un token, y el resto de la API que lo exige.

## 26.10. Buenas prácticas

- **Nunca la contraseña en claro**: siempre `passwordEncoder.encode` antes de guardar.
- **Claves por variable de entorno**: `jwt.secret` no va a ningún repositorio.
- **Verifica siempre la firma**: `verify`, nunca `decode` a secas.
- **Caducidad corta en tokens de acceso**: horas, no días.
- **`STATELESS`** si usas JWT: la sesión del servidor solo duplica el estado.
- **El filtro no decide la autorización**: solo llena el contexto; el qué-puede-hacer es del punto 27.
- **401, no 403**, cuando falta o caduca el token: el problema es de identidad, no de permiso.

## 26.11. Reto: API de Funkos con JWT

### 26.11.1. Contexto

La API de FunkoApp está abierta a cualquiera. El encargo: registro y sesión con contraseña cifrada, filtro JWT en todas las peticiones, y el catálogo solo accesible con token válido.

### 26.11.2. Modelo de datos

La entidad de usuario con su rol, tal como en el apartado 26.3:

```java
@Entity
@Table(name = "usuarios")
public class Usuario implements UserDetails
{
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String email;

    @Column(nullable = false)
    private String password;

    @Enumerated(EnumType.STRING)
    private Rol rol;

    // UserDetails: autoridades con ROLE_, username = email...
}

public enum Rol
{
    USER,
    ADMIN
}
```

### 26.11.3. Almacenamiento

El repositorio de usuarios y la configuración que lo conecta con el filtro:

```java
@Repository
public interface UsuarioRepository extends JpaRepository<Usuario, Long>
{
    Optional<Usuario> findByEmail(String email);
}
```

```properties
# application.properties
jwt.secret=cambiar-por-una-clave-larga-en-produccion
jwt.expiration=86400
```

### 26.11.4. Retos

1. **En papel primero:** dibuja en una hoja el viaje de un token: desde el registro hasta una petición protegida, con el filtro y el contexto en medio
2. Añade `spring-boot-starter-security` y `java-jwt` al `build.gradle.kts` y comprueba que el arranque pide credenciales por defecto
3. Escribe el `JwtService` del apartado 26.6 con generación y `verify`; comprueba que un token alterado a mano se rechaza
4. Escribe el filtro `JwtFiltroAutenticacion` y la `SeguridadConfig` con `/auth/**` abierta y el resto autenticado
5. Crea el controlador con `/auth/registrar` y `/auth/sesion` y pruébalos con `Invoke-WebRequest`
6. Comprueba que `GET /productos` sin token responde `401` y con token responde `200`
7. Registra dos usuarios y verifica que las contraseñas guardadas no están en claro en la base de datos

**Puntos extra:**

- Añade un `@PreAuthorize` a una ruta de administración y comprueba que un `USER` recibe `403`
- Pon la caducidad a 5 segundos y comprueba cómo el token deja de servir

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Autenticación / autorización** | Quién eres frente a qué puedes hacer |
| **`starter-security`** | Protege todo por defecto; tú reescribes las reglas |
| **`PasswordEncoder`** | Cifra contraseñas con BCrypt |
| **JWT** | `cabecera.cuerpo.firma`; la firma garantiza el contenido |
| **`JwtService`** | Genera, extraer y verifica con `verify` |
| **Filtro JWT** | Convierte la cabecera en usuario autenticado |
| **`SecurityFilterChain`** | Rutas abiertas, sin sesión y orden de filtros |
| **`STATELESS`** | El token es todo el estado de la sesión |

**¿Qué viene después?**

En el siguiente punto llega la segunda mitad del circuito: una vez sabemos quién es, decidimos qué puede hacer con los roles, las autoridades y las anotaciones de método.
