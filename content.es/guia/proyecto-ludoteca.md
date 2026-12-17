---
title: "Proyecto: Ludoteca Turia"
weight: 5
bookToc: true
---

# Proyecto transversal: la Ludoteca Turia

La **Ludoteca Turia** es una asociación (ficticia) de un barrio de València que presta juegos de mesa a sus socios. Hasta ahora lo apuntaban todo en una libreta. Tu trabajo, a lo largo del curso, es hacerles una aplicación de consola en Java que gestione **socios, juegos y préstamos**. La gracia es que **la aplicación no cambia, pero el almacén sí**: cada unidad guarda los mismos datos de una manera distinta.

## El modelo

```mermaid
classDiagram
    class Socio {
      int id
      String nombre
      String email
      LocalDate alta
    }
    class Juego {
      int id
      String titulo
      int jugadoresMin
      int jugadoresMax
      int edadMinima
      List~String~ categorias
    }
    class Prestamo {
      int id
      LocalDate fechaSalida
      LocalDate fechaDevolucion
    }
    Socio "1" --> "*" Prestamo : pide
    Juego "1" --> "*" Prestamo : se presta en
```

Reglas del negocio:

- Un socio puede tener **como máximo 3 préstamos abiertos** (sin fecha de devolución).
- Un juego solo puede estar prestado **a un socio a la vez**.
- Un préstamo dura **15 días**; si se pasa, el socio no puede pedir más hasta devolverlo.

## La aplicación

Un menú de consola con estas opciones, que no cambian en todo el curso:

1. Alta, baja y listado de socios.
2. Alta, baja y búsqueda de juegos (por título, por número de jugadores, por categoría).
3. Prestar un juego y registrar su devolución.
4. Informe: préstamos vencidos y los cinco juegos más prestados.
5. Exportar e importar el catálogo.

## Un almacén por unidad

| Unidad | Almacén | Lo nuevo |
|---|---|---|
| UD01 | `socios.csv`, `juegos.xml`, `prestamos.json` | leer y escribir ficheros; exportar el catálogo a HTML con XSLT |
| UD02 | H2 y PostgreSQL con JDBC | tablas, `PreparedStatement`, préstamo en una transacción |
| UD03 | PostgreSQL con JPA/Hibernate | entidades `@Entity`, relaciones y consultas JPQL |
| UD04 | ObjectDB y tipos compuestos de PostgreSQL | categorías como array, dirección del socio como objeto |
| UD05 | MongoDB (y BaseX para el catálogo en XML) | cada juego es un documento con sus préstamos dentro |
| UD06 | **todos**, detrás de una interfaz `LudotecaRepositorio` | se elige el almacén en un fichero de configuración, sin recompilar |

```mermaid
flowchart LR
    App[Menú de consola] --> I{{LudotecaRepositorio}}
    I --> F[Ficheros]
    I --> J[JDBC]
    I --> P[JPA]
    I --> O[ObjectDB]
    I --> M[MongoDB]
```

## Entregas

Cada tarea del proyecto se entrega en la carpeta `ludoteca/` de tu repositorio con una etiqueta de Git (`ud01`, `ud02`…). La de la UD06 incluye las pruebas automáticas de todas las implementaciones y un `README.md` que explique cómo cambiar de almacén.
