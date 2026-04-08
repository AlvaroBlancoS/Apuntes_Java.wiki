# 📘 Guía Completa de Anotaciones en Spring Boot

## 🧱 1. Validación de Datos --- Jakarta Validation

Permiten validar automáticamente los datos que llegan a tu API.

### Anotaciones clave

-   `@NotNull` → No permite null
-   `@NotBlank` → No permite vacío ni espacios
-   `@NotEmpty` → No permite colecciones vacías
-   `@Email` → Valida formato email
-   `@Size(min, max)` → Longitud
-   `@Pattern` → Regex
-   `@Min / @Max` → Rango numérico

### Ejemplo

``` java
public class UserDto {

    @NotBlank(message = "El nombre es obligatorio")
    private String name;

    @Email
    private String email;
}
```

------------------------------------------------------------------------

## 🔄 2. Jackson (JSON)

Controla cómo se serializan los objetos.

### Anotaciones clave

-   `@JsonProperty`
-   `@JsonIgnore`
-   `@JsonInclude`
-   `@JsonFormat`

### Ejemplo

``` java
public class UserDto {

    @JsonProperty(access = JsonProperty.Access.READ_ONLY)
    private UUID id;

    @JsonIgnore
    private String internalCode;
}
```

------------------------------------------------------------------------

## ⚙️ 3. Lombok

Reduce código repetitivo.

### Anotaciones clave

-   `@Getter`, `@Setter`
-   `@Builder`
-   `@NoArgsConstructor`
-   `@AllArgsConstructor`

### Ejemplo

``` java
@Getter
@Setter
@Builder
public class UserDto {
    private String name;
}
```

------------------------------------------------------------------------

## 📄 4. OpenAPI (Swagger)

Documenta automáticamente tu API.

### Anotaciones clave

####  `@Operation` : Es la anotación principal para documentar una operación HTTP.
👉 Es básicamente el “título + descripción” del endpoint en Swagger UI.
🔑** Propiedades importantes**
<table>
  <tr>
    <th>Propiedad</th>
    <th>Uso</th>
  </tr>
  <tr>
    <td>summary</td>
    <td>Descripción corta (lo primero que se ve)</td>
  </tr>
  <tr>
    <td>description</td>
    <td>Explicación más detallada</td>
  </tr>
  <tr>
    <td>tags</td>
    <td>Agrupa el endpoint</td>
  </tr>  
  <tr>
    <td>parameters</td>
    <td>Documenta parámetros manualmente</td>
  </tr> 
  <tr>
    <td>requestBody</td>
    <td>Describe el body</td>
  </tr> 
  <tr>
    <td>responses</td>
    <td>Alternativa a @ApiResponse</td>
  </tr> 
</table>

Ejemplo básico:
``` java
@Operation(
    summary = "Crear usuario",
    description = "Registra un nuevo usuario en el sistema"
)
@PostMapping
public ResponseEntity<UserDto> create(@RequestBody UserDto dto) {
    return ResponseEntity.ok(dto);
}
```
💡 **Cuándo usarlo**
- ✔ Siempre que tengas un endpoint
- ✔ Para que Swagger no muestre cosas genéricas
- ✔ Para APIs públicas o microservicios

#### `@ApiResponse` : Define las respuestas posibles del endpoint. 👉 Muy importante: Swagger por defecto NO sabe tus errores, esto se lo dices tú con esto.
🔑 **Propiedades importantes**
<table>
  <tr>
    <th>Propiedad</th>
    <th>Uso</th>
  </tr>
  <tr>
    <td>responseCode</td>
    <td>Código HTTP (200, 404, etc.)</td>
  </tr>
  <tr>
    <td>description</td>
    <td>Qué significa esa respuesta</td>
  </tr>
  <tr>
    <td>content</td>
    <td>Qué devuelve (JSON, DTO, etc.)</td>
  </tr>
</table>

Ejemplo básico:

``` java
@ApiResponse(responseCode = "200", description = "Usuario creado")
@ApiResponse(responseCode = "400", description = "Datos inválidos")
@ApiResponse(responseCode = "409", description = "Usuario ya existe")
```

Ejemplo avanzado (con body).

