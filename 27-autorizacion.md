- [27. Autorización: roles, permisos y políticas](#27-autorización-roles-permisos-y-políticas)
  - [27.1. Una vez dentro, ¿qué puedes hacer?](#271-una-vez-dentro-qué-puedes-hacer)
  - [27.2. Roles y autoridades](#272-roles-y-autoridades)
  - [27.3. Autorización en la cadena de seguridad](#273-autorización-en-la-cadena-de-seguridad)
  - [27.4. Autorización por método con @PreAuthorize](#274-autorización-por-método-con-preauthorize)
  - [27.5. El usuario en el controlador: @AuthenticationPrincipal](#275-el-usuario-en-el-controlador-authenticationprincipal)
  - [27.6. 401 Frente a 403](#276-401-frente-a-403)
  - [27.7. Probando la autorización con @WithMockUser](#277-probando-la-autorización-con-withmockuser)
  - [27.8. Buenas prácticas](#278-buenas-prácticas)
  - [27.9. Reto: roles y permisos en FunkoApp](#279-reto-roles-y-permisos-en-funkoapp)
    - [27.9.1. Contexto](#2791-contexto)
    - [27.9.2. Modelo de datos](#2792-modelo-de-datos)
    - [27.9.3. Almacenamiento](#2793-almacenamiento)
    - [27.9.4. Retos](#2794-retos)



# 27. Autorización: roles, permisos y políticas

> 💡 **Punto de partida:** el usuario ya está identificado con su token, pero acaba de pedir el borrado de todo el catálogo desde su cuenta normal. La identidad no basta: hace falta decidir quién puede qué. En este punto montas esa segunda barrera con los mecanismos de autorización de Spring Security.

En este punto aprenderás a trabajar con roles y autoridades, a declarar permisos en la cadena de seguridad, a usar `@PreAuthorize` en los métodos, a leer el usuario autenticado en el controlador y a probar todo con dobles de usuario.

**Objetivos de aprendizaje:**

- Distinguir roles de autoridades y el papel del prefijo `ROLE_`
- Declarar permisos por ruta en la cadena de seguridad
- Proteger métodos con `@EnableMethodSecurity` y `@PreAuthorize`
- Leer el usuario autenticado con `@AuthenticationPrincipal`
- Diferenciar las respuestas `401` y `403`
- Probar la autorización con `@WithMockUser`

📌 **Ejemplo real:** en el panel de administración de cualquier plataforma, el mismo botón de "borrar" está en la pantalla de todos, pero solo responde para los administradores: el control decide en el servidor, no en la interfaz.

## 27.1. Una vez dentro, ¿qué puedes hacer?

La autorización contesta a la segunda pregunta. Y se resuelve en dos planos que conviene distinguir:

- **Por ruta**: qué endpoints pide qué rol, declarado en la cadena de seguridad.
- **Por método**: qué operaciones concretas están protegidas, con anotaciones en el código.

El primer plano es la puerta principal; el segundo añade precisión dentro de la aplicación. Los dos usan los mismos conceptos de roles y autoridades.

## 27.2. Roles y autoridades

Una **autoridad** es la etiqueta más fina: `ROLE_ADMIN`, `ROLE_USER`, `PRODUCTO_LEER`. Un **rol** es un grupo de autoridades que se asigna de una vez. En Spring Security la distinción es mecánica:

| Concepto | Cómo se declara | Cómo se comprueba |
|----------|-----------------|-------------------|
| **Rol** | `hasRole("ADMIN")` | Spring busca `ROLE_ADMIN` por ti |
| **Autoridad** | `hasAuthority("PRODUCTO_LEER")` | Tiene que coincidir exacto |

Y la regla que ya viste en el punto 26: quien asigna la etiqueta lleva el prefijo:

```java
@Override
public Collection<? extends GrantedAuthority> getAuthorities()
{
    // Spring añade "ROLE_" por ti al usar hasRole; aquí se lo ponemos
    return List.of(new SimpleGrantedAuthority("ROLE_" + rol.name()));
}
```

📌 **Ejemplo real:** en un hospital, "médico" es un rol (con todo lo que implica) y "prescribir opiáceos" es una autoridad concreta que puede tener también un enfermero con permisos especiales.

## 27.3. Autorización en la cadena de seguridad

Las reglas por ruta se declaran en la `SeguridadConfig` del punto anterior, con `requestMatchers`:

```java
@Bean
public SecurityFilterChain seguridadFilterChain(HttpSecurity http) throws Exception
{
    http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                    // Abierto a cualquiera
                    .requestMatchers("/auth/**").permitAll()
                    .requestMatchers("/info").permitAll()

                    // Solo con rol de administrador
                    .requestMatchers("/funkos", "/funkos/**").hasRole("ADMIN")

                    // Cualquier usuario autenticado
                    .requestMatchers("/perfil/**").authenticated()

                    // Y lo que quede, autenticado también
                    .anyRequest().authenticated())
            .sessionManagement(session -> session
                    .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .addFilterBefore(jwtFiltro, UsernamePasswordAuthenticationFilter.class);

    return http.build();
}
```

El vocabulario completo de estas reglas:

| Regla | Efecto |
|-------|--------|
| **`permitAll()`** | Abierto, sin identidad |
| **`authenticated()`** | Cualquiera identificado |
| **`hasRole("X")`** | Identificado con el rol X |
| **`hasAnyRole("X", "Y")`** | Con cualquiera de esos roles |
| **`hasAuthority("a")`** | Con esa autoridad exacta |
| **`denyAll()`** | Nadie |

> ⚠️ **Advertencia:** el orden dentro de `authorizeHttpRequests` importa: Spring evalúa en cascada y se queda con la primera regla que aplique. Pon lo más específico antes que lo general, y `anyRequest` siempre al final.

## 27.4. Autorización por método con @PreAuthorize

La cadena protege rutas; dentro de la aplicación, las anotaciones protegen operaciones concretas. Se habilitan con `@EnableMethodSecurity` en la configuración:

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity   // activa @PreAuthorize, @PostAuthorize y compañía
public class SeguridadConfig
{
    // ... la cadena de seguridad del apartado anterior
}
```

Y se aplican en los controladores o servicios:

```java
import org.springframework.security.access.prepost.PreAuthorize;

@RestController
@RequestMapping("/funkos")
public class FunkosController
{
    @GetMapping
    public List<Funko> listar()
    {
        // Cualquier usuario autenticado puede ver el catálogo
        return servicio.findAll();
    }

    @PostMapping
    @PreAuthorize("hasRole('ADMIN')")
    public ResponseEntity<Funko> create(@RequestBody Funko funko)
    {
        // Solo los administradores dan de alta
        return ResponseEntity.status(201).body(servicio.create(funko));
    }

    @DeleteMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN')")
    public ResponseEntity<Void> delete(@PathVariable long id)
    {
        servicio.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

El texto de la expresión es un lenguaje de SpEL con toda la potencia: `hasRole('ADMIN')`, `hasAnyRole('ADMIN', 'GESTOR')`, `hasAuthority('PRODUCTO_LEER')` y combinaciones con `and` y `or`.

> 📝 **Nota:** `@EnableMethodSecurity` es el que existe desde Spring Security 6; la anotación antigua `@EnableGlobalMethodSecurity` está obsoleta y no debe usarse.

📌 **Ejemplo real:** el botón de moderación de cualquier red social está en todos los perfiles; la comprobación real es un `@PreAuthorize` del servidor que responde `403` a quien no es moderador.

## 27.5. El usuario en el controlador: @AuthenticationPrincipal

A veces el método necesita saber quién pregunta: para devolver solo lo suyo o para registrar quién actuó.

```java
import org.springframework.security.core.annotation.AuthenticationPrincipal;

@GetMapping("/perfil")
public ResponseEntity<Map<String, Object>> perfil(@AuthenticationPrincipal Usuario usuario)
{
    return ResponseEntity.ok(Map.of(
            "email", usuario.getEmail(),
            "rol", usuario.getRol().name()));
}
```

`@AuthenticationPrincipal` inyecta el usuario que montó el filtro del punto 26; si no hay nadie autenticado, la propia cadena de seguridad lo impide antes de llegar al método.

## 27.6. 401 Frente a 403

Los dos códigos se confunden, y el matiz importa para el cliente:

| Código | Significado | Cuándo |
|--------|-------------|--------|
| **`401 Unauthorized`** | No sé quién eres | Sin token, token caducado o firma inválida |
| **`403 Forbidden`** | Sé quién eres y no puedes | Autenticado, pero sin el rol o la autoridad |

La regla práctica: si el cliente puede arreglarse volviendo a identificarse, es `401`; si el problema es de permisos, `403` y no hay token que valga. El material antiguo mezclaba los dos; con el circuito del punto 26, el `401` lo emite el filtro cuando el token no vale y el `403` llega de la autorización.

## 27.7. Probando la autorización con @WithMockUser

Spring Security trae anotaciones de prueba que montan un usuario sin pasar por el login:

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.csrf;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.withUser;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.delete;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(FunkosController.class)
class FunkosAutorizacionTest
{
    @Autowired
    private MockMvc mockMvc;

    @Test
    void sinTokenResponde401() throws Exception
    {
        mockMvc.perform(delete("/funkos/1"))
                .andExpect(status().isUnauthorized());
    }

    @Test
    void usuarioNormalResponde403() throws Exception
    {
        mockMvc.perform(delete("/funkos/1")
                        .with(withUser("ana@correo.es").roles("USER")))
                .andExpect(status().isForbidden());
    }

    @Test
    void administradorResponde204() throws Exception
    {
        mockMvc.perform(delete("/funkos/1")
                        .with(withUser("admin@correo.es").roles("ADMIN")))
                .andExpect(status().isNoContent());
    }
}
```

También existe la anotación `@WithMockUser(roles = "ADMIN")` sobre el método de test, para el caso más directo. Las tres pruebas cubren las tres respuestas del circuito: sin identidad, con rol insuficiente y con permiso.

> 💡 **Consejo:** escribe siempre el test de la denegación (`403`) junto al de la aceptación; un `@PreAuthorize` que no se prueba parece que funciona hasta que alguien lo toca.

## 27.8. Buenas prácticas

- **El prefijo `ROLE_` en las autoridades**, o `hasRole` no encontrará nada.
- **Rutas específicas antes que generales** en la cadena, y `anyRequest` al final.
- **`@EnableMethodSecurity`** si usas anotaciones; nunca la versión obsoleta.
- **401 y 403 con significado propio**: identidad frente a permiso.
- **Prueba las tres respuestas**: `401`, `403` y `200` para cada recurso protegido.
- **Menos privilegios**: el rol por defecto de un alta nueva, `USER`, nunca `ADMIN`.
- **La autorización no sustituye la validación**: un administrador también envía datos correctos.

## 27.9. Reto: roles y permisos en FunkoApp

### 27.9.1. Contexto

FunkoApp ya autentica con JWT; ahora toca el segundo barrero: el catálogo se lee con cualquier sesión, las altas y bajas son de administrador, y el perfil lo ve cada cual con lo suyo. Todo probado con las tres respuestas.

### 27.9.2. Modelo de datos

El usuario con su rol, del apartado 26.3, que es quien aporta las autoridades:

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

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities()
    {
        return List.of(new SimpleGrantedAuthority("ROLE_" + rol.name()));
    }

    // Resto de UserDetails: username = email, cuentas siempre válidas...
}

public enum Rol
{
    USER,
    ADMIN
}
```

### 27.9.3. Almacenamiento

La configuración que combina la cadena con la anotación de método:

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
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
                .csrf(csrf -> csrf.disable())
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/auth/**").permitAll()
                        .requestMatchers("/funkos/**").authenticated()
                        .anyRequest().authenticated())
                .sessionManagement(session -> session
                        .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .addFilterBefore(jwtFiltro, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }
}
```

### 27.9.4. Retos

1. **En papel primero:** dibuja la tabla de rutas de tu API y anota en cada fila qué regla de la cadena le corresponde
2. Añade `@EnableMethodSecurity` a la configuración y comprueba que el arranque sigue limpio
3. Protege `POST` y `DELETE` de `/funkos` con `@PreAuthorize("hasRole('ADMIN')")`
4. Añade `@AuthenticationPrincipal` a `GET /perfil` y devuelve el email del usuario
5. Prueba con `Invoke-WebRequest`: sin token → `401`; con token de `USER` en un `DELETE` → `403`; con token de `ADMIN` → `204`
6. Escribe el test del apartado 27.7 con `withUser(...).roles(...)` para las tres respuestas
7. Crea un usuario `ADMIN` en la base de comprueba que puede dar de alta y un `USER` que no

**Puntos extra:**

- Añade una autoridad fina `PRODUCTO_LEER` y protégela con `hasAuthority` en vez de con el rol
- Escribe un `@PostAuthorize` que compruebe que solo puedes leer tu propio perfil

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Rol vs autoridad** | Grupo de permisos frente a etiqueta concreta |
| **Prefijo `ROLE_`** | Lo añades al crear las autoridades; `hasRole` lo busca |
| **`requestMatchers`** | Reglas por ruta en la cadena de seguridad |
| **`@EnableMethodSecurity`** | Activa las anotaciones de método (la versión vigente) |
| **`@PreAuthorize`** | Protege un método con una expresión de permisos |
| **`@AuthenticationPrincipal`** | El usuario autenticado llega al controlador |
| **401 / 403** | Sin identidad frente a sin permiso |
| **`@WithMockUser` / `withUser`** | Usuarios de prueba sin pasar por el login |

**¿Qué viene después?**

Con esto cierra la seguridad del apartado; en el siguiente punto llega el tiempo real: notificaciones que el servidor emite sin que nadie las pida.
