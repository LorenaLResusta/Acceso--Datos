---
title: "UD04 · Teoría"
weight: 1
bookToc: true
---

# UD04 · Bases de datos objeto-relacionales y orientadas a objetos

## Resumen del tema

Las bases de datos relacionales obligan a repartir cada objeto en filas de varias tablas. A finales de los años 80 aparecieron dos respuestas. Las **bases de datos orientadas a objetos (BDOO)** guardan directamente los objetos del lenguaje, con sus referencias. Las **bases de datos {{< g "objrel" "objeto-relacionales" >}} (BDOR)** amplían el modelo relacional con **tipos definidos por el usuario**, **colecciones**, **herencia** y **métodos**, y el estándar SQL:1999 recogió esas extensiones. Hoy las BDOO puras son un nicho, pero muchas de sus ideas viven en PostgreSQL, Oracle y en los {{< g "orm" "ORM" >}}. En esta unidad usas las dos: PostgreSQL como objeto-relacional y **{{< g "objectdb" "ObjectDB" >}}** como orientada a objetos.

{{< ra "RA4" >}}

> [!TIP]
> **Desde cero.** En una base relacional, la dirección de un socio son tres columnas sueltas: calle, ciudad, código postal. En una objeto-relacional es **una columna de tipo `direccion`** con tres campos dentro. En una orientada a objetos ni siquiera hay columnas: guardas el objeto `Socio` y su `Direccion` viaja con él.

### Objetivos de aprendizaje

- Identificar las ventajas e inconvenientes de las bases de datos que almacenan objetos.
- Establecer y cerrar conexiones con una BDOR y una BDOO.
- Gestionar la persistencia de objetos simples y estructurados.
- Consultar y modificar los objetos almacenados.
- Gestionar {{< g "transaccion" "transacciones" >}} y probar las aplicaciones.

---

## 1. Tres modelos

| | Relacional | Objeto-relacional | Orientado a objetos |
|---|---|---|---|
| **Unidad de almacenamiento** | fila de una tabla | fila con columnas de tipos complejos | objeto |
| **Relaciones** | claves ajenas | claves ajenas y referencias (`REF`) | referencias directas entre objetos |
| **Tipos** | predefinidos | predefinidos + definidos por el usuario | los del lenguaje |
| **Lenguaje de consulta** | SQL | SQL:1999 y extensiones | OQL, JPQL o API del lenguaje |
| **Ejemplos** | MariaDB, SQLite | PostgreSQL, Oracle, IBM Db2 | ObjectDB, db4o (abandonada), Versant, GemStone/S |

### Ventajas e inconvenientes de almacenar objetos

| Ventajas | Inconvenientes |
|---|---|
| Desaparece (o se reduce) el desajuste objeto-relacional | Menos estandarización: cada producto tiene su API y su lenguaje |
| Objetos estructurados en una sola lectura, sin `JOIN` | Las BDOO puras tienen poca comunidad y pocas herramientas |
| Modelado más natural: herencia, colecciones, métodos | Atan los datos a un lenguaje (las BDOO Java guardan clases Java) |
| Buen rendimiento navegando entre objetos relacionados | Consultas *ad hoc* e informes más limitados que con SQL |
| En las BDOR, se conserva todo SQL | Los tipos complejos complican la normalización y la portabilidad |

En los años 90 el grupo **ODMG** publicó un estándar para BDOO con el lenguaje de consulta **OQL**. No llegó a imponerse, pero JDO y después {{< g "jpa" "JPA" >}} heredaron muchas de sus ideas, y por eso ObjectDB se usa con la misma API que {{< g "hibernate" "Hibernate" >}}.

{{< practicas "4.1" >}}

## 2. PostgreSQL como base objeto-relacional

### Tipos compuestos

```sql
CREATE TYPE direccion AS (
  calle  VARCHAR(100),
  ciudad VARCHAR(60),
  cp     CHAR(5)
);

CREATE TABLE socio (
  id        INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  nombre    VARCHAR(80) NOT NULL,
  domicilio direccion
);

INSERT INTO socio (nombre, domicilio)
VALUES ('Ana Martí', ROW('C/ de la Reina 12', 'València', '46011'));

SELECT nombre, (domicilio).ciudad FROM socio WHERE (domicilio).cp LIKE '460%';
UPDATE socio SET domicilio.cp = '46012' WHERE id = 1;
```

### Arrays

