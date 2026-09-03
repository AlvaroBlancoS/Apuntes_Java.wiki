> 📌 **Guía pensada para personas con TDAH:** explicaciones cortas, ejemplos sencillos y reglas fáciles de recordar.
>
> 🎯 Objetivo: entender **de dónde recibe datos un Controller de Spring Boot** y cómo **validar esos datos antes de procesarlos**.

---

# 🧠 1. La idea principal

En un Controller de Spring Boot podemos recibir información principalmente de tres sitios:

```text
                    PETICIÓN HTTP
                         │
          ┌──────────────┼──────────────┐
          ↓              ↓              ↓
     URL / ruta       ?parámetros      BODY
          │              │              │
          ↓              ↓              ↓
  @PathVariable     @RequestParam   @RequestBody
```

Y después podemos pedirle a Spring:

```text
@Valid
   ↓
"Comprueba que los datos cumplen las reglas"
```

### 🧠 Regla rápida

```text
@PathVariable  → dato dentro de la ruta
@RequestParam  → dato después de ?
@RequestBody   → dato dentro del BODY
@Valid         → valida el objeto recibido
```

---

# 🔴 2. `@PathVariable`

## ¿Qué significa?

`@PathVariable` obtiene un valor que forma parte de la **ruta de la URL**.

Ejemplo:

```http
GET /users/25
```

El `25` forma parte de la ruta.

```java
@GetMapping("/users/{id}")
public User getUser(@PathVariable Long id) {
    return userService.findById(id);
}
```

Spring hace:

```text
/users/25
       ↓
id = 25
```

## 🧠 Para recordarlo

> **PathVariable = parte de la PATH (ruta).**

Se suele utilizar para identificar **qué recurso queremos**.

Ejemplos:

```text
/users/25
/products/100
/customers/7
/orders/52
```

---

# 🟡 3. `@RequestParam`

## ¿Qué significa?

`@RequestParam` obtiene valores que aparecen en la URL **después de `?`**.

Ejemplo:

```http
GET /users?page=2
```

Controller:

```java
@GetMapping("/users")
public List<User> getUsers(@RequestParam int page) {
    return userService.findUsers(page);
}
```

Spring obtiene:

```text
?page=2
      ↓
page = 2
```

## Varios parámetros

URL:

```http
GET /users?page=2&size=20
```

Controller:

```java
@GetMapping("/users")
public List<User> getUsers(
        @RequestParam int page,
        @RequestParam int size
) {
    ...
}
```

Tenemos:

```text
/users?page=2&size=20
       │       │
       │       └── size
       └────────── page
```

## ¿Para qué se suele utilizar?

Especialmente para:

- filtros
- búsquedas
- paginación
- ordenación
- opciones

Ejemplos:

```text
/products?name=iphone

/products?category=mobile

/products?page=2&size=10

/products?sort=name
```

## 🧠 Para recordarlo

> **RequestParam = parámetros después de `?`.**

---

# 🟢 4. `@RequestBody`

## ¿Qué significa?

`@RequestBody` obtiene información del **cuerpo (body) de la petición HTTP**.

Es muy habitual utilizarlo cuando enviamos un JSON.

Ejemplo:

```http
POST /users
```

Body:

```json
{
    "name": "Álvaro",
    "email": "alvaro@email.com"
}
```

Controller:

```java
@PostMapping("/users")
public User createUser(@RequestBody User user) {
    return userService.create(user);
}
```

Spring convierte el JSON en un objeto Java:

```text
JSON
 ↓
@RequestBody
 ↓
User
```

Normalmente esta conversión se realiza mediante Jackson.

---

# 🧠 5. Diferencia entre los tres

Imagina esta petición:

```http
PUT /products/50?notify=true
```

Body:

```json
{
    "name": "Teclado",
    "price": 35.99
}
```

Controller:

```java
@PutMapping("/products/{id}")
public Product updateProduct(
        @PathVariable Long id,
        @RequestParam boolean notify,
        @RequestBody Product product
) {
    return productService.update(id, notify, product);
}
```

Spring obtiene:

```text
/products/50
         ↑
    @PathVariable
         ↓
       id = 50
```

```text
?notify=true
 ↑
@RequestParam
     ↓
notify = true
```

Y:

