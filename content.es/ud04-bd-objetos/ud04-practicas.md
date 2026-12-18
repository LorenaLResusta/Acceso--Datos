---
title: "UD04 · Prácticas"
weight: 2
bookToc: true
---

# UD04 · Prácticas

{{< ra "RA4" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [4.1 Tipos compuestos y arrays en PostgreSQL](#práctica-41--tipos-compuestos-y-arrays-en-postgresql) | Guiada | ●○○ | 2 | RA4: a, b, c |
| [4.2 Herencia y funciones](#práctica-42--herencia-y-funciones) | Guiada | ●●○ | 2 | RA4: d, e |
| [4.3 La ludoteca en ObjectDB](#práctica-43--la-ludoteca-en-objectdb) | Guiada | ●●○ | 2,5 | RA4: b, c, d |
| [4.4 Consultar, modificar y deshacer](#práctica-44--consultar-modificar-y-deshacer) | Autónoma | ●●○ | 2 | RA4: e, f, g |
| [Tarea del proyecto · Objetos en la ludoteca](#tarea-del-proyecto--objetos-en-la-ludoteca) | Proyecto | ●●○ | 0,5 | RA4: a, d, h |
| **Total** | | | **9 h** | |

---

## Práctica 4.1 · Tipos compuestos y arrays en PostgreSQL

{{< practica num="4.1" tipo="Guiada" duracion="2 h" nivel="1" ra="RA4: a, b, c" entorno="PostgreSQL 17 · JDBC" entrega="p4_1/ + or.sql" >}}

{{< teoria "4.1" >}}

#### Objetivo

Usar las extensiones {{< g "objrel" "objeto-relacional" >}}es de PostgreSQL y acceder a ellas desde Java.

#### Desarrollo

{{% steps %}}

1. Crea el tipo `direccion` y la tabla `socio` con una columna `domicilio direccion` y otra `telefonos TEXT[]`.
2. Crea la tabla `juego` con `categorias TEXT[]`. Inserta diez juegos desde `psql`.
3. Escribe consultas SQL: socios de una ciudad, juegos de una categoría (`ANY` y `@>`), juegos con más de dos categorías (`cardinality`), todas las categorías distintas (`unnest`).
4. Desde Java, inserta socios y juegos con `createArrayOf` y léelos construyendo objetos `Socio` con su `Direccion`. Abre y cierra la conexión con *{{< g "trywith" "try-with-resources" >}}*.
5. Rellena en el README una tabla de ventajas e inconvenientes de `categorias TEXT[]` frente a la tabla intermedia `juego_categoria` de la UD02.

{{% /steps %}}

#### Lista de comprobación

- [ ] Script con tipo, tablas y cuatro consultas.
- [ ] Inserción y lectura desde Java de arrays y compuestos.
- [ ] Comparativa razonada con el modelo relacional.

---

## Práctica 4.2 · Herencia y funciones

{{< practica num="4.2" tipo="Guiada" duracion="2 h" nivel="2" ra="RA4: d, e" entorno="PostgreSQL 17" entrega="p4_2/ + or2.sql" >}}

{{< teoria "4.2" >}}

#### Objetivo

Modelar objetos estructurados con herencia de tablas y funciones que actúan como métodos.

#### Desarrollo

{{% steps %}}

1. Crea `juego_cartas` y `juego_tablero` heredando de `juego`. Inserta en las tres tablas.
2. Compara `SELECT ... FROM juego` y `FROM ONLY juego`. Usa `tableoid::regclass` para ver de qué tabla viene cada fila.
3. Demuestra el problema de las claves: inserta el mismo `id` en la padre y en una hija.
4. Escribe la función `etiqueta(direccion)` y otra `es_familiar(juego)` (edad ≤ 8 y hasta 6 jugadores). Úsalas en consultas desde Java.

{{% /steps %}}

#### Lista de comprobación

- [ ] Herencia consultada con y sin `ONLY`.
- [ ] Problema de claves demostrado.
- [ ] Dos funciones usadas desde Java.

---

## Práctica 4.3 · La ludoteca en ObjectDB

{{< practica num="4.3" tipo="Guiada" duracion="2,5 h" nivel="2" ra="RA4: b, c, d" entorno="ObjectDB 2.9 (versión gratuita) · JPA" entrega="p4_3/ + ludoteca.odb" >}}

{{< teoria "4.3" >}}

#### Objetivo

Guardar objetos simples y estructurados en una base de datos orientada a objetos.

#### Desarrollo

{{% steps %}}

1. Añade el repositorio {{< g "maven" "Maven" >}} de {{< g "objectdb" "ObjectDB" >}} y la dependencia `com.objectdb:objectdb`.
2. Abre `objectdb:datos/ludoteca.odb` y ciérralo correctamente (`EntityManager` y `EntityManagerFactory`).
3. Guarda juegos (objetos simples) y socios con `Direccion` embebida y lista de teléfonos (estructurados).
4. Guarda préstamos que referencian socio y juego. Comprueba qué pasa al persistir un préstamo cuyo socio aún no está guardado, con y sin cascada.
5. Abre el fichero con el **explorador de ObjectDB** y captura el árbol de objetos.

{{% /steps %}}

#### Lista de comprobación

- [ ] Conexión abierta y cerrada sin dejar el fichero bloqueado.
- [ ] Objetos simples, estructurados y relacionados guardados.
- [ ] Captura del explorador.

---

## Práctica 4.4 · Consultar, modificar y deshacer

{{< practica num="4.4" tipo="Autónoma" duracion="2 h" nivel="2" ra="RA4: e, f, g" entorno="ObjectDB 2.9 · JPA" entrega="p4_4/" >}}

{{< teoria "4.4" >}}

#### Objetivo

Consultar y modificar objetos almacenados dentro de {{< g "transaccion" "transacciones" >}}.

#### Desarrollo

Sobre la base de datos de la práctica anterior: lista los socios de una ciudad, los juegos de una categoría (`MEMBER OF`) y los préstamos vencidos. Cambia el código postal de todos los socios de una calle en una transacción. Provoca un error a mitad de una transacción que modifica diez juegos y comprueba con el explorador que **ninguno** ha cambiado tras el `rollback`. Mide el tiempo de cargar 1 000 socios con su dirección en {{< g "objectdb" "ObjectDB" >}} y en PostgreSQL relacional (con `JOIN`).

#### Lista de comprobación

- [ ] Tres consultas {{< g "jpql" "JPQL" >}} sobre ObjectDB.
- [ ] Modificación masiva en una transacción.
- [ ] `rollback` comprobado.
- [ ] Comparativa de tiempos.

---

## Tarea del proyecto · Objetos en la ludoteca

{{< practica etiqueta="Proyecto" num="UD04" tipo="Proyecto" duracion="0,5 h" nivel="2" ra="RA4: a, d, h" entorno="ObjectDB · PostgreSQL" entrega="ludoteca/ con etiqueta ud04" >}}

{{< teoria "4.P" >}}

Añade a la [Ludoteca Turia](/guia/proyecto-ludoteca/) la dirección del socio como objeto y las categorías como colección, y una implementación del almacén en {{< g "objectdb" "ObjectDB" >}}. Escribe pruebas {{< g "junit" "JUnit" >}} que creen una base `.odb` temporal (`@TempDir`) y comprueben altas, préstamos y consultas. En el README, una sección «¿Relacional, {{< g "objrel" "objeto-relacional" >}} u objetos?» argumenta cuál elegirías para la ludoteca real.
