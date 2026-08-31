# Flyway + PostgreSQL: eliminar una columna de forma segura

> 🧠 **Guía rápida para personas con TDAH**
>
> Si solo recuerdas una cosa, recuerda esto:
>
> **ANTES DE BORRAR UNA COLUMNA → COMPRUEBA SI TIENE DATOS.**
>
> Si tiene datos y no está autorizado perderlos → **DETENER LA MIGRACIÓN**.

---

## 1. El problema

Tenemos una tabla con una columna `old_code` que ya no se necesita:

```text
customer
├── id
├── name
└── old_code   ← queremos eliminarla
```

La pregunta importante es:

> ❓ ¿Qué hacemos si `old_code` todavía tiene valores?

Hay dos posibilidades principales:

1. 🛑 Detectar datos y lanzar un error.
2. 🗑️ Los datos están autorizados a eliminarse y borrar la columna.

---

# 2. ⭐ Opción recomendada: comprobar y detener

Esta opción es la más segura cuando **no queremos perder datos accidentalmente**.

```sql
DO $$
BEGIN

    IF EXISTS (
        SELECT 1
        FROM customer
        WHERE old_code IS NOT NULL
    ) THEN

        RAISE EXCEPTION
            'No se puede eliminar la columna old_code porque contiene datos.';

    END IF;

    ALTER TABLE customer
        DROP COLUMN old_code;

END $$;
```

## ¿Qué hace?

Piensa en el código como un semáforo:

```text
                 ¿Hay datos?
                    │
          ┌─────────┴─────────┐
          │                   │
         NO                   SÍ
          │                   │
          ▼                   ▼
   DROP COLUMN          RAISE EXCEPTION
          │                   │
          ▼                   ▼
       ✅ Sigue             🛑 Para
```

### Si NO hay datos

```text
old_code
--------
NULL
NULL
NULL
```

La migración continúa:

```sql
ALTER TABLE customer
DROP COLUMN old_code;
```

### Si SÍ hay datos

```text
old_code
--------
ABC123
XYZ456
```

Se ejecuta:

```sql
RAISE EXCEPTION
```

y Flyway falla.

Esto es bueno porque **no elimina información sin avisar**.

---

# 3. 🗑️ Opción 2: eliminar los datos y después la columna

Si el equipo ha confirmado expresamente que los valores de `old_code` **ya no sirven y pueden perderse**, podemos eliminar la columna.

```sql
ALTER TABLE customer
    DROP COLUMN old_code;
```

## ⚠️ Importante

No es necesario hacer primero:

```sql
UPDATE customer
SET old_code = NULL;
```

para después:

```sql
ALTER TABLE customer
DROP COLUMN old_code;
```

Esto sería normalmente redundante.

Cuando hacemos:

```sql
DROP COLUMN old_code;
```

PostgreSQL elimina:

- la columna
- sus valores

Por tanto:

```text
UPDATE → NULL
      ↓
DROP COLUMN
```

no aporta nada si igualmente vamos a borrar la columna.

---

# 4. 🧠 Regla para no despistarse

Antes de utilizar `DROP COLUMN`, piensa:

```text
        DROP COLUMN
             ↓
      ¿Hay información?
             ↓
       ┌─────┴─────┐
       │           │
      SÍ          NO
       │           │
       ▼           ▼
   ¿Está        DROP COLUMN
 autorizado?
       │
   ┌───┴───┐
   │       │
  NO      SÍ
   │       │
   ▼       ▼
 ERROR   BORRAR
```

### Regla de oro

> 🔴 **Si no estás seguro de poder perder los datos, NO los borres.**

---

# 5. 🌍 Cuidado con LOCAL, DEVELOP y PRE

Esto es especialmente importante cuando tenemos varios entornos.

Los datos pueden ser diferentes:

```text
LOCAL
old_code → NULL
       ↓
    ✅ OK


DEVELOP
old_code → NULL
       ↓
    ✅ OK


PRE
old_code → "ABC123"
       ↓
    🛑 ERROR
```