``` java
@ApiResponse(
    responseCode = "200",
    description = "Usuario encontrado",
    content = @Content(
        mediaType = "application/json",
        schema = @Schema(implementation = UserDto.class)
    )
)
```

💡 **Buenas prácticas**
1. ✔ Documenta mínimo:
- 200 / 201 → éxito
- 400 → validación
- 404 → no encontrado
- 500 → error interno
2. ✔ Si tienes un ErrorDTO, úsalo aquí 🔥

#### `@Tag` : Agrupa endpoints en Swagger UI.
👉 Es lo que crea secciones tipo:
- Usuarios
- Productos
- Pedidos

🔑 **Propiedades importantes**
<table>
  <tr>
    <th>Propiedad</th>
    <th>Uso</th>
  </tr>
  <tr>
    <td>name</td>
    <td>description</td>
  </tr>
  <tr>
    <td>description</td>
    <td>Explicación del grupo</td>
  </tr>
</table>

Ejemplo

``` java
@Tag(
    name = "Usuarios",
    description = "Operaciones relacionadas con usuarios"
)
@RestController
@RequestMapping("/users")
public class UserController {
}
```
🎯 **Resultado en Swagger**
En lugar de ver endpoints desordenados:
❌ /users, /orders, /auth mezclados

Verás:

✅ **Usuarios**
- POST /users
- GET /users
✅ **Pedidos**
- GET /orders

💡 **Cuándo usarlo**
- ✔ Siempre (esencial para APIs medianas/grandes)
- ✔ Muy útil en microservicios

🧩 **Cómo trabajan juntos**
Ejemplo completo:
``` java
@RestController
@RequestMapping("/users")
@Tag(name = "Usuarios", description = "Gestión de usuarios")
public class UserController {

    @PostMapping
    @Operation(
        summary = "Crear usuario",
        description = "Registra un usuario en el sistema"
    )
    @ApiResponse(responseCode = "201", description = "Usuario creado")
    @ApiResponse(responseCode = "400", description = "Datos inválidos")
    public ResponseEntity<UserDto> create(@RequestBody UserDto dto) {
        return ResponseEntity.status(HttpStatus.CREATED).body(dto);
    }
}
```
## 🧠 Resumen mental (muy importante)
Piensa así:
- @Tag → 📁 Carpeta (grupo)
- @Operation → 📄 Archivo (endpoint)
- @ApiResponse → 📤 Resultados posibles

## 🚀 Tip PRO (nivel senior)
Si no documentas @ApiResponse, tu API en Swagger:
- ❌ Parece simple pero incompleta
- ❌ No refleja errores reales
- ❌ No sirve como contrato
✔ Una buena documentación OpenAPI = API autoexplicativa
------------------------------------------------------------------------

## 🌐 5. Spring

Controladores y endpoints.

### Anotaciones clave

####  `@RestController`
🧠 **¿Qué es?**
Define una clave  como **controlador REST**
👉 Es una combinación de:
- `@Controller`
- `@ResponseBody`

💡 Es decir: todos los métodos devuelven JSON automáticamente.

Ejemplo: 
``` java
@RestController
public class UserController {

    @GetMapping("/hello")
    public String hello() {
        return "Hola mundo";
    }
}
```
🎯 **Qué hace realmente**
- ✔ Recibe peticiones HTTP
- ✔ Devuelve respuestas en JSON (o texto)
- ✔ Es el punto de entrada de tu API

####   `@RequestMapping`
🧠 **¿Qué es?**
Define la ruta base de un controlador o endpoint.
📌 **Se puede usar en:**
- Clase → ruta base
- Método → ruta específica

------------------Está sin terminar---------------------
####   `@GetMapping`, `@PostMapping`
####   `@RequestBody`
####   `@PathVariable`
####   `@RequestParam`
####   `@Valid`

### Ejemplo

``` java
@RestController
@RequestMapping("/users")
public class UserController {

    @PostMapping
    public ResponseEntity<?> create(@Valid @RequestBody UserDto dto) {
        return ResponseEntity.ok(dto);
    }
}
```

------------------------------------------------------------------------

## 🧠 Conclusión

Estas anotaciones permiten construir APIs limpias, validadas y
documentadas.
