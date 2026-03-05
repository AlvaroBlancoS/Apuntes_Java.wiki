## 🎯 Objetivo

Gestionar el borrado de registros en dos tablas relacionadas:

-   `tabla1` → tabla principal
-   `tabla2` → tabla dependiente (tiene clave foránea hacia `tabla1`)

Proceso deseado:

1.  Eliminar ciertos registros de `tabla2`
2.  Eliminar registros huérfanos en `tabla1`

------------------------------------------------------------------------

## 🗄️ SQL Tradicional (Referencia)

``` sql
BEGIN;

DELETE FROM tabla2
WHERE condicion = 'valor';

DELETE FROM tabla1
WHERE NOT EXISTS (
    SELECT 1 FROM tabla2
    WHERE tabla2.id_tabla1 = tabla1.id
);

COMMIT;
```

------------------------------------------------------------------------

# 🚫 Lo que NO se hace en Spring Boot

En Spring Boot:

-   ❌ No se usan `BEGIN` / `COMMIT`
-   ❌ No se ejecutan múltiples sentencias en un único `@Query`
-   ❌ No se gestionan transacciones manualmente

------------------------------------------------------------------------

# ✅ Implementación Correcta en Spring Boot

Separación de responsabilidades:

-   **Repositorio** → Contiene las queries
-   **Servicio** → Gestiona la lógica y la transacción

------------------------------------------------------------------------

# 1️⃣ Repositorio

``` java
@Repository
public interface TablaRepository extends JpaRepository<Tabla1, Long> {

    @Modifying
    @Query(value = "DELETE FROM tabla2 WHERE condicion = :valor", nativeQuery = true)
    void deleteFromTabla2(@Param("valor") String valor);

    @Modifying
    @Query(value = "DELETE FROM tabla1 t1 WHERE NOT EXISTS (" +
                   "SELECT 1 FROM tabla2 t2 WHERE t2.id_tabla1 = t1.id)",
           nativeQuery = true)
    void deleteOrphansFromTabla1();
}
```

------------------------------------------------------------------------

# 2️⃣ Servicio

``` java
@Service
@RequiredArgsConstructor
public class TablaService {

    private final TablaRepository repository;

    @Transactional
    public void borrarDatos(String valor) {
        repository.deleteFromTabla2(valor);
        repository.deleteOrphansFromTabla1();
    }
}
```

------------------------------------------------------------------------

# 🔐 ¿Por qué se borra primero `tabla2`?

Porque `tabla2` contiene la clave foránea hacia `tabla1`.

Si se intentara borrar primero `tabla1`:

-   ❌ Se produciría un error de integridad referencial
-   A menos que exista `ON DELETE CASCADE`

------------------------------------------------------------------------

# ⚠️ NOT EXISTS vs NOT IN

## ❌ No recomendado

``` sql
WHERE id NOT IN (SELECT id_tabla1 FROM tabla2)
```

Puede fallar si el subquery devuelve `NULL`.

## ✅ Recomendado

``` sql
WHERE NOT EXISTS (
    SELECT 1 FROM tabla2 
    WHERE tabla2.id_tabla1 = tabla1.id
)
```

------------------------------------------------------------------------

# 🚀 Alternativa Mejor: Usar JPA Correctamente

``` java
@OneToMany(
    mappedBy = "tabla1",
    cascade = CascadeType.ALL,
    orphanRemoval = true
)
private Set<Tabla2> hijos;
```

Entonces:

-   JPA puede gestionar automáticamente los borrados
-   Se evita el uso de SQL nativo
-   El código es más limpio y orientado al dominio

------------------------------------------------------------------------

# 🧠 Resumen Final

  Capa               Responsabilidad
  ------------------ ----------------------------------
  Repository         Ejecutar queries individuales
  Service            Gestionar la transacción
  `@Transactional`   Sustituye `BEGIN/COMMIT`
  `NOT EXISTS`       Mejor práctica frente a `NOT IN`

------------------------------------------------------------------------

📌 Documento preparado para Wiki interna del proyecto Spring Boot.
