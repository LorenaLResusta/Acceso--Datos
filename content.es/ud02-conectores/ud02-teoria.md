---
title: "UD02 · Teoría"
weight: 1
bookToc: true
---

# UD02 · Conectores: JDBC

## Resumen del tema

Un **conector** es la pieza de software que permite a un programa enviar órdenes a un gestor de bases de datos y recibir sus respuestas. En Java el estándar es **{{< g "jdbc" "JDBC" >}}** (*Java Database Connectivity*): una API común (`java.sql`) y, por debajo, un **{{< g "driver" "driver" >}}** distinto para cada gestor. Con JDBC abres una **conexión**, envías sentencias SQL, recorres los resultados fila a fila y controlas las **{{< g "transaccion" "transacciones" >}}**. Es la base sobre la que se construyen los {{< g "orm" "ORM" >}} de la UD03, así que entenderlo bien te ayudará a entender lo que hacen ellos por ti.

{{< ra "RA2" >}}

> [!TIP]
> **Desde cero.** JDBC es como un enchufe universal: tu programa siempre tiene la misma clavija (`java.sql`) y el **driver** es el adaptador del país. Cambiar de PostgreSQL a MariaDB es, en teoría, cambiar de adaptador. En la práctica, el SQL de cada gestor tiene sus diferencias.

### Objetivos de aprendizaje

- Valorar las ventajas e inconvenientes de usar conectores.
- Distinguir los {{< g "embebido" "gestores embebidos" >}} de los de servidor y usar ambos.
- Elegir el driver adecuado y establecer la conexión.
- Crear la estructura de la base de datos desde Java.
- Insertar, modificar, borrar y consultar datos con sentencias preparadas.
- Liberar los objetos JDBC cuando ya no se necesitan.
- Gestionar transacciones y ejecutar {{< g "almacenado" "procedimientos almacenados" >}}.

---

## 1. Conectores: por qué y para qué

Las aplicaciones están hechas de **objetos** y las bases de datos relacionales, de **tablas**. Un objeto `Socio` con una lista de `Prestamo` no cabe directamente en una fila: hay que repartirlo entre tablas, traducir tipos (un `LocalDate` a `DATE`) y reconstruirlo al leer. Es el llamado **desajuste de impedancia objeto-relacional**. Con un conector, esa traducción la escribes tú, en SQL.

| Ventajas | Inconvenientes |
|---|---|
| Control total del SQL que se ejecuta y de su rendimiento | Mucho código repetitivo (abrir, preparar, recorrer, cerrar) |
| Acceso a todas las funciones del gestor (procedimientos, tipos propios) | El SQL va en cadenas: los errores aparecen al ejecutar, no al compilar |
| Pocas dependencias, fácil de depurar | Hay que traducir a mano filas ↔ objetos |
| Es la base de cualquier tecnología superior (ORM, Spring Data) | Cambiar de gestor obliga a revisar el SQL específico |

Todos los lenguajes tienen su conector: **ODBC** en C y Windows, **ADO.NET** en C#, **PDO** en PHP, **DB-API** en Python. La idea es siempre la misma.

## 2. Arquitectura de JDBC

```mermaid
flowchart TB
    A[Tu aplicación Java] --> B[API JDBC<br/>java.sql: Connection, PreparedStatement, ResultSet]
    B --> C[DriverManager / DataSource]
    C --> D1[Driver H2]
    C --> D2[Driver PostgreSQL]
    C --> D3[Driver MariaDB]
    D1 --> E1[(fichero .mv.db<br/>en tu proceso)]
    D2 --> E2[(servidor PostgreSQL<br/>puerto 5432)]
    D3 --> E3[(servidor MariaDB<br/>puerto 3306)]
```

Los drivers actuales son de **tipo 4**: están escritos en Java y hablan directamente el protocolo de red del gestor. Solo hay que añadirlos al `pom.xml`; desde JDBC 4 se registran solos y ya no hace falta el antiguo `Class.forName("...")`.

