
</html>
</body>
<!--StartFragment--><html><head></head><body><h1>📘 Guía de Manejo de Errores en Spring Boot nivel básico</h1><p>Esta guía describe diferentes estrategias para manejar errores en aplicaciones Spring Boot, desde configuraciones básicas hasta un enfoque profesional y escalable.</p><hr><h1>1️⃣ Configuración rápida (application.properties / application.yml)</h1><p>Spring Boot permite controlar qué información se muestra en los errores mediante configuración.</p><h2>📄 application.properties</h2><pre><code class="language-properties">server.error.include-message=never<html>
server.error.include-binding-errors=never
server.error.include-stacktrace=never
server.error.include-exception=false
</code></pre><h2>📄 application.yml</h2><pre><code class="language-yaml">server:
  error:
    include-message: never
    include-binding-errors: never
    include-stacktrace: never
    include-exception: false
</code></pre><h2>🔎 Valores posibles</h2><ul><li><p><code inline="">always</code> → siempre se muestra</p></li><li><p><code inline="">never</code> → nunca se muestra</p></li><li><p><code inline="">on_param</code> → solo si se envía un parámetro en la URL</p></li></ul><p>Ejemplo:</p><pre><code class="language-yaml">server:
  error:
    include-stacktrace: on_param
</code></pre><p>👉 Se activa con:</p><pre><code>GET /endpoint?trace=true
</code></pre><h2>✅ Ventajas</h2><ul><li><p>Rápido y sencillo</p></li><li><p>Sin necesidad de código</p></li></ul><h2>❌ Desventajas</h2><ul><li><p>Poco flexible</p></li><li><p>No permite cambiar la estructura del JSON</p></li></ul><hr><h1>2️⃣ Uso de @ControllerAdvice (Mejor práctica)</h1><p>Permite manejar excepciones globalmente y definir respuestas personalizadas.</p><pre><code class="language-java">@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResponseStatusException.class)
    public ResponseEntity&lt;Map&lt;String, Object&gt;&gt; handleException(ResponseStatusException ex) {

        Map&lt;String, Object&gt; response = new HashMap&lt;&gt;();
        response.put("status", ex.getStatusCode().value());
        response.put("message", ex.getReason());

        return new ResponseEntity&lt;&gt;(response, ex.getStatusCode());
    }
}
</code></pre><h2>✅ Ventajas</h2><ul><li><p>Control total del formato</p></li><li><p>Centralización de errores</p></li><li><p>Ideal para APIs REST</p></body></html><!--EndFragment-->
