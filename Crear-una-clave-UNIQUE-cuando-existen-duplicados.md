# 🎯 Objetivo

Queremos crear una restricción `UNIQUE` sobre:

```sql
(client_id, code)
```

cuando ya existen datos duplicados.

Tenemos dos estrategias:

1. 🛑 **No modificar datos** → lanzar una excepción y detener Flyway.
2. 🔧 **Modificar automáticamente los duplicados** → usar `ROW_NUMBER()` para identificarlos y generar nuevos valores.

> 🧠 Idea clave para TDAH:
>
> **Primero detecto → después decido → finalmente creo la UNIQUE.**

---

# 1. Detectar duplicados

```sql
SELECT client_id, code, COUNT(*)
FROM public.product
GROUP BY client_id, code
HAVING COUNT(*) > 1;
```

Esto busca combinaciones repetidas de:

```text
client_id + code
```

`GROUP BY` agrupa las combinaciones, `COUNT(*)` las cuenta y `HAVING COUNT(*) > 1` deja solamente las repetidas.

---

# 2. Opción 1: lanzar una excepción

Es la opción más conservadora:

```sql
DO $$
BEGIN

    IF EXISTS (
        SELECT 1
        FROM public.product
        GROUP BY client_id, code
        HAVING COUNT(*) > 1
    ) THEN
        RAISE EXCEPTION
            'No se pudo crear la clave UNIQUE (client_id, code): existen registros duplicados';
    END IF;

    ALTER TABLE public.product
        ADD CONSTRAINT uk_product_client_code
        UNIQUE (client_id, code);

END $$;
```

El flujo es:

```text
¿Hay duplicados?
       │
   ┌───┴───┐
   │       │
  SÍ      NO
   │       │
   ↓       ↓
 ERROR    UNIQUE
   │
   ↓
Flyway para
```

### Ventaja

No se modifica ningún dato.

Si existen duplicados, Flyway se detiene y muestra un mensaje claro.

Esta opción es recomendable cuando `code` tiene significado para el negocio y no debemos cambiarlo automáticamente.

---

# 3. Opción 2: modificar automáticamente los duplicados

Podemos usar `ROW_NUMBER()`:

```sql
DO $$
BEGIN

    WITH duplicates AS (
        SELECT
            id,
            code,
            ROW_NUMBER() OVER (
                PARTITION BY client_id, code
                ORDER BY id
            ) AS rn
        FROM public.product
    )
    UPDATE public.product p
    SET code = p.code || (d.rn - 1)
    FROM duplicates d
    WHERE p.id = d.id
      AND d.rn > 1;

    ALTER TABLE public.product
        ADD CONSTRAINT uk_product_client_code
        UNIQUE (client_id, code);

END $$;
```

Por ejemplo:

| id | client_id | code |
|---:|---:|---|
| 10 | 1 | ABC |
| 20 | 1 | ABC |
| 30 | 1 | ABC |

`ROW_NUMBER()` produce:

| id | client_id | code | rn |
|---:|---:|---|---:|
| 10 | 1 | ABC | 1 |
| 20 | 1 | ABC | 2 |
| 30 | 1 | ABC | 3 |

Entonces:

```text
rn = 1 → conservar
rn > 1 → modificar
```

---

# 4. ¿Por qué `ROW_NUMBER()` sí y `random()` no?

## ✅ `ROW_NUMBER()`

```sql
ROW_NUMBER() OVER (
    PARTITION BY client_id, code
    ORDER BY id
)
```

Numera los registros de forma controlada:

```text
1
2
3
...
```

Es una herramienta adecuada para **identificar y numerar duplicados**.

## ❌ `random()`

`random()` genera valores aleatorios.

Por ejemplo, si tenemos:

```text
ABC
ABC
ABC57
```

y generamos `ABC57`, tendremos otra colisión.

Además, una migración Flyway debería ser lo más predecible posible.

### 🧠 Regla rápida

```text
random()
   ↓
🎲 impredecible
   ↓
❌ evitar

ROW_NUMBER()
   ↓
🔢 numeración controlada
   ↓
✅ mejor opción
```

---

# 5. ⚠️ Importante: `ROW_NUMBER()` no garantiza por sí solo que el nuevo código sea único

