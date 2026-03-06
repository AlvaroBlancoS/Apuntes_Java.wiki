## 🎯 Objetivo

Explicar cómo eliminar registros correctamente cuando existen
**relaciones entre tablas** usando:

-   Spring Boot
-   Spring Data JPA
-   Hibernate

Esta guía cubre los escenarios más comunes en aplicaciones reales.

------------------------------------------------------------------------

# 📚 Escenarios cubiertos

1.  **OneToMany**
2.  **ManyToMany con tabla intermedia**
3.  **Uso de orphanRemoval**
4.  **CascadeType.REMOVE**
5.  **Errores comunes en proyectos Spring Boot**

------------------------------------------------------------------------

# 1️⃣ Escenario OneToMany

## Estructura

    cliente
       id

    direccion
       id
       cliente_id

Un cliente puede tener muchas direcciones.

------------------------------------------------------------------------

## Entidad Cliente

``` java
@Entity
public class Cliente {

    @Id
    private Long id;

    @OneToMany(
        mappedBy = "cliente",
        cascade = CascadeType.ALL,
        orphanRemoval = true
    )
    private Set<Direccion> direcciones;

}
```

------------------------------------------------------------------------

## Entidad Dirección

``` java
@Entity
public class Direccion {

    @Id
    private Long id;

    @ManyToOne
    @JoinColumn(name = "cliente_id")
    private Cliente cliente;

}
```

------------------------------------------------------------------------

## Qué ocurre al borrar

``` java
clienteRepository.deleteById(id);
```

Hibernate automáticamente:

1.  Elimina las direcciones
2.  Elimina el cliente

Esto ocurre gracias a:

    cascade = CascadeType.ALL
    orphanRemoval = true

------------------------------------------------------------------------

# 2️⃣ Escenario ManyToMany (Tabla Intermedia)

## Estructura típica

    users
    roles
    user_roles

Tabla intermedia:

    user_roles
       user_id
       role_id

------------------------------------------------------------------------

## Entidad User

``` java
@Entity
public class User {

    @Id
    private UUID id;

    @ManyToMany
    @JoinTable(
        name = "user_roles",
        joinColumns = @JoinColumn(name = "user_id"),
        inverseJoinColumns = @JoinColumn(name = "role_id")
    )
    private Set<Role> roles;

}
```

------------------------------------------------------------------------

## Problema al borrar

Si intentamos borrar directamente:

    DELETE FROM users WHERE id = ?

Puede aparecer error:

    Foreign Key Constraint Violation

Porque aún existen registros en **user_roles**.

------------------------------------------------------------------------

# Orden correcto de borrado

1.  Borrar tabla intermedia
2.  Borrar tabla principal

------------------------------------------------------------------------

# Implementación con Repository

``` java
@Repository
public interface PermissionRepository extends JpaRepository<Permission, UUID> {

    @Modifying
    @Query(value = "DELETE FROM user_roles WHERE user_id = :id", nativeQuery = true)
    void deleteFromUserRoles(UUID id);

    @Modifying
    @Query(value = "DELETE FROM users WHERE id = :id", nativeQuery = true)
    void deleteUser(UUID id);

}
```

------------------------------------------------------------------------

# Service con Transacción

``` java
@Service
@RequiredArgsConstructor
public class UserService {

    private final PermissionRepository repository;

    @Transactional
    public void deleteUser(UUID id) {

        repository.deleteFromUserRoles(id);
        repository.deleteUser(id);

    }
}
```

------------------------------------------------------------------------

# 3️⃣ orphanRemoval

`orphanRemoval = true` elimina automáticamente entidades hijas cuando
dejan de estar asociadas.

Ejemplo:

``` java
cliente.getDirecciones().remove(direccion);
```

Hibernate ejecutará:

    DELETE FROM direccion WHERE id = ?

------------------------------------------------------------------------

# 4️⃣ CascadeType.REMOVE

Elimina automáticamente entidades relacionadas cuando se borra el padre.

``` java
@OneToMany(
    mappedBy = "cliente",
    cascade = CascadeType.REMOVE
)
```

Cuando se ejecuta:

    clienteRepository.delete(cliente)

Hibernate también elimina las direcciones.

------------------------------------------------------------------------

# ⚠️ Diferencia importante

  Configuración    Comportamiento
  ---------------- ----------------------------------------
  orphanRemoval    Borra hijos eliminados de la colección
  Cascade REMOVE   Borra hijos cuando se borra el padre

Muchos proyectos usan **ambos**.

------------------------------------------------------------------------

# 🏗️ Arquitectura recomendada

    Controller
         ↓
    Service (@Transactional)
         ↓
    Repository

Reglas:

-   Repository → acceso a datos
-   Service → lógica de negocio
-   Controller → API REST

------------------------------------------------------------------------

# ❌ Errores comunes

## 1. Usar @Transactional en Repository

Incorrecto:

    @Repository
    @Transactional

Debe ir en **Service**.

------------------------------------------------------------------------

## 2. No usar @Modifying

Para queries DELETE o UPDATE es obligatorio.

    @Modifying
    @Query(...)

------------------------------------------------------------------------

## 3. Borrar tabla padre primero

Orden incorrecto:

    DELETE tabla_padre
    DELETE tabla_hija

Orden correcto:

    DELETE tabla_hija
    DELETE tabla_padre

------------------------------------------------------------------------

# 🧠 Recomendación profesional

Siempre que sea posible:

-   usar **relaciones JPA**
-   evitar **SQL nativo**
-   dejar que **Hibernate gestione las relaciones**

Ejemplo ideal:

``` java
repository.deleteById(id);
```

Hibernate gestionará automáticamente las tablas relacionadas.

------------------------------------------------------------------------

# 📌 Resumen

  Escenario       Solución
  --------------- ---------------------------------
  OneToMany       cascade + orphanRemoval
  ManyToMany      borrar tabla intermedia primero
  DELETE custom   usar @Modifying
  Transacciones   usar @Transactional en Service

------------------------------------------------------------------------

# 🚀 Conclusión

Entender cómo funcionan las relaciones entre tablas es clave para:

-   evitar errores de integridad
-   simplificar código
-   aprovechar Hibernate correctamente

Esta guía está pensada como documentación base para **proyectos Spring
Boot profesionales**.

# JPQL
En vez de usar SQL, se puede usar con JPQL. Nombrar la entidad y sus atributos en java. Es más recomendable
``` java
@Modifying
@Query("""
    DELETE FROM UserRole ur
    WHERE ur.user.id = :id
""")
void deleteUserRoles(UUID id);

```
