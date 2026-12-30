---
title: "UD06 · Teoría"
weight: 1
bookToc: true
---

# UD06 · Componentes de acceso a datos

## Resumen del tema

Un **componente** es una pieza de software **reutilizable**, con una **interfaz** bien definida, que se puede **desplegar y sustituir** sin tocar a quien la usa. En el acceso a datos, el componente ofrece operaciones del negocio («prestar un juego», «buscar socios») y esconde el almacén: el resto de la aplicación no sabe si debajo hay {{< g "jdbc" "JDBC" >}}, {{< g "jpa" "JPA" >}} o {{< g "mongodb" "MongoDB" >}}. En Java se construyen con **interfaces**, los patrones **{{< g "dao" "DAO" >}}** y **repositorio**, **{{< g "javabean" "JavaBeans" >}}**, **{{< g "di" "inyección de dependencias" >}}** y se empaquetan como **bibliotecas {{< g "maven" "Maven" >}}**. Es la unidad que junta todo el curso.

{{< ra "RA6" >}}

> [!TIP]
> **Desde cero.** Un enchufe de la pared es un componente: tiene una interfaz estándar y te da igual que la electricidad venga de una central solar o eólica. Si mañana la compañía cambia de central, no cambias las lámparas.

### Objetivos de aprendizaje

- Valorar las ventajas e inconvenientes de la programación orientada a componentes.
- Identificar las herramientas de desarrollo de componentes.
- Programar componentes que gestionan datos en ficheros, con conectores, con {{< g "orm" "ORM" >}}, en bases de objetos y en bases documentales.
- Probar y documentar los componentes.
- Integrarlos en aplicaciones.

---

## 1. Programación orientada a componentes

### Características de un componente

| Característica | Qué significa |
|---|---|
| **Interfaz definida** | se usa solo a través de sus operaciones públicas, documentadas |
| **Encapsulación** | oculta cómo lo hace (el almacén, el SQL, la conexión) |
| **Reutilizable** | sirve en más de una aplicación |
| **Sustituible** | otra implementación con la misma interfaz lo puede reemplazar |
| **Independiente** | se compila, prueba, versiona y distribuye por separado |
| **Configurable** | se adapta con propiedades (URL, usuario, tamaño del pool) sin recompilar |

| Ventajas | Inconvenientes |
|---|---|
| Reutilización: se escribe una vez y se usa en varios proyectos | Diseñar bien la interfaz cuesta; cambiarla después rompe a todos sus usuarios |
| Mantenimiento: cada pieza se cambia sin tocar las demás | Más capas y más ficheros: puede parecer excesivo en programas pequeños |
| Pruebas: se prueba aislado y se sustituye por un doble en las pruebas de otros | Gestión de versiones y dependencias entre componentes |
| Trabajo en equipo: cada equipo se encarga de uno | Una abstracción muy genérica puede esconder capacidades del almacén |

{{< practicas "6.1" >}}

## 2. JavaBeans

Un **JavaBean** es una clase que sigue unas convenciones para que las herramientas puedan manejarla sin conocerla:

- constructor público sin argumentos;
- **propiedades** accesibles con `getX` / `setX` (o `isX` para `boolean`);
- `Serializable`;
- opcionalmente, **eventos** de cambio de propiedad (`PropertyChangeSupport`).

```java
public class ConfigAlmacen implements Serializable {
    private final PropertyChangeSupport pcs = new PropertyChangeSupport(this);
    private String tipo = "h2";
    private String url;

    public ConfigAlmacen() {}
    public String getTipo() { return tipo; }
    public void setTipo(String nuevo) {
        String viejo = this.tipo;
        this.tipo = nuevo;
        pcs.firePropertyChange("tipo", viejo, nuevo);   // avisa a quien escuche
    }
    public void addPropertyChangeListener(PropertyChangeListener l) { pcs.addPropertyChangeListener(l); }
    // getUrl, setUrl...
}
```

Nacieron para los editores visuales de interfaces, pero sus convenciones están por todas partes: JPA, {{< g "jaxb" "JAXB" >}}, {{< g "jackson" "Jackson" >}} y Spring leen y escriben propiedades siguiendo exactamente estas reglas. Los antiguos **Enterprise JavaBeans (EJB)** son otra cosa: componentes de servidor de Jakarta EE.

{{< practicas "6.2" >}}

## 3. DAO y repositorio

El patrón **DAO** (*Data Access Object*) separa el acceso a datos en una interfaz por entidad con operaciones CRUD. El **repositorio** (de *Domain-Driven Design*) es parecido, pero habla el idioma del negocio y se comporta como una colección de objetos.

```java
public interface JuegoRepositorio {
    Juego guardar(Juego j);
    Optional<Juego> buscarPorId(int id);
    List<Juego> buscarParaJugadores(int n);
    List<Juego> buscarPorCategoria(String categoria);
    void borrar(int id);
}

public interface PrestamoServicio {                  // regla de negocio por encima de los repositorios
    Prestamo prestar(int socioId, int juegoId) throws LudotecaException;
    void devolver(int prestamoId);
}
```

