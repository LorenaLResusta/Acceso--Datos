---
title: "UD02 · Prácticas"
weight: 2
bookToc: true
---

# UD02 · Prácticas

{{< ra "RA2" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [2.1 Primer contacto con un gestor embebido](#práctica-21--primer-contacto-con-un-gestor-embebido) | Guiada | ●○○ | 1,5 | RA2: a, b |
| [2.2 El mismo código con tres gestores](#práctica-22--el-mismo-código-con-tres-gestores) | Guiada | ●○○ | 2,5 | RA2: b, c, d |
| [2.3 La estructura desde Java](#práctica-23--la-estructura-desde-java) | Guiada | ●●○ | 2 | RA2: e |
| [2.4 Altas, bajas y cambios sin inyección](#práctica-24--altas-bajas-y-cambios-sin-inyección) | Guiada | ●●○ | 2,5 | RA2: f, i |
| [2.5 Consultas e informes](#práctica-25--consultas-e-informes) | Guiada | ●●○ | 2,5 | RA2: g, h, i |
| [2.6 Préstamos concurrentes](#práctica-26--préstamos-concurrentes) | Reto | ●●● | 2,5 | RA2: j |
| [2.7 Procedimientos almacenados y pool](#práctica-27--procedimientos-almacenados-y-pool) | Autónoma | ●●○ | 2 | RA2: d, k |
| [Tarea del proyecto · La ludoteca con JDBC](#tarea-del-proyecto--la-ludoteca-con-jdbc) | Proyecto | ●●○ | 0,5 | RA2: d, e, f, h, j, k |
| **Total** | | | **16 h** | |

---

## Práctica 2.1 · Primer contacto con un gestor embebido

{{< practica num="2.1" tipo="Guiada" duracion="1,5 h" nivel="1" ra="RA2: a, b" entorno="Java 21 · H2 2.3" entrega="p2_1/ + respuestas en README.md" >}}

{{< teoria "2.1" >}}

#### Objetivo

Crear una base de datos H2 desde Java y verla con un cliente externo.

#### Desarrollo

{{% steps %}}

1. Añade la dependencia `com.h2database:h2` al `pom.xml`.
2. Conéctate a `jdbc:h2:./datos/prueba`, crea una tabla `nota(id, texto)`, inserta tres filas y muéstralas.
3. Mira la carpeta `datos/`: ¿qué fichero ha aparecido? ¿Cuánto ocupa?
4. Cierra el programa y abre la base de datos con **DBeaver**. ¿Qué pasa si intentas abrirla mientras el programa está en marcha? Prueba después con `;AUTO_SERVER=TRUE` en la URL.
5. Cambia la URL a `jdbc:h2:mem:prueba` y ejecuta dos veces. Explica la diferencia.
6. Responde en el README: tres ventajas y tres inconvenientes de acceder a datos con un conector frente a ficheros como los de la UD01.

{{% /steps %}}

#### Lista de comprobación

- [ ] Tabla creada y consultada desde Java.
- [ ] Captura de DBeaver con los datos.
- [ ] Explicación de fichero contra memoria y del bloqueo.
- [ ] Ventajas e inconvenientes razonados.

---

## Práctica 2.2 · El mismo código con tres gestores

{{< practica num="2.2" tipo="Guiada" duracion="2,5 h" nivel="1" ra="RA2: b, c, d" entorno="H2 · PostgreSQL 17 · MariaDB 11 en Docker" entrega="p2_2/" >}}

{{< teoria "2.2" >}}

#### Objetivo

Elegir el {{< g "driver" "driver" >}} adecuado, conectarse a un gestor embebido y a dos de servidor, y aislar los datos de conexión del código.

#### Desarrollo

{{% steps %}}

1. Arranca PostgreSQL y MariaDB con el `compose.yaml` del [entorno](/guia/entorno/).
2. Añade los drivers `org.postgresql:postgresql` y `org.mariadb.jdbc:mariadb-java-client`.
3. Crea `db.properties` (en `.gitignore`) con `url`, `user` y `password`, y una clase `Conexiones` que lea el fichero y devuelva la `Connection`. Entrega un `db.properties.example` sin contraseñas.
4. El programa muestra, para cada gestor, el nombre y la versión del producto y del driver (`DatabaseMetaData`) y el tiempo que ha tardado en conectar.
5. Para el servidor PostgreSQL y comprueba qué excepción se produce. Muestra un mensaje útil con el `SQLState`.

{{% /steps %}}

#### Lista de comprobación

- [ ] Tres conexiones con un único código cambiando solo la configuración.
- [ ] Contraseñas fuera del repositorio.
- [ ] Tabla de tiempos de conexión (embebido contra servidor).
- [ ] Error de conexión controlado.

---

## Práctica 2.3 · La estructura desde Java

{{< practica num="2.3" tipo="Guiada" duracion="2 h" nivel="2" ra="RA2: e" entorno="PostgreSQL 17 · H2" entrega="p2_3/ + schema.sql" >}}

{{< teoria "2.3" >}}

#### Objetivo

Definir la estructura de la base de datos de la ludoteca desde la aplicación y comprobarla con metadatos.

#### Desarrollo

{{% steps %}}

1. Escribe `schema.sql` con las tablas `socio`, `juego`, `categoria`, `juego_categoria` y `prestamo`, con claves primarias, ajenas, `UNIQUE` y `CHECK`.
2. Programa `Esquema.crear(Connection)`, que lee el fichero de recursos (`src/main/resources/schema.sql`), lo divide en sentencias y las ejecuta.
3. Con `DatabaseMetaData.getTables` y `getColumns` muestra las tablas creadas con sus columnas y tipos.
4. Ejecuta el mismo script en H2 y en PostgreSQL. Anota qué tuviste que cambiar.
5. Añade un `V2` que agregue la columna `telefono` a `socio` con `ALTER TABLE`, y una tabla `version_esquema` que registre qué versión está aplicada para no repetir.

{{% /steps %}}

#### Lista de comprobación

- [ ] Script con todas las restricciones.
- [ ] Listado de tablas y columnas con metadatos.
- [ ] Diferencias H2/PostgreSQL anotadas.
- [ ] Migración V2 que no se aplica dos veces.

---

## Práctica 2.4 · Altas, bajas y cambios sin inyección

{{< practica num="2.4" tipo="Guiada" duracion="2,5 h" nivel="2" ra="RA2: f, i" entorno="PostgreSQL 17" entrega="p2_4/" >}}

{{< teoria "2.4" >}}

#### Objetivo

Modificar el contenido de la base de datos con `PreparedStatement`, lotes y cierre correcto de los recursos.

#### Desarrollo

{{% steps %}}

1. **Inyección.** Programa primero un `buscarPorEmail` concatenando cadenas y demuestra el ataque con `' OR '1'='1`. Captura el resultado. Después corrígelo con `PreparedStatement`.
2. **Altas.** `insertar(Socio)` devuelve el socio con el id generado.
3. **Cambios y bajas.** `actualizarEmail(id, email)` y `borrar(id)` devuelven si se ha encontrado la fila. ¿Qué ocurre al borrar un socio con préstamos? Captura la `SQLException` por violación de clave ajena y conviértela en un mensaje para el usuario.
4. **Carga masiva.** Importa los 300 juegos del CSV de la práctica 1.4 con `addBatch`. Mide el tiempo con y sin lotes.
5. **Recursos.** Ejecuta 2 000 consultas **sin cerrar** los `PreparedStatement` y observa en PostgreSQL `SELECT count(*) FROM pg_stat_activity`. Repite con *{{< g "trywith" "try-with-resources" >}}*.

{{% /steps %}}

#### Lista de comprobación

- [ ] Ataque demostrado y corregido.
- [ ] CRUD de socios con mensajes claros.
- [ ] Comparativa de tiempos con y sin lotes.
- [ ] Prueba de recursos sin cerrar documentada.

---

## Práctica 2.5 · Consultas e informes

{{< practica num="2.5" tipo="Guiada" duracion="2,5 h" nivel="2" ra="RA2: g, h, i" entorno="PostgreSQL 17" entrega="p2_5/" >}}

{{< teoria "2.5" >}}

#### Objetivo

Desarrollar consultas parametrizadas y guardar sus resultados en objetos del modelo.

#### Desarrollo

{{% steps %}}

1. Escribe un método `mapear(ResultSet) → Juego` y úsalo en `buscarPorTitulo(String parte)` (con `ILIKE`) y `paraJugadores(int n)`.
2. Informe **préstamos vencidos**: socio, juego, fecha de salida y días de retraso, ordenado por retraso.
3. Informe **ranking**: los cinco juegos más prestados con su número de préstamos.
4. **Visor genérico.** Un método `mostrar(String sql)` que imprime cualquier consulta como tabla, con cabeceras y anchos sacados de `ResultSetMetaData`.
5. Comprueba con `getObject(..., LocalDate.class)` que las fechas `NULL` de devolución se leen como `null`.

{{% /steps %}}

#### Lista de comprobación

- [ ] Búsquedas que devuelven objetos `Juego`.
- [ ] Dos informes correctos.
- [ ] Visor genérico con metadatos.
- [ ] Todos los `ResultSet` cerrados.

---

## Práctica 2.6 · Préstamos concurrentes

{{< practica num="2.6" tipo="Reto" duracion="2,5 h" nivel="3" ra="RA2: j" entorno="PostgreSQL 17 · hilos de Java" entrega="p2_6/ + explicación" >}}

{{< teoria "2.6" >}}

#### Objetivo

Comprobar por qué hacen falta las {{< g "transaccion" "transacciones" >}} y resolver un problema real de concurrencia.

#### Desarrollo

Te damos un método `prestar(socio, juego)` que primero comprueba con un `SELECT` si el juego está libre y luego hace el `INSERT`, en modo autocommit. Lanza 20 hilos que intentan prestar **el mismo juego** a la vez (con un `ExecutorService`).

1. ¿Cuántos préstamos abiertos tiene el juego al final? Repite varias veces.
2. Corrige el método con una transacción y `SELECT ... FOR UPDATE`. Repite la prueba.
3. Propón otra solución sin `FOR UPDATE` (pista: un índice único parcial en PostgreSQL) y compárala.
4. Añade la regla de los tres préstamos por socio dentro de la misma transacción y usa un `Savepoint` para registrar el intento fallido en una tabla `incidencia` aunque el préstamo se deshaga.

#### Lista de comprobación

- [ ] Problema reproducido con evidencias.
- [ ] Dos soluciones que dejan siempre un único préstamo.
- [ ] Regla de los tres préstamos con savepoint.

---

## Práctica 2.7 · Procedimientos almacenados y pool

{{< practica num="2.7" tipo="Autónoma" duracion="2 h" nivel="2" ra="RA2: d, k" entorno="PostgreSQL 17 · HikariCP" entrega="p2_7/" >}}

{{< teoria "2.7" >}}

#### Objetivo

Llamar a funciones del gestor desde Java y sustituir `DriverManager` por un {{< g "pool" "pool de conexiones" >}}.

#### Desarrollo

Crea en PostgreSQL la función `prestamos_abiertos(socio)` y un procedimiento `devolver(prestamo)` que ponga la fecha de devolución y registre si ha habido retraso. Llámalos con `CallableStatement`. Después cambia la clase `Conexiones` para que use un `HikariDataSource` y compara el tiempo de 500 consultas abriendo conexión cada vez frente al pool.

#### Lista de comprobación

- [ ] Función y procedimiento llamados desde Java.
- [ ] Pool configurado con `DataSource`.
- [ ] Comparativa de tiempos.

---

## Tarea del proyecto · La ludoteca con JDBC

{{< practica etiqueta="Proyecto" num="UD02" tipo="Proyecto" duracion="0,5 h" nivel="2" ra="RA2: d, e, f, h, j, k" entorno="H2 · PostgreSQL" entrega="ludoteca/ con etiqueta ud02" >}}

{{< teoria "2.P" >}}

Cambia el almacén de la [Ludoteca Turia](/guia/proyecto-ludoteca/) a una base de datos relacional. La aplicación funciona con H2 por defecto y con PostgreSQL cambiando solo `db.properties`. El préstamo se hace en una {{< g "transaccion" "transacción" >}} que respeta las tres reglas del negocio. La comprobación de los préstamos abiertos llama a la función `prestamos_abiertos` de la práctica 2.7. La opción 5 importa el catálogo XML y el CSV de la UD01 a las tablas.