```sql
CREATE TABLE juego (
  id         INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  titulo     VARCHAR(120) NOT NULL,
  categorias TEXT[] NOT NULL DEFAULT '{}',
  puntuaciones SMALLINT[]
);

INSERT INTO juego (titulo, categorias) VALUES ('Catán', ARRAY['estrategia', 'comercio']);
SELECT titulo FROM juego WHERE 'estrategia' = ANY(categorias);
SELECT titulo FROM juego WHERE categorias @> ARRAY['familiar'];
UPDATE juego SET categorias = array_append(categorias, 'clásico') WHERE id = 1;
```

### Herencia de tablas

```sql
CREATE TABLE juego_cartas  (num_cartas SMALLINT)       INHERITS (juego);
CREATE TABLE juego_tablero (tablero    VARCHAR(20))    INHERITS (juego);

SELECT titulo FROM juego;          -- incluye los juegos de cartas y de tablero
SELECT titulo FROM ONLY juego;     -- solo los de la tabla padre
```

{{< ilustra id="ud04-herencia" alt="La tabla juego es la padre y juego_cartas y juego_tablero heredan sus columnas. SELECT sobre juego devuelve las filas de las tres. SELECT con ONLY devuelve solo las de la tabla padre." pie="Sin ONLY salen también las filas de las hijas." >}}

> [!WARNING]
> La herencia de tablas de PostgreSQL **no hereda** claves primarias, únicas ni ajenas: un `id` puede repetirse entre la tabla padre y una hija. Por eso se usa poco para modelar; su uso principal fue el particionado, que hoy tiene una sintaxis propia (`PARTITION BY`).

### Funciones sobre tipos

Las funciones hacen de **métodos**:

```sql
CREATE FUNCTION etiqueta(d direccion) RETURNS TEXT AS $$
  SELECT d.calle || ', ' || d.cp || ' ' || d.ciudad;
$$ LANGUAGE sql IMMUTABLE;

SELECT nombre, etiqueta(domicilio) FROM socio;
```

**Oracle** va más allá: `CREATE TYPE ... AS OBJECT` con métodos `MEMBER`, tablas de objetos, referencias `REF` y colecciones `VARRAY` y `NESTED TABLE`. Si trabajas con Oracle verás esa sintaxis; los conceptos son los mismos.

### Acceso desde Java

{{< g "jdbc" "JDBC" >}} tiene tipos para esto: `java.sql.Array` para arrays y `java.sql.Struct` para {{< g "compuesto" "tipos compuestos" >}} (con soporte desigual según el driver; con PostgreSQL es más práctico leer el compuesto campo a campo).

```java
// Escribir un array
try (PreparedStatement ps = con.prepareStatement(
        "INSERT INTO juego (titulo, categorias) VALUES (?, ?)")) {
    ps.setString(1, "Azul");
    ps.setArray(2, con.createArrayOf("text", new String[]{"abstracto", "familiar"}));
    ps.executeUpdate();
}
// Leer un array y un compuesto
try (Statement st = con.createStatement();
     ResultSet rs = st.executeQuery(
         "SELECT s.nombre, (s.domicilio).calle, (s.domicilio).ciudad, (s.domicilio).cp FROM socio s")) {
    while (rs.next()) {
        Direccion d = new Direccion(rs.getString(2), rs.getString(3), rs.getString(4));
    }
}
```

Hibernate 6 y 7 mapean arrays directamente (`List<String>` con `@JdbcTypeCode(SqlTypes.ARRAY)`) y tipos compuestos de PostgreSQL con `@Struct` sobre un `@Embeddable`.

{{< practicas "4.2" >}}

## 3. Bases de datos orientadas a objetos: ObjectDB

**ObjectDB** es una BDOO para Java que se usa con la API estándar **JPA** (y JDO). No hay tablas ni `persistence.xml` obligatorio: la base de datos es un fichero `.odb` y guarda los objetos de las clases `@Entity` tal como están, incluidos objetos embebidos y colecciones.

> [!NOTE]
> ObjectDB es un producto comercial con una **versión gratuita** limitada (10 clases de {{< g "entidad" "entidad" >}} y un millón de objetos por base de datos), suficiente para el aula. Se descarga de su web o de su repositorio {{< g "maven" "Maven" >}} propio, no de Maven Central.

### Conectar y cerrar

```java
EntityManagerFactory emf = Persistence.createEntityManagerFactory("objectdb:datos/ludoteca.odb");
EntityManager em = emf.createEntityManager();
try {
    // trabajo
} finally {
    em.close();
    emf.close();     // cierra el fichero de la base de datos
}
```

