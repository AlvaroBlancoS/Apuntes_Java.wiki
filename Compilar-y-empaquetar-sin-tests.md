Explicación sencilla de dos comandos de Maven que se saltan los tests.

# ¿Qué hace `mvn clean package -Dmaven.test.skip=true`?

Se divide en tres partes:

1. **`mvn clean`**: borra la carpeta `target/`. Es como "limpiar" lo que se generó antes para empezar de cero.
2. **`package`**: compila el código y crea el archivo final (un `.jar` o `.war`).
3. **`-Dmaven.test.skip=true`**: le dice a Maven que **se salte los tests por completo**.

# Diferencia importante: "no ejecutar" vs "no compilar"

| Opción | ¿Compila los tests? | ¿Ejecuta los tests? |
|---|---|---|
| `-DskipTests` | Sí | No |
| `-Dmaven.test.skip=true` | No | No |

Por eso el texto dice "sin ejecutar **ni compilar** tests". Con `maven.test.skip=true` Maven ignora los tests del todo. Es más rápido, y útil si los tests tienen errores de compilación o tardan mucho.

# ¿Y `mvn compile -Dmaven.test.skip=true`?

- **`compile`**: solo compila las clases principales (`src/main`).
- **No crea el `.jar`**, solo genera los `.class` en `target/classes`.
- Sirve para comprobar rápido que tu código compila, sin empaquetar nada.

# Resumen rápido

- Quieres el **`.jar` final** sin tests: `mvn clean package -Dmaven.test.skip=true`
- Solo quieres **comprobar que compila**: `mvn compile -Dmaven.test.skip=true`

# Consejo

Saltarse los tests va bien para ir rápido, pero antes de subir código conviene ejecutarlos para detectar errores.
