## Introducción

Un `ArrayList` es una colección ordenada que permite almacenar elementos dinámicamente. Existen varias formas de recorrer sus elementos dependiendo de la necesidad del programa.

Para los ejemplos utilizaremos el siguiente `ArrayList`:

```java
import java.util.ArrayList;

ArrayList<String> nombres = new ArrayList<>();

nombres.add("Ana");
nombres.add("Luis");
nombres.add("Carlos");
nombres.add("María");
```

---

# 1. Recorrer con `for`

Es la forma clásica de recorrer un `ArrayList` utilizando un índice.

```java
for (int i = 0; i < nombres.size(); i++) {
    System.out.println(nombres.get(i));
}
```

## ¿Cómo funciona?

- `i` comienza en `0`.
- `size()` devuelve el número de elementos del `ArrayList`.
- `get(i)` obtiene el elemento situado en la posición `i`.
- Después de cada iteración, `i` aumenta en uno.

Visualmente:

| Índice | Valor |
|---------|-------|
| 0 | Ana |
| 1 | Luis |
| 2 | Carlos |
| 3 | María |

Salida:

```text
Ana
Luis
Carlos
María
```

### Ventajas

- Permite conocer el índice.
- Permite recorrer hacia delante o hacia atrás.
- Permite acceder a posiciones concretas.

### Desventajas

- Es más verboso que otras opciones.

---

# 2. Recorrer con `foreach` (Enhanced For)

Disponible desde **Java 5**.

```java
for (String nombre : nombres) {
    System.out.println(nombre);
}
```

## ¿Cómo funciona?

En cada iteración, la variable `nombre` recibe automáticamente el siguiente elemento del `ArrayList`.

Es como si Java hiciera internamente:

```text
nombre = "Ana"
nombre = "Luis"
nombre = "Carlos"
nombre = "María"
```

Salida:

```text
Ana
Luis
Carlos
María
```

### Ventajas

- Código limpio y fácil de leer.
- No necesitas controlar índices.

### Desventajas

- No tienes acceso al índice.
- No es recomendable modificar la colección mientras se recorre.

---

# 3. Recorrer con `while`

Con `while` el índice debe controlarse manualmente.

```java
int i = 0;

while (i < nombres.size()) {
    System.out.println(nombres.get(i));
    i++;
}
```

## Funcionamiento

```
i = 0 → Ana
i = 1 → Luis
i = 2 → Carlos
i = 3 → María
```

Cuando:

```text
i = 4
```

La condición

```java
i < nombres.size()
```

ya no se cumple y el bucle finaliza.

Salida:

```text
Ana
Luis
Carlos
María
```

### Ventajas

- Muy flexible.
- Útil cuando el recorrido depende de condiciones.

### Desventajas

- Debes controlar el índice manualmente.
- Es fácil provocar bucles infinitos si olvidas incrementar el contador.

---

# 4. Recorrer con `do-while`

El bloque de código se ejecuta al menos una vez.

```java
int i = 0;

do {
    System.out.println(nombres.get(i));
    i++;
} while (i < nombres.size());
```

Salida:

```text
Ana
Luis
Carlos
María
```

## Diferencia con `while`

`while` comprueba la condición antes de ejecutar.

`do-while` ejecuta primero el bloque y después comprueba la condición.

---

# 5. Recorrer con `forEach()` (Java 8+)

Desde **Java 8**, todas las colecciones implementan el método `forEach()`.

```java
nombres.forEach(nombre -> {
    System.out.println(nombre);
});
```

Salida:

```text
Ana
Luis
Carlos
María
```

## ¿Qué es una lambda?

La expresión:

```java
nombre -> {
    System.out.println(nombre);
}
```

es una **expresión lambda**.

Es equivalente al siguiente código:

```java
for (String nombre : nombres) {
    System.out.println(nombre);
}
```

---

# 6. Lambda simplificada

Cuando solamente existe una instrucción, pueden eliminarse las llaves.

```java
nombres.forEach(nombre -> System.out.println(nombre));
```

Es exactamente igual al ejemplo anterior.

---

# 7. Referencia a método

Cuando únicamente se llama a un método utilizando el elemento recibido, puede utilizarse una referencia a método.

```java
nombres.forEach(System.out::println);
```

Es equivalente a:

```java
nombres.forEach(nombre -> System.out.println(nombre));
```

Esta sintaxis es una de las más utilizadas en Java moderno.

---

# 8. `forEach()` con varias instrucciones

Las expresiones lambda pueden contener varias líneas.

```java
nombres.forEach(nombre -> {
    System.out.println("Nombre: " + nombre);
    System.out.println("Longitud: " + nombre.length());
});
```

Salida:

```text
Nombre: Ana
Longitud: 3
Nombre: Luis
Longitud: 4
Nombre: Carlos
Longitud: 6
Nombre: María
Longitud: 5
```

---

# Comparativa

| Forma | Disponible desde | Usa índice | Fácil de leer | Cuándo utilizar |
|--------|------------------|------------|----------------|-----------------|
| `for` | Java 1 | Sí | ⭐⭐⭐ | Cuando necesitas el índice o recorrer hacia atrás. |
| `foreach` | Java 5 | No | ⭐⭐⭐⭐⭐ | Cuando solo quieres recorrer los elementos. |
| `while` | Java 1 | Sí | ⭐⭐ | Cuando el recorrido depende de una condición. |
| `do-while` | Java 1 | Sí | ⭐⭐ | Cuando el bloque debe ejecutarse al menos una vez. |
| `forEach()` | Java 8 | No | ⭐⭐⭐⭐⭐ | Cuando trabajas con lambdas o referencias a métodos. |

---

# `foreach` vs `forEach()`

Es habitual confundir ambos conceptos, pero no son lo mismo.

## `foreach`

Es una estructura propia del lenguaje Java.

```java
for (String nombre : nombres) {
    System.out.println(nombre);
}
```

No es un método.

---

## `forEach()`

Es un método definido en la interfaz `Iterable`.

```java
nombres.forEach(nombre -> System.out.println(nombre));
```

Recibe como parámetro una función (normalmente una lambda).

También puede utilizar referencias a métodos.

```java
nombres.forEach(System.out::println);
```

---

# ¿Cuál debería utilizar?

- **`for`** cuando necesites conocer el índice o modificar elementos mediante su posición.
- **`foreach`** cuando únicamente quieras recorrer todos los elementos de forma sencilla.
- **`while`** cuando el recorrido dependa de una condición específica.
- **`do-while`** cuando el bloque deba ejecutarse al menos una vez.
- **`forEach()`** cuando trabajes con Java moderno, expresiones lambda o referencias a métodos.

En aplicaciones Java actuales, las opciones más utilizadas son:

- `foreach` para recorridos sencillos.
- `forEach()` cuando se emplean características funcionales introducidas en Java 8.
- `for` cuando es necesario trabajar con índices.