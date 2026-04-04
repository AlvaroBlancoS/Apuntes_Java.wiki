<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📦 Dependencias comunes en Spring Boot</h1><p>Este documento describe las dependencias más utilizadas en proyectos Spring Boot, explicando su propósito y cuándo usarlas.</p><hr><h2>🔹 jakarta.annotation-api</h2><pre><code class="language-xml">&lt;dependency&gt;
    &lt;groupId&gt;jakarta.annotation&lt;/groupId&gt;
    &lt;artifactId&gt;jakarta.annotation-api&lt;/artifactId&gt;
    &lt;version&gt;2.1.1&lt;/version&gt;
&lt;/dependency&gt;
</code></pre><h3>📌 ¿Qué es?</h3><p>Proporciona anotaciones estándar de Java bajo el namespace moderno <code inline="">jakarta.*</code>.</p><h3>🧠 Uso común</h3><ul><li><p><code inline="">@PostConstruct</code> → ejecutar código después de crear el bean</p></li><li><p><code inline="">@PreDestroy</code> → ejecutar antes de destruir el bean</p></li><li><p><code inline="">@Resource</code> → inyección de dependencias</p></li></ul><h3>⚠️ Nota</h3><p>Es la versión <strong>moderna</strong> (Jakarta EE). Sustituye a <code inline="">javax.annotation</code>.</p><hr><h2>🔹 javax.annotation-api</h2><pre><code class="language-xml">&lt;dependency&gt;
    &lt;groupId&gt;javax.annotation&lt;/groupId&gt;
    &lt;artifactId&gt;javax.annotation-api&lt;/artifactId&gt;
    &lt;version&gt;1.3.2&lt;/version&gt;
&lt;/dependency&gt;
</code></pre><h3>📌 ¿Qué es?</h3><p>Versión antigua de las anotaciones estándar (<code inline="">javax.*</code>).</p><h3>🧠 Uso común</h3><p>Igual que <code inline="">jakarta.annotation</code>, pero en proyectos legacy.</p><h3>⚠️ Nota importante</h3><ul><li><p>❌ No mezclar con <code inline="">jakarta.annotation</code></p></li><li><p>✅ Usar solo si trabajas con versiones antiguas de Spring / Java EE</p></li></ul><hr><h2>🔹 spring-boot-dependencies</h2><pre><code class="language-xml">&lt;dependency&gt;
    &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
    &lt;artifactId&gt;spring-boot-dependencies&lt;/artifactId&gt;
    &lt;version&gt;${spring.boot.version}&lt;/version&gt;
    &lt;type&gt;pom&lt;/type&gt;
    &lt;scope&gt;import&lt;/scope&gt;
&lt;/dependency&gt;
</code></pre><h3>📌 ¿Qué es?</h3><p>BOM (Bill of Materials) de Spring Boot.</p><h3>🧠 ¿Para qué sirve?</h3><ul><li><p>Gestiona versiones automáticamente</p></li><li><p>Evita conflictos de dependencias</p></li><li><p>Permite no especificar versiones manualmente</p></li></ul><h3>✅ Ejemplo</h3><pre><code class="language-xml">&lt;dependency&gt;
    &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
    &lt;artifactId&gt;spring-boot-starter-web&lt;/artifactId&gt;
&lt;/dependency&gt;
</code></pre><p>👉 No necesitas poner versión.</p><hr><h2>🔹 Lombok</h2><pre><code class="language-xml">&lt;dependency&gt;
    &lt;groupId&gt;org.projectlombok&lt;/groupId&gt;
    &lt;artifactId&gt;lombok&lt;/artifactId&gt;
    &lt;version&gt;${lombok.version}&lt;/version&gt;
