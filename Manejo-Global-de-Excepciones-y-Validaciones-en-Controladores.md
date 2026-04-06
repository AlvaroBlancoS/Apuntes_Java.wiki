# 📌 Manejo Global de Excepciones y Validaciones en Controladores

## 🧩 Descripción General

Este documento describe la implementación de validaciones en DTOs y un manejador global de excepciones en una API Spring Boot.

---

## ⚠️ Regla Importante para Endpoints

Todos los endpoints **POST** y **PUT** deben incluir:

```java
@Valid
@RequestBody
```

---

## 🧱 Ejemplo de DTO con Validaciones

```java
public class UserRequest {

    @NotNull(message = "El nombre es obligatorio")
    @Size(min = 3, max = 50, message = "El nombre debe tener entre 3 y 50 caracteres")
    private String name;

    @NotNull(message = "El email es obligatorio")
    @Email(message = "El formato del email es inválido")
    private String email;

    @Size(min = 8, message = "La contraseña debe tener al menos 8 caracteres")
    private String password;

    @Pattern(regexp = "^[0-9]{10}$", message = "El teléfono debe tener 10 dígitos")
    private String phone;

    // getters y setters
}
```

---

## 🧪 Ejemplo de Endpoint

```java
@PostMapping("/users")
public ResponseEntity<?> createUser(@Valid @RequestBody UserRequest request) {
    return ResponseEntity.ok("Usuario válido");
}
```

---

## 🌐 GlobalExceptionHandler (Manejo de Errores)

Cuando una validación falla, Spring lanza `MethodArgumentNotValidException`, que es capturada globalmente:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<?> handleValidationErrors(
            MethodArgumentNotValidException ex,
            HttpServletRequest request) {

        FieldError fieldError = ex.getBindingResult()
                .getFieldErrors()
                .stream()
                .findFirst()
                .orElse(null);

        Map<String, Object> response = new HashMap<>();
        response.put("timestamp", LocalDateTime.now());
        response.put("status", 400);
        response.put("error", "Bad Request");
        response.put("code", "VALIDATION_ERROR");

        if (fieldError != null) {
            response.put("message", fieldError.getDefaultMessage());
            response.put("field", fieldError.getField());
            response.put("rejectedValue", fieldError.getRejectedValue());
        }

        response.put("path", request.getRequestURI());

        return ResponseEntity.badRequest().body(response);
    }
}
```

---

## 🔄 Flujo Completo

1. Cliente envía request inválido
2. DTO valida con anotaciones (`@NotNull`, `@Email`, etc.)
3. Spring lanza excepción
4. `GlobalExceptionHandler` captura el error
5. Se devuelve una respuesta estructurada

---

## 🧠 Ejemplo de Respuesta

```json
{
  "timestamp": "2026-04-06T12:00:00",
  "status": 400,
  "error": "Bad Request",
  "code": "VALIDATION_ERROR",
  "message": "El email es obligatorio",
  "field": "email",
  "rejectedValue": null,
  "path": "/users"
}
```

---

## 🚀 Conclusión

- Las validaciones deben definirse en los DTOs
- Siempre usar `@Valid` en controladores
- Centralizar errores con `GlobalExceptionHandler`
