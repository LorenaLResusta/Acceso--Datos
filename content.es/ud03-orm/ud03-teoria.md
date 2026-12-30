---
title: "UD03 · Teoría"
weight: 1
bookToc: true
---

# UD03 · Mapeo objeto-relacional (ORM)

## Resumen del tema

Un **{{< g "orm" "ORM" >}}** (*Object-Relational Mapping*) es una herramienta que guarda y recupera objetos en una base de datos relacional sin que escribas el SQL de cada operación. Tú describes la correspondencia entre clases y tablas (con **anotaciones** o con **ficheros XML de mapeo**) y el ORM genera las sentencias, convierte los tipos, sigue las relaciones entre objetos y detecta qué ha cambiado para guardarlo. En Java el estándar es **Jakarta Persistence ({{< g "jpa" "JPA" >}})** y su implementación más usada es **{{< g "hibernate" "Hibernate" >}} ORM**. Es lo que hay debajo de Spring Data JPA, que usarás en cuanto hagas una aplicación web con Spring Boot.

{{< ra "RA3" >}}

> [!TIP]
> **Desde cero.** Con {{< g "jdbc" "JDBC" >}} eres tú quien desmonta el objeto `Socio` en columnas y lo vuelve a montar. Con un ORM le das al ORM el plano del mueble (el mapeo) y él lo monta y desmonta cada vez. Sigue habiendo tablas y SQL; simplemente lo escribe otro.

### Objetivos de aprendizaje

- Explicar qué problema resuelve un ORM y sus inconvenientes.
- Instalar y configurar Hibernate como proveedor de JPA.
- Definir el mapeo de {{< g "entidad" "entidades" >}} y relaciones con anotaciones y con XML.
- Aplicar persistencia a los objetos y entender su ciclo de vida.
- Desarrollar aplicaciones que modifican, recuperan y consultan objetos persistentes.
- Gestionar {{< g "transaccion" "transacciones" >}} y evitar los errores típicos de rendimiento.

---

## 1. El desajuste objeto-relacional

| Mundo de objetos | Mundo relacional |
|---|---|
| Identidad: dos referencias al mismo objeto (`==`) | Identidad: clave primaria |
| Herencia (`Juego` → `JuegoCartas`) | No existe: hay que simularla con tablas |
| Asociaciones con referencias y colecciones (`socio.getPrestamos()`) | Claves ajenas y `JOIN` |
| Navegación de un objeto a otro | Consultas que combinan tablas |
| Tipos ricos (`LocalDate`, `enum`, objetos valor) | Tipos SQL |

{{< ilustra id="ud03-desajuste" alt="A la izquierda, dos objetos: un Socio con una lista de Préstamos, unidos por una referencia. A la derecha, dos tablas: socio y prestamo, unidas por la clave ajena socio_id. El ORM traduce de un lado a otro." pie="El mismo dato en dos formas; el ORM hace de traductor." >}}

Un ORM resuelve estas diferencias de forma declarativa. Ventajas: mucho menos código, independencia del gestor (cambiar de PostgreSQL a MariaDB es cambiar el dialecto), caché, {{< g "lazy" "carga perezosa" >}} y detección automática de cambios. Inconvenientes: una capa más que aprender, SQL generado que a veces no es el óptimo y problemas de rendimiento difíciles de ver si no sabes lo que pasa por debajo.

## 2. JPA e Hibernate

**JPA** es una **especificación**: define las anotaciones (`@Entity`, `@Id`…), la interfaz `EntityManager` y el lenguaje {{< g "jpql" "JPQL" >}}. Desde 2020 vive en la Eclipse Foundation con el nombre **Jakarta Persistence** y el paquete `jakarta.persistence` (antes `javax.persistence`). Hay varias **implementaciones** (proveedores): **Hibernate ORM**, EclipseLink y OpenJPA. Si programas contra JPA, puedes cambiar de proveedor.

```mermaid
flowchart TB
    A[Tu código<br/>entidades + EntityManager] --> B[Jakarta Persistence<br/>API estándar]
    B --> C[Hibernate ORM<br/>proveedor]
    C --> D[JDBC + driver]
    D --> E[(PostgreSQL / H2 / MariaDB)]
```

{{< practicas "3.2" >}}

## 3. Instalación y configuración

**Instalar** la herramienta es añadir dos dependencias: Hibernate (que trae la API de JPA) y el driver del gestor.

```xml
<dependency>
  <groupId>org.hibernate.orm</groupId>
  <artifactId>hibernate-core</artifactId>
  <version>7.0.0.Final</version>
</dependency>
<dependency>
  <groupId>org.postgresql</groupId>
  <artifactId>postgresql</artifactId>
  <version>42.7.4</version>
</dependency>
```

