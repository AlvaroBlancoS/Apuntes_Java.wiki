# Almacenamiento temporal con `Map` en Java

## Introducción

Un `Map` permite almacenar información en memoria asociando una
**clave** con un **valor**. Es una de las estructuras más utilizadas
para guardar datos temporalmente durante la ejecución de una aplicación.

> **Importante:** Un `Map` almacena los datos en memoria (RAM). Cuando
> la aplicación finaliza, su contenido se pierde, salvo que se persista
> en una base de datos o archivo.

------------------------------------------------------------------------

# ¿Cuándo utilizar un `Map`?

Utiliza un `Map` cuando necesites:

-   Buscar un dato rápidamente mediante una clave.
-   Evitar recorrer una lista completa para localizar un elemento.
-   Mantener información temporal durante un proceso.
-   Implementar una caché sencilla.
-   Agrupar datos por una clave.

------------------------------------------------------------------------

# Crear un `Map`

``` java
Map<String, Person> empleados = new HashMap<>();
```

Agregar elementos:

``` java
empleados.put("EMP001", new Person("Juan"));
empleados.put("EMP002", new Person("Ana"));
```

Obtener un elemento:

``` java
Person empleado = empleados.get("EMP001");
```

Comprobar si existe:

``` java
if (empleados.containsKey("EMP001")) {
    System.out.println("Existe");
}
```

Eliminar:

``` java
empleados.remove("EMP002");
```

Vaciar:

``` java
empleados.clear();
```

------------------------------------------------------------------------

# Ejemplo: Caché temporal

``` java
Map<Long, Person> cache = new HashMap<>();

cache.put(person.getId(), person);

Person p = cache.get(id);

if (p == null) {
    // Consultar base de datos
}
```

Mientras la aplicación esté ejecutándose, el `Map` actúa como una caché
en memoria.

------------------------------------------------------------------------

# Ejemplo: Agrupar información

``` java
Map<String, List<Person>> personasPorDepartamento = new HashMap<>();

personasPorDepartamento
    .computeIfAbsent("IT", k -> new ArrayList<>())
    .add(new Person("Juan"));

personasPorDepartamento
    .computeIfAbsent("IT", k -> new ArrayList<>())
    .add(new Person("Ana"));
```

Resultado:

``` text
IT
 ├── Juan
 └── Ana
```

`computeIfAbsent()` crea automáticamente la lista si la clave no existe
y reutiliza la existente en caso contrario.

------------------------------------------------------------------------

# Ejemplo: Procesar un archivo

``` java
Map<Integer, Person> personas = new HashMap<>();

while (...) {
    Person person = leerLinea();
    personas.put(person.getId(), person);
}
```

Al finalizar el proceso, el `Map` contiene toda la información cargada
para seguir procesándola.

------------------------------------------------------------------------

# Ciclo de vida

Los datos almacenados en un `Map`:

-   Permanecen disponibles mientras exista la instancia del mapa.
-   Se eliminan al destruir el objeto o finalizar la aplicación.
-   No sustituyen una base de datos.

------------------------------------------------------------------------

# Buenas prácticas

-   Usa claves únicas y significativas.
-   Elige el tipo de `Map` adecuado (`HashMap`, `LinkedHashMap`,
    `TreeMap`) según tus necesidades.
-   Utiliza `computeIfAbsent()` para inicializar colecciones asociadas a
    una clave.
-   Elimina datos que ya no necesites para liberar memoria.

------------------------------------------------------------------------

# Resumen

Un `Map` es una estructura ideal para almacenar datos temporalmente en
memoria cuando necesitas acceder a ellos rápidamente mediante una clave.
Es una herramienta fundamental para implementar cachés, agrupaciones de
datos y procesamiento intermedio antes de persistir la información.
