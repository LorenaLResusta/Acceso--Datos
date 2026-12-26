---
title: "Acceso a datos"
weight: 1
bookToc: true
---

# Acceso a datos

Apuntes y prácticas del módulo **0486 · Acceso a datos**, de **2.º del ciclo de grado superior de Desarrollo de Aplicaciones Multiplataforma (DAM)**. Currículo del [Real Decreto 450/2010](https://www.boe.es/eli/es/rd/2010/04/16/450), con el módulo redactado de nuevo por el [Real Decreto 405/2023](https://www.boe.es/eli/es/rd/2023/05/29/405) (80 h mínimas, 9 ECTS); en la Comunitat Valenciana tiene **120 horas**. Curso **2026/27**.

Casi todas las aplicaciones guardan algo: una lista de tareas, las partidas de un juego, los pedidos de una tienda. En este módulo aprendes **todas las formas de guardar y recuperar datos desde un programa Java**: en **ficheros** (texto, binarios, CSV, XML y JSON), en **bases de datos relacionales** con JDBC, a través de un **ORM** como Hibernate, en **bases de datos de objetos**, en **bases de datos documentales** como MongoDB y, al final, a **empaquetar todo eso en componentes** reutilizables que cualquier aplicación puede usar sin saber dónde viven los datos.

| Característica | Valor |
|---|---|
| **Duración** | **120 horas** · ≈ 39 h de teoría y 81 h de prácticas |
| **Resultados de aprendizaje** | 6 (RA1 a RA6). Consulta la [guía](/guia/ra-ce/) |
| **Curso** | 2.º DAM |
| **Lenguaje y herramientas** | Java 21 · Maven · IntelliJ IDEA o VS Code · JUnit 5 · Docker para los servidores |
| **Gestores** | H2 y SQLite (embebidos) · PostgreSQL y MariaDB (servidor) · ObjectDB · BaseX · MongoDB |
| **Proyecto común** | [La Ludoteca Turia](/guia/proyecto-ludoteca/), una aplicación de préstamo de juegos de mesa que cambia de almacén unidad a unidad |

> [!NOTE]
> Este módulo se apoya en dos de 1.º: **Bases de datos** (SQL, modelo relacional) y **Programación** (Java y orientación a objetos). Si tienes que repasar Java, empieza por el [Repaso de Java](/guia/repaso-java/); si es SQL, los apuntes de [Bases de datos](https://lorenalresusta.github.io/BBDD/) están en la misma red. El [portal de FP](https://lorenalresusta.github.io/FP/) reúne todas las asignaturas.

## El hilo del módulo

```mermaid
flowchart LR
    A[Ficheros<br/>texto, binarios,<br/>XML y JSON · UD01] --> B[Conectores<br/>JDBC, consultas<br/>y transacciones · UD02]
    B --> C[ORM<br/>JPA e Hibernate<br/>entidades y JPQL · UD03]
    C --> D[Bases de datos<br/>de objetos<br/>OR y OO · UD04]
    D --> E[Bases de datos<br/>documentales<br/>XML y MongoDB · UD05]
    E --> F[Componentes<br/>DAO, repositorios<br/>y bibliotecas · UD06]
```

## Unidades didácticas

<div class="sad-cards">
  <div class="sad-card"><span class="sad-card-ra">RA1 · 22 h</span><h3>UD01 · Ficheros</h3><p>Rutas y directorios con java.nio, flujos de texto y binarios, acceso secuencial y aleatorio, serialización, CSV, XML con DOM, SAX, StAX y JAXB, XPath, XSLT y JSON.</p><div class="sad-card-links"><a href="ud01-ficheros/ud01-teoria/">Teoría</a> · <a href="ud01-ficheros/ud01-practicas/">Prácticas</a> · <a href="ud01-ficheros/ud01-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA2 · 24 h</span><h3>UD02 · Conectores: JDBC</h3><p>Qué es un conector, gestores embebidos y de servidor, conexión, DDL, consultas, PreparedStatement, ResultSet, transacciones, procedimientos almacenados y pool de conexiones.</p><div class="sad-card-links"><a href="ud02-conectores/ud02-teoria/">Teoría</a> · <a href="ud02-conectores/ud02-practicas/">Prácticas</a> · <a href="ud02-conectores/ud02-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA3 · 22 h</span><h3>UD03 · Mapeo objeto-relacional</h3><p>El desajuste objeto-relacional, JPA e Hibernate, entidades y anotaciones, relaciones, ciclo de vida, EntityManager, JPQL, consultas nativas y transacciones.</p><div class="sad-card-links"><a href="ud03-orm/ud03-teoria/">Teoría</a> · <a href="ud03-orm/ud03-practicas/">Prácticas</a> · <a href="ud03-orm/ud03-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA4 · 14 h</span><h3>UD04 · Bases de datos de objetos</h3><p>Bases objeto-relacionales (tipos compuestos, arrays y herencia en PostgreSQL) y orientadas a objetos (ObjectDB): objetos simples y estructurados, consultas y transacciones.</p><div class="sad-card-links"><a href="ud04-bd-objetos/ud04-teoria/">Teoría</a> · <a href="ud04-bd-objetos/ud04-practicas/">Prácticas</a> · <a href="ud04-bd-objetos/ud04-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA5 · 18 h</span><h3>UD05 · Bases de datos documentales</h3><p>NoSQL y documentos, bases nativas XML con BaseX y XQuery, MongoDB con el driver de Java: colecciones, CRUD, filtros, agregaciones e índices.</p><div class="sad-card-links"><a href="ud05-bd-documentales/ud05-teoria/">Teoría</a> · <a href="ud05-bd-documentales/ud05-practicas/">Prácticas</a> · <a href="ud05-bd-documentales/ud05-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA6 · 20 h</span><h3>UD06 · Componentes de acceso a datos</h3><p>Qué es un componente, JavaBeans, patrón DAO y repositorio, interfaces e inyección de dependencias, empaquetado con Maven, pruebas con JUnit y Testcontainers e integración.</p><div class="sad-card-links"><a href="ud06-componentes/ud06-teoria/">Teoría</a> · <a href="ud06-componentes/ud06-practicas/">Prácticas</a> · <a href="ud06-componentes/ud06-juego/">Juego</a></div></div>
</div>

## Tu progreso

Cada unidad tiene un **juego** con tres retos: quiz, parejas y caza de errores. Complétalos para ganar su medalla y subir de nivel. Las marcas se guardan solo en este navegador.

{{< progreso >}}

## Relación entre unidades y resultados de aprendizaje

| Unidad | RA1 | RA2 | RA3 | RA4 | RA5 | RA6 | Horas |
|---|:-:|:-:|:-:|:-:|:-:|:-:|--:|
| UD01 Ficheros | ● | | | | | ○ | 22 |
| UD02 Conectores: JDBC | | ● | | | | ○ | 24 |
| UD03 Mapeo objeto-relacional | | ○ | ● | | | ○ | 22 |
| UD04 Bases de datos de objetos | | | ○ | ● | | ○ | 14 |
| UD05 Bases de datos documentales | ○ | | | | ● | ○ | 18 |
| UD06 Componentes de acceso a datos | | | | | | ● | 20 |
| **Total** | | | | | | | **120** |

● contribución principal · ○ contribución secundaria. El detalle por criterio está en [Resultados de aprendizaje y criterios de evaluación](/guia/ra-ce/).
