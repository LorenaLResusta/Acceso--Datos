---
title: "Repaso de Java"
weight: 5
bookToc: true
---

# Repaso de Java: lo mínimo que necesitas

Este módulo da por sabido el Java básico de **Programación** de 1.º. Si hace tiempo que no lo usas, o vienes de otro ciclo, repasa esta página antes de la UD01: son los conceptos que aparecen en casi todas las prácticas. Cada bloque termina con una pregunta de comprobación; si la contestas sin dudar, sigue adelante.

> [!TIP]
> Copia los ejemplos en un fichero `Repaso.java` y ejecútalos con `java Repaso.java` (Java 21 compila y ejecuta el fichero de una vez). Es la forma más rápida de probar algo.

## 1. Clases, objetos y `record`

Una **clase** es el molde; un **objeto** es una pieza hecha con ese molde. Tiene **atributos** (datos) y **métodos** (acciones).

```java
class Socio {
    private final String nombre;
    private int puntos;

    Socio(String nombre) { this.nombre = nombre; }

    String getNombre() { return nombre; }
    void sumar(int p)  { puntos += p; }
}

// Desde Java 16: un «record» es una clase inmutable de solo datos
record Juego(int id, String titulo) { }

Socio s = new Socio("Ana");
s.sumar(10);
Juego j = new Juego(1, "Catan");
System.out.println(j.titulo());   // los records generan titulo(), equals(), toString()…
```

En este módulo cada fila de una tabla, cada elemento de un XML y cada documento de MongoDB acaba siendo un objeto como estos. Los **atributos privados con getters y setters** son la base de un {{< g "javabean" >}}.

**Comprueba:** ¿qué diferencia hay entre `new Socio("Ana")` y la clase `Socio`?

## 2. Interfaces y herencia

Una **interfaz** dice *qué* se puede hacer sin decir *cómo*. Varias clases la implementan y el resto del programa solo conoce la interfaz.

```java
interface Almacen {
    void guardar(Juego j);
    java.util.List<Juego> todos();
}

class AlmacenEnMemoria implements Almacen {
    private final java.util.List<Juego> datos = new java.util.ArrayList<>();
    public void guardar(Juego j) { datos.add(j); }
    public java.util.List<Juego> todos() { return datos; }
}
```

Es la idea del proyecto de la ludoteca: el programa habla con `Almacen` y tú cambias la implementación (ficheros, JDBC, JPA, MongoDB) sin tocar el resto. Lo verás formalizado en el patrón {{< g "dao" >}}.

**Comprueba:** ¿por qué declarar `Almacen a = new AlmacenEnMemoria();` y no `AlmacenEnMemoria a = …`?

## 3. Colecciones y genéricos

| Necesito… | Usa | Ejemplo |
|---|---|---|
| Una lista ordenada | `List<T>` (`ArrayList`) | `List<Juego> juegos = new ArrayList<>();` |
| Elementos sin repetir | `Set<T>` (`HashSet`) | `Set<String> etiquetas = new HashSet<>();` |
| Buscar por clave | `Map<K,V>` (`HashMap`) | `Map<Integer,Juego> porId = new HashMap<>();` |

Los **genéricos** (`<Juego>`) indican qué tipo guarda la colección y evitan conversiones y errores.

```java
List<Juego> juegos = List.of(new Juego(1, "Catan"), new Juego(2, "Dixit"));
for (Juego j : juegos) {
    System.out.println(j.id() + " · " + j.titulo());
}
Map<Integer, Juego> porId = new HashMap<>();
juegos.forEach(j -> porId.put(j.id(), j));
System.out.println(porId.get(2));
```

**Comprueba:** ¿qué devuelve `porId.get(99)` si no existe esa clave?

## 4. Lambdas y *streams*

Una **lambda** es una función corta sin nombre (`j -> j.id()`). Un **stream** encadena operaciones sobre una colección: filtrar, transformar, recoger.

```java
List<String> titulos = juegos.stream()
        .filter(j -> j.id() > 1)
        .map(Juego::titulo)
        .toList();
```

Las usarás para recorrer resultados, para ordenar y, en MongoDB y JPA, para tratar listas de documentos o entidades.

**Comprueba:** ¿qué contiene `titulos` con la lista de arriba?

## 5. Excepciones y `try-with-resources`

Cuando algo falla (no existe el fichero, se cae la conexión) Java lanza una **excepción**. Las **comprobadas** (`IOException`, `SQLException`) obligan a capturarlas o declararlas con `throws`.

```java
try (var in = java.nio.file.Files.newBufferedReader(java.nio.file.Path.of("socios.csv"))) {
    System.out.println(in.readLine());
} catch (java.io.IOException e) {
    System.err.println("No se pudo leer: " + e.getMessage());
}
```

El recurso declarado entre paréntesis se cierra solo al salir ({{< g "trywith" >}}). Es **obligatorio** en este módulo para ficheros, conexiones y sentencias.

**Comprueba:** ¿qué pasa con el fichero si `readLine()` lanza una excepción?

## 6. Tipos de datos que cambian de sitio

| Java | Texto en un fichero | SQL |
|---|---|---|
| `int` / `long` | `42` | `INTEGER` / `BIGINT` |
| `double` / `BigDecimal` | `19.95` | `NUMERIC(8,2)` |
| `String` | `"Catan"` | `VARCHAR` |
| `boolean` | `true` | `BOOLEAN` |
| `LocalDate` | `2026-12-18` | `DATE` |

Para dinero usa siempre `BigDecimal`, nunca `double`. Para fechas, `java.time` (`LocalDate`, `LocalDateTime`), nunca `Date`.

## 7. Maven en un minuto

**Maven** descarga las bibliotecas que declaras en el `pom.xml` y construye el proyecto. Lo único que necesitas al principio:

```bash
mvn compile          # compila
mvn test             # compila y ejecuta las pruebas
mvn package          # genera el .jar en target/
mvn dependency:tree  # qué bibliotecas se han descargado
```

La estructura es fija: el código va en `src/main/java` y las pruebas en `src/test/java`. Más detalle en [Entorno de trabajo](../entorno/).

## ¿Te falta algo?

- **Orientación a objetos y colecciones**: repasa los apartados 1 a 3.
- **SQL**: los apuntes de [Bases de datos](https://lorenalresusta.github.io/BBDD/) están en la misma red.
- **Git**: [Git desde cero](https://lorenalresusta.github.io/Git/).
- El **glosario** del módulo tiene una burbuja para cada término nuevo: [ver glosario](../glosario/).
