---
title: "UD05 · Teoría"
weight: 1
bookToc: true
---

# UD05 · Bases de datos documentales

## Resumen del tema

Una **base de datos documental** guarda **documentos**: unidades autocontenidas con estructura de árbol, normalmente en **XML** o en **{{< g "json" "JSON" >}}**. Cada documento puede tener campos distintos, listas y subdocumentos, y la base de datos los entiende por dentro: puede buscar por cualquier campo, indexarlo y devolver solo una parte. Las hay de dos familias: las **nativas XML** ({{< g "basex" "BaseX" >}}, eXist-db), que se consultan con **{{< g "xpath" "XPath" >}} y {{< g "xquery" "XQuery" >}}**, y las **documentales JSON** ({{< g "mongodb" "MongoDB" >}}, Couchbase, Amazon DocumentDB), que forman parte del mundo **{{< g "nosql" "NoSQL" >}}**. En esta unidad trabajas con las dos desde Java.

{{< ra "RA5" >}}

> [!TIP]
> **Desde cero.** Una base relacional es un archivador de fichas iguales: todas tienen las mismas casillas. Una base documental es una carpeta de expedientes: cada expediente lleva los papeles que necesita, y unos tienen tres hojas y otros veinte. Para leer un expediente no hace falta juntar fichas de varios cajones.

### Objetivos de aprendizaje

- Valorar las ventajas e inconvenientes de una base de datos documental.
- Instalar y configurar un gestor nativo XML y uno documental.
- Establecer la conexión desde Java.
- Añadir y eliminar colecciones.
- Añadir, modificar, eliminar y consultar documentos.

---

## 1. NoSQL y el modelo documental

**NoSQL** («no solo SQL») agrupa los gestores que no siguen el modelo relacional. Surgieron en los años 2000 por las necesidades de las grandes webs: escalar repartiendo datos entre muchas máquinas, esquemas que cambian cada semana y volúmenes enormes.

{{< ilustra id="documental" alt="El expediente de Ana en el modelo relacional está repartido en tres tablas: alumno, matrícula y módulo. En el documental, un solo documento contiene el alumno y, dentro, la lista de sus módulos." pie="Los mismos datos: repartidos en tablas o juntos en un documento." >}}

| Familia | Modelo | Ejemplos | Uso típico |
|---|---|---|---|
| Clave-valor | un valor opaco por clave | Redis, Valkey, DynamoDB | cachés, sesiones |
| **Documental** | documentos JSON/XML consultables | **MongoDB**, Couchbase, **BaseX**, eXist-db | catálogos, contenidos, perfiles, APIs |
| Columnar ancha | filas con columnas dinámicas por familia | Cassandra, HBase | series temporales, escritura masiva |
| Grafos | nodos y aristas | Neo4j | redes sociales, recomendaciones |

### Ventajas e inconvenientes

| Ventajas | Inconvenientes |
|---|---|
| Esquema flexible: cada documento puede tener campos distintos | Sin esquema, los errores de datos aparecen tarde (campos mal escritos, tipos mezclados) |
| Un objeto con sus listas se lee y escribe de una vez, sin `JOIN` | Los datos relacionados se **duplican** o se resuelven en la aplicación |
| Se parece al JSON de las APIs y a los objetos del programa | Las consultas que cruzan muchas entidades son más difíciles |
| Escalado horizontal (*sharding*) y réplicas integrados | Transacciones entre documentos más limitadas o costosas |
| Las nativas XML conservan el documento exacto y validan con XSD | Menos personal y herramientas que SQL en muchas empresas |

La pregunta clave del diseño documental es **qué se incrusta y qué se referencia**. Se incrusta lo que se lee siempre junto y no crece sin límite (la dirección de un socio, las categorías de un juego, sus últimos préstamos); se referencia lo que es compartido o crece mucho (el socio de un préstamo, el histórico completo).

> [!TIP]
> **¿Incrustar o referenciar?** Si dos datos se leen siempre juntos y no crecen sin límite, incrústalos. Si uno cambia a menudo o lo comparten muchos, usa una referencia.

{{< practicas "5.1" >}}

## 2. Bases de datos nativas XML

Una base **nativa XML** guarda documentos XML como árboles, no como texto ni como tablas, y los indexa para consultarlos con **XPath** y **XQuery**. Los documentos se organizan en **colecciones** (como carpetas). Las usan sobre todo editoriales, archivos, administraciones y sistemas que intercambian XML (facturas, expedientes, normas técnicas).

**BaseX** es una base nativa XML ligera, de código abierto y escrita en Java. Funciona embebida, como servidor o con interfaz web, y trae una interfaz gráfica para probar consultas.

### XQuery

XQuery es a XML lo que SQL a las tablas. Su construcción principal es la expresión **FLWOR** (*for, let, where, order by, return*):

