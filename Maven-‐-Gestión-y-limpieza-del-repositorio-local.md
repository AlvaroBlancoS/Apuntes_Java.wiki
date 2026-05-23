# Maven - Gestión y limpieza del repositorio local

## Introducción

Maven utiliza un repositorio local para almacenar todas las dependencias descargadas de los proyectos Java.

Por defecto, este repositorio se encuentra en:

```bash
~/.m2/repository
```

Dentro de esta carpeta Maven guarda:

- Dependencias (`.jar`)
- Archivos `pom.xml`
- Plugins
- Dependencias SNAPSHOT
- Metadatos de compilación

---

# ¿Cuándo conviene limpiar el repositorio local?

Puede ser útil eliminar o limpiar el repositorio cuando:

- Existen dependencias corruptas
- Maven descarga versiones antiguas
- Hay conflictos de versiones
- Un proyecto no actualiza correctamente
- Aparecen errores extraños de compilación
- Las dependencias SNAPSHOT no se actualizan

---

# Eliminar el repositorio local completo

## Linux / macOS

```bash
rm -rf ~/.m2/repository
```

## Windows (PowerShell)

```powershell
Remove-Item -Recurse -Force "$HOME\.m2\repository"
```

---

# ¿Qué ocurre después?

La próxima vez que ejecutes Maven:

```bash
mvn clean install
```

Maven descargará nuevamente todas las dependencias necesarias.

---

# Flujo recomendado

## 1. Cerrar Visual Studio Code

No es obligatorio, pero ayuda a evitar problemas de caché o bloqueo de archivos.

## 2. Eliminar el repositorio local

```bash
rm -rf ~/.m2/repository
```

## 3. Abrir nuevamente VS Code

## 4. Ejecutar Maven

```bash
mvn clean install
```

---

# Forzar actualización sin eliminar dependencias

En muchos casos no hace falta borrar todo el repositorio.

Puedes forzar la actualización usando:

```bash
mvn clean install -U
```

La opción `-U` significa:

```text
--update-snapshots
```

y obliga a Maven a buscar nuevas versiones y actualizar dependencias SNAPSHOT.

---

# Eliminar únicamente una dependencia

En lugar de eliminar todo el repositorio, puedes borrar solo una librería concreta.

## Ejemplo: Spring Framework

```bash
rm -rf ~/.m2/repository/org/springframework
```

## Ejemplo: Jackson

```bash
rm -rf ~/.m2/repository/com/fasterxml/jackson
```

Maven volverá a descargar únicamente esas dependencias.

---

# Verificar la ruta real del repositorio local

Algunas empresas o proyectos personalizan la ubicación mediante `settings.xml`.

Puedes comprobar la ruta activa con:

```bash
mvn help:evaluate -Dexpression=settings.localRepository -q -DforceStdout
```

---

# Comandos básicos de Maven

## Limpiar el proyecto

```bash
mvn clean
```

Elimina la carpeta `target/`.

---

## Compilar el proyecto

```bash
mvn compile
```

Compila el código fuente.

---

## Ejecutar pruebas

```bash
mvn test
```

Ejecuta los tests unitarios.

---

## Empaquetar la aplicación

```bash
mvn package
```

Genera el `.jar` o `.war`.

---

## Instalar en el repositorio local

```bash
mvn install
```

Instala el artefacto generado en el repositorio local Maven.

---

## Limpieza + compilación completa

```bash
mvn clean install
```

Es el comando más utilizado en desarrollo diario.

---

# Herramientas útiles

## Ver árbol de dependencias

```bash
mvn dependency:tree
```

Permite detectar conflictos entre versiones.

---

## Ver información del proyecto

```bash
mvn help:effective-pom
```

Muestra el `pom.xml` final resultante tras aplicar herencias y perfiles.

---

## Descargar dependencias sin compilar

```bash
mvn dependency:resolve
```

---

# Buenas prácticas

- No eliminar todo el repositorio frecuentemente
- Probar primero con `-U`
- Eliminar únicamente dependencias problemáticas
- Mantener actualizados plugins y dependencias
- Revisar conflictos con `mvn dependency:tree`

---

# Resumen rápido

| Acción | Comando |
|---|---|
| Limpiar proyecto | `mvn clean` |
| Compilar | `mvn compile` |
| Ejecutar tests | `mvn test` |
| Empaquetar | `mvn package` |
| Instalar localmente | `mvn install` |
| Limpieza completa | `mvn clean install` |
| Forzar actualización | `mvn clean install -U` |
| Eliminar repositorio local | `rm -rf ~/.m2/repository` |

---

# Referencias útiles

- https://maven.apache.org/
- https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html
- https://maven.apache.org/plugins/maven-dependency-plugin/
- https://github.com/AlvaroBlancoS/Apuntes_Java/wiki/Comandos-B%C3%A1sicos-de-Maven
