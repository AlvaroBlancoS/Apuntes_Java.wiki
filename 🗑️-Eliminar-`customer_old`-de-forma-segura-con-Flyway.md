> 🧠 **Guía pensada:**
>
> La idea es hacer **una cosa cada vez** y no mezclar conceptos.
>
> **Objetivo:** eliminar definitivamente la tabla `customer_old`, incluyendo las Foreign Keys que todavía apunten hacia ella.

---

## 🎯 1. ¿Qué queremos conseguir?

Tenemos una tabla antigua:

```text
customer_old
```

Y queremos terminar así:

```text
customer_old
     ❌
     │
     └── tabla eliminada
```

Pero puede haber otras tablas que todavía tengan Foreign Keys apuntando a ella:

```text
product
   │
   └──────────> customer_old

orders
   │
   └──────────> customer_old
```

Por eso **NO podemos empezar directamente con `DROP TABLE`**.

---

# 🧠 2. La regla principal

Recuerda solamente esto:

```text
BUSCAR FKs
    ↓
ELIMINAR FKs
    ↓
BORRAR TABLA
```

No necesitamos hacer:

```text
❌ DELETE de todos los registros
❌ UPDATE de IDs
❌ cambiar datos de otras tablas
```

---

# 🔎 3. ¿Por qué hay que eliminar las Foreign Keys?

Una Foreign Key crea una dependencia.

Por ejemplo:

```text
product.customer_id
        │
        ▼
customer_old.id
```

Mientras exista esa relación, PostgreSQL puede impedir:

```sql
DROP TABLE customer_old;
```

porque otra tabla todavía depende de ella.

Por eso primero quitamos las relaciones.

---

# 🧩 4. ¿Tenemos que conocer el nombre de todas las FKs?

**No.**

Esto es importante.

Puede haber:

```text
fk_product_customer_old
fk_orders_customer_old
fk_address_customer_old
...
```

En lugar de escribirlas manualmente una por una, podemos preguntarle a PostgreSQL:

> "¿Qué Foreign Keys apuntan a `customer_old`?"

El script las encuentra automáticamente.

---

# 🛠️ 5. Flyway completo

Este es el script completo:

```sql
DO $$
DECLARE
    constraint_record RECORD;
BEGIN

    ----------------------------------------------------------------
    -- 1. Comprobar que existe customer_old
    ----------------------------------------------------------------
    IF to_regclass('public.customer_old') IS NULL THEN
        RAISE NOTICE 'La tabla public.customer_old no existe. No hay nada que hacer.';
        RETURN;
    END IF;


    ----------------------------------------------------------------
    -- 2. Buscar TODAS las Foreign Keys que apuntan a customer_old
    ----------------------------------------------------------------
    FOR constraint_record IN
        SELECT
            con.conname AS constraint_name,
            nsp.nspname AS table_schema,
            rel.relname AS table_name
        FROM pg_constraint con
        INNER JOIN pg_class rel
            ON rel.oid = con.conrelid
        INNER JOIN pg_namespace nsp
            ON nsp.oid = rel.relnamespace
        INNER JOIN pg_class referenced_rel
            ON referenced_rel.oid = con.confrelid
        INNER JOIN pg_namespace referenced_nsp
            ON referenced_nsp.oid = referenced_rel.relnamespace
        WHERE con.contype = 'f'
          AND referenced_nsp.nspname = 'public'
          AND referenced_rel.relname = 'customer_old'
    LOOP

        ----------------------------------------------------------------
        -- 3. Eliminar la Foreign Key encontrada
        ----------------------------------------------------------------
        RAISE NOTICE
            'Eliminando FK %.% desde %.%',
            constraint_record.table_schema,
            constraint_record.constraint_name,
            constraint_record.table_schema,
            constraint_record.table_name;

        EXECUTE format(
            'ALTER TABLE %I.%I DROP CONSTRAINT %I',
            constraint_record.table_schema,
            constraint_record.table_name,
            constraint_record.constraint_name
        );

    END LOOP;


    ----------------------------------------------------------------
    -- 4. Eliminar customer_old
    ----------------------------------------------------------------
    RAISE NOTICE 'Eliminando tabla public.customer_old';

    EXECUTE 'DROP TABLE public.customer_old';


    ----------------------------------------------------------------
    -- 5. Mensaje final
    ----------------------------------------------------------------
    RAISE NOTICE 'La tabla public.customer_old ha sido eliminada correctamente.';

END $$;
```

---

# 🧠 6. No intentes entender todo el SQL de golpe