```xquery
for $j in collection("ludoteca")//juego
let $n := count($j/categoria)
where $j/@edad <= 8
order by $j/titulo
return <familiar id="{$j/@id}" categorias="{$n}">{ $j/titulo/text() }</familiar>
```

XQuery Update permite modificar:

```xquery
insert node <categoria>clásico</categoria> into collection("ludoteca")//juego[@id = 1]
replace value of node collection("ludoteca")//juego[@id = 1]/@edad with 12
delete node collection("ludoteca")//juego[@id = 9]
```

### Desde Java

BaseX ofrece varias APIs; la más directa es el **cliente** por red (`org.basex.api.client.ClientSession`, incluido en la dependencia `org.basex:basex`):

```java
try (ClientSession bx = new ClientSession("localhost", 1984, "admin", "admin")) {
    bx.execute("CREATE DB ludoteca");                              // colección
    bx.add("juegos.xml", Files.newInputStream(Path.of("juegos.xml")));
    try (ClientQuery q = bx.query("""
            declare variable $max external;
            for $t in //juego[@edad <= $max]/titulo/text() return $t""")) {
        q.bind("$max", "8");
        while (q.more()) System.out.println(q.next());
    }
    bx.execute("DROP DB ludoteca");
}
```

Existe una API estándar para bases nativas XML, **XQJ** (*XQuery API for Java*, JSR 225), y otra más antigua, **XML:DB**, que eXist-db sigue usando.

{{< practicas "5.2" >}}

## 3. MongoDB

**MongoDB** es la base documental más usada. Guarda documentos en **{{< g "bson" "BSON" >}}** (JSON binario con más tipos: fechas, enteros de 64 bits, decimales, `ObjectId`), agrupados en **colecciones** dentro de **bases de datos**.

| Relacional | MongoDB |
|---|---|
| base de datos | base de datos |
| tabla | colección |
| fila | documento |
| columna | campo |
| clave primaria | `_id` (por defecto un `ObjectId`) |
| `JOIN` | documento incrustado o `$lookup` |

```json
{
  "_id": { "$oid": "6761f0c2a1b2c3d4e5f60718" },
  "titulo": "Catán",
  "jugadores": { "min": 3, "max": 4 },
  "edad": 10,
  "categorias": ["estrategia", "comercio"],
  "prestamos": [
    { "socio": 4, "salida": { "$date": "2026-11-03" }, "devolucion": { "$date": "2026-11-15" } }
  ]
}
```

### Instalar y configurar

En clase se arranca con Docker (`mongo:8`, puerto 27017). La configuración del servidor va en `mongod.conf` (puerto, ruta de datos, autenticación, réplicas). Para ver los datos se usa la consola **mongosh** o **MongoDB Compass**. En producción se activa la autenticación y se crean usuarios con roles por base de datos.

### Conectar desde Java

Con el driver síncrono oficial (`org.mongodb:mongodb-driver-sync`):

```java
try (MongoClient cliente = MongoClients.create("mongodb://localhost:27017")) {
    MongoDatabase db = cliente.getDatabase("ludoteca");
    MongoCollection<Document> juegos = db.getCollection("juegos");   // se crea al insertar
    // ...
}
```

Las colecciones se crean solas al insertar el primer documento, o explícitamente con `db.createCollection("juegos")` (por ejemplo, para añadir validación). Se eliminan con `juegos.drop()`.

### CRUD

```java
// Crear
juegos.insertOne(new Document("titulo", "Azul")
        .append("jugadores", new Document("min", 2).append("max", 4))
        .append("edad", 8)
        .append("categorias", List.of("abstracto", "familiar")));

// Leer
for (Document d : juegos.find(and(lte("jugadores.min", 2), gte("jugadores.max", 2)))
                         .projection(fields(include("titulo"), excludeId()))
                         .sort(ascending("titulo"))) {
    System.out.println(d.getString("titulo"));
}
Document uno = juegos.find(eq("titulo", "Azul")).first();

// Modificar
juegos.updateOne(eq("titulo", "Azul"), combine(set("edad", 10), addToSet("categorias", "premiado")));
juegos.updateMany(in("categorias", "infantil"), inc("edad", -1));

// Borrar
juegos.deleteOne(eq("titulo", "Azul"));
```

{{< ilustra id="embebido-referenciado" alt="Embebido: el documento del alumno contiene dentro sus direcciones; se lee todo de una vez. Referenciado: el documento del alumno guarda solo el identificador del módulo, que es otro documento compartido por muchos alumnos." pie="Embebido si se lee junto y es solo suyo; referenciado si lo comparten muchos." >}}

Los métodos estáticos `eq`, `lte`, `in`, `set`, `inc`… vienen de las clases `Filters`, `Updates`, `Projections` y `Sorts`.