**Configurar** es escribir `src/main/resources/META-INF/persistence.xml`, que define una **unidad de persistencia**: qué clases se mapean y cómo conectarse.

```xml
<persistence xmlns="https://jakarta.ee/xml/ns/persistence" version="3.2">
  <persistence-unit name="ludoteca" transaction-type="RESOURCE_LOCAL">
    <class>es.ludoteca.modelo.Socio</class>
    <class>es.ludoteca.modelo.Juego</class>
    <class>es.ludoteca.modelo.Prestamo</class>
    <properties>
      <property name="jakarta.persistence.jdbc.url" value="jdbc:postgresql://localhost:5432/ludoteca"/>
      <property name="jakarta.persistence.jdbc.user" value="ludoteca"/>
      <property name="jakarta.persistence.jdbc.password" value="ludoteca"/>
      <!-- create | drop-and-create | update (solo Hibernate) | validate | none -->
      <property name="jakarta.persistence.schema-generation.database.action" value="drop-and-create"/>
      <property name="hibernate.show_sql" value="true"/>
      <property name="hibernate.format_sql" value="true"/>
    </properties>
  </persistence-unit>
</persistence>
```

```java
EntityManagerFactory emf = Persistence.createEntityManagerFactory("ludoteca");   // una vez, es costosa
EntityManager em = emf.createEntityManager();                                    // una por unidad de trabajo
```

> [!WARNING]
> `drop-and-create` **borra las tablas** en cada arranque: perfecto para practicar, desastroso en producción. En un proyecto real se usa `validate` o `none` y la estructura se gestiona con migraciones (Flyway).

{{< practicas "3.3" >}}

## 4. Entidades y anotaciones

Una **entidad** es una clase cuyas instancias se guardan en la base de datos. Necesita `@Entity`, un `@Id` y un constructor sin argumentos.

```java
@Entity
@Table(name = "juego")
public class Juego {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    @Column(nullable = false, length = 120)
    private String titulo;

    @Column(name = "jugadores_min") private int jugadoresMin;
    @Column(name = "jugadores_max") private int jugadoresMax;

    @Enumerated(EnumType.STRING)
    private Estado estado = Estado.DISPONIBLE;           // se guarda "DISPONIBLE", no 0

    @ElementCollection
    @CollectionTable(name = "juego_categoria", joinColumns = @JoinColumn(name = "juego_id"))
    @Column(name = "categoria")
    private Set<String> categorias = new HashSet<>();

    @Transient
    private int vecesConsultado;                          // no se guarda

    protected Juego() {}                                  // obligatorio para JPA
    public Juego(String titulo, int min, int max) { ... }
    // getters y setters
}
```

| Anotación | Para qué |
|---|---|
| `@Entity`, `@Table` | la clase es persistente y en qué tabla |
| `@Id`, `@GeneratedValue` | clave primaria y cómo se genera (`IDENTITY`, `SEQUENCE`, `UUID`) |
| `@Column` | nombre, longitud, `nullable`, `unique` |
| `@Enumerated`, `@Lob`, `@Transient` | tipos especiales y atributos no persistentes |
| `@Embedded`, `@Embeddable` | objeto valor guardado en las columnas de la misma tabla (una `Direccion`) |
| `@ElementCollection` | colección de valores simples en una tabla aparte |
| `@Version` | bloqueo optimista |

### Mapeo con ficheros XML

JPA también admite el mapeo en un fichero `orm.xml`, sin tocar las clases. Es útil cuando no puedes modificar el código del modelo (viene de una biblioteca) o quieres separar el modelo de la persistencia. Lo que ponga el XML **prevalece** sobre las anotaciones. Hibernate tiene además su formato histórico `*.hbm.xml`, que verás en proyectos antiguos.

```xml
<entity-mappings xmlns="https://jakarta.ee/xml/ns/persistence/orm" version="3.2">
  <entity class="es.ludoteca.modelo.Socio">
    <table name="socio"/>
    <attributes>
      <id name="id"><generated-value strategy="IDENTITY"/></id>
      <basic name="nombre"><column nullable="false" length="80"/></basic>
      <basic name="email"><column unique="true"/></basic>
    </attributes>
  </entity>
</entity-mappings>
```

{{< practicas "3.4" >}}

## 5. Relaciones

