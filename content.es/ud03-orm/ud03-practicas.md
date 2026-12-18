---
title: "UD03 · Prácticas"
weight: 2
bookToc: true
---

# UD03 · Prácticas

{{< ra "RA3" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [3.1 Instalar y configurar Hibernate](#práctica-31--instalar-y-configurar-hibernate) | Guiada | ●○○ | 2 | RA3: a, b |
| [3.2 La primera entidad](#práctica-32--la-primera-entidad) | Guiada | ●○○ | 2 | RA3: c, d |
| [3.3 Relaciones entre entidades](#práctica-33--relaciones-entre-entidades) | Guiada | ●●○ | 3 | RA3: c, e |
| [3.4 El ciclo de vida, paso a paso](#práctica-34--el-ciclo-de-vida-paso-a-paso) | Guiada | ●●○ | 2 | RA3: d, e |
| [3.5 Consultas JPQL y SQL nativo](#práctica-35--consultas-jpql-y-sql-nativo) | Guiada | ●●○ | 2,5 | RA3: f |
| [3.6 Transacciones y bloqueo optimista](#práctica-36--transacciones-y-bloqueo-optimista) | Reto | ●●● | 2 | RA3: g |
| [3.7 Caza del N+1](#práctica-37--caza-del-n1) | Autónoma | ●●● | 1 | RA3: e, f |
| [Tarea del proyecto · La ludoteca con JPA](#tarea-del-proyecto--la-ludoteca-con-jpa) | Proyecto | ●●○ | 0,5 | RA3: b, c, e, f, g |
| **Total** | | | **15 h** | |

---

## Práctica 3.1 · Instalar y configurar Hibernate

{{< practica num="3.1" tipo="Guiada" duracion="2 h" nivel="1" ra="RA3: a, b" entorno="Java 21 · Hibernate ORM 7 · H2 · PostgreSQL 17" entrega="p3_1/" >}}

{{< teoria "3.1" >}}

#### Objetivo

Añadir {{< g "hibernate" "Hibernate" >}} a un proyecto {{< g "maven" "Maven" >}} y configurar dos unidades de persistencia.

#### Desarrollo

{{% steps %}}

1. Añade `hibernate-core`, el driver de H2 y el de PostgreSQL. Ejecuta `mvn dependency:tree` y localiza la dependencia `jakarta.persistence-api`: ¿de qué versión es?
2. Crea `META-INF/persistence.xml` con dos unidades: `ludoteca-h2` (en memoria, `drop-and-create`) y `ludoteca-pg` (PostgreSQL, `validate`).
3. Programa un `main` que cree la `EntityManagerFactory` de la unidad recibida como argumento y muestre el dialecto que usa Hibernate.
4. Activa `hibernate.show_sql`, `format_sql` y `highlight_sql`. Configura el nivel de registro de `org.hibernate.SQL` con SLF4J.
5. Lee las propiedades de conexión de variables de entorno pasándolas a `createEntityManagerFactory(nombre, mapa)`.

{{% /steps %}}

#### Lista de comprobación

- [ ] Árbol de dependencias con la versión de {{< g "jpa" "JPA" >}}.
- [ ] Dos unidades de persistencia que arrancan.
- [ ] Contraseña fuera del `persistence.xml`.

---

## Práctica 3.2 · La primera entidad

{{< practica num="3.2" tipo="Guiada" duracion="2 h" nivel="1" ra="RA3: c, d" entorno="Hibernate ORM 7 · H2" entrega="p3_2/ + SQL generado" >}}

{{< teoria "3.2" >}}

#### Objetivo

Mapear la clase `Juego` con anotaciones y con XML, y ver el SQL que genera {{< g "hibernate" "Hibernate" >}}.

#### Desarrollo

{{% steps %}}

1. Anota `Juego` como en la teoría (id generado, título obligatorio, `enum` de estado como texto, categorías con `@ElementCollection`).
2. Persiste cinco juegos y copia en el README el `CREATE TABLE` y los `INSERT` que aparecen en la consola.
3. Añade un objeto valor `@Embeddable Caja(ancho, alto, fondo)` y comprueba en qué columnas acaba.
4. Quita las anotaciones de `Socio` y mapéalo con `orm.xml`. Comprueba que la tabla se crea igual.
5. Cambia la estrategia del id a `SEQUENCE` y explica en el README qué cambia en el SQL.

{{% /steps %}}

#### Lista de comprobación

- [ ] `Juego` mapeado con anotaciones y `Socio` con XML.
- [ ] SQL generado copiado y comentado.
- [ ] Objeto embebido y comparación de estrategias de id.

---

## Práctica 3.3 · Relaciones entre entidades

{{< practica num="3.3" tipo="Guiada" duracion="3 h" nivel="2" ra="RA3: c, e" entorno="Hibernate ORM 7 · PostgreSQL 17" entrega="p3_3/ + diagrama de tablas" >}}

{{< teoria "3.3" >}}

#### Objetivo

Mapear las relaciones del modelo de la ludoteca y trabajar con objetos relacionados.

#### Desarrollo

{{% steps %}}

1. Mapea `Prestamo` con dos `@ManyToOne` y `Socio` con un `@OneToMany(mappedBy)` hacia sus préstamos.
2. Añade `Autor` con una relación `@ManyToMany` con `Juego`.
3. Añade herencia: `JuegoCartas` (número de cartas) y `JuegoTablero` (tamaño del tablero) heredan de `Juego`. Prueba `SINGLE_TABLE` y `JOINED` y dibuja las tablas resultantes con DBeaver.
4. Programa `socio.prestar(juego)` y `prestamo.devolver()` manteniendo los dos lados de la relación.
5. Borra un socio con préstamos con y sin `cascade`/`orphanRemoval`. Anota qué pasa en cada caso.

{{% /steps %}}

#### Lista de comprobación

- [ ] Cuatro tipos de relación mapeados.
- [ ] Dos estrategias de herencia comparadas con diagrama.
- [ ] Efecto de la cascada documentado.

---

## Práctica 3.4 · El ciclo de vida, paso a paso

{{< practica num="3.4" tipo="Guiada" duracion="2 h" nivel="2" ra="RA3: d, e" entorno="Hibernate ORM 7 · H2" entrega="p3_4/ + tabla de estados" >}}

{{< teoria "3.4" >}}

#### Objetivo

Comprobar cuándo {{< g "hibernate" "Hibernate" >}} lanza cada sentencia según el estado del objeto.

#### Desarrollo

Escribe un programa que, con `show_sql` activado, haga en este orden: crear un juego, `persist`, cambiar su título, `flush`, cambiar otra vez, `commit`, cerrar el `EntityManager`, cambiar el título del objeto ya desconectado, abrir otro `EntityManager`, `merge`, `commit`, `find` dos veces del mismo id y `remove`. Rellena una tabla con cada línea de código, el estado del objeto y la sentencia SQL que aparece (o «ninguna»). Añade al final un caso que provoque `LazyInitializationException` y explica cómo evitarlo.

#### Lista de comprobación

- [ ] Tabla completa línea a línea.
- [ ] Explicación de por qué el segundo `find` no lanza SQL.
- [ ] `LazyInitializationException` provocada y resuelta.

---

## Práctica 3.5 · Consultas JPQL y SQL nativo

{{< practica num="3.5" tipo="Guiada" duracion="2,5 h" nivel="2" ra="RA3: f" entorno="Hibernate ORM 7 · PostgreSQL 17" entrega="p3_5/" >}}

{{< teoria "3.5" >}}

#### Objetivo

Recuperar información con {{< g "jpql" "JPQL" >}}, consultas con nombre, Criteria y SQL nativo.

#### Desarrollo

{{% steps %}}

1. JPQL: juegos para *n* jugadores, socios sin préstamos (`NOT EXISTS`) y préstamos vencidos con `JOIN FETCH`.
2. Proyección a un `record`: ranking de los cinco juegos más prestados.
3. Dos `@NamedQuery` en `Juego`. Escribe una mal a propósito y mira cuándo falla.
4. Criteria: búsqueda de juegos con filtros opcionales (título, jugadores, edad máxima, categoría); solo se añaden al `WHERE` los que vienen informados.
5. SQL nativo: búsqueda insensible a tildes con la extensión `unaccent` de PostgreSQL, mapeada a `Juego`.
6. Paginación: listado de juegos de 10 en 10 con `setFirstResult` y `setMaxResults`.

{{% /steps %}}

#### Lista de comprobación

- [ ] Tres consultas JPQL y una proyección.
- [ ] Consultas con nombre validadas al arrancar.
- [ ] Búsqueda dinámica con Criteria.
- [ ] Consulta nativa y paginación.

---

## Práctica 3.6 · Transacciones y bloqueo optimista

{{< practica num="3.6" tipo="Reto" duracion="2 h" nivel="3" ra="RA3: g" entorno="Hibernate ORM 7 · PostgreSQL 17" entrega="p3_6/ + explicación" >}}

{{< teoria "3.6" >}}

#### Objetivo

Gestionar {{< g "transaccion" "transacciones" >}} con {{< g "jpa" "JPA" >}} y resolver conflictos entre usuarios que modifican lo mismo.

#### Desarrollo

Simula dos empleados de la ludoteca con dos `EntityManager`: los dos cargan el mismo juego, uno cambia la edad mínima y guarda, el otro cambia el título y guarda.

1. Sin `@Version`: ¿qué cambio sobrevive?
2. Con `@Version`: captura la `OptimisticLockException` y ofrece al usuario recargar y reintentar.
3. Repite el reto de los préstamos concurrentes de la práctica 2.6 con JPA y `LockModeType.PESSIMISTIC_WRITE`.
4. Explica cuándo usarías {{< g "optimista" "bloqueo optimista" >}} y cuándo pesimista en la ludoteca.

#### Lista de comprobación

- [ ] Pérdida de actualización demostrada.
- [ ] Conflicto detectado con `@Version` y gestionado.
- [ ] Préstamo concurrente correcto con bloqueo pesimista.

---

## Práctica 3.7 · Caza del N+1

{{< practica num="3.7" tipo="Autónoma" duracion="1 h" nivel="3" ra="RA3: e, f" entorno="Hibernate ORM 7 · estadísticas de Hibernate" entrega="p3_7/" >}}

{{< teoria "3.7" >}}

#### Objetivo

Detectar y corregir un problema de rendimiento típico de los {{< g "orm" "ORM" >}}.

#### Desarrollo

Activa `hibernate.generate_statistics`. Carga 200 préstamos y muestra para cada uno el nombre del socio y el título del juego. Cuenta las consultas con `Statistics.getPrepareStatementCount()`. Corrígelo de dos formas (`JOIN FETCH` y `@EntityGraph`) y compara.

#### Lista de comprobación

- [ ] Número de consultas antes y después.
- [ ] Dos soluciones funcionando.

---

## Tarea del proyecto · La ludoteca con JPA

{{< practica etiqueta="Proyecto" num="UD03" tipo="Proyecto" duracion="0,5 h" nivel="2" ra="RA3: b, c, e, f, g" entorno="Hibernate ORM 7 · PostgreSQL 17" entrega="ludoteca/ con etiqueta ud03" >}}

{{< teoria "3.P" >}}

Pasa la [Ludoteca Turia](/guia/proyecto-ludoteca/) de {{< g "jdbc" "JDBC" >}} a {{< g "jpa" "JPA" >}}. Las {{< g "entidad" "entidades" >}} `Socio`, `Juego` y `Prestamo` se mapean con anotaciones, las búsquedas usan {{< g "jpql" "JPQL" >}}, el préstamo va en una {{< g "transaccion" "transacción" >}} con bloqueo y los juegos tienen `@Version`. Añade pruebas {{< g "junit" "JUnit" >}} con la unidad de persistencia de H2. Compara en el README cuántas líneas tenía la capa de datos con JDBC y cuántas tiene ahora.