**Con {{< g "pojo" "POJO" >}}.** En lugar de `Document` puedes trabajar con tus clases o `record` registrando un `CodecRegistry` con `PojoCodecProvider`: `db.getCollection("juegos", Juego.class)`.

### Agregaciones

El **{{< g "agregacion" "pipeline de agregación" >}}** encadena etapas, como una tubería de Unix:

```java
List<Bson> pipeline = List.of(
    unwind("$prestamos"),                                    // un documento por préstamo
    group("$titulo", sum("veces", 1)),                       // contar por juego
    sort(descending("veces")),
    limit(5)
);
juegos.aggregate(pipeline).forEach(d -> System.out.println(d.toJson()));
```

{{< ilustra id="ud05-pipeline" alt="Tres etapas encadenadas. unwind saca un documento por cada préstamo, group los junta por título y los cuenta, y sort los ordena de más a menos." pie="Lo que sale de una etapa entra en la siguiente." >}}

| Etapa | Equivale a |
|---|---|
| `$match` | `WHERE` |
| `$group` | `GROUP BY` |
| `$project` | lista del `SELECT` |
| `$sort`, `$limit`, `$skip` | `ORDER BY`, `LIMIT`, `OFFSET` |
| `$unwind` | «despliega» un array en varios documentos |
| `$lookup` | algo parecido a un `LEFT JOIN` con otra colección |

### Índices, esquemas y transacciones

Sin índice, MongoDB recorre toda la colección. Crea índices en los campos por los que buscas: `juegos.createIndex(Indexes.ascending("titulo"))`, índices únicos (`new IndexOptions().unique(true)`) o de texto. Comprueba el plan con `explain()`.

Aunque MongoDB no exige esquema, puedes **validar** con JSON Schema al crear la colección (campos obligatorios, tipos, rangos). Es buena práctica en cuanto la aplicación crece.

Las operaciones sobre **un documento** son atómicas. Desde la versión 4.0 hay **{{< g "transaccion" "transacciones" >}} multidocumento** con `ClientSession`, que exigen que el servidor sea un conjunto de réplicas (*replica set*). Si diseñas bien qué incrustar, casi nunca las necesitas.

> [!NOTE]
> PostgreSQL también guarda JSON con el tipo **`jsonb`**, indexable y consultable. Muchos proyectos usan una base relacional con algunas columnas `jsonb` en lugar de una documental. Saber las dos cosas te permite elegir.

> [!WARNING]
> **Error típico:** escribir mal el nombre de un campo o de una colección. MongoDB no avisa: devuelve cero resultados o crea una colección nueva. Usa constantes para los nombres.

{{< practicas "5.3" >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Qué lenguaje se usa para consultar una base de datos nativa XML como BaseX?"
  options: ["SQL", "XQuery (y XPath)", "JPQL", "El pipeline de agregación"]
  answer: 1
  explain: "XQuery con expresiones FLWOR es el lenguaje estándar de consulta de XML."
- q: "En MongoDB, ¿cuándo se crea una colección si no la creas explícitamente?"
  options: ["Nunca", "Al conectarse", "Al insertar el primer documento", "Al crear un índice solo"]
  answer: 2
  explain: "MongoDB crea la base de datos y la colección de forma implícita con la primera escritura."
- q: "¿Qué hace la etapa $unwind sobre un documento con un array de 3 préstamos?"
  options: ["Lo borra", "Produce 3 documentos, uno por préstamo", "Ordena el array", "Cuenta los préstamos"]
  answer: 1
  explain: "$unwind genera un documento por cada elemento del array."
- q: "¿Qué conviene incrustar dentro del documento de un socio?"
  options: ["El histórico completo de todos sus préstamos de diez años", "Su dirección", "Todos los juegos de la ludoteca", "Los demás socios de su calle"]
  answer: 1
  explain: "Se incrusta lo que se lee junto y no crece sin límite; el histórico completo mejor en otra colección."
- q: "¿Qué ventaja tiene validar una colección de MongoDB con JSON Schema?"
  options: ["Hace las consultas más rápidas", "Evita documentos con campos o tipos incorrectos", "Activa las transacciones", "Sustituye a los índices"]
  answer: 1
  explain: "El esquema flexible es cómodo, pero sin validación entran datos erróneos."
- q: "¿Qué necesita MongoDB para usar transacciones multidocumento?"
  options: ["Nada especial", "Un conjunto de réplicas o un clúster fragmentado", "El driver asíncrono", "Colecciones con validación"]
  answer: 1
  explain: "Las transacciones multidocumento requieren replica set (o sharded cluster)."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud05-bd-documentales/ud05-juego/): quiz, parejas y caza de errores.