| Relación | Anotación | Ejemplo | En la base de datos |
|---|---|---|---|
| Muchos a uno | `@ManyToOne` | muchos `Prestamo` → un `Socio` | clave ajena en `prestamo` |
| Uno a muchos | `@OneToMany(mappedBy=…)` | un `Socio` → sus `Prestamo` | la misma clave ajena, vista desde el otro lado |
| Uno a uno | `@OneToOne` | `Socio` → `Carnet` | clave ajena única |
| Muchos a muchos | `@ManyToMany` | `Juego` ↔ `Autor` | tabla intermedia |

```java
@Entity
public class Prestamo {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Integer id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "socio_id")
    private Socio socio;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "juego_id")
    private Juego juego;

    private LocalDate salida;
    private LocalDate devolucion;
}

@Entity
public class Socio {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Integer id;
    private String nombre;

    @OneToMany(mappedBy = "socio", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Prestamo> prestamos = new ArrayList<>();

    public void prestar(Juego j) {                     // mantiene los dos lados sincronizados
        Prestamo p = new Prestamo(this, j, LocalDate.now());
        prestamos.add(p);
    }
}
```

En una relación bidireccional, el lado con `mappedBy` es el **inverso**: Hibernate solo mira el lado **propietario** (el que tiene la clave ajena) para guardar. Por eso conviene escribir métodos que actualicen los dos lados a la vez.

**Herencia.** JPA ofrece tres estrategias: `SINGLE_TABLE` (una tabla con columna discriminadora; rápida, con columnas a `NULL`), `JOINED` (una tabla por clase unida por clave; normalizada, más `JOIN`) y `TABLE_PER_CLASS` (una tabla completa por clase concreta).

{{< practicas "3.5" >}}

## 6. Ciclo de vida y `EntityManager`

```mermaid
stateDiagram-v2
    [*] --> Nuevo: new Juego()
    Nuevo --> Gestionado: persist()
    Gestionado --> Desconectado: close() / clear() / detach()
    Desconectado --> Gestionado: merge()
    Gestionado --> Eliminado: remove()
    Eliminado --> [*]: commit
    [*] --> Gestionado: find() / consulta
```

El `EntityManager` mantiene un **{{< g "contexto" "contexto de persistencia" >}}**: el conjunto de objetos **gestionados**. Mientras un objeto está gestionado, cualquier cambio en sus atributos se guarda solo al hacer *commit* (*dirty checking*): **no hay método `update`**.

```java
EntityManager em = emf.createEntityManager();
EntityTransaction tx = em.getTransaction();
try {
    tx.begin();
    Juego j = new Juego("Azul", 2, 4);
    em.persist(j);                           // INSERT al hacer flush/commit
    Socio s = em.find(Socio.class, 3);       // SELECT por clave
    s.setEmail("nuevo@example.com");         // UPDATE automático al hacer commit
    em.remove(em.find(Juego.class, 9));      // DELETE
    tx.commit();
} catch (RuntimeException e) {
    if (tx.isActive()) tx.rollback();
    throw e;
} finally {
    em.close();
}
```

{{< practicas "3.6" >}}

## 7. Consultas

**JPQL** es parecido a SQL, pero trabaja con **entidades y atributos**, no con tablas y columnas. Hibernate lo traduce al SQL del gestor.

```java
List<Juego> paraDos = em.createQuery("""
        SELECT j FROM Juego j
        WHERE j.jugadoresMin <= :n AND j.jugadoresMax >= :n
        ORDER BY j.titulo""", Juego.class)
    .setParameter("n", 2)
    .getResultList();

List<Prestamo> vencidos = em.createQuery("""
        SELECT p FROM Prestamo p JOIN FETCH p.socio JOIN FETCH p.juego
        WHERE p.devolucion IS NULL AND p.salida < :limite""", Prestamo.class)
    .setParameter("limite", LocalDate.now().minusDays(15))
    .getResultList();

record Ranking(String titulo, long veces) {}
List<Ranking> top = em.createQuery("""
        SELECT new es.ludoteca.Ranking(p.juego.titulo, COUNT(p))
        FROM Prestamo p GROUP BY p.juego.titulo ORDER BY COUNT(p) DESC""", Ranking.class)
    .setMaxResults(5)
    .getResultList();
```

Otras formas de consultar:

- **Consultas con nombre** (`@NamedQuery`): JPQL definido en la entidad y validado al arrancar.
- **Criteria API**: consultas construidas con objetos Java, útiles cuando los filtros son dinámicos.
- **SQL nativo** (`createNativeQuery`): para lo que JPQL no tiene (funciones propias del gestor, `WITH RECURSIVE`…). El resultado se puede mapear a entidades.

