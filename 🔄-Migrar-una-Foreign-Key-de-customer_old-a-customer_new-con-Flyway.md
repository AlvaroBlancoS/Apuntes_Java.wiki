> 🧠 **Guía rápida**
>
> Esta guía explica cómo cambiar una `Foreign Key` de una tabla antigua a una tabla nueva **sin modificar los datos de `product`**.
>
> La idea es sencilla:
>
> ```text
> FK antigua
> product.customer_id
>        ↓
> customer_old.id
>
>         ↓ CAMBIO ↓
>
> FK nueva
> product.customer_new_id
>        ↓
> customer_new.id
> ```

---

## 🧠 1. El problema

Tenemos tres tablas:

```text
customer_old
     │
     │ FK
     ▼
 product
```

Y queremos sustituir `customer_old` por `customer_new`=> ([Modificar una tabla o migrar datos a una tabla nueva](https://github.com/AlvaroBlancoS/Apuntes_Java/wiki/Modificar-una-tabla-o-migrar-datos-a-una-tabla-nueva))

Actualmente:

```text
product
├── id
└── customer_id
        │
        └──────> customer_old.id
```

Después queremos:

```text
product
├── id
└── customer_new_id
        │
        └──────> customer_new.id
```

### 🚨 Importante

**NO queremos modificar los datos de `product`.**

Solo queremos cambiar:

1. La `Foreign Key`.
2. El nombre de la columna.

---

# 🧩 2. Nuestro escenario

Tenemos varios entornos:

```text
🖥️ LOCAL
🖥️ DEV
🖥️ PRE
```

Cada entorno tiene su propia base de datos.

Por eso los IDs pueden ser diferentes:

```text
LOCAL
customer_new
id
---
1
2
3
```

```text
DEV
customer_new
id
---
37
38
39
```

```text
PRE
customer_new
id
---
892
893
894
```

### 🧠 Esto NO es un problema

Flyway ejecuta la migración **por separado en cada entorno**.

No estamos mezclando los datos:

```text
LOCAL ──→ ejecuta Flyway ──→ LOCAL

DEV   ──→ ejecuta Flyway ──→ DEV

PRE   ──→ ejecuta Flyway ──→ PRE
```

Lo importante es que `customer_new` sea una copia de `customer_old` **manteniendo los mismos IDs dentro de cada entorno**.

Ejemplo:

```text
LOCAL

customer_old       customer_new
     1                   1
     2                   2
     3                   3
```

DEV:

```text
customer_old       customer_new
    37                  37
    38                  38
    39                  39
```

PRE:

```text
customer_old       customer_new
   892                 892
   893                 893
   894                 894
```

No importa que los números sean diferentes entre entornos.

---

# 🔴 3. Lo que NO vamos a hacer

Esta guía **NO actualiza los datos de `product`**.

No hacemos:

```sql
UPDATE product ...
```

No buscamos equivalencias:

```text
customer_old.id → customer_new.id
```

No cambiamos:

```text
1 → 50
2 → 51
3 → 52
```

La migración solamente cambia la estructura.

---

# 🟢 4. Lo que SÍ vamos a hacer

Nuestro proceso tiene solamente 3 pasos:

```text
1️⃣ Eliminar FK antigua

2️⃣ Cambiar nombre de columna

3️⃣ Crear FK nueva
```

Visualmente:

```text
FK antigua
    ↓
DROP
    ↓
RENAME COLUMN
    ↓
ADD FK nueva
```

---

# 🛠️ 5. SQL completo

> ⚠️ Cambia los nombres si en tu proyecto son diferentes.

```sql
DO $$
BEGIN

    IF to_regclass('public.product') IS NOT NULL THEN

        ----------------------------------------------------------------
        -- Drop old FK
        ----------------------------------------------------------------
        IF EXISTS (
            SELECT 1
            FROM information_schema.table_constraints
            WHERE constraint_schema = 'public'
              AND table_name = 'product'
              AND constraint_name = 'fkhn1gwyyns6o80bu8rdb4bqnj1'
              AND constraint_type = 'FOREIGN KEY'
        ) THEN

            EXECUTE '
                ALTER TABLE public.product
                DROP CONSTRAINT fkhn1gwyyns6o80bu8rdb4bqnj1
            ';

        END IF;

        ----------------------------------------------------------------
        -- Rename column
        ----------------------------------------------------------------
        IF EXISTS (
            SELECT 1
            FROM information_schema.columns
            WHERE table_schema = 'public'
              AND table_name = 'product'
              AND column_name = 'customer_id'
        )
        AND NOT EXISTS (
            SELECT 1
            FROM information_schema.columns
            WHERE table_schema = 'public'
              AND table_name = 'product'
              AND column_name = 'customer_new_id'
        ) THEN

            EXECUTE '
                ALTER TABLE public.product
                RENAME COLUMN customer_id TO customer_new_id
            ';

        END IF;

        ----------------------------------------------------------------
        -- Create new FK
        ----------------------------------------------------------------
        IF NOT EXISTS (
            SELECT 1
            FROM information_schema.table_constraints
            WHERE constraint_schema = 'public'
              AND table_name = 'product'
              AND constraint_name = 'fk_product_customer_new'
              AND constraint_type = 'FOREIGN KEY'
        ) THEN

            EXECUTE '
                ALTER TABLE public.product
                ADD CONSTRAINT fk_product_customer_new
                FOREIGN KEY (customer_new_id)
                REFERENCES public.customer_new(id)
            ';

        END IF;

    END IF;

END $$;
```

---

# 🧠 6. Explicación del SQL sin liarnos

## Paso 1 — ¿Existe `product`?

```sql
IF to_regclass('public.product') IS NOT NULL THEN
```

Significa:

> "¿Existe la tabla `product`?"

Si no existe:

```text
❌ No hago nada.
```

Si existe:

```text
✅ Continúo.
```

---

# Paso 2 — Eliminar la FK antigua

Buscamos:

```text
fkhn1gwyyns6o80bu8rdb4bqnj1
```

Si existe:

```sql
DROP CONSTRAINT
```

La relación:

```text
product.customer_id
        ↓
customer_old.id
```

desaparece.

### 🧠 Ojo

**No estamos borrando datos.**

Solo estamos quitando la relación.

---

# Paso 3 — Cambiar el nombre de la columna

Tenemos:

```text
customer_id
```

Queremos:

```text
customer_new_id
```

Ejecutamos:

```sql
ALTER TABLE public.product
RENAME COLUMN customer_id TO customer_new_id;
```

### 🧠 ¿Se pierden los datos?

**NO.**

Antes:

```text
customer_id
-----------
1
2
3
```

Después:

```text
customer_new_id
---------------
1
2
3
```

Solo cambia el nombre.

Los valores siguen siendo los mismos.

---

# Step 4 — Crear la nueva FK

Ahora creamos:

```text
product.customer_new_id
          ↓
          ↓
customer_new.id
```

Con:

```sql
ALTER TABLE public.product
ADD CONSTRAINT fk_product_customer_new
FOREIGN KEY (customer_new_id)
REFERENCES public.customer_new(id);
```

---

# 🔐 7. ¿Qué pasa con `NOT NULL`?

Si antes teníamos:

```text
customer_id NOT NULL
```

después del `RENAME` tendremos:

```text
customer_new_id NOT NULL
```

### 🧠 No tienes que hacer nada.

`RENAME COLUMN` **no elimina el `NOT NULL`**.

---

# 🌍 8. LOCAL, DEV y PRE

Esta parte es MUY importante.

No pienses:

```text
LOCAL ID = DEV ID = PRE ID
```

Eso **no tiene por qué ser cierto**.

Piensa:

```text
LOCAL
product.customer_new_id
        ↓
LOCAL customer_new.id
```

```text
DEV
product.customer_new_id
        ↓
DEV customer_new.id
```

```text
PRE
product.customer_new_id
        ↓
PRE customer_new.id
```

Cada base de datos trabaja con sus propios datos.

---

# 🚨 9. La única condición importante

Dentro de **cada entorno**, los IDs deben coincidir entre la copia antigua y la nueva.

Ejemplo correcto:

```text
LOCAL

customer_old.id = 10
customer_new.id = 10
```

Entonces:

```text
product.customer_new_id = 10
```

puede apuntar a:

```text
customer_new.id = 10
```

---

# ❌ Ejemplo que NO funcionaría

Si dentro del mismo entorno tenemos:

```text
product.customer_new_id = 10
```

pero:

```text
customer_new.id
---------------
20
21
22
```

Entonces PostgreSQL no puede crear la FK.

¿Por qué?

Porque estamos diciendo:

```text
"Product pertenece al customer 10"
```

pero `customer_new` responde:

```text
"Yo no tengo ningún customer 10."
```

---

# 🧠 10. Regla para recordar

Si solo recuerdas una cosa de esta guía, recuerda esto:

> **Una Foreign Key no cambia los datos. Solo cambia la relación entre tablas.**

Nuestro cambio es:

```text
ANTES

product.customer_id
        ↓
customer_old.id
```

⬇️

```text
DESPUÉS

product.customer_new_id
        ↓
customer_new.id
```

Los datos de `product` permanecen intactos.

---

# ✅ 11. Checklist antes de ejecutar Flyway

- [ ] Existe `public.product`.
- [ ] Existe la FK antigua `fkhn1gwyyns6o80bu8rdb4bqnj1`.
- [ ] Existe `product.customer_id`.
- [ ] No existe todavía `product.customer_new_id`.
- [ ] Existe `public.customer_new`.
- [ ] `customer_new.id` es la columna que debe recibir la FK.
- [ ] `customer_new` conserva los mismos IDs que `customer_old` dentro de cada entorno.
- [ ] No queremos hacer ningún `UPDATE` sobre `product`.

---

# 🎯 Resultado final

Antes:

```text
┌─────────────┐
│   product   │
├─────────────┤
│ id          │
│ customer_id │──────────┐
└─────────────┘          │
                         ▼
                  ┌──────────────┐
                  │ customer_old │
                  └──────────────┘
```

Después:

```text
┌──────────────────┐
│     product      │
├──────────────────┤
│ id               │
│ customer_new_id  │──────────┐
└──────────────────┘          │
                              ▼
                       ┌──────────────┐
                       │ customer_new │
                       └──────────────┘
```

### 🧠 Frase final para tu wiki

> **No estoy migrando los datos de `product`. Estoy cambiando la relación de su Foreign Key y renombrando la columna.**