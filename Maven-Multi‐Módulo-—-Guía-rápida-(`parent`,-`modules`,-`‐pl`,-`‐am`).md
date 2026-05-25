# Introducción

En proyectos grandes con Maven es común usar una estructura **multi-módulo**.

Esto permite:

- Separar responsabilidades.
- Reutilizar librerías internas.
- Compartir configuración.
- Compilar varios proyectos juntos.
- Reducir tiempos de build.

---

# Estructura típica

```text
proyecto-raiz/
│
├── pom.xml            ← POM padre (packaging = pom)
│
├── modulo-a/
│   ├── pom.xml        ← módulo hijo
│   └── src/
│
├── modulo-b/
│   ├── pom.xml        ← módulo hijo
│   └── src/
│
└── modulo-c/
    ├── pom.xml        ← módulo hijo
    │
    └── submodulo-c1/
        ├── pom.xml    ← submódulo
        └── src/
```

---

# Conceptos importantes

## Parent

El `pom.xml` padre centraliza configuración compartida:

- versiones
- plugins
- dependencias
- propiedades
- configuración común

Ejemplo:

```xml
<parent>
    <groupId>com.ejemplo</groupId>
    <artifactId>proyecto-raiz</artifactId>
    <version>1.0.0</version>
</parent>
```

---

## Aggregator

El proyecto raíz normalmente también actúa como agregador.

Eso significa que contiene:

```xml
<modules>
    <module>modulo-a</module>
    <module>modulo-b</module>
</modules>
```

Esto permite ejecutar Maven desde el raíz y construir todos los módulos.

---

# Packaging tipo `pom`

El padre normalmente usa:

```xml
<packaging>pom</packaging>
```

Esto indica que:

- NO genera `.jar`
- NO genera `.war`
- solo organiza módulos y configuración

---

# Builds desde el raíz

## Compilar todo

```bash
mvn clean install
```

Esto:

1. limpia `target/`
2. compila
3. ejecuta tests
4. instala artifacts en `~/.m2`

---

# Uso de `-pl`

`-pl` significa:

```text
--projects
```

Sirve para construir únicamente ciertos módulos.

Ejemplo:

```bash
mvn clean install -pl modulo-a
```

Esto compila solamente `modulo-a`.

---

# Uso de `-am`

`-am` significa:

```text
--also-make
```

Hace que Maven construya también las dependencias necesarias.

Ejemplo:

```text
commons
   ↑
api
   ↑
web
```

Si ejecutas:

```bash
mvn clean install -pl web -am
```

Maven construirá:

1. `commons`
2. `api`
3. `web`

Esto evita hacer un build completo del proyecto.

---

# Uso de `-amd`

`-amd` significa:

```text
--also-make-dependents
```

Compila los módulos que dependen del módulo seleccionado.

Ejemplo:

```bash
mvn clean install -pl commons -amd
```

Si `api` y `web` dependen de `commons`, también serán compilados.

---

# Módulos anidados

Si existen submódulos:

```text
proyecto-raiz/
└── backend/
    └── servicio-usuarios/
```

Entonces se usa la ruta relativa:

```bash
mvn clean install -pl backend/servicio-usuarios -am
```

---

# Compilar múltiples módulos

Puedes indicar varios módulos:

```bash
mvn clean install -pl api,web,batch -am
```

---

# Uso de `:artifactId`

También puedes usar directamente el `artifactId`:

```bash
mvn clean install -pl :web
```

Muy útil cuando:

- conoces el artifactId
- no quieres escribir rutas
- trabajas en proyectos grandes

---

# Ejecutar desde dentro del módulo

Otra opción es entrar al módulo:

```bash
cd modulo-a
mvn clean install
```

Esto funciona porque Maven resuelve el `<parent>` automáticamente.

Sin embargo, si existen dependencias hermanas no instaladas en `~/.m2`, puede ser necesario ejecutar antes un build desde el raíz.

---

# Recomendaciones prácticas

## Para proyectos pequeños

```bash
mvn clean install
```

Suele ser suficiente.

---

## Para proyectos grandes

Conviene usar:

```bash
-pl
-am
-amd
```

para:

- ahorrar tiempo
- evitar builds completos
- trabajar más rápido
- reducir consumo de CPU y memoria

---

# Ejemplos rápidos

## Compilar un módulo

```bash
mvn clean install -pl modulo-a
```

---

## Compilar un módulo y sus dependencias

```bash
mvn clean install -pl modulo-a -am
```

---

## Compilar dependientes

```bash
mvn clean install -pl commons -amd
```

---

## Compilar varios módulos

```bash
mvn clean install -pl api,web,batch -am
```

---

## Usar artifactId

```bash
mvn clean install -pl :web
```

---

# Resumen

| Comando | Significado |
|---|---|
| `-pl` | Selecciona módulos específicos |
| `-am` | Compila dependencias necesarias |
| `-amd` | Compila módulos dependientes |
| `clean` | Borra `target/` |
| `install` | Instala artifacts en `~/.m2` |

---

# Conclusión

El enfoque multi-módulo en Maven permite:

- modularizar aplicaciones
- compartir configuración
- acelerar builds
- trabajar mejor en equipos grandes

El uso combinado de:

```bash
-pl
-am
-amd
```

es una práctica muy común en proyectos enterprise grandes.

