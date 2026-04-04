# 📘 Manejo de Excepciones Personalizadas con Messages Properties

## 🎯 Objetivo

Implementar un manejo de errores consistente en la API que:

-   Use excepciones personalizadas
-   Obtenga mensajes desde archivos `.properties`
-   Devuelva un DTO estándar de error

------------------------------------------------------------------------

## 🧱 DTO de Respuesta de Error

``` java
public class ErrorResponse {
    private LocalDateTime timestamp;
    private int status;
    private String error;
    private String code;
    private String message;
    private String path;
}
```

------------------------------------------------------------------------

## ⚙️ Archivo de Mensajes (messages.properties)

``` properties
error.user.notfound=El usuario no fue encontrado
error.user.invalid=Datos de usuario inválidos
error.internal=Error interno del servidor
```

------------------------------------------------------------------------

## 🧩 Excepción Personalizada

``` java
public class CustomException extends RuntimeException {

    private final String code;
    private final HttpStatus status;

    public CustomException(String code, HttpStatus status) {
        super(code);
        this.code = code;
        this.status = status;
    }

    public String getCode() {
        return code;
    }

    public HttpStatus getStatus() {
        return status;
    }
}
```

------------------------------------------------------------------------

## 🌐 Configuración de MessageSource

``` java
@Bean
public MessageSource messageSource() {
    ResourceBundleMessageSource messageSource = new ResourceBundleMessageSource();
    messageSource.setBasename("messages");
    messageSource.setDefaultEncoding("UTF-8");
    return messageSource;
}
```

------------------------------------------------------------------------

## 🧠 Manejo Global de Excepciones

``` java
@RestControllerAdvice
public class GlobalExceptionHandler {

    private final MessageSource messageSource;

    public GlobalExceptionHandler(MessageSource messageSource) {
        this.messageSource = messageSource;
    }

    @ExceptionHandler(CustomException.class)
    public ResponseEntity<ErrorResponse> handleCustomException(
            CustomException ex,
            HttpServletRequest request,
            Locale locale) {

        String message = messageSource.getMessage(ex.getCode(), null, locale);

        ErrorResponse error = new ErrorResponse();
        error.setTimestamp(LocalDateTime.now());
        error.setStatus(ex.getStatus().value());
        error.setError(ex.getStatus().getReasonPhrase());
        error.setCode(ex.getCode());
        error.setMessage(message);
        error.setPath(request.getRequestURI());

        return new ResponseEntity<>(error, ex.getStatus());
    }
}
```

------------------------------------------------------------------------

## 🚀 Uso

``` java
if (user == null) {
    throw new CustomException("error.user.notfound", HttpStatus.NOT_FOUND);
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
