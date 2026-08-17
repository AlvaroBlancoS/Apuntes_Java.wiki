> **Objetivo:** entender, sin mezclar conceptos, las dos formas habituales de cambiar una tabla cuando **Flyway es el responsable de modificar la base de datos**.

---

## 🧠 La idea principal

Cuando usamos Spring Boot + Hibernate/JPA + Flyway, piensa así:

```text
Java / Entidad JPA
       │
       ▼
   Hibernate
       │
       │  NO modifica el esquema
       ▼
     Flyway
       │
       ▼
Base de datos PostgreSQL
```

La propiedad:

```env
SPRING_JPA_PROPERTIES_JAKARTA_PERSISTENCE_SCHEMA_GENERATION_DATABASE_ACTION=none
```

indica que Hibernate/JPA **no debe crear ni modificar tablas**.

Por tanto:

- **Hibernate/JPA:** trabaja con las entidades.
- **Flyway:** crea y modifica la estructura de la base de datos.
- **SQL de Flyway:** también puede migrar los datos.

---

# 1. Opción A: modificar la tabla existente

Esta opción es la más sencilla cuando **no necesitas crear una tabla nueva**.

## Ejemplo

Tenemos:

```text
customer
-------------------------
id
name
email
```

Y queremos cambiar el nombre de la tabla:

```text
customer
    ↓
client
```

No necesitamos copiar los datos.

Usamos una migración Flyway:

```sql
ALTER TABLE customer
RENAME TO client;
```

Los datos siguen estando en la misma tabla:

```text
ANTES

customer
-------------------------
1 | Juan | juan@email.com
2 | Ana  | ana@email.com
3 | Pedro| pedro@email.com


        ↓ RENAME


DESPUÉS

client
-------------------------
1 | Juan | juan@email.com
2 | Ana  | ana@email.com
3 | Pedro| pedro@email.com
```

### ✅ Ventaja

Es sencillo y no hay que copiar los registros.

### ⚠️ Importante

Si solamente quieres cambiar el nombre, **no crees otra tabla**.

Usa:

```sql
ALTER TABLE customer
RENAME TO client;
```

---

# 2. Opción B: crear una tabla nueva y copiar los datos

Está opción es útil para un proyecto avanzado o algo importante. A veces, el proyecto no le permite que hibernate no debería modificar la base de datos. En lugar de usar en el archivo .env, hay otra opción que es crear una nueva tabla y copiar datos de la tabla original. 

Esta opción sirve cuando la nueva tabla tiene una estructura diferente o necesitas hacer una transformación.

Vamos a suponer:

```text
customer_old
-------------------------
id
name
email
```

Y queremos crear:

```text
customer_new
-------------------------
id
name
email
```

## Paso 1 — Crear la tabla nueva

```sql
CREATE TABLE customer_new (
    id BIGINT PRIMARY KEY,
    name VARCHAR(255),
    email VARCHAR(255)
);
```

Ahora tenemos:

```text
customer_old                 customer_new
-------------                -------------
1 | Juan                     (vacía)
2 | Ana
3 | Pedro
```

---

# 3. 🧠 El "copy & paste" de SQL

Para copiar todos los registros:

```sql
INSERT INTO customer_new (id, name, email)
SELECT id, name, email
FROM customer_old;
```

Piensa en esta frase:

```text
SELECT = coger los datos

INSERT = meter los datos

INSERT INTO customer_new
SELECT FROM customer_old
```

Después:

```text
customer_old                 customer_new
-------------                -------------
1 | Juan              ───►   1 | Juan
2 | Ana               ───►   2 | Ana
3 | Pedro             ───►   3 | Pedro
```

No necesitas hacer:

```sql
INSERT INTO customer_new VALUES (...);
INSERT INTO customer_new VALUES (...);
INSERT INTO customer_new VALUES (...);
```

El `INSERT ... SELECT` copia todas las filas de una sola vez.

---

# 4. ¿Qué ocurre si las columnas tienen nombres diferentes?

Supongamos:

```text
customer_old
-------------------------
id
name
email
```

pero la nueva tabla tiene:

```text
customer_new
-------------------------
id
full_name
email
```

Podemos hacer:

```sql
INSERT INTO customer_new (id, full_name, email)
SELECT id, name, email
FROM customer_old;
```

La correspondencia es:

```text
customer_new             customer_old
------------             ------------
id             ◄──────── id
full_name      ◄──────── name
email          ◄──────── email
```

Esto es especialmente útil cuando la migración también cambia nombres de columnas.

---

# 5. 🚨 ¿Cómo evitamos duplicados?

Aquí hay una decisión importante.

Para una migración Flyway, normalmente **no queremos ocultar un problema**.

No es recomendable hacer automáticamente:

```sql
ON CONFLICT DO NOTHING;
```

porque podría ocurrir esto:

```text
100 registros antiguos
        │
        ▼
80 insertados
20 ignorados
        │
        ▼
Flyway termina aparentemente bien ❌
```

Es mejor que la migración falle si existe un problema.

---

# 6. Crear una condición con mensaje personalizado

Podemos comprobar antes de copiar los datos si existen IDs duplicados entre las dos tablas.

```sql
DO $$
BEGIN
    IF EXISTS (
        SELECT 1
        FROM customer_old old
        INNER JOIN customer_new new
            ON old.id = new.id
    ) THEN

        RAISE EXCEPTION
            'ERROR: No se puede migrar customer_old porque existen IDs duplicados en customer_new';

    END IF;
END $$;
```