```json
{
    "name": "Teclado",
    "price": 35.99
}
```

se convierte en:

```java
Product product
```

gracias a:

```java
@RequestBody
```

---

# 🎯 6. Chuleta definitiva

Cuando veas una URL, busca **dónde está el dato**.

## 🔴 Está dentro de la ruta

```text
/users/25
       ↑
```

Usa:

```java
@PathVariable
```

---

## 🟡 Está después de `?`

```text
/users?page=2
       ↑
```

Usa:

```java
@RequestParam
```

---

## 🟢 Está dentro del JSON/body

```json
{
    "name": "Álvaro"
}
```

Usa:

```java
@RequestBody
```

---

# 🧩 7. ¿Qué es `@Valid`?

Aquí aparece otro concepto importante.

`@Valid` **no define las reglas de validación**.

Su función es decirle a Spring:

> "Valida este objeto utilizando las reglas que tiene definidas."

Por ejemplo:

```java
@Valid @RequestBody UserCreateDto dto
```

Significa:

```text
@RequestBody
     ↓
recibe el JSON
     ↓
lo convierte en UserCreateDto
     ↓
@Valid
     ↓
comprueba las validaciones
```

---

# 🔵 8. Las anotaciones de validación

Las reglas se definen mediante anotaciones como:

```java
@NotNull
@NotBlank
@Email
@Size
@Min
@Max
@Pattern
```

Ejemplo:

```java
public class UserCreateDto {

    @NotBlank(message = "El nombre es obligatorio")
    private String name;

    @NotBlank(message = "El correo es obligatorio")
    @Email(message = "El correo electrónico no tiene un formato válido")
    private String email;

    @NotBlank(message = "La contraseña es obligatoria")
    @Size(
        min = 10,
        message = "La contraseña debe tener al menos 10 caracteres"
    )
    private String password;
}
```

Aquí tenemos:

```text
name
 ↓
@NotBlank
 ↓
No puede estar vacío
```

```text
email
 ↓
@NotBlank
 ↓
No puede estar vacío

@Email
 ↓
Debe tener formato de correo
```

```text
password
 ↓
@NotBlank
 ↓
No puede estar vacío

@Size(min = 10)
 ↓
Mínimo 10 caracteres
```

---

# 🧠 9. Diferencia entre `@Valid` y `@Email`, `@Size`, etc.

Esta parte es MUY importante.

No son lo mismo.

## Las reglas

```java
@NotBlank
@Email
@Size
@Min
@Max
```

dicen:

> "Estas son las condiciones que debe cumplir el dato."

## `@Valid`

```java
@Valid
```

dice:

> "Spring, comprueba esas condiciones."

### 🧠 Analogía

Piensa en un examen:

```text
@Email
@Size
@NotBlank
    ↓
son las preguntas/reglas
```

Y:

```text
@Valid
   ↓
es quien dice:
"vamos a corregir el examen"
```

---

# 🚀 10. `@Valid` con `@RequestBody`

Este es uno de los casos más importantes en una API REST.

DTO:

```java
public class UserCreateDto {

    @NotBlank(message = "El nombre es obligatorio")
    private String name;

    @NotBlank(message = "El correo es obligatorio")
    @Email(message = "El correo electrónico no tiene un formato válido")
    private String email;

    @NotBlank(message = "La contraseña es obligatoria")
    @Size(min = 10, message = "La contraseña debe tener al menos 10 caracteres")
    private String password;
}
```

Controller:

```java
@PostMapping("/users")
public User createUser(
        @Valid @RequestBody UserCreateDto dto
) {
    return userService.create(dto);
}
```

---

# 🔄 11. ¿Qué ocurre cuando llega una petición?

El cliente envía:

```json
{
    "name": "",
    "email": "hola",
    "password": "123"
}
```

Spring hace aproximadamente esto:

```text
JSON
 ↓
@RequestBody
 ↓
UserCreateDto
 ↓
@Valid
 ↓
¿Cumple las reglas?
```

Comprueba:

```text
name
 ↓
@NotBlank
 ↓
❌
```

```text
email
 ↓
@Email
 ↓
❌
```

```text
password
 ↓
@Size(min = 10)
 ↓
❌
```

Por tanto, la petición falla.

---

# ⚠️ 12. ¿`@Valid` solamente sirve para `@RequestBody`?

