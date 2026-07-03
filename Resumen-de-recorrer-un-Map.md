Esta guía muestra las formas más comunes de recorrer un `Map` en Java,
incluyendo el caso en el que los valores del mapa son listas
(`Map<String, List<Person>>`).

## 1. `entrySet()` (Recomendado)

``` java
Map<String, Integer> edades = new HashMap<>();

for (Map.Entry<String, Integer> entry : edades.entrySet()) {
    System.out.println(entry.getKey());
    System.out.println(entry.getValue());
}
```

## 2. `forEach()` (Java 8+)

``` java
edades.forEach((clave, valor) -> {
    System.out.println(clave + " -> " + valor);
});
```

## 3. Solo claves

``` java
for (String clave : edades.keySet()) {
    System.out.println(clave);
}
```

## 4. Solo valores

``` java
for (Integer valor : edades.values()) {
    System.out.println(valor);
}
```

## 5. `Iterator`

``` java
Iterator<Map.Entry<String, Integer>> it = edades.entrySet().iterator();

while (it.hasNext()) {
    Map.Entry<String, Integer> entry = it.next();
    System.out.println(entry.getKey() + " -> " + entry.getValue());
}
```

## `Map<String, List<Person>>`

``` java
for (Map.Entry<String, List<Person>> entry : personasPorCiudad.entrySet()) {
    String ciudad = entry.getKey();

    for (Person persona : entry.getValue()) {
        System.out.println(persona.getNombre());
    }
}
```

### Con `forEach`

``` java
personasPorCiudad.forEach((ciudad, personas) -> {
    personas.forEach(persona -> System.out.println(persona.getNombre()));
});
```

## Buenas prácticas

-   Usa `entrySet()` cuando necesites clave y valor.
-   Usa `forEach()` para un estilo más moderno.
-   Evita `map.get(clave)` dentro de un recorrido por `keySet()`.
-   Si el valor es una colección, primero recorre el `Map` y luego la
    colección.
-   Usa `Iterator` cuando necesites eliminar elementos durante la
    iteración.
