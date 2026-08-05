# Spring Boot + JPA - ¿Cuándo eliminar manualmente una tabla intermedia?

## Introducción

En una base de datos relacional es muy habitual encontrar una relación **Muchos a Muchos (Many-to-Many)**.

Por ejemplo:

```text
User
------
id

Product
---------
id

product_users
--------------
user_id
product_id
```

La tabla **`product_users`** es una **tabla intermedia** (Join Table) que relaciona usuarios con productos.

---

# Caso 1. Existe `@ManyToMany`

Cuando la relación está definida mediante JPA:

```java
@Entity
public class User {

    @ManyToMany
    @JoinTable(
        name = "product_users",
        joinColumns = @JoinColumn(name = "user_id"),
        inverseJoinColumns = @JoinColumn(name = "product_id")
    )
    private Set<Product> products = new HashSet<>();
}
```

Hibernate conoce la existencia de la tabla intermedia.

Por tanto, normalmente basta con:

```java
user.getProducts().clear();
userRepository.delete(user);
```

Hibernate eliminará automáticamente los registros de `product_users`.

### Ventajas

* Menos código.
* Hibernate gestiona la relación.
* Más sencillo de desarrollar.

### Inconvenientes

* Menor control sobre las consultas SQL.
* Puede cargar relaciones innecesarias.
* En proyectos grandes puede afectar al rendimiento.

---

# Caso 2. No existe `@ManyToMany`

En muchos proyectos empresariales la tabla intermedia existe **únicamente en la base de datos**.

Las entidades son independientes.

```text
User

Product

product_users
```

No existe ninguna relación JPA.

En este caso Hibernate **no sabe** que existe `product_users`.

Por tanto, antes de eliminar un usuario hay que borrar manualmente las relaciones.

## Ejemplo

Repositorio:

```java
@Modifying
@Transactional
@Query(value = """
DELETE FROM product_users
WHERE user_id = :userId
""", nativeQuery = true)
int deleteProductUsers(@Param("userId") Long userId);
```

Servicio:

```java
@Transactional
public void deleteUser(UUID id){

    User user = userRepository.findById(id)
            .orElseThrow(() -> new UserNotFoundException(id));

    productUserRepository.deleteProductUsers(user.getId());

    userRepository.delete(user);
}
```

---

# ¿Por qué eliminar primero la tabla intermedia?

Supongamos que tenemos:

```
users

id
--
5
```

```
product_users

user_id   product_id
-------   ----------
5         12
5         25
5         31
```

Si intentamos ejecutar:

```sql
DELETE FROM users
WHERE id = 5;
```

La base de datos puede responder con un error parecido a:

```
ERROR:
update or delete on table "users"
violates foreign key constraint
```

¿Por qué?

Porque todavía existen registros en `product_users` que hacen referencia al usuario.

La secuencia correcta es:

```text
DELETE product_users
        ↓
DELETE users
```

---

# Flujo recomendado

```text
Buscar usuario
      │
      ▼
Eliminar relaciones de product_users
      │
      ▼
Eliminar usuario
```

---

# ¿Hace falta comprobar las filas eliminadas?

No.

No es necesario hacer algo como:

```java
int deletedRows = repository.deleteProductUsers(userId);

if(deletedRows > 0){
    userRepository.delete(user);
}else{
    userRepository.delete(user);
}
```

Porque ambas ramas hacen exactamente lo mismo.

Lo correcto es simplemente:

```java
repository.deleteProductUsers(userId);

userRepository.delete(user);
```

Si no existían relaciones, el `DELETE` devolverá `0` filas afectadas y la ejecución continuará sin problemas.

---

# ¿Por qué algunas empresas no usan `@ManyToMany`?

En proyectos pequeños suele utilizarse sin problemas.

Sin embargo, en proyectos grandes es frecuente evitarlo porque:

* Se obtiene un mayor control sobre el SQL ejecutado.
* Es más fácil optimizar el rendimiento.
* Se evitan cargas innecesarias de datos.
* Reduce problemas relacionados con `Lazy Loading`.
* Facilita el mantenimiento de aplicaciones grandes.

Por ello es habitual encontrar repositorios con consultas SQL como:

```sql
DELETE FROM product_users
WHERE user_id = ?
```

en lugar de depender completamente de Hibernate.

---

# Mi aprendizaje

Cuando una tabla intermedia **no está gestionada por JPA**, el orden correcto para eliminar un registro es:

```text
1. Buscar la entidad principal.
2. Eliminar las relaciones de la tabla intermedia.
3. Eliminar la entidad principal.
```

Este razonamiento proviene de la **integridad referencial** de la base de datos y evita errores de claves foráneas (`Foreign Key Constraint`).

Es un patrón muy habitual en aplicaciones empresariales donde las relaciones se gestionan manualmente mediante SQL o consultas nativas.