```mermaid
classDiagram
    class JuegoRepositorio {
      <<interface>>
      guardar(Juego)
      buscarPorId(int)
      buscarParaJugadores(int)
    }
    JuegoRepositorio <|.. JuegoRepositorioFicheros
    JuegoRepositorio <|.. JuegoRepositorioJdbc
    JuegoRepositorio <|.. JuegoRepositorioJpa
    JuegoRepositorio <|.. JuegoRepositorioObjectDb
    JuegoRepositorio <|.. JuegoRepositorioMongo
    App --> JuegoRepositorio : usa solo la interfaz
```

Cada implementación es lo que has hecho en una unidad: `JuegoRepositorioFicheros` (UD01), `JuegoRepositorioJdbc` (UD02), `JuegoRepositorioJpa` (UD03), `JuegoRepositorioObjectDb` (UD04) y `JuegoRepositorioMongo` (UD05). Un detalle importante: las excepciones de cada tecnología (`IOException`, `SQLException`, `PersistenceException`, `MongoException`) **no deben salir** del componente. Se traducen a una excepción propia (`AlmacenException`), o el usuario del componente tendría que conocer el almacén.

> [!TIP]
> **La prueba del cambio de base de datos.** Si para pasar de PostgreSQL a MongoDB tendrías que tocar algo más que el repositorio, se te ha escapado un detalle de JDBC fuera de su sitio.

{{< practicas "6.3" >}}

## 4. Elegir la implementación sin recompilar

La aplicación no debe hacer `new JuegoRepositorioJdbc()`: entonces sí conocería el almacén. Hay varias formas de desacoplarla:

**Factoría con configuración.** Una clase lee `almacen.properties` y crea la implementación adecuada.

{{< ilustra id="ud06-factoria" alt="La aplicación solo conoce la interfaz JuegoRepositorio. Una factoría lee almacen.properties y crea la implementación que diga: con ficheros, con JDBC o con MongoDB. Cambiar de almacén es cambiar una línea del fichero." pie="La aplicación habla con la interfaz; el fichero de configuración decide quién responde." >}}

```java
public static JuegoRepositorio crear(Properties cfg) {
    return switch (cfg.getProperty("almacen.tipo", "h2")) {
        case "ficheros" -> new JuegoRepositorioFicheros(Path.of(cfg.getProperty("almacen.carpeta")));
        case "h2", "postgres" -> new JuegoRepositorioJdbc(crearDataSource(cfg));
        case "jpa" -> new JuegoRepositorioJpa(Persistence.createEntityManagerFactory("ludoteca"));
        case "mongo" -> new JuegoRepositorioMongo(MongoClients.create(cfg.getProperty("almacen.url")));
        default -> throw new IllegalArgumentException("Almacén desconocido");
    };
}
```

**`ServiceLoader`.** El JDK busca implementaciones de una interfaz declaradas en `META-INF/services/es.ludoteca.JuegoRepositorioProveedor` dentro de los {{< g "jar" "JAR" >}} del *classpath*. Añadir un almacén nuevo es añadir un JAR, sin tocar la aplicación. Así se cargan, por ejemplo, los drivers JDBC.

**Inyección de dependencias.** Un contenedor (Spring, Jakarta CDI, Guice) crea los objetos y le pasa a cada uno lo que necesita. La clase solo declara lo que necesita en el constructor:

```java
public class PrestamoServicioImpl implements PrestamoServicio {
    private final JuegoRepositorio juegos;
    private final SocioRepositorio socios;
    public PrestamoServicioImpl(JuegoRepositorio juegos, SocioRepositorio socios) {
        this.juegos = juegos;
        this.socios = socios;
    }
}
```

{{< practicas "6.4" >}}

## 5. Herramientas de desarrollo de componentes

| Herramienta | Para qué |
|---|---|
| **IDE** (IntelliJ IDEA, Eclipse, VS Code) | crear, refactorizar y depurar; generar getters, setters e interfaces |
| **Maven** o **Gradle** | gestionar dependencias, compilar, probar, empaquetar en JAR y publicar |
| **Módulos multiproyecto de Maven** | un proyecto padre con módulos `ludoteca-api`, `ludoteca-jdbc`, `ludoteca-mongo`, `ludoteca-app` |
| **Sistema de módulos de Java** (`module-info.java`) | declarar qué paquetes exporta un componente y qué servicios ofrece |
| **JUnit 5**, **Mockito**, **Testcontainers** | pruebas unitarias, dobles de prueba y bases de datos reales en contenedores |
| **Javadoc** | documentación de la interfaz pública |
| **Spring Boot / Spring Data**, **Jakarta EE** | contenedores de componentes con inyección de dependencias y repositorios generados |
| **Repositorios de artefactos** (Maven Central, GitHub Packages, Nexus) | distribuir los componentes a otros proyectos |

Con **Spring Data**, la interfaz del repositorio basta: la implementación la genera el *framework* a partir del nombre de los métodos, para JPA, MongoDB y otros almacenes.

