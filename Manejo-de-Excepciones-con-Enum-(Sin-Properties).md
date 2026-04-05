# 📘 Manejo de Excepciones con Enum (Sin Properties)

## 🎯 Objetivo

Reemplazar `messages.properties` por un Enum de errores que contenga:

-   Código de error
-   Mensaje
-   HTTP Status

------------------------------------------------------------------------

## 🧩 Enum de Errores

``` java
public enum ErrorCode {

    USER_NOT_FOUND("error.user.notfound", "El usuario no fue encontrado", HttpStatus.NOT_FOUND),
    USER_INVALID("error.user.invalid", "Datos de usuario inválidos", HttpStatus.BAD_REQUEST),
    INTERNAL_ERROR("error.internal", "Error interno del servidor", HttpStatus.INTERNAL_SERVER_ERROR);

    private final String code;
    private final String message;
    private final HttpStatus status;

    ErrorCode(String code, String message, HttpStatus status) {
        this.code = code;
        this.message = message;
        this.status = status;
    }

    public String getCode() { return code; }
    public String getMessage() { return message; }
    public HttpStatus getStatus() { return status; }
}
```

------------------------------------------------------------------------

## 🧱 Excepción Personalizada

``` java
public class CustomException extends RuntimeException {

    private final ErrorCode errorCode;

    public CustomException(ErrorCode errorCode) {
        super(errorCode.getMessage());
        this.errorCode = errorCode;
    }

    public ErrorCode getErrorCode() {
        return errorCode;
    }
}
```

------------------------------------------------------------------------

## 🧠 Handler Global

``` java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(CustomException.class)
    public ResponseEntity<ErrorResponse> handleCustomException(
            CustomException ex,
            HttpServletRequest request) {

        ErrorCode errorCode = ex.getErrorCode();

        ErrorResponse error = new ErrorResponse();
        error.setTimestamp(LocalDateTime.now());
        error.setStatus(errorCode.getStatus().value());
        error.setError(errorCode.getStatus().getReasonPhrase());
        error.setCode(errorCode.getCode());
        error.setMessage(errorCode.getMessage());
        error.setPath(request.getRequestURI());

        return new ResponseEntity<>(error, errorCode.getStatus());
    }
}
```

------------------------------------------------------------------------

## 🚀 Uso

``` java
if (user == null) {
    throw new CustomException(ErrorCode.USER_NOT_FOUND);
}
```

------------------------------------------------------------------------

## ✅ Ejemplo de Respuesta

``` json
{
  "timestamp": "2026-04-04T12:00:00",
  "status": 404,
  "error": "Not Found",
  "code": "error.user.notfound",
  "message": "El usuario no fue encontrado",
  "path": "/api/users/1"
}
```

------------------------------------------------------------------------

## ⚖️ Enum vs Properties
<table>
  <tr>
    <th>Característica</th>
    <th>Enum</th>
    <th>Properties</th>
  </tr>
  <tr>
    <td>Tipado fuerte</td>
    <td>✅</td>
    <td>❌</td>
  </tr>
  <tr>
    <td>Refactorización</td>
    <td>✅</td>
    <td>❌</td>
  </tr>
  <tr>
    <td>Multi-idioma</td>
    <td>❌</td>
    <td>✅</td>
  </tr>
  <tr>
    <td>Externalización</td>
    <td>❌</td>
    <td>✅</td>
  </tr>  
</table>
------------------------------------------------------------------------

## 💡 Recomendación

Usar Enum cuando no necesitas internacionalización y quieres control
total desde código.
