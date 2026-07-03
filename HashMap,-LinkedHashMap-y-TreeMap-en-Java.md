## Introducción

`HashMap`, `LinkedHashMap` y `TreeMap` son las implementaciones más
utilizadas de la interfaz `Map`. Todas almacenan pares **clave →
valor**, pero difieren en cómo almacenan los datos, el orden de
iteración y el rendimiento.

------------------------------------------------------------------------

# Comparativa rápida

  Característica                HashMap         LinkedHashMap   TreeMap
  ----------------------------- --------------- --------------- ----------
  Orden de inserción            ❌              ✅              ❌
  Orden natural de las claves   ❌              ❌              ✅
  Rendimiento promedio          Muy alto O(1)   Alto O(1)       O(log n)
  Claves `null`                 1 permitida     1 permitida     No
  Valores `null`                Sí              Sí              Sí

------------------------------------------------------------------------

# HashMap

Es la implementación más utilizada. No garantiza ningún orden.

``` java
Map<String,Integer> edades = new HashMap<>();

edades.put("Luis",30);
edades.put("Ana",25);
edades.put("Carlos",40);

System.out.println(edades);
```

El orden puede cambiar entre ejecuciones.

## Cuándo usarlo

-   Búsquedas rápidas.
-   Cachés.
-   Datos temporales.
-   Cuando el orden no importa.

------------------------------------------------------------------------

# LinkedHashMap

Mantiene el orden en que se insertan los elementos.

``` java
Map<String,Integer> edades = new LinkedHashMap<>();

edades.put("Luis",30);
edades.put("Ana",25);
edades.put("Carlos",40);
```

Recorrer el mapa devolverá:

``` text
Luis
Ana
Carlos
```

## Cuándo usarlo

-   Mostrar datos al usuario.
-   Exportar información.
-   Mantener el orden de carga.

También puede configurarse para mantener el orden por acceso, útil para
implementar cachés LRU.

------------------------------------------------------------------------

# TreeMap

Ordena automáticamente las claves.

``` java
Map<String,Integer> edades = new TreeMap<>();

edades.put("Luis",30);
edades.put("Ana",25);
edades.put("Carlos",40);
```

Resultado:

``` text
Ana
Carlos
Luis
```

También funciona con números:

``` java
Map<Integer,String> empleados = new TreeMap<>();
empleados.put(10,"Ana");
empleados.put(3,"Luis");
empleados.put(7,"Carlos");
```

Recorrido:

``` text
3
7
10
```

## Cuándo usarlo

-   Informes ordenados.
-   Rankings.
-   Rangos de datos.
-   Cuando necesites métodos como `firstKey()`, `lastKey()`,
    `higherKey()` o `lowerKey()`.

------------------------------------------------------------------------

# Rendimiento

-   **HashMap**: inserción, búsqueda y eliminación O(1) promedio.
-   **LinkedHashMap**: prácticamente igual que `HashMap`, con un pequeño
    coste por mantener el orden.
-   **TreeMap**: O(log n) porque internamente utiliza un árbol
    balanceado.

------------------------------------------------------------------------

# ¿Cuál elegir?

  Necesidad                     Implementación
  ----------------------------- -----------------
  Máximo rendimiento            `HashMap`
  Mantener orden de inserción   `LinkedHashMap`
  Mantener claves ordenadas     `TreeMap`

------------------------------------------------------------------------

# Buenas prácticas

-   Usa `HashMap` por defecto si no necesitas un orden específico.
-   Usa `LinkedHashMap` cuando el orden de inserción sea importante.
-   Usa `TreeMap` únicamente cuando realmente necesites las claves
    ordenadas.
-   Evita usar `TreeMap` solo para ordenar resultados al final;
    normalmente es más eficiente ordenar una colección cuando sea
    necesario.

------------------------------------------------------------------------

# Resumen

-   **HashMap**: rápido, sin orden.
-   **LinkedHashMap**: rápido y conserva el orden de inserción.
-   **TreeMap**: mantiene las claves ordenadas automáticamente con un
    coste de rendimiento mayor.

En la mayoría de las aplicaciones empresariales, `HashMap` es la primera
elección. Recurre a `LinkedHashMap` o `TreeMap` solo cuando sus
características específicas aporten valor.