❌ **No.**

`@Valid` se utiliza principalmente para validar objetos, pero la validación en Spring también puede aplicarse a parámetros individuales mediante la validación de métodos.

Por ejemplo, un `@RequestParam` puede tener una restricción:

```java
@RequestParam
@Min(1)
int page
```

Y un `@PathVariable` también:

```java
@PathVariable
@Min(1)
Long id
```

Dependiendo de la configuración y versión de Spring, para validar parámetros de métodos puede ser necesario habilitar la validación de métodos, por ejemplo con:

```java
@Validated
```

en el Controller.

Ejemplo:

```java
@Validated
@RestController
public class UserController {

    @GetMapping("/users")
    public List<User> getUsers(
            @RequestParam
            @Min(1)
            int page
    ) {
        ...
    }
}
```

---

# 🧠 13. Pero no confundas una cosa

`@Valid` **no comprueba que un correo electrónico exista realmente**.

Por ejemplo:

```text
pepe@pepito.com
```

puede cumplir:

```java
@Email
```

porque tiene un formato válido.

Pero eso no significa que el buzón exista.

Igualmente:

```java
@Size(min = 10)
```

solo comprueba el tamaño.

Por ejemplo:

```text
123456789
```

tiene 9 caracteres:

```text
❌
```

Mientras:

```text
1234567890
```

tiene 10:

```text
✅
```

No significa que sea una contraseña segura.

---

# 💥 14. ¿Hay que crear una excepción?

Aquí hay una distinción importante.

Cuando `@Valid` encuentra errores, Spring genera una excepción de validación.

Para un `@RequestBody` validado, una excepción habitual es:

```java
MethodArgumentNotValidException
```

Por defecto Spring puede responder con:

```text
HTTP 400 Bad Request
```

Pero normalmente queremos controlar el formato del error.

---

# 🛠️ 15. `@RestControllerAdvice`

En lugar de poner `try/catch` en cada Controller, podemos centralizar los errores.

Creamos:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidation(
            MethodArgumentNotValidException ex
    ) {

        Map<String, String> errors = new HashMap<>();

        ex.getBindingResult()
                .getFieldErrors()
                .forEach(error ->
                        errors.put(
                                error.getField(),
                                error.getDefaultMessage()
                        )
                );

        return ResponseEntity
                .badRequest()
                .body(errors);
    }
}
```

---

# 🧠 16. ¿Qué hace este `GlobalExceptionHandler`?

Su trabajo es:

```text
Error de validación
       ↓
@RestControllerAdvice
       ↓
@ExceptionHandler
       ↓
captura la excepción
       ↓
crea una respuesta
       ↓
HTTP 400
```

Por ejemplo:

```json
{
    "name": "El nombre es obligatorio",
    "email": "El correo electrónico no tiene un formato válido",
    "password": "La contraseña debe tener al menos 10 caracteres"
}
```

---

# 🎯 17. Flujo completo

Este es el flujo que conviene memorizar:

```text
                CLIENTE
                   │
                   ↓
              HTTP REQUEST
                   │
          ┌────────┼────────┐
          ↓        ↓        ↓
       Path     Params     Body
          │        │        │
          ↓        ↓        ↓
   @PathVariable  @RequestParam  @RequestBody
                              │
                              ↓
                            DTO
                              │
                              ↓
                            @Valid
                              │
                       ┌──────┴──────┐
                       ↓             ↓
                    VÁLIDO        INVÁLIDO
                       │             │
                       ↓             ↓
                    Service     Excepción
                                     │
                                     ↓
                           @RestControllerAdvice
                                     │
                                     ↓
                                  HTTP 400
```

---

# 🧠 18. Ejemplo completo

## DTO

```java
public class UserCreateDto {

    @NotBlank(message = "El nombre es obligatorio")
    private String name;

    @NotBlank(message = "El correo es obligatorio")
    @Email(message = "El correo electrónico no tiene un formato válido")
    private String email;