```java
List<Juego> r = em.createNativeQuery(
        "SELECT * FROM juego WHERE titulo ILIKE ?1", Juego.class)
    .setParameter(1, "%" + texto + "%")
    .getResultList();
```

> [!TIP]
> **Activa el registro de SQL mientras aprendes.** Ver las consultas que lanza Hibernate es la mejor forma de descubrir que hace cincuenta donde esperabas una.

{{< practicas "3.7" >}}

## 8. Transacciones, carga perezosa y rendimiento

Toda modificación va dentro de una **transacción**. En aplicaciones Java SE (como las nuestras) la controlas tú con `EntityTransaction`; en servidores de aplicaciones o Spring se usa `@Transactional` y la gestiona el contenedor.

**Bloqueo optimista.** Si dos usuarios editan el mismo juego, el segundo en guardar pisaría al primero. Con un atributo `@Version int version`, Hibernate añade `WHERE version = ?` al `UPDATE` y lanza `OptimisticLockException` si alguien lo cambió antes. El **pesimista** (`em.find(Juego.class, id, LockModeType.PESSIMISTIC_WRITE)`) equivale al `FOR UPDATE` de la UD02.

**Carga perezosa (*lazy*).** Con `FetchType.LAZY` la colección o el objeto relacionado no se carga hasta que se usa. Ahorra consultas, pero si cierras el `EntityManager` antes de usarlo obtienes `LazyInitializationException`.

**El {{< g "n1" "problema N+1" >}}.** Listas 100 préstamos y, para cada uno, muestras el nombre del socio: Hibernate hace 1 consulta para los préstamos y 100 más para los socios. Se resuelve con `JOIN FETCH` en la consulta o con un *entity graph*. Activa `hibernate.show_sql` mientras desarrollas y cuenta las consultas.

{{< ilustra id="ud03-n1" alt="Problema N más 1: para listar 50 socios con sus préstamos, la carga perezosa hace una consulta para los socios y otra por cada socio, 51 en total. Con JOIN FETCH se hace una sola." pie="51 viajes a la base de datos o uno solo." >}}

> [!NOTE]
> En el mundo profesional casi nadie usa `EntityManager` directamente: **Spring Data JPA** genera los repositorios a partir de interfaces (`List<Juego> findByTituloContaining(String t)`). Pero por debajo es exactamente lo que has visto aquí, y cuando algo va lento o falla, hay que bajar a este nivel.

{{< practicas "3.8" >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Qué es Hibernate respecto a JPA?"
  options: ["Una alternativa incompatible", "Una implementación (proveedor) de la especificación", "Un gestor de bases de datos", "Un driver JDBC"]
  answer: 1
  explain: "JPA define la API; Hibernate, EclipseLink u OpenJPA la implementan."
- q: "Cargas un socio con find, cambias su email con setEmail y haces commit sin llamar a ningún otro método. ¿Qué pasa?"
  options: ["Nada, falta llamar a update", "Se guarda el cambio, porque el objeto está gestionado", "Error: hay que llamar a persist", "Se crea un socio nuevo"]
  answer: 1
  explain: "El dirty checking detecta los cambios en objetos gestionados y genera el UPDATE en el commit."
- q: "¿En qué lado de una relación bidireccional Socio–Prestamo va mappedBy?"
  options: ["En @ManyToOne de Prestamo", "En @OneToMany de Socio", "En los dos", "En ninguno"]
  answer: 1
  explain: "El propietario es Prestamo, que tiene la clave ajena; el lado inverso (Socio) lleva mappedBy."
- q: "Listas 50 préstamos y para cada uno lees p.getJuego().getTitulo() con carga perezosa. ¿Cuántas consultas puede lanzar Hibernate?"
  options: ["1", "2", "Hasta 51", "50"]
  answer: 2
  explain: "Es el problema N+1: una para los préstamos y una por cada juego distinto. Se evita con JOIN FETCH."
- q: "¿Para qué sirve un atributo con @Version?"
  options: ["Para guardar la versión de Hibernate", "Para el bloqueo optimista", "Para las migraciones", "Para la auditoría"]
  answer: 1
  explain: "Hibernate comprueba la versión al actualizar y lanza OptimisticLockException si otro la cambió."
- q: "¿Qué valor de schema-generation NO deberías usar nunca en producción?"
  options: ["validate", "none", "drop-and-create", "Ninguno es peligroso"]
  answer: 2
  explain: "drop-and-create borra todas las tablas y sus datos en cada arranque."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud03-orm/ud03-juego/): quiz, parejas y caza de errores.
