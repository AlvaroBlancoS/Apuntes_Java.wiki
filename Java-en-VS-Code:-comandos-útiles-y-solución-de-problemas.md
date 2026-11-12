> **Para qué sirve esta guía:** recordar rápido qué comando usar cuando Java se comporta raro en VS Code.

---

# 1. Cómo abrir los comandos

1. Pulsa **Ctrl + Shift + P** (Paleta de comandos).
2. Escribe **`Java:`**
3. Verás toda la lista de comandos de Java. Elige uno.

> 💡 Truco: escribe solo una parte, por ejemplo `clean` o `reload`, y VS Code filtra la lista.

---

# 2. Comandos más usados

| Comando | Qué hace (en simple) | Cuándo usarlo |
|---|---|---|
| `Java: Clean Java Language Server Workspace` | Borra la caché del servidor de Java y lo reinicia | Errores rojos raros, autocompletado roto, nada funciona tras cambios |
| `Java: Reload Projects` | Vuelve a leer `pom.xml` o `build.gradle` | Añadiste una dependencia y VS Code no la ve |
| `Java: Force Java Compilation` | Obliga a compilar todo de nuevo | Hay errores que ya corregiste pero siguen apareciendo |
| `Java: Organize Imports` | Ordena y elimina imports que sobran | Código limpio antes de guardar |
| `Java: Configure Java Runtime` | Muestra qué JDK usa VS Code y permite cambiarlo | Versión de Java equivocada |
| `Java: Open Java Language Server Log File` | Abre el registro de errores del servidor | Cuando necesitas saber **por qué** falla |
| `Java: Open All Log Files` | Abre todos los registros de Java | Para revisar errores o pedir ayuda |
| `Java: Create Java Project...` | Crea un proyecto nuevo con asistente | Empezar un proyecto desde cero |
| `Java: Import Java Projects into Workspace` | Importa proyectos Java de una carpeta | La carpeta tiene proyectos y VS Code no los reconoce |

> ⚠️ Los nombres pueden cambiar un poco según la versión de la extensión. Si no aparece uno, escribe `Java:` y busca el parecido.

---

# 3. El comando estrella: Clean Java Language Server Workspace

**Pasos:**

1. `Ctrl + Shift + P`
2. Escribe `Java: Clean Java Language Server Workspace`
3. Pulsa **Enter**
4. VS Code pregunta si quieres reiniciar y borrar. Pulsa **Restart and delete**.
5. Espera 1 o 2 minutos. Abajo a la derecha verás el icono de carga de Java.

**Qué pasa por dentro:** se borra la caché y VS Code vuelve a analizar el proyecto desde cero.

---

# 4. Problema → Solución

| Problema | Prueba esto (en orden) |
|---|---|
| Errores rojos que no existen | 1. `Java: Clean Java Language Server Workspace`<br>2. `Java: Force Java Compilation` |
| No reconoce una dependencia nueva | 1. Guarda `pom.xml`<br>2. `Java: Reload Projects` |
| El autocompletado no funciona | 1. Espera a que termine la carga<br>2. `Java: Clean Java Language Server Workspace` |
| Usa un JDK equivocado | `Java: Configure Java Runtime` |
| Todo sigue mal | `Developer: Reload Window` |
| Aún falla | Abre los logs con `Java: Open Java Language Server Log File` |

---

# 5. Otros comandos útiles de VS Code (no son de Java)

| Comando | Para qué |
|---|---|
| `Developer: Reload Window` | Reinicia la ventana de VS Code sin cerrar |
| `Maven: ...` | Comandos de Maven (si tienes la extensión Maven for Java) |

---

# 6. Comandos de terminal para Maven y Spring Boot

```bash
## Limpiar y compilar, forzando la descarga de dependencias
mvn clean install -U

## Solo limpiar la carpeta target
mvn clean

## Arrancar Spring Boot
mvn spring-boot:run
```

> 💡 Si Maven descarga mal una dependencia, `-U` fuerza a actualizar.

---

# 7. Extensión necesaria

Instala **Extension Pack for Java** (de Microsoft). Incluye todo lo necesario:

- Language Support for Java
- Debugger for Java
- Test Runner for Java
- Maven for Java
- Project Manager for Java

---

# 8. Resumen rápido

1. ¿Algo raro? → **`Java: Clean Java Language Server Workspace`**
2. ¿Dependencia nueva? → **`Java: Reload Projects`**
3. ¿Sigue mal? → **`Developer: Reload Window`**
4. ¿Necesitas ver el error real? → **abre los logs**