Si tienes TDAH, quédate primero con estas **5 piezas**.

## ① Comprobar si existe la tabla

```sql
IF to_regclass('public.customer_old') IS NULL THEN
```

Significa:

> ¿Existe `customer_old`?

Si NO existe:

```text
➡️ No hacemos nada.
```

Si SÍ existe:

```text
➡️ Continuamos.
```

---

## ② Buscar las Foreign Keys

Esta parte:

```sql
FOR constraint_record IN
    SELECT ...
```

busca las Foreign Keys cuyo destino es:

```text
public.customer_old
```

No tienes que memorizar el `SELECT`.

Piensa simplemente:

```text
🔎 PostgreSQL → "búscame las FKs que apuntan a customer_old"
```

---

## ③ Eliminar cada Foreign Key

Esta parte:

```sql
ALTER TABLE ...
DROP CONSTRAINT ...
```

significa:

```text
❌ eliminar la relación
```

**No elimina la tabla que tiene la FK.**

Por ejemplo:

```text
product
   │
   └──── FK ────> customer_old
```

Después:

```text
product

customer_old
```

Las dos tablas siguen existiendo.

Lo único que desaparece es la relación.

---

## ④ Eliminar la tabla

Finalmente:

```sql
DROP TABLE public.customer_old;
```

Ahora sí:

```text
customer_old
     ❌
```

La tabla desaparece.

---

## ⑤ `RAISE NOTICE`

Encontrarás mensajes como:

```sql
RAISE NOTICE 'Eliminando tabla public.customer_old';
```

Sirven para que puedas ver qué está haciendo la migración.

No modifican los datos.

Son simplemente mensajes informativos.

---

# 🗑️ 7. ¿Tengo que hacer `DELETE` antes?

**No.**

Si el objetivo es eliminar la tabla completa:

```sql
DROP TABLE public.customer_old;
```

ya elimina:

```text
customer_old
├── columnas
├── registros
├── índices asociados a la tabla
└── restricciones propias de la tabla
```

Por eso:

```sql
DELETE FROM customer_old;
```

es innecesario si inmediatamente después vas a hacer:

```sql
DROP TABLE customer_old;
```

### 🧠 Regla fácil

```text
DELETE
  ↓
borra FILAS

DROP TABLE
  ↓
borra TABLA
```

---

# ⚠️ 8. MUY IMPORTANTE: no estamos borrando `product`

Supongamos:

```text
product
├── id
└── customer_id
       │
       └──────> customer_old.id
```

El Flyway elimina la Foreign Key:

```text
product.customer_id ──X──> customer_old.id
```

Pero **no elimina `product`**.

Tampoco elimina automáticamente sus registros.

```text
product
├── id
└── customer_id
```

sigue existiendo.

---

# 🔄 9. ¿Qué ocurre con los datos de las otras tablas?

Esta migración está pensada para eliminar:

```text
customer_old
```

y sus relaciones de Foreign Key.

No hace:

```sql
UPDATE product ...
```

ni:

```sql
DELETE FROM product ...
```

Por tanto, los datos de las tablas que apuntaban a `customer_old` **no se modifican por este script**.

> ⚠️ Después de eliminar la FK, esas columnas pueden quedar con valores que ya no tienen una relación válida con `customer_old`, pero eso dependerá del diseño final de la base de datos.

---

# 🌍 10. LOCAL, DEV y PRE

Este punto es especialmente importante.

Tenemos:

```text
LOCAL
DEV
PRE
```

Y cada entorno tiene su propia base de datos.

```text
LOCAL DB
    ↓
customer_old

DEV DB
    ↓
customer_old

PRE DB
    ↓
customer_old
```

Flyway ejecutará la migración **en cada base de datos por separado**.

No estamos copiando IDs entre servidores.

No estamos haciendo:

```text
LOCAL ID → DEV ID → PRE ID
```

La migración solamente comprueba la estructura de cada base de datos.

---

# 🧠 11. ¿Qué pasa si en DEV hay 3 FKs y en PRE hay 5?

No pasa nada.

El script busca automáticamente las FKs existentes en cada entorno.

Por ejemplo:

```text
LOCAL
customer_old
   ↑
   └── 2 FKs
```

```text
DEV
customer_old
   ↑
   └── 3 FKs
```

```text
PRE
customer_old
   ↑
   └── 5 FKs
```

Cada ejecución trabaja con lo que realmente existe en ese servidor.

---

# 🛡️ 12. ¿Por qué usamos `format()` y `%I`?

