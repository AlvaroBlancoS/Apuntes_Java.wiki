> 📚 Guía sencilla para entender quién modifica la base de datos y qué hace Hibernate al arrancar.
>
> 🧠 **Idea principal:** si utilizas Flyway para controlar las migraciones, lo recomendable es que **Flyway sea quien cambie la estructura de la BD** y que Hibernate no la modifique automáticamente.

---

## 1. La idea más importante

En un proyecto Spring Boot con JPA/Hibernate y Flyway tenemos dos piezas:

- **Flyway** 🛠️ → modifica la estructura de la base de datos mediante migraciones.
- **Hibernate** ☕ → trabaja con las tablas y columnas que existen en la base de datos.

Por ejemplo:

```text
Aplicación Spring Boot
        │
        ├── Flyway 🛠️
        │      │
        │      └── Ejecuta V1__, V2__, V3__...
        │
        └── Hibernate ☕
               │
               └── Trabaja con las tablas
```

### 🧠 Regla TDAH

> **Flyway = CAMBIA la BD 🛠️**  
> **Hibernate = TRABAJA con la BD ☕**

---

# 2. ¿Qué es `ddl-auto`?

`ddl-auto` indica a Hibernate qué debe hacer con el **esquema de la base de datos** al iniciar la aplicación.

Por ejemplo, tenemos esta entidad:

```java
@Entity
public class Customer {

    @Id
    private Long id;

    private String name;
}
```

Y en PostgreSQL tenemos:

```text
customer
---------
id
name
```

La pregunta es:

> ¿Qué debe hacer Hibernate con esa tabla cuando arranca Spring Boot?

La respuesta depende de:

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: ...
```

---

# 3. `ddl-auto: none`

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: none
```

## ¿Qué significa?

Hibernate:

- ❌ No crea tablas.
- ❌ No elimina tablas.
- ❌ No añade columnas.
- ❌ No modifica columnas.
- ❌ No cambia la estructura.

Simplemente utiliza la estructura que ya existe.

```text
Base de datos
      ↓
Hibernate
      ↓
"Utilizo lo que hay"
```

### Ejemplo

Java:

```java
private String name;
```

BD:

```text
customer
---------
id
name
```

Hibernate no modifica nada.

### 🧠 Recuerda

> `none` = **NO TOCAR** 🙅

---

# 4. `ddl-auto: validate`

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
```

## ¿Qué significa?

Hibernate:

- ❌ No modifica la BD.
- ✅ Comprueba que la BD coincide con las entidades.

### Ejemplo correcto

Entidad:

```java
@Entity
public class Customer {

    @Id
    private Long id;

    private String name;
}
```

BD:

```text
customer
---------
id
name
```

Hibernate comprueba:

```text
¿Existe customer?  ✅
¿Existe id?        ✅
¿Existe name?      ✅
```

La aplicación puede arrancar.

### Ejemplo incorrecto

Entidad:

```java
private String name;
```

BD:

```text
customer
---------
id
surname
```

Hibernate detecta que falta `name`.

Resultado:

```text
❌ La estructura de la BD no coincide con las entidades.
```

Normalmente la aplicación no arrancará correctamente.

### 🧠 Recuerda

> `validate` = **COMPROBAR** 🔍

---

# 5. `ddl-auto: update`

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: update
```

## ¿Qué significa?

Hibernate puede intentar **modificar la estructura de la BD** para que coincida con las entidades.

### Ejemplo

Entidad:

```java
private String name;
```

BD:

```text
customer
---------
id
```

Hibernate puede intentar hacer algo parecido a:

```sql
ALTER TABLE customer
ADD COLUMN name VARCHAR(...);
```

Es decir:

```text
Java
 ↓
Hibernate detecta diferencia
 ↓
Hibernate modifica BD
```

## ⚠️ Problema con Flyway

Si utilizas Flyway, puedes terminar teniendo dos responsables de la BD:

```text
Flyway ───────┐
              ├──> Base de datos
Hibernate ────┘
```

Esto puede provocar confusión.

Por ejemplo:

```text
Flyway
 ↓
V5__add_customer_name.sql
 ↓
Añade name
```

Y Hibernate también podría intentar modificar la tabla.

### 🧠 Recuerda

> `update` = **Hibernate también puede CAMBIAR** ⚠️

Para un proyecto donde Flyway controla las migraciones, normalmente **no es la opción recomendada**.

---

# 6. `ddl-auto: create`

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: create
```

## ¿Qué significa?

Hibernate crea el esquema basándose en las entidades.

Puede eliminar previamente estructuras gestionadas por Hibernate y volver a crearlas.

Conceptualmente:

```text
BD existente
     ↓
💣 Hibernate
     ↓
Crea el esquema
```

### ⚠️ Cuidado

Puede provocar **pérdida de datos**.

No es una opción apropiada para utilizar sin cuidado en una base de datos con datos importantes.

### 🧠 Recuerda

> `create` = **CREAR** 💣

---

# 7. `ddl-auto: create-drop`

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: create-drop
```

Es parecido a `create`, pero además elimina el esquema cuando termina la aplicación.

```text
Aplicación arranca
       ↓
CREATE
       ↓
Trabajamos
       ↓
Aplicación termina
       ↓
DROP 💣
```

### ¿Para qué puede servir?

Es especialmente útil en determinados escenarios de **pruebas**.

Por ejemplo:

