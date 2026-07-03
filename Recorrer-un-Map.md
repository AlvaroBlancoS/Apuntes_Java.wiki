Esta guía explica las formas más comunes de recorrer un `Map` en Java y
el caso especial en el que el valor del mapa es una lista
(`Map<String, List<Person>>`).

------------------------------------------------------------------------

# 1. Recorrer un `Map` con `entrySet()` (Recomendado)

Cuando necesitas acceder tanto a la **clave** como al **valor**, la
forma más eficiente es utilizar `entrySet()`.

``` java
Map<String, Integer> edades = new HashMap<>();

edades.put("Ana", 25);
edades.put("Luis", 30);
edades.put("María", 28);

for (Map.Entry<String, Integer> entry : edades.entrySet()) {
    System.out.println("Clave: " + entry.getKey());
    System.out.println("Valor: " + entry.getValue());
}
```

## Ventajas

-   Acceso directo a la clave y al valor.
-   Es la opción recomendada.
-   Evita búsquedas adicionales dentro del mapa.

------------------------------------------------------------------------

# 2. Recorrer un `Map` con `forEach()` (Java 8+)

``` java
edades.forEach((clave, valor) -> {
    System.out.println("Clave: " + clave);
    System.out.println("Valor: " + valor);
});
```

O de forma abreviada:

``` java
edades.forEach((clave, valor) ->
    System.out.println(clave + " -> " + valor)
);
```

## Ventajas

-   Código más conciso.
-   Muy legible.
-   Ideal cuando no necesitas lógica compleja.

------------------------------------------------------------------------

# 3. Solo las claves

``` java
for (String clave : edades.keySet()) {
    System.out.println(clave);
}
```

------------------------------------------------------------------------

# 4. Solo los valores

``` java
for (Integer valor : edades.values()) {
    System.out.println(valor);
}
```

------------------------------------------------------------------------

# 5. Con `Iterator`

Útil cuando necesitas eliminar elementos durante el recorrido.

``` java
Iterator<Map.Entry<String, Integer>> it = edades.entrySet().iterator();

while (it.hasNext()) {
    Map.Entry<String, Integer> entry = it.next();

    System.out.println(entry.getKey() + " -> " + entry.getValue());

    // it.remove();
}
```

------------------------------------------------------------------------

# ¿Qué opción elegir?

  Necesidad            Opción
  -------------------- --------------
  Clave y valor        `entrySet()`
  Código moderno       `forEach()`
  Solo claves          `keySet()`
  Solo valores         `values()`
  Eliminar elementos   `Iterator`

------------------------------------------------------------------------

# Recorrer un `Map<String, List<Person>>`

Cuando el valor del mapa es una lista, el recorrido tiene **dos
niveles**:

1.  Recorrer el `Map`.
2.  Recorrer la lista asociada a cada clave.

## Ejemplo

``` java
Map<String, List<Person>> personasPorCiudad = new HashMap<>();
```

## Opción 1: `for-each`

``` java
for (Map.Entry<String, List<Person>> entry : personasPorCiudad.entrySet()) {

    String ciudad = entry.getKey();
    List<Person> personas = entry.getValue();

    System.out.println("Ciudad: " + ciudad);

    for (Person persona : personas) {
        System.out.println(persona.getNombre());
    }
}
```

### Explicación

-   `entry.getKey()` devuelve la ciudad.
-   `entry.getValue()` devuelve la lista de personas.
-   Después se recorre la lista normalmente.

## Opción 2: `forEach()`

``` java
personasPorCiudad.forEach((ciudad, personas) -> {

    System.out.println("Ciudad: " + ciudad);

    personas.forEach(persona ->
        System.out.println(persona.getNombre())
    );
});
```

## Opción 3: Si necesitas el índice

``` java
for (Map.Entry<String, List<Person>> entry : personasPorCiudad.entrySet()) {

    List<Person> personas = entry.getValue();

    for (int i = 0; i < personas.size(); i++) {
        Person persona = personas.get(i);
        System.out.println(i + ": " + persona.getNombre());
    }
}
```

## Ejemplo completo

``` java
Map<String, List<Person>> personasPorCiudad = new HashMap<>();

personasPorCiudad.put("Madrid",
    List.of(new Person("Ana"), new Person("Luis")));

personasPorCiudad.put("Barcelona",
    List.of(new Person("María"), new Person("Carlos")));

for (Map.Entry<String, List<Person>> entry : personasPorCiudad.entrySet()) {

    System.out.println("Ciudad: " + entry.getKey());

    for (Person persona : entry.getValue()) {
        System.out.println("- " + persona.getNombre());
    }
}
```

Salida:

``` text
Ciudad: Madrid
- Ana
- Luis

Ciudad: Barcelona
- María
- Carlos
```

------------------------------------------------------------------------

# Resumen

## Valor simple

``` java
for (Map.Entry<String, Integer> entry : mapa.entrySet()) {
    String clave = entry.getKey();
    Integer valor = entry.getValue();
}
```

## Valor tipo lista

``` java
for (Map.Entry<String, List<Person>> entry : mapa.entrySet()) {

    for (Person persona : entry.getValue()) {
        // Procesar persona
    }
}
```

------------------------------------------------------------------------

# Buenas prácticas

-   ✅ Usa `entrySet()` cuando necesites la clave y el valor.
-   ✅ Usa `forEach()` para un estilo más moderno.
-   ✅ Evita `map.get(clave)` dentro de un recorrido por `keySet()`.
-   ✅ Si el valor es una colección, primero recorre el `Map` y después
    la colección.
-   ✅ Usa `Iterator` cuando necesites modificar el mapa durante la
    iteración.
