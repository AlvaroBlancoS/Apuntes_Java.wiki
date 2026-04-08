# 🔐 PasswordEncoder en Spring Boot

Guía práctica y clara para entender cómo funciona `PasswordEncoder`, dónde usarlo y buenas prácticas en aplicaciones con Spring Boot.
Antes que nada, es importante de agregar una dependencia:

```xml
<dependency>
     <groupId>org.springframework.boot</groupId>
     <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

---

# 📌 ¿Qué es PasswordEncoder?

`PasswordEncoder` es una interfaz de Spring Security encargada de:

* Encriptar contraseñas
* Verificar contraseñas en login

---

# ⚙️ Métodos principales

## 1. encode()

Convierte una contraseña en texto plano en un hash seguro:

```java
String hash = passwordEncoder.encode("1234");
```

---

## 2. matches()

Verifica si una contraseña coincide con su hash:

```java
passwordEncoder.matches("1234", hash);
```

---

## ⚠️ Error común

```java
hash.equals(passwordEncoder.encode("1234")); // ❌ INCORRECTO
```

Cada hash generado es diferente, aunque la contraseña sea la misma.

---

# 🔐 Implementaciones disponibles

## ✅ BCryptPasswordEncoder (RECOMENDADO)

* Usa salt automáticamente
* Resistente a ataques de fuerza bruta
* Estándar en la industria

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

---

## ⚙️ Configuración avanzada

Puedes aumentar la seguridad:

```java
new BCryptPasswordEncoder(12);
```

Mayor número → más seguro, pero más lento

---

## 🔹 Otros encoders

### NoOpPasswordEncoder

```java
NoOpPasswordEncoder.getInstance();
```

❌ No encripta (solo pruebas)

---

### Pbkdf2PasswordEncoder

* Más configurable
* Usado en entornos exigentes

---

### SCryptPasswordEncoder

* Muy seguro contra ataques por hardware

---

# 🚀 Nivel PRO: DelegatingPasswordEncoder

Permite usar múltiples algoritmos:

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}
```

Ejemplo de hash generado:

```
{bcrypt}$2a$10$abc...
```

✔ Permite migrar algoritmos sin romper usuarios existentes

---

# 🏗️ Dónde usar PasswordEncoder

## ✅ En el Service

```java
user.setPassword(passwordEncoder.encode(dto.getPassword()));
```

---

## ❌ NO en el Mapper

El mapper debe ser solo transformación de datos.

---

# 🔄 Uso en CREATE

```java
public User create(UserDto dto) {
    User user = mapper.convertToEntity(dto);
    user.setPassword(passwordEncoder.encode(dto.getPassword()));
    return repository.save(user);
}
```

---

# 🔄 Uso en UPDATE

```java
if (dto.getPassword() != null) {
    user.setPassword(passwordEncoder.encode(dto.getPassword()));
}
```

---

# 🔑 Uso en LOGIN

```java
if (!passwordEncoder.matches(loginDto.getPassword(), user.getPassword())) {
    throw new RuntimeException("Credenciales inválidas");
}
```
Otra manera de usar en LOGIN

```java
boolean isValid = passwordEncoder.matches(
   dto.getPassword(),      // lo que escribe el usuario
   user.getPassword()      // hash guardado
);
if (!isValid) {
   throw new RuntimeException("Contraseña incorrecta");
}
System.out.println("Login correcto");

```
---

# 🛑 Buenas prácticas

## ✔️ Nunca guardar contraseñas en texto plano

## ✔️ Nunca devolver password en DTO

## ✔️ No usar unique en password

```java
@Column(nullable = false)
private String password;
```

## ✔️ Validar en Service, no en Mapper

# 🧠 Resumen

* PasswordEncoder encripta y valida contraseñas
* BCrypt es el estándar recomendado
* encode() → guardar contraseña
* matches() → validar login
* Va en el Service, no en el Mapper
* Nunca expongas passwords

# 🔐 Configuración básica de SecurityConfig
## 📌 ¿Para qué sirve este código?

Esta clase configura Spring Security para:

- Proveer un PasswordEncoder (para encriptar contraseñas)
- Desactivar la seguridad de endpoints (modo desarrollo)

```java
@Configuration
public class SecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .anyRequest().permitAll()
            );

        return http.build();
    }
}
```
# 🔍 Explicación paso a paso

## 🟢 @Configuration

Indica que esta clase define configuración de Spring.

## 🟢 @Bean PasswordEncoder
```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```
✔ Crea un bean reutilizable en toda la aplicación ✔ Permite inyectar PasswordEncoder con **@Autowired** o **@RequiredArgsConstructor**

## 🔐 ¿Para qué sirve?

- Encriptar contraseñas → encode()
- Verificar contraseñas → matches()

## 🟢 SecurityFilterChain
```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http)
```
✔ Define las reglas de seguridad HTTP ✔ Sustituye a la antigua configuración con **WebSecurityConfigurerAdapter**

## 🔴 csrf().disable()

```java
http.csrf(csrf -> csrf.disable())
```
✔ Desactiva protección CSRF

## 🧠 ¿Qué es CSRF?
Ataques donde un usuario autenticado ejecuta acciones sin querer.
## ⚠️ Importante
- ✔ OK en APIs REST
- ❌ No recomendado en aplicaciones con formularios web

# 🟢 authorizeHttpRequests
```java
authorizeHttpRequests(auth -> auth
    .anyRequest().permitAll()
)
```
✔ Permite acceso a TODOS los endpoints ✔ Desactiva autenticación
---

# 🚀 Resultado final

Con esta configuración:
- ✔ No hay login obligatorio
- ✔ Swagger funciona sin autenticación
- ✔ Puedes usar PasswordEncoder
- ❌ No hay seguridad en la API

# 🧠 ¿Cuándo usar esta configuración?
✅ Desarrollo
- Probar endpoints
- Usar Swagger
- Implementar lógica sin seguridad

# ❌ Producción
- NO usar permitAll()
- NO desactivar CSRF sin control´

# 🔐 Evolución futura
Más adelante deberías:
- Implementar login con UserDetailsService
- Usar PasswordEncoder.matches()
- Añadir JWT
- Proteger endpoints con roles

# 🧠 Resumen
- **@Configuration** → clase de configuración
- **PasswordEncoder** → encriptar contraseñas
- **SecurityFilterChain** → reglas de seguridad
- **permitAll()** → API abierta
- **csrf().disable()** → simplificación para APIs