Esto **no significa que Flyway esté mal**.

Significa que Flyway ha detectado que en PRE todavía hay información.

La migración está haciendo su trabajo:

> "¡Cuidado! Aquí todavía existen datos que vas a eliminar."

---

# 6. 🔍 Consulta para comprobar los datos antes de migrar

Puedes comprobar manualmente si existen valores:

```sql
SELECT *
FROM customer
WHERE old_code IS NOT NULL;
```

Si no devuelve filas:

```text
0 filas
```

➡️ No hay valores.

Si devuelve filas:

```text
id | name    | old_code
---+---------+---------
1  | Alvaro  | ABC123
2  | Pedro   | XYZ456
```

➡️ Hay datos que debes revisar.

---

# 7. 🔢 ¿Cuántos registros tienen datos?

Si solo quieres saber cuántos:

```sql
SELECT COUNT(*)
FROM customer
WHERE old_code IS NOT NULL;
```

Ejemplo:

```text
count
-----
25
```

Significa:

> Hay 25 registros con información en `old_code`.

---

# 8. 🛡️ Migración Flyway recomendada

Una migración sencilla y segura sería:

```sql
DO $$
BEGIN

    -- 1. Comprobar si la columna contiene datos
    IF EXISTS (
        SELECT 1
        FROM customer
        WHERE old_code IS NOT NULL
    ) THEN

        -- 2. Detener la migración
        RAISE EXCEPTION
            'No se puede eliminar customer.old_code porque contiene datos.';

    END IF;

    -- 3. Si está vacía, eliminar la columna
    ALTER TABLE customer
        DROP COLUMN old_code;

END $$;
```

## 🧠 Léelo como una frase

```text
SI old_code tiene datos
    → PARAR

SI old_code NO tiene datos
    → BORRAR
```

---

# 9. ❌ Error típico

No hagas esto sin haberlo hablado con el equipo:

```sql
ALTER TABLE customer
    DROP COLUMN old_code;
```

¿Por qué?

Porque podrías tener:

```text
LOCAL     → sin datos
DEVELOP   → sin datos
PRE       → tiene datos
```

y estarías eliminando información de PRE.

---

# 10. ⚠️ ¿Y si el equipo dice "borra los datos"?

Entonces la decisión cambia.

Si existe autorización explícita para perder esos datos:

```sql
ALTER TABLE customer
    DROP COLUMN old_code;
```

No necesitas:

```sql
UPDATE customer
SET old_code = NULL;
```

---

# 11. 🧩 Checklist para TDAH

Antes de crear la migración:

- [ ] ¿Estoy eliminando una columna?
- [ ] ¿Sé exactamente qué columna es?
- [ ] ¿Puede contener datos?
- [ ] ¿He comprobado si tiene valores?
- [ ] ¿El equipo ha confirmado que esos datos pueden perderse?
- [ ] ¿LOCAL, DEVELOP y PRE pueden tener datos diferentes?
- [ ] Si no estoy seguro → ¿he puesto `RAISE EXCEPTION`?

### 🚦 Si tienes dudas

**PARA.**

No hagas directamente:

```sql
DROP COLUMN
```

Primero comprueba los datos.

---

# 12. 🏁 Resumen de 30 segundos

## Si quieres recordar solo esto:

```text
¿QUIERO BORRAR UNA COLUMNA?
          ↓
¿TIENE DATOS?
     ↓           ↓
    NO           SÍ
     ↓           ↓
  BORRAR     ¿PUEDO PERDERLOS?
                 ↓
             ┌───┴───┐
             NO      SÍ
             ↓        ↓
          ERROR     BORRAR
```

### ⭐ Recomendación

Cuando no tengas autorización clara para perder los datos:

```sql
IF EXISTS (...)
    RAISE EXCEPTION;
ELSE
    DROP COLUMN;
```

**Es mejor que Flyway falle y te avise a que la migración borre información inesperadamente.**