{{< practicas "2.2" >}}

## 3. Gestores embebidos y de servidor

| | Embebido | De servidor (independiente) |
|---|---|---|
| **Dónde se ejecuta** | dentro del proceso de tu aplicación, como una biblioteca | en un proceso aparte, a menudo en otra máquina |
| **Ejemplos** | H2, SQLite, HSQLDB, Apache Derby | PostgreSQL, MariaDB/MySQL, Oracle, SQL Server |
| **Instalación** | ninguna: una dependencia de Maven | servidor, usuarios, red (en clase, Docker) |
| **Usuarios a la vez** | normalmente uno (la propia aplicación) | muchos, con control de concurrencia |
| **Uso típico** | apps de escritorio y móviles, pruebas automáticas, prototipos | aplicaciones web y empresariales |

SQLite es, con diferencia, el gestor más instalado del mundo: va dentro de cada móvil Android e iPhone y de cada navegador. Cuando programes una app Android en **Programación multimedia y dispositivos móviles**, guardarás datos en SQLite.

{{< practicas "2.3" >}}

## 4. Conectarse

La **URL JDBC** indica el driver, el servidor y la base de datos:

| Gestor | URL de ejemplo |
|---|---|
| H2 en fichero | `jdbc:h2:./datos/ludoteca` |
| H2 en memoria | `jdbc:h2:mem:pruebas;DB_CLOSE_DELAY=-1` |
| SQLite | `jdbc:sqlite:datos/ludoteca.db` |
| PostgreSQL | `jdbc:postgresql://localhost:5432/ludoteca` |
| MariaDB | `jdbc:mariadb://localhost:3306/ludoteca` |

```java
String url = System.getenv().getOrDefault("DB_URL", "jdbc:h2:./datos/ludoteca");
String user = System.getenv().getOrDefault("DB_USER", "sa");
String pass = System.getenv().getOrDefault("DB_PASS", "");

try (Connection con = DriverManager.getConnection(url, user, pass)) {
    DatabaseMetaData md = con.getMetaData();
    System.out.println(md.getDatabaseProductName() + " " + md.getDatabaseProductVersion());
}
```

> [!WARNING]
> No escribas usuario y contraseña en el código: acaban en Git. Léelos de **variables de entorno** o de un fichero de configuración que esté en `.gitignore`.

> [!TIP]
> **`No suitable driver` significa una de dos cosas:** falta la dependencia en el `pom.xml` o la URL está mal escrita. Mira primero la URL, letra a letra.

{{< practicas "2.4" >}}

## 5. Definir la estructura

Las sentencias DDL (`CREATE`, `ALTER`, `DROP`) se ejecutan con un `Statement` y `execute` o `executeUpdate`:

```java
try (Statement st = con.createStatement()) {
    st.execute("""
        CREATE TABLE IF NOT EXISTS socio (
          id     INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
          nombre VARCHAR(80)  NOT NULL,
          email  VARCHAR(120) NOT NULL UNIQUE,
          alta   DATE         NOT NULL DEFAULT CURRENT_DATE
        )""");
    st.execute("""
        CREATE TABLE IF NOT EXISTS juego (
          id            INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
          titulo        VARCHAR(120) NOT NULL,
          jugadores_min SMALLINT NOT NULL,
          jugadores_max SMALLINT NOT NULL CHECK (jugadores_max >= jugadores_min),
          edad_minima   SMALLINT NOT NULL
        )""");
    st.execute("""
        CREATE TABLE IF NOT EXISTS prestamo (
          id         INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
          socio_id   INTEGER NOT NULL REFERENCES socio(id),
          juego_id   INTEGER NOT NULL REFERENCES juego(id),
          salida     DATE NOT NULL,
          devolucion DATE
        )""");
}
```

En proyectos reales la estructura no se crea «a mano» en el arranque, sino con **migraciones** versionadas (Flyway o Liquibase): ficheros `V1__crear_tablas.sql`, `V2__añadir_telefono.sql`… que se aplican en orden y quedan registrados.