```java
public interface JuegoRepository extends JpaRepository<Juego, Integer> {
    List<Juego> findByJugadoresMinLessThanEqualAndJugadoresMaxGreaterThanEqual(int n1, int n2);
    List<Juego> findByCategoriasContaining(String categoria);
}
```

{{< practicas "6.5" >}}

## 6. Probar y documentar

Un componente se entrega **con sus pruebas**. La técnica más potente aquí es escribir **una sola batería de pruebas contra la interfaz** y ejecutarla con cada implementación: si todas pasan las mismas pruebas, son intercambiables de verdad.

```java
abstract class JuegoRepositorioContrato {
    protected abstract JuegoRepositorio repo();

    @Test void guardaYRecuperaPorId() {
        Juego j = repo().guardar(new Juego("Azul", 2, 4));
        assertEquals("Azul", repo().buscarPorId(j.getId()).orElseThrow().getTitulo());
    }
    @Test void buscaParaDosJugadores() { /* ... */ }
}

@Testcontainers
class JuegoRepositorioJdbcTest extends JuegoRepositorioContrato {
    @Container static PostgreSQLContainer<?> pg = new PostgreSQLContainer<>("postgres:17");
    protected JuegoRepositorio repo() { return new JuegoRepositorioJdbc(dataSourcePara(pg)); }
}
```

**{{< g "testcontainers" "Testcontainers" >}}** arranca un PostgreSQL o un MongoDB de verdad en Docker durante las pruebas y lo destruye al terminar: pruebas realistas sin instalar nada. **Mockito** sirve para lo contrario: probar `PrestamoServicioImpl` con repositorios falsos, sin base de datos.

La documentación de un componente tiene tres partes: **{{< g "javadoc" "Javadoc" >}}** de cada método público (qué hace, parámetros, excepciones), un **README** con cómo se añade como dependencia y se configura, y un **registro de cambios** (`CHANGELOG.md`) con lo que cambia en cada versión.

{{< practicas "6.6" >}}

## 7. Empaquetar e integrar

Con Maven, `mvn package` genera `ludoteca-jdbc-1.0.0.jar`; `mvn install` lo copia al repositorio local (`~/.m2`) y otro proyecto lo usa como dependencia:

```xml
<dependency>
  <groupId>es.ludoteca</groupId>
  <artifactId>ludoteca-jdbc</artifactId>
  <version>1.0.0</version>
</dependency>
```

Las versiones siguen **versionado semántico** (MAJOR.MINOR.PATCH): un cambio incompatible en la interfaz sube el MAJOR. La integración en una aplicación consiste en añadir la dependencia, proporcionar la configuración y usar solo la interfaz. Así, la misma biblioteca de la ludoteca puede servir a la aplicación de consola, a una aplicación de escritorio de **Desarrollo de interfaces** o a una app móvil con su API.

{{< practicas "6.7" >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Cuál NO es una convención de un JavaBean?"
  options: ["Constructor público sin argumentos", "Propiedades con get y set", "Implementar Serializable", "Todos los atributos públicos"]
  answer: 3
  explain: "Los atributos son privados; se accede a ellos con getters y setters."
- q: "Un componente de acceso a datos JDBC lanza SQLException hacia la aplicación. ¿Qué problema tiene?"
  options: ["Ninguno", "La aplicación queda atada al almacén: el componente no es sustituible", "Es más lento", "No compila"]
  answer: 1
  explain: "Las excepciones propias de cada tecnología deben traducirse a una excepción del componente."
- q: "¿Qué ventaja tiene ejecutar la misma batería de pruebas contra todas las implementaciones de un repositorio?"
  options: ["Tarda menos", "Demuestra que son intercambiables", "Evita escribir Javadoc", "No necesita Docker"]
  answer: 1
  explain: "Si todas cumplen el mismo contrato, se pueden sustituir sin cambiar la aplicación."
- q: "¿Qué hace Testcontainers?"
  options: ["Simula la base de datos en memoria", "Arranca gestores reales en contenedores Docker durante las pruebas", "Genera los repositorios", "Empaqueta el JAR"]
  answer: 1
  explain: "Levanta un contenedor con el gestor real y lo destruye al acabar las pruebas."
- q: "Cambias un método de la interfaz pública de tu componente de forma incompatible. Si estabas en la versión 1.4.2, ¿cuál toca?"
  options: ["1.4.3", "1.5.0", "2.0.0", "1.4.2-b"]
  answer: 2
  explain: "En versionado semántico, un cambio incompatible incrementa el número MAJOR."
- q: "¿Qué mecanismo del JDK encuentra implementaciones de una interfaz declaradas en META-INF/services?"
  options: ["Reflection", "ServiceLoader", "ClassLoader.getResource", "DriverManager"]
  answer: 1
  explain: "ServiceLoader carga los proveedores declarados en los JAR del classpath o en module-info."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud06-componentes/ud06-juego/): quiz, parejas y caza de errores.
