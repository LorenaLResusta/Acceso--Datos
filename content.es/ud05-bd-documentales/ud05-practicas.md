---
title: "UD05 · Prácticas"
weight: 2
bookToc: true
---

# UD05 · Prácticas

{{< ra "RA5" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [5.1 BaseX y XQuery](#práctica-51--basex-y-xquery) | Guiada | ●○○ | 2 | RA5: a, c |
| [5.2 El catálogo XML desde Java](#práctica-52--el-catálogo-xml-desde-java) | Guiada | ●●○ | 2,5 | RA5: b, c, d, e |
| [5.3 MongoDB en marcha](#práctica-53--mongodb-en-marcha) | Guiada | ●○○ | 1,5 | RA5: a, d |
| [5.4 CRUD con el driver de Java](#práctica-54--crud-con-el-driver-de-java) | Guiada | ●●○ | 3 | RA5: b, d, e |
| [5.5 Agregaciones e índices](#práctica-55--agregaciones-e-índices) | Autónoma | ●●● | 2,5 | RA5: c |
| [Tarea del proyecto · La ludoteca en MongoDB](#tarea-del-proyecto--la-ludoteca-en-mongodb) | Proyecto | ●●○ | 0,5 | RA5: a, b, c, e |
| **Total** | | | **12 h** | |

---

## Práctica 5.1 · BaseX y XQuery

{{< practica num="5.1" tipo="Guiada" duracion="2 h" nivel="1" ra="RA5: a, c" entorno="BaseX 11 (Docker o instalación local)" entrega="p5_1/ + consultas.xq" >}}

{{< teoria "5.1" >}}

#### Objetivo

Instalar una base de datos nativa XML, cargar documentos y consultarlos con {{< g "xquery" "XQuery" >}}.

#### Desarrollo

{{% steps %}}

1. Arranca {{< g "basex" "BaseX" >}} con el `compose.yaml` del [entorno](/guia/entorno/) o descárgalo y abre la interfaz gráfica.
2. Cambia la contraseña del usuario `admin` y crea un usuario `ludoteca` con permiso de escritura solo sobre su base de datos.
3. Crea la base de datos `ludoteca` y carga el `juegos.xml` de la UD01 y un `socios.xml` que te damos.
4. Escribe en `consultas.xq`: títulos ordenados, juegos para 2 jugadores, número de juegos por categoría y un listado HTML de juegos familiares (FLWOR que construye elementos).
5. Modifica con XQuery Update: añade una categoría, cambia una edad y borra un juego.
6. Responde en el README: ventajas e inconvenientes de guardar el catálogo en una base nativa XML frente a la tabla relacional de la UD02.

{{% /steps %}}

#### Lista de comprobación

- [ ] Usuario propio con permisos limitados.
- [ ] Cuatro consultas XQuery y tres modificaciones.
- [ ] Ventajas e inconvenientes razonados.

---

## Práctica 5.2 · El catálogo XML desde Java

{{< practica num="5.2" tipo="Guiada" duracion="2,5 h" nivel="2" ra="RA5: b, c, d, e" entorno="BaseX 11 · Java 21" entrega="p5_2/" >}}

{{< teoria "5.2" >}}

#### Objetivo

Gestionar colecciones y documentos de una base nativa XML desde una aplicación Java.

#### Desarrollo

{{% steps %}}

1. Añade `org.basex:basex` al `pom.xml` y conéctate con `ClientSession` leyendo los datos de conexión de la configuración.
2. Programa `crearColeccion(nombre)`, `borrarColeccion(nombre)` y `listarColecciones()` (comando `LIST`).
3. Programa `añadirDocumento(ruta)`, `reemplazarDocumento(nombre, ruta)` y `borrarDocumento(nombre)`.
4. Programa búsquedas con variables externas (`bind`): por título, por edad máxima y por categoría.
5. Comprueba que ninguna búsqueda se puede romper con un título que contenga comillas.

{{% /steps %}}

#### Lista de comprobación

- [ ] Colecciones creadas, listadas y borradas desde Java.
- [ ] Documentos añadidos, reemplazados y borrados.
- [ ] Tres búsquedas parametrizadas.

---

## Práctica 5.3 · MongoDB en marcha

{{< practica num="5.3" tipo="Guiada" duracion="1,5 h" nivel="1" ra="RA5: a, d" entorno="MongoDB 8 en Docker · mongosh · Compass" entrega="p5_3.md + capturas" >}}

{{< teoria "5.3" >}}

#### Objetivo

Instalar y configurar {{< g "mongodb" "MongoDB" >}} y trabajar con la consola.

#### Desarrollo

{{% steps %}}

1. Arranca MongoDB con Docker y conéctate con `mongosh` y con MongoDB Compass.
2. Activa la autenticación: crea un usuario administrador y un usuario `ludoteca` con rol `readWrite` en la base `ludoteca`. Reinicia con `--auth` y comprueba que sin usuario no puedes leer.
3. En `mongosh`, crea la colección `juegos` con un validador {{< g "json" "JSON" >}} Schema (título obligatorio, edad entera entre 0 y 18).
4. Inserta cinco juegos con `insertMany`, uno de ellos con un campo que los demás no tienen. Intenta insertar uno que viole el validador.
5. Prueba `find` con filtros, proyección y orden.

{{% /steps %}}

#### Lista de comprobación

- [ ] Autenticación activada y usuario con rol limitado.
- [ ] Colección con validador y error provocado.
- [ ] Consultas desde la consola.

---

## Práctica 5.4 · CRUD con el driver de Java

{{< practica num="5.4" tipo="Guiada" duracion="3 h" nivel="2" ra="RA5: b, d, e" entorno="MongoDB 8 · mongodb-driver-sync 5" entrega="p5_4/" >}}

{{< teoria "5.4" >}}

#### Objetivo

Conectarse a {{< g "mongodb" "MongoDB" >}} desde Java y gestionar colecciones y documentos.

#### Desarrollo

{{% steps %}}

1. Añade `org.mongodb:mongodb-driver-sync`. Conéctate con la cadena de conexión leída de una variable de entorno.
2. Crea y borra colecciones desde Java (`createCollection`, `drop`, `listCollectionNames`).
3. Importa el catálogo de la UD01 ({{< g "json" "JSON" >}} con {{< g "jackson" "Jackson" >}} o XML con {{< g "jaxb" "JAXB" >}}) a la colección `juegos`.
4. Programa el CRUD de juegos con `Document` y después con {{< g "pojo" "POJO" >}} (`record Juego`) y `PojoCodecProvider`.
5. Registra un préstamo **incrustándolo** en el juego con `push` y la devolución con `updateOne` y un filtro posicional (`prestamos.$[p]`).
6. Prueba qué pasa al borrar un juego con préstamos y compáralo con la clave ajena de la UD02.

{{% /steps %}}

#### Lista de comprobación

- [ ] Conexión con credenciales fuera del código.
- [ ] Colecciones gestionadas desde Java.
- [ ] CRUD con `Document` y con POJO.
- [ ] Préstamos incrustados y devueltos.

---

## Práctica 5.5 · Agregaciones e índices

{{< practica num="5.5" tipo="Autónoma" duracion="2,5 h" nivel="3" ra="RA5: c" entorno="MongoDB 8 · Java 21" entrega="p5_5/ + explain antes/después" >}}

{{< teoria "5.5" >}}

#### Objetivo

Hacer consultas complejas con el {{< g "agregacion" "pipeline de agregación" >}} y mejorar su rendimiento con índices.

#### Desarrollo

Genera 50 000 juegos y 200 000 préstamos aleatorios. Programa en Java tres informes con agregaciones: los diez juegos más prestados, préstamos por mes del último año y media de días de préstamo por categoría (`$unwind` dos veces). Mide el tiempo de una búsqueda por título y de un informe con y sin índice, y adjunta la salida de `explain()` en los dos casos (`COLLSCAN` frente a `IXSCAN`). Añade un índice de texto y una búsqueda por palabras del título.

#### Lista de comprobación

- [ ] Tres informes con agregación.
- [ ] Índices creados y planes comparados.
- [ ] Búsqueda de texto.

---

## Tarea del proyecto · La ludoteca en MongoDB

{{< practica etiqueta="Proyecto" num="UD05" tipo="Proyecto" duracion="0,5 h" nivel="2" ra="RA5: a, b, c, e" entorno="MongoDB 8 · BaseX" entrega="ludoteca/ con etiqueta ud05" >}}

{{< teoria "5.P" >}}

Añade a la [Ludoteca Turia](/guia/proyecto-ludoteca/) un almacén en {{< g "mongodb" "MongoDB" >}}: colecciones `socios` y `juegos`, con los préstamos abiertos incrustados en el juego y el histórico en una colección `prestamos`. El informe de la opción 4 usa {{< g "agregacion" "agregaciones" >}}. La opción 5 publica además el catálogo en {{< g "basex" "BaseX" >}} como XML. En el README, justifica qué has incrustado y qué has referenciado.
