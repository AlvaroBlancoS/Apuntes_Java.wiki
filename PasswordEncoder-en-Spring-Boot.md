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

---

# 🧠 Resumen

* PasswordEncoder encripta y valida contraseñas
* BCrypt es el estándar recomendado
* encode() → guardar contraseña
* matches() → validar login
* Va en el Service, no en el Mapper
* Nunca expongas passwords