```text
Test
 ↓
Crear estructura
 ↓
Ejecutar prueba
 ↓
Termina prueba
 ↓
Eliminar estructura
```

### 🧠 Recuerda

> `create-drop` = **CREAR + BORRAR** 💣💣

---

# 8. Tabla resumen

| `ddl-auto` | ¿Modifica BD? | ¿Comprueba? | Idea |
|---|---:|---:|---|
| `none` | ❌ No | ❌ No | No toca nada |
| `validate` | ❌ No | ✅ Sí | Comprueba |
| `update` | ✅ Sí | ✅ Implícitamente | Actualiza |
| `create` | ✅ Sí | ❌ No | Crea |
| `create-drop` | ✅ Sí | ❌ No | Crea y borra |

---

# 9. Flyway + Hibernate

Si utilizamos Flyway, lo importante es evitar que Hibernate se convierta también en responsable de modificar el esquema.

Tenemos dos opciones especialmente interesantes.

## Opción A — Flyway modifica y Hibernate no toca

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: none
```

Flujo:

```text
Flyway 🛠️
    ↓
MODIFICA la BD
    ↓
Hibernate ☕
    ↓
UTILIZA la BD
```

---

## Opción B — Flyway modifica y Hibernate comprueba ⭐

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
```

Flujo:

```text
Flyway 🛠️
    ↓
MODIFICA la BD
    ↓
Hibernate 🔍
    ↓
COMPRUEBA la BD
```

Esta opción es especialmente interesante porque tenemos una separación clara:

> **Flyway cambia. Hibernate verifica.**

---

# 10. ¿Qué pasa si una migración Flyway está mal?

Supongamos que la entidad tiene:

```java
private String name;
```

Pero la migración Flyway deja la BD así:

```text
customer
---------
id
surname
```

Con:

```yaml
ddl-auto: validate
```

Hibernate comprueba la estructura:

```text
Entidad Java
    ↓
name
    ↓
Hibernate 🔍
    ↓
BD
    ↓
❌ Falta name
```

La aplicación detectará que la estructura no coincide.

Esto ayuda a encontrar errores antes de trabajar con la aplicación.

---

# 11. ¿Y el código que puede aparecer en `.env`?

También existe esta configuración:

```properties
SPRING_JPA_PROPERTIES_JAKARTA_PERSISTENCE_SCHEMA_GENERATION_DATABASE_ACTION=none
```

Esta propiedad impide que la generación de esquema de Jakarta Persistence ejecute acciones sobre la base de datos.

Es válida, pero para un proyecto Spring Boot suele resultar más fácil de entender y mantener:

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: none
```

o:

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
```

---

# 12. ¿Cuál elegir?

## Si Flyway es el dueño de las migraciones

Una configuración habitual es:

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
```

Así:

```text
             ┌──────────────────┐
             │      Flyway      │
             │     🛠️ CAMBIA    │
             └────────┬─────────┘
                      ↓
                 BASE DE DATOS
                      ↑
                      │
             ┌────────┴─────────┐
             │     Hibernate    │
             │    🔍 COMPRUEBA  │
             └──────────────────┘
```

## Si quieres que Hibernate simplemente no haga nada con el esquema

Utiliza:

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: none
```

---

# 13. La regla TDAH definitiva 🧠

No intentes memorizar toda la tabla.

Quédate con esto:

```text
none
 ↓
🙅 NO TOCA

validate
 ↓
🔍 COMPRUEBA

update
 ↓
⚠️ ACTUALIZA

create
 ↓
💣 CREA

create-drop
 ↓
💣 CREA + BORRA
```

Y si utilizas Flyway:

```text
🛠️ Flyway
   ↓
CAMBIA LA BD

🔍 Hibernate validate
   ↓
COMPRUEBA LA BD
```

### ⭐ Frase para memorizar

> **"Flyway modifica; Hibernate valida."**

---

# 14. Configuración recomendada para recordar

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
```

Con esto tienes:

```text
Flyway
  ↓
Migraciones SQL
  ↓
Base de datos
  ↓
Hibernate
  ↓
VALIDA que todo coincida
```

Esto evita que tengas a **Flyway y Hibernate compitiendo por modificar el esquema**.

---

## 🚨 Importante

`ddl-auto` no sustituye a Flyway.

Si utilizas Flyway para versionar las modificaciones de la base de datos:

```text
❌ Hibernate → modificar BD
❌ Hibernate → crear migraciones

✅ Flyway → modificar BD
✅ Flyway → versionar migraciones
✅ Hibernate → utilizar/validar la BD
```

---

# 📝 Chuleta rápida

```text
¿Quién modifica la BD?
        ↓
     FLYWAY 🛠️

¿Qué hace Hibernate?
        ↓
     JPA / ORM ☕

¿Quiero que no toque?
        ↓
     ddl-auto: none

¿Quiero que compruebe?
        ↓
     ddl-auto: validate

¿Quiero que Hibernate actualice?
        ↓
     ddl-auto: update ⚠️

¿Quiero crear?
        ↓
     ddl-auto: create 💣

¿Quiero crear y borrar?
        ↓
     ddl-auto: create-drop 💣💣
```

---

## 🎯 Recomendación final

Para un proyecto Spring Boot donde **Flyway controla las migraciones**, una configuración clara y segura es:

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
```

**Flyway = responsable de cambiar la estructura.**

**Hibernate = responsable de trabajar con ella y comprobar que coincide.**