Esta parte:

```sql
EXECUTE format(
    'ALTER TABLE %I.%I DROP CONSTRAINT %I',
    constraint_record.table_schema,
    constraint_record.table_name,
    constraint_record.constraint_name
);
```

permite construir dinámicamente el SQL utilizando los nombres que PostgreSQL acaba de encontrar.

No necesitamos escribir:

```sql
ALTER TABLE product ...
ALTER TABLE orders ...
ALTER TABLE address ...
```

uno por uno.

PostgreSQL encuentra el nombre y ejecuta el `DROP CONSTRAINT`.

### 🧠 Para recordar

```text
pg_constraint
      ↓
encuentra FK
      ↓
format()
      ↓
DROP CONSTRAINT
```

---

# 🚨 13. ¿Y si `customer_old` no existe?

Tenemos esta comprobación:

```sql
IF to_regclass('public.customer_old') IS NULL THEN
```

Si la tabla no existe:

```text
customer_old ❌
```

Flyway muestra:

```text
La tabla public.customer_old no existe.
No hay nada que hacer.
```

Y termina el bloque.

Esto evita intentar buscar Foreign Keys o hacer un `DROP TABLE` sobre una tabla inexistente.

---

# 📋 14. Checklist antes de crear la migración

- [ ] Confirmar que `customer_old` realmente debe desaparecer.
- [ ] Confirmar que ya no será utilizada por la aplicación.
- [ ] Confirmar que existe `customer_new` si es la sustituta.
- [ ] Confirmar que las tablas que apuntaban a `customer_old` ya tienen la nueva relación que necesiten.
- [ ] Confirmar que no necesitamos migrar ningún dato.
- [ ] Crear la migración Flyway.
- [ ] Ejecutar primero en LOCAL.
- [ ] Comprobar que la aplicación funciona.
- [ ] Ejecutar posteriormente en DEV.
- [ ] Comprobar DEV.
- [ ] Ejecutar posteriormente en PRE.
- [ ] Comprobar PRE.

---

# 🔍 15. Comprobar antes qué Foreign Keys existen

Antes de ejecutar el Flyway puedes consultar:

```sql
SELECT
    nsp.nspname AS table_schema,
    rel.relname AS table_name,
    con.conname AS constraint_name
FROM pg_constraint con
INNER JOIN pg_class rel
    ON rel.oid = con.conrelid
INNER JOIN pg_namespace nsp
    ON nsp.oid = rel.relnamespace
INNER JOIN pg_class referenced_rel
    ON referenced_rel.oid = con.confrelid
INNER JOIN pg_namespace referenced_nsp
    ON referenced_nsp.oid = referenced_rel.relnamespace
WHERE con.contype = 'f'
  AND referenced_nsp.nspname = 'public'
  AND referenced_rel.relname = 'customer_old';
```

El resultado podría ser:

```text
table_schema | table_name | constraint_name
-------------+------------+-------------------------
public       | product    | fk_product_customer_old
public       | orders     | fk_orders_customer_old
public       | address    | fk_address_customer_old
```

### 🧠 ¿Qué significa?

Estas tablas:

```text
product
orders
address
```

tienen Foreign Keys hacia:

```text
customer_old
```

El Flyway las eliminará automáticamente.

---

# ✅ 16. Resultado esperado

### Antes

```text
product ──────────┐
                  │
orders ───────────┼──> customer_old
                  │
address ──────────┘
```

### Durante Flyway

```text
product ──X
orders  ──X
address ──X
           ↓
    DROP customer_old
```

### Después

```text
product

orders

address

customer_old ❌
```

---

# 🧠 17. Resumen para no confundirse

Quédate con esta imagen:

```text
┌───────────────────────────┐
│  1. BUSCAR FKs            │
└─────────────┬─────────────┘
              ↓
┌───────────────────────────┐
│  2. ELIMINAR FKs          │
└─────────────┬─────────────┘
              ↓
┌───────────────────────────┐
│  3. DROP customer_old     │
└───────────────────────────┘
```

### ❌ No hacemos

```text
DELETE de customer_old
UPDATE de product
UPDATE de IDs
copiar datos entre LOCAL/DEV/PRE
```

### ✅ Sí hacemos

```text
buscar Foreign Keys
        ↓
eliminarlas
        ↓
DROP TABLE customer_old
```

---

# 🎯 Frase para recordar

> **Primero quito las relaciones que apuntan a `customer_old`. Después elimino `customer_old`.**

Ese es todo el concepto.
