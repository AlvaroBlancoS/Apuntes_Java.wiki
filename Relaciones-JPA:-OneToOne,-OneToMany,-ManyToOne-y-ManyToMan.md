> Guía sencilla para entender las relaciones entre entidades en Java + Spring Boot + JPA/Hibernate.
---
🧠 1. La idea más importante
Cuando trabajamos con JPA, normalmente tenemos varias entidades relacionadas entre sí.
Por ejemplo:
```text
Cliente
   |
   └── Pedido
```
La pregunta que debemos hacernos es:
> **¿Cuántos objetos de un lado pueden estar relacionados con cuántos objetos del otro lado?**
Las cuatro relaciones principales son:
Relación	Significado
`@OneToOne`	Uno con uno
`@OneToMany`	Uno con muchos
`@ManyToOne`	Muchos con uno
`@ManyToMany`	Muchos con muchos
---
2. `@OneToOne` — Uno a uno
Significa:
> **Un elemento de A está relacionado con un único elemento de B.**
Y normalmente:
> **Un elemento de B está relacionado con un único elemento de A.**
Ejemplo
Una persona tiene un DNI.
```text
Persona ─────── DNI
   1              1
```
Una persona tiene un DNI y ese DNI pertenece a una sola persona.
Entidades
```java
@Entity
public class Persona {

    @Id
    @GeneratedValue
    private Long id;

    private String nombre;

    @OneToOne
    private Dni dni;
}
```
Y:
```java
@Entity
public class Dni {

    @Id
    @GeneratedValue
    private Long id;

    private String numero;
}
```
Visualmente:
```text
Persona
--------
id
nombre
dni_id
   |
   | 1
   |
   | 1
   ↓
Dni
--------
id
numero
```
🧠 Cómo recordarlo
Piensa:
```text
1 Persona → 1 DNI
1 DNI     → 1 Persona
```
Por eso:
```java
@OneToOne
```
---
3. `@OneToMany` — Uno a muchos
Esta es una de las relaciones más importantes.
Significa:
> **Un elemento puede tener muchos elementos relacionados.**
Ejemplo: Cliente y pedidos
Un cliente puede realizar muchos pedidos.
```text
Cliente
   |
   ├── Pedido
   ├── Pedido
   ├── Pedido
   └── Pedido
```
Por ejemplo:
```text
Cliente Juan
     |
     ├── Pedido 1
     ├── Pedido 2
     └── Pedido 3
```
Por tanto:
```text
1 Cliente → muchos Pedidos
```
En Java:
```java
@Entity
public class Cliente {

    @Id
    @GeneratedValue
    private Long id;

    private String nombre;

    @OneToMany
    private List<Pedido> pedidos;
}
```
Aquí:
```java
@OneToMany
private List<Pedido> pedidos;
```
significa:
> Un `Cliente` tiene muchos `Pedido`.
---
4. Pero cuidado: la relación también se puede mirar desde el otro lado
Si tenemos:
```text
Cliente
   |
   ├── Pedido 1
   ├── Pedido 2
   └── Pedido 3
```
Podemos preguntar:
> ¿Cuántos clientes puede tener un pedido?
La respuesta normalmente es:
```text
1 Pedido → 1 Cliente
```
Por tanto, desde `Pedido` tenemos:
```java
@ManyToOne
private Cliente cliente;
```
Esto es muy importante.
Tenemos:
```text
Cliente                Pedido
   1                     *
   |                     |
   |                     |
   └────── pedidos ──────┘
```
Desde `Cliente`:
```java
@OneToMany
```
Desde `Pedido`:
```java
@ManyToOne
```
---
5. `@ManyToOne` — Muchos a uno
Significa:
> **Muchos elementos están relacionados con un único elemento.**
Ejemplo
Muchos pedidos pertenecen al mismo cliente.
```text
              ┌── Pedido 1
              |
Cliente Juan ─┼── Pedido 2
              |
              └── Pedido 3
```
Tenemos:
```text
Muchos Pedidos → 1 Cliente
```
Por eso:
```java
@ManyToOne
private Cliente cliente;
```
Ejemplo completo
```java
@Entity
public class Pedido {

    @Id
    @GeneratedValue
    private Long id;

    private Double precio;

    @ManyToOne
    private Cliente cliente;
}
```
Podríamos tener:
```text
Pedido 1 → Juan
Pedido 2 → Juan
Pedido 3 → Juan
Pedido 4 → Pedro
```
Por tanto:
```text
Pedido → Cliente
   *        1
```
---
6. `@OneToMany` y `@ManyToOne` suelen ir juntas
Este es uno de los conceptos más importantes de JPA.
Tenemos:
```text
Cliente 1 ───────── * Pedido
```
Desde `Cliente`:
```java
@OneToMany
private List<Pedido> pedidos;
```
Desde `Pedido`:
```java
@ManyToOne
private Cliente cliente;
```
Es la misma relación vista desde dos lados diferentes.
Ejemplo
Cliente
```java
@Entity
public class Cliente {

    @Id
    @GeneratedValue
    private Long id;

    private String nombre;

    @OneToMany(mappedBy = "cliente")
    private List<Pedido> pedidos;
}
```
Pedido
```java
@Entity
public class Pedido {

    @Id
    @GeneratedValue
    private Long id;

    private Double precio;

    @ManyToOne
    private Cliente cliente;
}
```
Observa:
```java
mappedBy = "cliente"
```
Esto significa:
> La relación está controlada por el atributo `cliente` de la entidad `Pedido`.
---
7. ¿Quién tiene la clave foránea?
Este concepto ayuda muchísimo a entender JPA.
Tenemos:
```text
Cliente
---------
id
nombre

        1
        |
        |
        *
Pedido
---------
id
precio
cliente_id
```
La tabla `pedido` tiene:
```text
cliente_id
```
porque muchos pedidos pueden pertenecer a un cliente.
En SQL sería algo parecido a:
```sql
CREATE TABLE cliente (
    id BIGINT PRIMARY KEY,
    nombre VARCHAR(100)
);
```
Y:
```sql
CREATE TABLE pedido (
    id BIGINT PRIMARY KEY,
    precio DECIMAL(10,2),
    cliente_id BIGINT,

    FOREIGN KEY (cliente_id)
        REFERENCES cliente(id)
);
```
🧠 Regla muy útil
En una relación:
```text
Cliente 1 ───── * Pedido
```
normalmente la clave foránea está en el lado `*`.
Es decir:
```text
Pedido
   ↓
cliente_id
```
---
8. `@ManyToMany` — Muchos a muchos
Ahora tenemos una relación diferente.
Ejemplo: alumnos y asignaturas
Un alumno puede estar matriculado en muchas asignaturas.
```text
Alumno
  |
  ├── Java
  ├── SQL
  └── Spring
```
Pero una asignatura también puede tener muchos alumnos.
```text
Java
 |
 ├── Juan
 ├── Pedro
 └── María
```
Por tanto:
```text
Alumno * ───────── * Asignatura
```
Es:
```java
@ManyToMany
```
---
9. Ejemplo de `@ManyToMany`
Alumno
```java
@Entity
public class Alumno {

    @Id
    @GeneratedValue
    private Long id;

    private String nombre;

    @ManyToMany
    private List<Asignatura> asignaturas;
}
```
Asignatura
```java
@Entity
public class Asignatura {

    @Id
    @GeneratedValue
    private Long id;

    private String nombre;
}
```
Visualmente:
```text
Alumno
  *
  |
  |
  *
Asignatura
```
Pero en una base de datos necesitamos una tabla intermedia.
Por ejemplo:
```text
alumno
---------
id
nombre


asignatura
----------
id
nombre


alumno_asignatura
-----------------
alumno_id
asignatura_id
```
La tabla intermedia permite almacenar las relaciones:
```text
alumno_id | asignatura_id
----------|-------------
1         | 1
1         | 2
1         | 3
2         | 1
2         | 2
```
---
10. ¿Cómo saber qué relación utilizar?
Esta es probablemente la parte más importante.
Antes de escribir:
```java
@OneToMany
```
o:
```java
@ManyToOne
```
hazte estas preguntas.
Pregunta 1
> ¿Un elemento de A puede tener solamente un elemento de B?
Si la respuesta es sí:
```text
A 1 ─── 1 B
```
Usamos:
```java
@OneToOne
```
---
Pregunta 2
> ¿Un elemento de A puede tener muchos elementos de B?
Si la respuesta es sí:
```text
A 1 ─── * B
```
Desde A:
```java
@OneToMany
```
---
Pregunta 3
> ¿Muchos elementos de A pertenecen a un único B?
Entonces:
```text
A * ─── 1 B
```
Desde A:
```java
@ManyToOne
```
---
Pregunta 4
> ¿Muchos elementos de A pueden estar relacionados con muchos elementos de B?
Entonces:
```text
A * ─── * B
```
Usamos:
```java
@ManyToMany
```
---
11. Tabla mental para recordar las relaciones
Relación	Pregunta	Ejemplo
`OneToOne`	¿Uno con uno?	Persona → DNI
`OneToMany`	¿Uno tiene muchos?	Cliente → Pedidos
`ManyToOne`	¿Muchos pertenecen a uno?	Pedidos → Cliente
`ManyToMany`	¿Muchos con muchos?	Alumnos ↔ Asignaturas
Una forma sencilla de memorizarlo:
```text
ONE   = 1
MANY  = muchos
```
Por ejemplo:
```text
@OneToMany
```
se lee literalmente:
```text
UNO → MUCHOS
```
Y:
```text
@ManyToOne
```
se lee:
```text
MUCHOS → UNO
```
---
12. Ejemplo completo: restaurante
Vamos a utilizar un ejemplo parecido a un proyecto real.
Tenemos:
```text
Restaurante
    |
    └── Menús
```
Un restaurante puede tener muchos menús.
```text
Restaurante 1 ───── * Menu
```
Restaurante
```java
@Entity
public class Restaurante {

    @Id
    @GeneratedValue
    private Long id;

    private String nombre;

    @OneToMany(mappedBy = "restaurante")
    private List<Menu> menus;
}
```
Menu
```java
@Entity
public class Menu {

    @Id
    @GeneratedValue
    private Long id;

    private String nombre;

    @ManyToOne
    private Restaurante restaurante;
}
```
La base de datos podría terminar teniendo:
```text
restaurante
-----------
id
nombre


menu
----
id
nombre
restaurante_id
```
---
13. Otro ejemplo: usuario y dirección
Un usuario puede tener una única dirección principal.
```text
Usuario 1 ───── 1 Dirección
```
Podríamos utilizar:
```java
@OneToOne
private Direccion direccion;
```
Por ejemplo:
```java
@Entity
public class Usuario {

    @Id
    @GeneratedValue
    private Long id;

    private String nombre;

    @OneToOne
    private Direccion direccion;
}
```
---
14. Ejemplo que NO debemos confundir
Imaginemos:
```text
Cliente
   |
   ├── Producto A
   ├── Producto B
   └── Producto C
```
Podría parecer:
```java
@OneToMany
```
Pero hay que pensar qué significa realmente.
Si un producto puede ser comprado por muchos clientes:
```text
Cliente 1 ───── * Producto
Cliente 2 ───── * Producto
Cliente 3 ───── * Producto
```
Entonces:
```text
Cliente * ───── * Producto
```
sería:
```java
@ManyToMany
```
Sin embargo, en un sistema de compras real normalmente no conviene modelarlo directamente como `ManyToMany`.
Es mejor crear una entidad intermedia:
```text
Cliente
   |
   └── Pedido
          |
          └── LineaPedido
                    |
                    └── Producto
```
Por ejemplo:
```text
Pedido
------
id
cliente_id


LineaPedido
-----------
id
pedido_id
producto_id
cantidad
precio
```
Esto permite guardar información adicional:
```text
Producto
Cantidad
Precio
Descuento
```
La relación real del negocio deja de ser simplemente:
```text
Cliente ↔ Producto
```
y pasa a ser algo más parecido a:
```text
Cliente
   |
   1
   |
   *
Pedido
   |
   1
   |
   *
LineaPedido
   |
   *
   |
   1
Producto
```
Este patrón es muy importante en aplicaciones reales.
---
15. Error frecuente: elegir la relación solamente por cómo se ve
No debemos pensar:
> "Tengo una lista, entonces es `@OneToMany`."
No necesariamente.
Por ejemplo:
```java
private List<Producto> productos;
```
tener una `List` solamente nos dice que tenemos varios productos.
No nos dice qué relación existe en la base de datos.
Tenemos que analizar el negocio.
Ejemplo
```text
Un pedido contiene muchos productos.
```
Pero:
```text
Un producto puede aparecer en muchos pedidos.
```
Por tanto:
```text
Pedido * ───── * Producto
```
Si además necesitamos:
```text
cantidad
precio
descuento
```
probablemente necesitaremos una entidad intermedia como:
```text
LineaPedido
```
---
16. Truco mental para TDAH 🧠
Cuando veas dos entidades, no intentes memorizar inmediatamente la anotación.
Primero dibuja esto:
```text
A ? ───── ? B
```
Y responde:
Paso 1
¿Cuántos B puede tener un A?
```text
1
```
o:
```text
muchos
```
Paso 2
¿Cuántos A puede tener un B?
```text
1
```
o:
```text
muchos
```
Entonces tienes:
```text
1 ─── 1  → OneToOne
1 ─── *  → OneToMany
* ─── 1  → ManyToOne
* ─── *  → ManyToMany
```
---
17. Chuleta rápida
```text
┌─────────────────────────────────────┐
│          RELACIONES JPA             │
├─────────────────────────────────────┤
│                                     │
│  1 ─── 1    @OneToOne               │
│                                     │
│  1 ─── *    @OneToMany              │
│                                     │
│  * ─── 1    @ManyToOne              │
│                                     │
│  * ─── *    @ManyToMany              │
│                                     │
└─────────────────────────────────────┘
```
Ejemplos
```text
Persona 1 ─── 1 DNI
@OneToOne


Cliente 1 ─── * Pedido
@OneToMany


Pedido * ─── 1 Cliente
@ManyToOne


Alumno * ─── * Asignatura
@ManyToMany
```
---
18. Lo más importante que debes recordar
No memorices solamente:
```java
@OneToOne
@OneToMany
@ManyToOne
@ManyToMany
```
Memoriza primero estas cuatro figuras:
```text
1 ─── 1
1 ─── *
* ─── 1
* ─── *
```
Después tradúcelas:
```text
1 ─── 1  → OneToOne
1 ─── *  → OneToMany
* ─── 1  → ManyToOne
* ─── *  → ManyToMany
```
Y finalmente piensa en un ejemplo real:
```text
Persona → DNI
Cliente → Pedidos
Pedido → Cliente
Alumno → Asignaturas
```
> **Regla de oro:** primero entiende la relación entre los objetos y después escribe la anotación JPA.