    @NotBlank(message = "La contraseña es obligatoria")
    @Size(
        min = 10,
        message = "La contraseña debe tener al menos 10 caracteres"
    )
    private String password;
}
```

## Controller

```java
@PostMapping("/users")
public User createUser(
        @Valid @RequestBody UserCreateDto dto
) {
    return userService.create(dto);
}
```

## Error handler

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidation(
            MethodArgumentNotValidException ex
    ) {

        Map<String, String> errors = new HashMap<>();

        ex.getBindingResult()
                .getFieldErrors()
                .forEach(error ->
                        errors.put(
                                error.getField(),
                                error.getDefaultMessage()
                        )
                );

        return ResponseEntity
                .badRequest()
                .body(errors);
    }
}
```

---

# 📌 19. No hagas esto

No es recomendable repetir un `try/catch` de validación en cada Controller:

```java
@PostMapping("/users")
public User createUser(...) {

    try {
        ...
    } catch (...) {
        ...
    }
}
```

Si tienes muchos Controllers:

```text
UserController
ProductController
CustomerController
OrderController
...
```

terminarías repitiendo la misma lógica.

Mejor:

```text
                    Controllers
                         │
                         ↓
              GlobalExceptionHandler
                         │
                         ↓
                 errores centralizados
```

---

# 🧠 20. La chuleta final

## ¿Dónde está el dato?

```text
/users/25
       ↑
       │
       └── @PathVariable
```

```text
/users?page=2
       ↑
       │
       └── @RequestParam
```

```json
{
    "name": "Álvaro"
}
```

```text
       ↑
       │
       └── @RequestBody
```

---

## ¿Qué hace `@Valid`?

```text
@Valid
  ↓
"Comprueba las reglas de validación"
```

---

## ¿Qué hacen las anotaciones?

```text
@NotBlank  → no vacío
@NotNull   → no null
@Email     → formato email
@Size      → tamaño
@Min       → mínimo
@Max       → máximo
@Pattern   → patrón
```

---

## ¿Qué pasa si falla?

```text
@Valid
  ↓
validación falla
  ↓
excepción
  ↓
@RestControllerAdvice
  ↓
HTTP 400
  ↓
JSON con los errores
```

---

# 🏆 21. Regla de oro para TDAH

Si mañana se te olvida todo, recuerda solamente esto:

```text
🔴 @PathVariable
   ↓
   /users/25
   "¿QUÉ recurso?"

🟡 @RequestParam
   ↓
   /users?page=2
   "¿QUÉ opciones/filtros?"

🟢 @RequestBody
   ↓
   { "name": "Álvaro" }
   "¿QUÉ información envío?"

🔵 @Valid
   ↓
   "¿Los datos cumplen las reglas?"
```

Y para una petición típica de registro:

```java
@PostMapping("/users")
public User createUser(
        @Valid @RequestBody UserCreateDto dto
) {
    return userService.create(dto);
}
```

👉 **`@RequestBody` recibe el DTO.**

👉 **`@Valid` activa la validación.**

👉 **`@NotBlank`, `@Email`, `@Size`, etc. definen las reglas.**

👉 **`@RestControllerAdvice` permite gestionar los errores de forma centralizada.**

---

# 📚 22. Resumen en una sola imagen mental

```text
             PETICIÓN HTTP
                   │
        ┌──────────┼──────────┐
        ↓          ↓          ↓
      /25       ?page=2      JSON
        │          │           │
        ↓          ↓           ↓
   PathVariable RequestParam RequestBody
                               │
                               ↓
                              DTO
                               │
                               ↓
                             @Valid
                               │
                         ┌─────┴─────┐
                         ↓           ↓
                       ✅ OK        ❌ ERROR
                         │           │
                         ↓           ↓
                      Service   ExceptionHandler
```
# required

Si dejamos por defecto:
```java
@RequestParam String name
```
El campo es obligatoriamente de enviar. Sin embargo, si agregamos una _required=false_:
```java
@RequestParam(required = false) String name
```
Ya es un campo opcional. 

Un campo obligatorio no es necesario poner required = true. Sin poner required es obligatorio enviarlo.

Regla para **TDAH**
```md
required = true
      ↓
🔴 OBLIGATORIO
"TIENE que venir"


required = false
      ↓
🟢 OPCIONAL
"Puede venir o NO venir"
```

 
> 💡 **No intentes memorizar todo de golpe. Primero memoriza los tres sitios: `PATH`, `PARAM`, `BODY`. Después añade `@Valid`. Por último, si es necesario agregar required=false**
