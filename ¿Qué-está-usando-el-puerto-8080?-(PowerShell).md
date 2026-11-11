> **Resumen en una línea:** si algo "escucha" en el puerto 8080, hay un programa abierto en tu PC que lo está usando. Con 3 comandos puedes ver **cuál es**, **qué programa es** y **cerrarlo**.

---

# 1. Conceptos básicos (versión sencilla)

| Concepto | Explicación simple |
|---|---|
| **Puerto** | Una "puerta" numerada de tu PC. Cada programa que recibe conexiones usa una puerta. |
| **8080** | Puerta muy usada por servidores web de desarrollo (Tomcat, Spring Boot, Jenkins, proxys…). |
| **Escuchar (Listen)** | El programa tiene la puerta abierta y espera visitas. |
| **PID** | Número de identificación de un programa en ejecución (*Process ID*). |

**Regla clave:** solo **un** programa puede usar un puerto a la vez. Si intentas arrancar otro en el 8080, da error:

```
Port 8080 was already in use
```

---

# 2. ¿Por qué suele estar ocupado el 8080?

- Una app **Spring Boot** o **Tomcat** que dejaste abierta.
- Un IDE (IntelliJ, Eclipse, VS Code) que no cerró bien el servidor.
- **Docker** con un contenedor que publica el 8080.
- **Jenkins** u otro servicio instalado.
- Un proceso "zombi" de una ejecución anterior.

---

# 3. Paso 1: ¿Quién usa el puerto?

```powershell
Get-NetTCPConnection -LocalPort 8080 | Select-Object LocalAddress,LocalPort,State,OwningProcess
```

## ¿Qué hace cada parte?

| Parte | Significado |
|---|---|
| `Get-NetTCPConnection` | Muestra las conexiones TCP de tu PC. |
| `-LocalPort 8080` | Filtra solo las del puerto 8080. |
| `\|` (tubería) | Pasa el resultado al siguiente comando. |
| `Select-Object ...` | Elige solo las columnas que nos interesan. |

## ¿Cómo leer el resultado?

```
LocalAddress LocalPort State  OwningProcess
------------ --------- -----  -------------
::                8080 Listen         12345
```

| Columna | Qué significa |
|---|---|
| `LocalAddress` | Desde dónde acepta conexiones. `0.0.0.0` o `::` = **desde cualquier sitio**. `127.0.0.1` = **solo tu PC**. |
| `LocalPort` | El puerto (8080). |
| `State` | Estado de la conexión (ver tabla abajo). |
| `OwningProcess` | **El PID** del programa dueño. Este es el número que necesitas. |

## Estados más comunes

| Estado | Significado |
|---|---|
| `Listen` | Puerta abierta, esperando conexiones. **Es el que buscas.** |
| `Established` | Hay una conexión activa ahora mismo. |
| `TimeWait` | Conexión cerrada hace poco. Se limpia sola. |

> **Nota:** si no sale nada, el puerto está libre. En algunos casos PowerShell muestra un error de "no se encontró"; significa lo mismo: nadie lo usa.

---

# 4. Paso 2: ¿Qué programa es ese PID?

```powershell
Get-Process -Id 12345
```

Cambia `12345` por el PID que obtuviste. Ejemplo de resultado:

```
Handles  NPM(K)  PM(K)   WS(K)  CPU(s)   Id  SI ProcessName
-------  ------  -----   -----  ------   --  -- -----------
   1200      80 350000  400000   45,20 12345   1 java
```

- `ProcessName` te dice el programa. Si es `java`, probablemente es Spring Boot o Tomcat.

## Para saber **de dónde** viene (más detalle)

Ruta del ejecutable:

```powershell
Get-Process -Id 12345 | Select-Object Name, Path
```

Comando completo con el que se lanzó (muy útil con `java`, porque muestra el `.jar`):

```powershell
Get-CimInstance Win32_Process -Filter "ProcessId = 12345" | Select-Object Name, CommandLine
```

---

# 5. Paso 3: Cerrar el programa

```powershell
Stop-Process -Id 12345
```

Si no se cierra, **forzar**:

```powershell
Stop-Process -Id 12345 -Force
```

> **Cuidado:** `-Force` cierra de golpe, sin guardar nada. Antes de cerrar, confirma en el Paso 2 que **sabes qué programa es**.

---

# 6. Todo en un solo comando (atajo)

Muestra el nombre del programa que usa el 8080:

```powershell
Get-Process -Id (Get-NetTCPConnection -LocalPort 8080 -State Listen).OwningProcess
```

Cerrarlo directamente (**solo si estás seguro**):

```powershell
Stop-Process -Id (Get-NetTCPConnection -LocalPort 8080 -State Listen).OwningProcess
```

---

# 7. Alternativa clásica (CMD o PowerShell)

```powershell
netstat -ano | findstr :8080
```

La **última columna** es el PID.

---

# 8. Si el puerto lo usa Docker

Si el proceso es `com.docker.backend` o `wslrelay`, no lo mates a mano. Mejor:

```powershell
docker ps
docker stop <nombre_o_id_del_contenedor>
```

---

# 9. Otra solución: cambiar el puerto de tu app

En vez de cerrar el otro programa, usa otro puerto.

**Spring Boot** (`application.properties`):

```properties
server.port=8081
```

**Spring Boot** (`application.yml`):

```yaml
server:
  port: 8081
```

**Desde la línea de comandos:**

```powershell
java -jar app.jar --server.port=8081
```

---

# 10. Problemas frecuentes

| Problema | Causa probable | Solución |
|---|---|---|
| "Acceso denegado" al cerrar | Falta de permisos | Abre PowerShell **como administrador**. |
| El puerto vuelve a ocuparse | Un servicio lo reinicia solo | Detén el **servicio** (`Get-Service`, `Stop-Service`). |
| El PID es `4` (System) | Lo usa Windows (por ejemplo, IIS/HTTP.sys) | No lo mates. Cambia el puerto de tu app. |
| El PID es `0` | Conexión en `TimeWait` | Espera unos segundos. |

---

# 11. Chuleta rápida

```powershell
# 1. ¿Quién usa el 8080?
Get-NetTCPConnection -LocalPort 8080 | Select-Object LocalAddress,LocalPort,State,OwningProcess

# 2. ¿Qué programa es?
Get-Process -Id <PID>

# 3. Cerrarlo
Stop-Process -Id <PID>
```

**Flujo mental:** `Puerto → PID → Programa → Decidir → Cerrar`
