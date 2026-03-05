## 1. Objetivo

Implementar un sistema de autenticación donde:

* El usuario introduce username y password.
* Se validan las credenciales.
* Se genera un JWT con fecha de expiración.
* Se registra una auditoría del login.
* Cuando el token expira, el usuario debe volver a autenticarse.

---

## 2. Arquitectura General

### Componentes principales

* User (Entidad de usuario)
* LoginAudit (Entidad de auditoría)
* UserDetailsService personalizado
* JwtService (Generación y validación del token)
* Filtro JWT
* SecurityFilterChain

---

## 3. Entidad User

```java
@Entity
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String username;
    private String password;
    private String role;
}
```

---

## 4. Entidad LoginAudit

```java
@Entity
public class LoginAudit {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String username;
    private LocalDateTime loginDate;
    private boolean success;
    private String ipAddress;
}
```

---

## 5. Servicio de Usuario (UserDetailsService)

```java
@Service
public class CustomUserDetailsService implements UserDetailsService {

    @Autowired
    private UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String username) {

        User user = userRepository.findByUsername(username)
                .orElseThrow(() -> new UsernameNotFoundException("No encontrado"));

        return org.springframework.security.core.userdetails.User
                .builder()
                .username(user.getUsername())
                .password(user.getPassword())
                .roles(user.getRole())
                .build();
    }
}
```

---

## 6. Servicio JWT

### Expiración (7 días)

```java
private final long EXPIRATION = 1000 * 60 * 60 * 24 * 7;
```

### Generación del token

```java
public String generateToken(String username) {

    return Jwts.builder()
            .setSubject(username)
            .setIssuedAt(new Date())
            .setExpiration(new Date(System.currentTimeMillis() + EXPIRATION))
            .signWith(Keys.hmacShaKeyFor(SECRET.getBytes()))
            .compact();
}
```

---

## 7. Endpoint de Login con Auditoría

```java
@PostMapping("/login")
public ResponseEntity<?> login(
        @RequestBody AuthRequest request,
        HttpServletRequest httpRequest) {

    try {

        authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                        request.getUsername(),
                        request.getPassword()
                )
        );

        String token = jwtService.generateToken(request.getUsername());

        saveAudit(request.getUsername(), true, httpRequest);

        return ResponseEntity.ok(new AuthResponse(token));

    } catch (Exception e) {

        saveAudit(request.getUsername(), false, httpRequest);

        throw new RuntimeException("Credenciales inválidas");
    }
}
```

---

## 8. Método de Auditoría

```java
private void saveAudit(String username, boolean success, HttpServletRequest request) {

    LoginAudit audit = new LoginAudit();
    audit.setUsername(username);
    audit.setLoginDate(LocalDateTime.now());
    audit.setSuccess(success);
    audit.setIpAddress(request.getRemoteAddr());

    loginAuditRepository.save(audit);
}
```

---

## 9. Flujo Completo

1. POST /login
2. Validación de credenciales
3. Generación del JWT (7 días)
4. Registro en tabla LoginAudit
5. Cliente guarda token
6. Cliente envía token en cada petición:
   Authorization: Bearer TOKEN
7. Si expira → 401 Unauthorized → nuevo login

---

## 10. Recomendación Profesional

En entornos empresariales:

* Access Token: 15 minutos
* Refresh Token: 7 días
* Guardar Refresh Token en base de datos
* Permitir revocación de tokens
* Registrar auditoría tanto de login como de refresh

---

## 11. Buenas Prácticas

* Usar BCryptPasswordEncoder para contraseñas
* No almacenar claves secretas en código (usar variables de entorno)
* Controlar intentos fallidos
* Registrar IP y fecha en auditoría
* Separar capas: controller, service, repository

---

Documento preparado para uso en proyectos Spring Boot profesionales.
