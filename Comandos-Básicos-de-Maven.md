# Introducción

Maven es una herramienta de automatización y gestión de dependencias utilizada principalmente en proyectos Java.

Permite:

- Compilar proyectos
- Ejecutar pruebas
- Empaquetar aplicaciones
- Gestionar dependencias
- Instalar artefactos localmente
- Automatizar builds

El archivo principal de configuración es:

```text
pom.xml
```

---

# Ciclo de Vida Básico de Maven

Maven trabaja mediante fases llamadas *lifecycle phases*.

Las más utilizadas son:

| Fase | Descripción |
|---|---|
| clean | Limpia archivos generados |
| compile | Compila el código fuente |
| test | Ejecuta pruebas unitarias |
| package | Genera el artefacto del proyecto |
| install | Instala el artefacto en el repositorio local |
| deploy | Publica el artefacto en un repositorio remoto |

---

# Limpiar el Proyecto

El comando `clean` elimina todos los archivos generados previamente por Maven, normalmente dentro de la carpeta:

```text
target/
```

## Comando

```bash
mvn clean
```

## Cuándo usarlo

- Antes de una build completa
- Cuando existen archivos corruptos
- Después de cambios importantes
- Para evitar inconsistencias

---

# Compilar el Proyecto

El comando `compile` compila únicamente el código fuente principal del proyecto.

## Comando

```bash
mvn compile
```

## Qué hace

- Descarga dependencias necesarias
- Compila el código Java
- Genera archivos `.class`

## Resultado

Los archivos compilados se generan en:

```text
target/classes
```

---

# Ejecutar Pruebas

El comando `test` ejecuta las pruebas unitarias del proyecto.

## Comando

```bash
mvn test
```

## Qué hace

- Compila el código de pruebas
- Ejecuta tests unitarios
- Genera reportes de pruebas

## Ubicación habitual de tests

```text
src/test/java
```

---

# Empaquetar el Proyecto

El comando `package` genera el artefacto final del proyecto.

## Comando

```bash
mvn package
```

## Qué genera

Dependiendo del tipo de proyecto:

| Tipo | Resultado |
|---|---|
| jar | Archivo `.jar` |
| war | Archivo `.war` |
| ear | Archivo `.ear` |

## Resultado

El artefacto se genera normalmente en:

```text
target/
```

---

# Instalar en el Repositorio Local

El comando `install` instala el artefacto generado en el repositorio local de Maven.

## Comando

```bash
mvn install
```

## Qué hace

- Compila el proyecto
- Ejecuta pruebas
- Genera el artefacto
- Lo instala localmente

## Repositorio local

```text
~/.m2/repository
```

## Cuándo usarlo

- Cuando otro proyecto depende de este
- Para pruebas locales
- En desarrollo multi-módulo

---

# Comando Más Utilizado

## Limpiar y Construir Todo

```bash
mvn clean install
```

## Qué hace

Este comando ejecuta:

1. Limpieza (`clean`)
2. Compilación (`compile`)
3. Pruebas (`test`)
4. Empaquetado (`package`)
5. Instalación local (`install`)

Es el comando más utilizado durante el desarrollo.

---

# Opciones Útiles

# Omitir Tests

## Opción recomendada

Compila las pruebas pero no las ejecuta.

```bash
mvn clean install -DskipTests
```
Compila sin compilar los tests

```bash
mvn clean install -Dmaven.test.skip=true
```
Otra opción es compilar y ejecutar pruebas excepto uno

```bash
mvn clean install '-Dtest=*,!ExampleTest'
```

También se puede agregar dos o más test para que no se ejecuten

```bash
mvn clean install '-Dtest=*,!ExampleTest,!Example2Test'
```

## Omitir completamente tests

No compila ni ejecuta pruebas.

```bash
mvn clean install -Dmaven.test.skip=true
```

---

# Ejecutar Maven en Modo Debug

Muestra información detallada de la build.

```bash
mvn clean install -X
```

## Útil para

- Diagnóstico de errores
- Problemas de dependencias
- Problemas de plugins
- Errores de compilación

---

# Ejecutar Maven en Modo Silencioso

Reduce la salida por consola.

```bash
mvn clean install -q
```

---

# Forzar Actualización de Dependencias

Descarga nuevamente las dependencias desde el repositorio remoto.

```bash
mvn clean install -U
```

## Cuándo usarlo

- Dependencias corruptas
- Cambios en SNAPSHOT
- Problemas de caché

---

# Ejecutar una Prueba Específica

## Ejecutar una clase de test

```bash
mvn test -Dtest=MiPrueba
```

## Ejecutar un método específico

```bash
mvn test -Dtest=MiPrueba#miMetodo
```

---

# Uso de Profiles

Los profiles permiten utilizar configuraciones diferentes según el entorno.

## Ejemplo

```bash
mvn clean install -Pproduccion
```

## Otros ejemplos

```bash
mvn clean install -Pdev
mvn clean install -Pqa
```

---

# Builds Multi-Módulo

En proyectos multi-módulo se puede construir únicamente un módulo específico.

## Construir un módulo

```bash
mvn clean install -pl modulo
```

## Construir módulo y dependencias

```bash
mvn clean install -pl modulo -am
```

## Parámetros

| Parámetro | Descripción |
|---|---|
| -pl | Selecciona módulos |
| -am | Compila dependencias necesarias |

---

# Diferencia entre package e install

| Comando | Resultado |
|---|---|
| package | Genera el artefacto |
| install | Genera e instala localmente |

---

# Comandos Más Utilizados

| Acción | Comando |
|---|---|
| Limpiar proyecto | `mvn clean` |
| Compilar | `mvn compile` |
| Ejecutar pruebas | `mvn test` |
| Empaquetar | `mvn package` |
| Instalar localmente | `mvn install` |
| Build completa | `mvn clean install` |
| Omitir tests | `mvn clean install -DskipTests` |
| Debug | `mvn clean install -X` |
| Actualizar dependencias | `mvn clean install -U` |

---

# Ejemplos Recomendados

## Desarrollo diario

```bash
mvn clean install
```

## Desarrollo rápido sin tests

```bash
mvn clean install -DskipTests
```

## Diagnóstico de errores

```bash
mvn clean install -X
```

## Actualizar dependencias

```bash
mvn clean install -U
```

---

# Conclusión

Maven automatiza todo el proceso de construcción de aplicaciones Java.

El comando más utilizado durante el desarrollo es:

```bash
mvn clean install
```

ya que limpia el proyecto, compila el código, ejecuta pruebas, empaqueta la aplicación e instala el resultado en el repositorio local.