Con `objectdb://servidor:6136/ludoteca.odb;user=admin;password=admin` se conecta a un servidor ObjectDB en vez de abrir el fichero.

### Objetos simples y estructurados

Un **objeto simple** solo tiene atributos de tipos básicos. Uno **estructurado** contiene otros objetos o colecciones.

```java
@Embeddable
public class Direccion { String calle; String ciudad; String cp; }

@Entity
public class Socio {
    @Id @GeneratedValue long id;
    String nombre;
    Direccion domicilio;                   // objeto embebido: se guarda dentro del socio
    List<String> telefonos = new ArrayList<>();
    @OneToMany(mappedBy = "socio") List<Prestamo> prestamos = new ArrayList<>();
}

em.getTransaction().begin();
Socio s = new Socio("Ana Martí", new Direccion("C/ de la Reina 12", "València", "46011"));
s.telefonos.add("600111222");
em.persist(s);                             // guarda el socio con su dirección y teléfonos
em.getTransaction().commit();
```

Por defecto ObjectDB aplica **persistencia por alcance**: los objetos referenciados desde uno persistente también se guardan si la relación tiene cascada.

### Consultas, modificaciones y transacciones

Las consultas son {{< g "jpql" "JPQL" >}}, igual que en la UD03, porque la API es la misma:

```java
List<Socio> deValencia = em.createQuery(
        "SELECT s FROM Socio s WHERE s.domicilio.ciudad = :c", Socio.class)
    .setParameter("c", "València").getResultList();

em.getTransaction().begin();
for (Socio s : deValencia) s.domicilio.cp = s.domicilio.cp.trim();   // modificar = cambiar el objeto
em.getTransaction().commit();
```

Las transacciones son {{< g "acid" "ACID" >}} y se controlan con `EntityTransaction` (`begin`, `commit`, `rollback`). ObjectDB trae un **explorador** gráfico (`explorer.jar`) para ver los objetos guardados y lanzar consultas.

{{< practicas "4.3" >}}

## 4. ¿Cuándo usar cada una?

| Situación | Elección razonable |
|---|---|
| Aplicación de gestión con informes y muchos usuarios | relacional (con ORM) |
| Datos relacionales con algún atributo multivalor o estructurado (etiquetas, direcciones) | objeto-relacional: arrays y tipos de PostgreSQL |
| Modelo de objetos muy complejo, navegado desde una única aplicación Java (CAD, simulación) | orientada a objetos |
| Documentos de estructura variable, intercambio con la web | documental (UD05) |

> [!TIP]
> **Pregúntate quién más va a leer esos datos.** Si solo los usa tu programa, un tipo propio es cómodo. Si también los lee otra aplicación o un informe, la tabla de siempre evita problemas.

{{< practicas "4.4" >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Qué estándar SQL incorporó los tipos definidos por el usuario, la herencia y las colecciones?"
  options: ["SQL-86", "SQL-92", "SQL:1999", "SQL:2016"]
  answer: 2
  explain: "SQL:1999 (SQL3) añadió las características objeto-relacionales."
- q: "En PostgreSQL, ¿qué devuelve SELECT titulo FROM ONLY juego si existen tablas hijas con INHERITS?"
  options: ["Todos los juegos", "Solo las filas de la tabla padre", "Solo las de las hijas", "Un error"]
  answer: 1
  explain: "ONLY excluye las tablas que heredan de juego."
- q: "¿Cuál es un inconveniente real de las bases de datos orientadas a objetos puras?"
  options: ["No admiten transacciones", "No pueden guardar colecciones", "Poca estandarización y herramientas, y datos atados al lenguaje", "Son siempre más lentas"]
  answer: 2
  explain: "Cada producto tiene su API; los objetos guardados son clases de un lenguaje concreto."
- q: "Un Socio con un objeto Direccion embebido y una lista de teléfonos es un objeto…"
  options: ["simple", "estructurado", "transitorio", "relacional"]
  answer: 1
  explain: "Contiene otros objetos y colecciones."
- q: "¿Qué API se usa para trabajar con ObjectDB desde Java?"
  options: ["JDBC", "JPA (y JDO)", "ODBC", "Solo una API propia"]
  answer: 1
  explain: "ObjectDB implementa JPA y JDO: las consultas son JPQL."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud04-bd-objetos/ud04-juego/): quiz, parejas y caza de errores.