Este código:

```sql
SET code = p.code || (d.rn - 1)
```

puede tener colisiones.

Ejemplo:

| id | client_id | code |
|---:|---:|---|
| 10 | 1 | ABC |
| 20 | 1 | ABC |
| 30 | 1 | ABC1 |

El segundo `ABC` podría convertirse en:

```text
ABC1
```

pero `ABC1` ya existe.

Resultado:

```text
ABC
ABC1
ABC1
```

💥 Sigue habiendo un duplicado.

Por tanto:

> **`ROW_NUMBER()` es una buena herramienta para identificar los duplicados, pero la lógica que genera el nuevo `code` debe comprobar que el valor nuevo tampoco existe.**

---

# 6. Comparación

| Estrategia | Modifica datos | Riesgo | Recomendación |
|---|---|---|---|
| `RAISE EXCEPTION` | ❌ No | 🟢 Bajo | ⭐⭐⭐⭐⭐ |
| `ROW_NUMBER()` + modificación | ✅ Sí | 🟡 Depende de la lógica | ⭐⭐⭐ |
| `random()` | ✅ Sí | 🔴 Puede colisionar | ❌ Evitar |

---

# 7. ¿Cuál elegir en Flyway?

## 🥇 Opción recomendada: `RAISE EXCEPTION`

Si no existe una regla clara para cambiar `code`:

```text
Detectar duplicados
        ↓
RAISE EXCEPTION
        ↓
Flyway se detiene
        ↓
Revisar los datos
        ↓
Solucionar duplicados
        ↓
Ejecutar nuevamente
        ↓
Crear UNIQUE
```

Es la opción más segura porque no modifica información automáticamente.

## 🥈 Opción automática

Si el negocio permite modificar `code`:

```text
Detectar duplicados
        ↓
ROW_NUMBER()
        ↓
Identificar rn > 1
        ↓
Generar nuevos códigos
        ↓
Comprobar que no existen
        ↓
Crear UNIQUE
```

Aquí necesitamos una regla clara para generar los nuevos códigos.

---

# 8. ⚠️ Varios entornos

En un proyecto con:

```text
LOCAL
DESARROLLO
PRE
PRODUCCIÓN
```

los datos pueden ser diferentes.

Por ejemplo:

```text
LOCAL       → no hay duplicados
DESARROLLO  → hay 2 duplicados
PRE         → hay 5 duplicados
```

Una migración que hace `UPDATE` puede modificar datos de forma diferente en cada entorno.

Por eso hay que tener especial cuidado con `UPDATE` dentro de una migración Flyway.

---

# 9. 🧠 Chuleta para TDAH

### 🔎 Buscar duplicados

```sql
GROUP BY client_id, code
HAVING COUNT(*) > 1
```

### ❓ Saber si existe alguno

```sql
IF EXISTS (...)
```

### 🚨 Detener la migración

```sql
RAISE EXCEPTION 'Mensaje';
```

### 🔢 Numerar registros

```sql
ROW_NUMBER() OVER (
    PARTITION BY client_id, code
    ORDER BY id
)
```

### 🔐 Crear la restricción

```sql
UNIQUE (client_id, code)
```

---

# 10. 🎯 Regla de oro

No hace falta memorizar todo el código.

Quédate con:

> 🔎 **`GROUP BY + HAVING`** → encuentra duplicados.

> 🚨 **`RAISE EXCEPTION`** → detiene la migración sin tocar datos.

> 🔢 **`ROW_NUMBER()`** → numera e identifica los duplicados.

> 🎲 **`random()`** → evitar para generar valores únicos en una migración.

> 🔐 **`UNIQUE (client_id, code)`** → impide que vuelva a existir la misma combinación.

### Flujo mental

```text
DETECTAR
   ↓
¿HAY DUPLICADOS?
   ↓
┌───────────────┐
│               │
SÍ              NO
│               │
↓               ↓
DECIDIR        UNIQUE
│
├─ No tocar → RAISE EXCEPTION
│
└─ Corregir → ROW_NUMBER()
```

**Primero detectar → después decidir → después modificar (si procede) → finalmente crear la `UNIQUE`.**
