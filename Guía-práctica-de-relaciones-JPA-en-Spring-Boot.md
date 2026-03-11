Guía rápida para entender **ManyToOne, OneToMany y ManyToMany** en
Spring Boot con JPA/Hibernate.

------------------------------------------------------------------------

# 1. Pensar primero en la base de datos

Antes de escribir anotaciones en Java, piensa en la relación entre
tablas.

  Caso real                                                 Relación
  --------------------------------------------------------- ------------
  Un cliente tiene muchas direcciones                       OneToMany
  Muchas direcciones pertenecen a un cliente                ManyToOne
  Un pedido tiene un cliente                                ManyToOne
  Un alumno tiene muchos cursos y un curso muchos alumnos   ManyToMany

Regla mental:

-   **ManyToOne → la más común**
-   **OneToMany → lado inverso**
-   **ManyToMany → usar solo si realmente es necesario**

------------------------------------------------------------------------

# 2. Relación más común: ManyToOne

Ejemplo base de datos:

    CLIENT
    id

    ADDRESS
    id
    client_id

Entidad Address:

``` java
@Entity
public class Address {

    @Id
    @GeneratedValue
    private Long id;

    @ManyToOne
    @JoinColumn(name = "client_id")
    private Client client;
}
```

Consejo:\
Siempre define **@JoinColumn**.

------------------------------------------------------------------------

# 3. OneToMany (lado inverso)

``` java
@Entity
public class Client {

    @Id
    @GeneratedValue
    private Long id;

    @OneToMany(mappedBy = "client")
    private Set<Address> addresses;
}
```

Problema típico: bucles infinitos en JSON.

Soluciones:

    @JsonManagedReference
    @JsonBackReference

o

    @JsonIgnore

------------------------------------------------------------------------

# 4. ManyToMany

Ejemplo:

    STUDENT
    COURSE
    STUDENT_COURSE

Entidad:

``` java
@ManyToMany
@JoinTable(
    name = "student_course",
    joinColumns = @JoinColumn(name = "student_id"),
    inverseJoinColumns = @JoinColumn(name = "course_id")
)
private Set<Course> courses;
```

Problema:

Si la tabla intermedia necesita más campos:

    student_course
    - student_id
    - course_id
    - date
    - grade

Entonces **ManyToMany deja de ser buena opción**.

------------------------------------------------------------------------

# 5. Patrón profesional: entidad intermedia

En vez de:

    Student  --- ManyToMany --- Course

Usar:

    Student
    Course
    Enrollment

Tabla:

    Enrollment
    - student_id
    - course_id
    - date
    - grade

Entidad:

``` java
@Entity
public class Enrollment {

    @ManyToOne
    private Student student;

    @ManyToOne
    private Course course;
}
```

Ventajas:

-   más flexible
-   permite más campos
-   mejor control del negocio

------------------------------------------------------------------------

# 6. Cascade

Ejemplo:

``` java
@OneToMany(mappedBy = "client", cascade = CascadeType.ALL)
```

Significa:

Si guardas el cliente → también guarda las direcciones.

Tipos:

-   PERSIST
-   MERGE
-   REMOVE
-   ALL

Consejo:

Usar **CascadeType.ALL** solo cuando la entidad depende totalmente de la
otra.

Ejemplo bueno:

    Client → Address

Ejemplo malo:

    Order → Product

------------------------------------------------------------------------

# 7. Fetch (rendimiento)

Por defecto:

    ManyToOne → EAGER
    OneToMany → LAZY

Consejo profesional:

Usar normalmente:

``` java
fetch = FetchType.LAZY
```

Ejemplo:

``` java
@ManyToOne(fetch = FetchType.LAZY)
```

Esto evita problemas de rendimiento.

------------------------------------------------------------------------

# 8. Regla rápida

  Relación          Qué usar
  ----------------- ---------------------------------
  muchos → uno      ManyToOne
  uno → muchos      OneToMany
  muchos ↔ muchos   ManyToMany o entidad intermedia

Recordatorio:

**ManyToOne es el dueño de la relación.**

------------------------------------------------------------------------

# 9. Error clásico

Evitar:

    @OneToMany
    @JoinColumn

Forma recomendada:

    ManyToOne + OneToMany(mappedBy)

------------------------------------------------------------------------

# 10. Ejemplo completo

Cliente con direcciones.

Client:

``` java
@Entity
public class Client {

    @Id
    @GeneratedValue
    private Long id;

    @OneToMany(mappedBy = "client", cascade = CascadeType.ALL)
    private Set<Address> addresses;
}
```

Address:

``` java
@Entity
public class Address {

    @Id
    @GeneratedValue
    private Long id;

    @ManyToOne
    @JoinColumn(name = "client_id")
    private Client client;
}
```

------------------------------------------------------------------------

# Consejo final

Cuando diseñes entidades pregúntate:

**¿Quién tiene la clave foránea en la base de datos?**

Esa entidad normalmente lleva:

    @ManyToOne