{{< practicas "2.5" >}}

## 6. Modificar datos: `PreparedStatement`

Para insertar, modificar o borrar se usa **siempre** `PreparedStatement`: la sentencia lleva `?` en lugar de los valores y estos se pasan aparte, con su tipo.

{{< ilustra id="ud06-pdo" alt="Si el texto del usuario se pega dentro de la consulta, puede cambiarla y devolver todas las filas. Con una consulta preparada, el texto viaja aparte y se trata siempre como un dato." pie="Con prepare y execute, lo que escribe el usuario nunca se convierte en parte de la orden." >}}

```java
String sql = "INSERT INTO socio (nombre, email) VALUES (?, ?)";
try (PreparedStatement ps = con.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {
    ps.setString(1, socio.nombre());
    ps.setString(2, socio.email());
    int filas = ps.executeUpdate();             // número de filas afectadas
    try (ResultSet claves = ps.getGeneratedKeys()) {
        if (claves.next()) socio.setId(claves.getInt(1));
    }
}
```

Tiene tres ventajas sobre concatenar cadenas: el gestor puede **reutilizar** el plan de ejecución, los tipos se convierten bien (fechas, decimales, `null`) y, sobre todo, **evita la {{< g "inyeccion" "inyección SQL" >}}**.

> [!CAUTION]
> Nunca construyas SQL concatenando lo que escribe el usuario: `"SELECT * FROM socio WHERE email = '" + email + "'"`. Si alguien escribe `' OR '1'='1`, la consulta devuelve todos los socios; con otras cadenas puede borrar tablas. La inyección SQL lleva años entre los riesgos más graves del [OWASP Top 10](https://owasp.org/Top10/).

Para muchas filas, agrupa con **lotes** (`addBatch` y `executeBatch`): una sola ida y vuelta al servidor para cientos de inserciones.

{{< practicas "2.6" >}}

## 7. Consultar: `ResultSet`

`executeQuery` devuelve un `ResultSet`, un cursor que apunta **antes** de la primera fila. Cada `next()` avanza una fila y devuelve `false` al terminar. Los valores se leen por nombre o por posición (empezando en 1).

{{< ilustra id="ud02-resultset" alt="El ResultSet empieza antes de la primera fila. Cada next avanza una: primera, segunda, tercera, y devuelve true. Al pasar de la última devuelve false." pie="El cursor empieza antes de la primera fila: sin next() no hay nada que leer." >}}

```java
String sql = """
    SELECT j.titulo, COUNT(p.id) AS veces
    FROM juego j LEFT JOIN prestamo p ON p.juego_id = j.id
    WHERE j.jugadores_min <= ? AND j.jugadores_max >= ?
    GROUP BY j.titulo ORDER BY veces DESC
    """;
try (PreparedStatement ps = con.prepareStatement(sql)) {
    ps.setInt(1, jugadores);
    ps.setInt(2, jugadores);
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) {
            System.out.printf("%-30s %3d%n", rs.getString("titulo"), rs.getInt("veces"));
        }
    }
}
```

| Para leer… | Método | Ojo |
|---|---|---|
| `VARCHAR`, `TEXT` | `getString` | |
| `INTEGER` | `getInt` | devuelve 0 si es `NULL`: comprueba `rs.wasNull()` o usa `getObject(col, Integer.class)` |
| `DECIMAL` | `getBigDecimal` | no uses `double` para dinero |
| `DATE` | `getObject(col, LocalDate.class)` | evita el antiguo `java.sql.Date` |
| `TIMESTAMP` | `getObject(col, LocalDateTime.class)` | |

El `ResultSet` puede ser **desplazable** (`TYPE_SCROLL_INSENSITIVE`, con `previous`, `absolute`, `last`) o **actualizable** (`CONCUR_UPDATABLE`, con `updateString` y `updateRow`), pero lo normal es el modo por defecto: solo hacia delante y solo lectura.

Los **metadatos** te dan información sin conocer la consulta de antemano: `ResultSetMetaData` (número, nombre y tipo de las columnas) y `DatabaseMetaData` (tablas, claves, versión del gestor). Con ellos se programa, por ejemplo, un visor genérico de tablas.

{{< practicas "2.7" >}}

## 8. Liberar los objetos

`Connection`, `Statement` y `ResultSet` ocupan recursos **en el servidor** (sesiones, cursores, memoria). Si no se cierran, el gestor acaba rechazando conexiones. Todos implementan `AutoCloseable`, así que la forma correcta es *{{< g "trywith" "try-with-resources" >}}*, que los cierra en orden inverso aunque haya excepción.

```java
try (Connection con = ds.getConnection();
     PreparedStatement ps = con.prepareStatement(sql)) {
    ps.setInt(1, id);
    try (ResultSet rs = ps.executeQuery()) { /* ... */ }
}   // aquí se cierran rs, ps y con, en ese orden
```

{{< practicas "2.8" >}}

## 9. Transacciones

Una **transacción** es un grupo de operaciones que se hacen **todas o ninguna**. Prestar un juego implica comprobar que el socio no tiene tres préstamos, comprobar que el juego está libre e insertar el préstamo: si dos personas prestan el mismo juego a la vez, el resultado tiene que seguir siendo correcto. Las transacciones cumplen las propiedades **{{< g "acid" "ACID" >}}**: atomicidad, consistencia, aislamiento y durabilidad.

{{< ilustra id="ud03-transaccion" alt="Se cobran tres plazos y falla el tercero. Sin transacción quedan dos cobrados y uno no. Con transacción, el ROLLBACK deshace los dos primeros y todo queda como al principio." pie="O los tres o ninguno: la transacción no deja cobros a medias." >}}

Por defecto JDBC está en modo **autocommit**: cada sentencia es una transacción. Para agrupar:

```java
con.setAutoCommit(false);
try {
    // 1. ¿Está libre el juego? FOR UPDATE bloquea la fila hasta el final de la transacción
    try (PreparedStatement ps = con.prepareStatement(
            "SELECT 1 FROM prestamo WHERE juego_id = ? AND devolucion IS NULL FOR UPDATE")) {
        ps.setInt(1, juegoId);
        try (ResultSet rs = ps.executeQuery()) {
            if (rs.next()) throw new LudotecaException("El juego ya está prestado");
        }
    }
    // 2. Insertar el préstamo
    try (PreparedStatement ps = con.prepareStatement(
            "INSERT INTO prestamo (socio_id, juego_id, salida) VALUES (?, ?, CURRENT_DATE)")) {
        ps.setInt(1, socioId);
        ps.setInt(2, juegoId);
        ps.executeUpdate();
    }
    con.commit();
} catch (SQLException | LudotecaException e) {
    con.rollback();
    throw e;
} finally {
    con.setAutoCommit(true);
}
```

Con `setSavepoint` puedes deshacer solo una parte, y con `setTransactionIsolation` eliges el **nivel de aislamiento** (`READ_COMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE`): cuanto más alto, menos anomalías entre transacciones concurrentes y más bloqueos.

> [!WARNING]
> **Error típico:** poner `commit()` al final y no poner `rollback()` en el `catch`. Con un pool, la conexión puede volver con la transacción a medias.

{{< practicas "2.9" >}}

## 10. Procedimientos almacenados

Un **procedimiento almacenado** o una función es código que vive en el propio gestor (PL/pgSQL en PostgreSQL, SQL/PSM en MariaDB). Se llama con `CallableStatement`:

```sql
-- PostgreSQL
CREATE OR REPLACE FUNCTION prestamos_abiertos(p_socio INTEGER) RETURNS INTEGER AS $$
  SELECT COUNT(*) FROM prestamo WHERE socio_id = p_socio AND devolucion IS NULL;
$$ LANGUAGE sql;
```

```java
try (CallableStatement cs = con.prepareCall("{? = call prestamos_abiertos(?)}")) {
    cs.registerOutParameter(1, Types.INTEGER);
    cs.setInt(2, socioId);
    cs.execute();
    int abiertos = cs.getInt(1);
}
```

Centralizan reglas de negocio cerca de los datos y reducen viajes por la red, pero atan la aplicación a un gestor concreto y son más difíciles de versionar y probar.

{{< practicas "2.10" >}}

## 11. Pool de conexiones

Abrir una conexión cuesta decenas de milisegundos (red, autenticación, sesión). Una aplicación con muchos usuarios no puede abrir una por petición. Un **{{< g "pool" "pool" >}}** mantiene unas cuantas conexiones abiertas y las presta: `close()` no cierra la conexión, la devuelve al pool. En Java el más usado es **{{< g "hikari" "HikariCP" >}}**, y se usa a través de la interfaz estándar `DataSource`:

```java
HikariConfig cfg = new HikariConfig();
cfg.setJdbcUrl("jdbc:postgresql://localhost:5432/ludoteca");
cfg.setUsername(System.getenv("DB_USER"));
cfg.setPassword(System.getenv("DB_PASS"));
cfg.setMaximumPoolSize(10);
DataSource ds = new HikariDataSource(cfg);

try (Connection con = ds.getConnection()) { /* ... */ }   // préstamo y devolución al pool
```

{{< ilustra id="ud02-pool" alt="Un pool tiene cuatro conexiones ya abiertas con la base de datos. Dos peticiones usan una cada una. Al hacer close, la conexión no se cierra: vuelve al pool para la siguiente petición." pie="close() devuelve la conexión al pool; no la cierra." >}}

{{< practicas "2.11" >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Qué tipo de gestor usarías para las pruebas automáticas de una aplicación que en producción usa PostgreSQL, si quieres que las pruebas no necesiten instalar nada?"
  options: ["Oracle", "Un gestor embebido como H2", "MariaDB en otro servidor", "Ficheros CSV"]
  answer: 1
  explain: "H2 se añade como dependencia y puede crear la base de datos en memoria; incluso tiene un modo de compatibilidad con PostgreSQL."
- q: "¿Qué devuelve executeUpdate en un UPDATE?"
  options: ["Un ResultSet", "El número de filas afectadas", "true o false", "La clave generada"]
  answer: 1
  explain: "executeUpdate devuelve un int con las filas insertadas, modificadas o borradas."
- q: "Lees con getInt una columna que vale NULL. ¿Qué obtienes?"
  options: ["null", "Una SQLException", "0", "-1"]
  answer: 2
  explain: "getInt devuelve un primitivo; hay que comprobar wasNull() o usar getObject(col, Integer.class)."
- q: "¿Por qué PreparedStatement evita la inyección SQL?"
  options: ["Porque cifra la consulta", "Porque los valores se envían separados de la sentencia y nunca se interpretan como SQL", "Porque solo admite SELECT", "Porque filtra las comillas"]
  answer: 1
  explain: "La sentencia se analiza con los ? y luego se le pasan los valores como datos."
- q: "Insertas un préstamo con autocommit desactivado y el programa termina sin llamar a commit. ¿Qué pasa con el préstamo?"
  options: ["Se guarda", "Se pierde: la transacción se deshace al cerrar sin commit", "Se guarda a medias", "Queda bloqueado para siempre"]
  answer: 1
  explain: "Sin commit la transacción no se confirma; la mayoría de drivers hacen rollback al cerrar."
- q: "En una aplicación con pool, ¿qué hace con.close()?"
  options: ["Cierra la conexión con el servidor", "Devuelve la conexión al pool", "Nada", "Cierra todas las conexiones del pool"]
  answer: 1
  explain: "El DataSource del pool envuelve la conexión real; close() la devuelve para reutilizarla."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud02-conectores/ud02-juego/): quiz, parejas y caza de errores.