&lt;/dependency&gt;
</code></pre><h3>📌 ¿Qué es?</h3><p>Librería que reduce código repetitivo en Java.</p><h3>🧠 Anotaciones más usadas</h3><ul><li><p><code inline="">@Getter</code> / <code inline="">@Setter</code></p></li><li><p><code inline="">@Builder</code></p></li><li><p><code inline="">@NoArgsConstructor</code> / <code inline="">@AllArgsConstructor</code></p></li><li><p><code inline="">@Data</code></p></li><li><p><code inline="">@Slf4j</code></p></li></ul><h3>🚀 Ejemplo</h3><pre><code class="language-java">@Data
@Builder
public class User {
    private Long id;
    private String name;
}
</code></pre><h3>⚠️ Requisitos</h3><ul><li><p>Plugin instalado en el IDE</p></li><li><p>Habilitar annotation processing</p></li></ul><hr><h2>🔹 swagger-annotations</h2><pre><code class="language-xml">&lt;dependency&gt;
    &lt;groupId&gt;io.swagger.core.v3&lt;/groupId&gt;
    &lt;artifactId&gt;swagger-annotations&lt;/artifactId&gt;
    &lt;version&gt;2.2.22&lt;/version&gt;
&lt;/dependency&gt;
</code></pre><h3>📌 ¿Qué es?</h3><p>Permite documentar APIs REST mediante anotaciones.</p><h3>🧠 Ejemplo</h3><pre><code class="language-java">@Operation(summary = "Obtener usuario por ID")
@ApiResponse(responseCode = "200", description = "Usuario encontrado")
</code></pre><h3>🧩 Uso</h3><p>Se usa junto con OpenAPI / Swagger UI.</p><hr><h2>🔹 springdoc-openapi-starter-webmvc-ui</h2><pre><code class="language-xml">&lt;dependency&gt;
    &lt;groupId&gt;org.springdoc&lt;/groupId&gt;
    &lt;artifactId&gt;springdoc-openapi-starter-webmvc-ui&lt;/artifactId&gt;
    &lt;version&gt;2.5.0&lt;/version&gt;
&lt;/dependency&gt;
</code></pre><h3>📌 ¿Qué es?</h3><p>Genera automáticamente documentación OpenAPI + interfaz Swagger UI.</p><h3>🌐 Acceso</h3><pre><code>http://localhost:8080/swagger-ui.html
</code></pre><h3>🧠 Ventajas</h3><ul><li><p>Detecta endpoints automáticamente</p></li><li><p>Integra con anotaciones Swagger</p></li><li><p>No requiere configuración compleja</p></li></ul><hr><h2>🔹 spring-boot-devtools</h2><pre><code class="language-xml">&lt;dependency&gt;
    &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
    &lt;artifactId&gt;spring-boot-devtools&lt;/artifactId&gt;
    &lt;scope&gt;runtime&lt;/scope&gt;
&lt;/dependency&gt;
</code></pre><h3>📌 ¿Qué es?</h3><p>Herramienta para desarrollo que mejora productividad.</p><h3>🚀 Funcionalidades</h3><ul><li><p>🔄 Reinicio automático al cambiar código</p></li><li><p>⚡ LiveReload (recarga navegador)</p></li><li><p>🧠 Cachés deshabilitados en desarrollo</p></li></ul><h3>⚠️ Importante</h3><ul><li><p>Solo usar en desarrollo</p></li><li><p>No incluir en producción</p></li></ul><hr><h1>🧾 Resumen rápido</h1>
Dependencia | Uso principal
-- | --
jakarta.annotation | Anotaciones modernas
javax.annotation | Anotaciones legacy
spring-boot-dependencies | Gestión de versiones
Lombok | Reducir código
swagger-annotations | Documentar API
springdoc-openapi | UI Swagger automática
devtools | Desarrollo rápido

<hr><h1>💡 Recomendación</h1><p>Para proyectos nuevos:</p><ul><li><p>✅ Usa <code inline="">jakarta.annotation</code></p></li><li><p>❌ Evita <code inline="">javax.annotation</code></p></li><li><p>✅ Usa <code inline="">springdoc-openapi</code> en lugar de configuraciones manuales Swagger</p></li></ul><hr></body></html><!--EndFragment-->
</body>
</html>