La parte importante es:

```sql
IF EXISTS (...)
```

Significa:

> "¿Existe al menos un registro que cumpla esta condición?"

La condición es:

```sql
old.id = new.id
```

Es decir:

> "¿Hay algún ID de `customer_old` que ya exista en `customer_new`?"

Si existe, hacemos:

```sql
RAISE EXCEPTION
```

y mostramos nuestro mensaje.

---

# 7. Migración completa con comprobación de duplicados

Una migración Flyway podría quedar así:

```sql
-- V2__migrate_customer.sql

CREATE TABLE customer_new (
    id BIGINT PRIMARY KEY,
    name VARCHAR(255),
    email VARCHAR(255)
);

DO $$
BEGIN
    IF EXISTS (
        SELECT 1
        FROM customer_old old
        INNER JOIN customer_new new
            ON old.id = new.id
    ) THEN

        RAISE EXCEPTION
            'ERROR: No se puede migrar customer_old: existen IDs duplicados en customer_new';

    END IF;
END $$;

INSERT INTO customer_new (id, name, email)
SELECT id, name, email
FROM customer_old;
```

---

# 8. ⚠️ Pero hay un detalle importante

En el ejemplo anterior acabamos de crear `customer_new`.

Por tanto:

```text
customer_new
-------------
VACÍA
```

En ese caso, **no puede haber duplicados entre `customer_old` y `customer_new`**.

La comprobación de duplicados tendría sentido si `customer_new`:

- ya existía;
- contiene datos;
- o la migración puede ejecutarse sobre una tabla que ya tiene registros.

Si `customer_new` se crea dentro de la misma migración, la propia `PRIMARY KEY` ya protege contra IDs duplicados dentro de la información que se intenta insertar.

---

# 9. Una versión más útil: comprobar duplicados antes de insertar

Si `customer_new` ya existe y quieres añadir los datos de `customer_old`, entonces sí tiene sentido:

```sql
DO $$
BEGIN
    IF EXISTS (
        SELECT 1
        FROM customer_old old
        INNER JOIN customer_new new
            ON old.id = new.id
    ) THEN

        RAISE EXCEPTION
            'ERROR: La migración no puede continuar. Ya existen clientes con el mismo ID en customer_new';

    END IF;
END $$;

INSERT INTO customer_new (id, name, email)
SELECT id, name, email
FROM customer_old;
```

El flujo es:

```text
          customer_old
               │
               ▼
     ¿Hay IDs que ya existen?
               │
        ┌──────┴──────┐
        │             │
       NO             SÍ
        │             │
        ▼             ▼
     INSERT         ERROR
     todos          personalizado
     los datos
```

---

# 10. 🧩 ¿Qué opción debo elegir?

Usa esta pequeña regla:

```text
¿Solo necesito cambiar algo de la tabla?
             │
             ▼
            SÍ
             │
             ▼
      ALTER TABLE
```

Ejemplo:

```sql
ALTER TABLE customer
RENAME TO client;
```

---

```text
¿Necesito una tabla nueva?
             │
             ▼
            SÍ
             │
             ▼
       CREATE TABLE
             │
             ▼
    INSERT ... SELECT
```

Ejemplo:

```sql
CREATE TABLE customer_new (
    id BIGINT PRIMARY KEY,
    name VARCHAR(255),
    email VARCHAR(255)
);

INSERT INTO customer_new (id, name, email)
SELECT id, name, email
FROM customer_old;
```

---

# 11. 📌 Resumen para recordar

## Opción A — Modificar la tabla

```sql
ALTER TABLE customer
RENAME TO client;
```

**No copia datos.**

La tabla sigue siendo la misma, simplemente cambia su estructura o nombre.

---

## Opción B — Crear y copiar

```sql
CREATE TABLE customer_new (...);

INSERT INTO customer_new (...)
SELECT ...
FROM customer_old;
```

**Crea una tabla nueva y copia los datos.**

---

## Para evitar que una migración continúe con datos duplicados

```sql
DO $$
BEGIN
    IF EXISTS (
        SELECT 1
        FROM customer_old old
        INNER JOIN customer_new new
            ON old.id = new.id
    ) THEN
        RAISE EXCEPTION
            'ERROR: existen registros duplicados';
    END IF;
END $$;
```

Después:

```sql
INSERT INTO customer_new (...)
SELECT ...
FROM customer_old;
```

---

# 🧠 Chuleta rápida

| Necesito hacer... | Utilizo |
|---|---|
| Cambiar nombre de tabla | `ALTER TABLE ... RENAME` |
| Añadir columna | `ALTER TABLE ... ADD COLUMN` |
| Modificar columna | `ALTER TABLE ... ALTER COLUMN` |
| Crear tabla nueva | `CREATE TABLE` |
| Copiar datos | `INSERT INTO ... SELECT` |
| Comprobar si existe un registro | `IF EXISTS` |
| Lanzar error personalizado | `RAISE EXCEPTION` |
| Ejecutar la migración | Flyway |
| Modificar automáticamente el esquema con Hibernate | ❌ No |

## ⭐ Regla mental

> **Hibernate conoce las entidades. Flyway conoce la evolución de la base de datos.**

Y cuando tengas que pasar datos de una tabla antigua a una nueva:

> **`INSERT INTO nueva SELECT FROM antigua`**

Ese es tu **"copy & paste" de SQL**.
