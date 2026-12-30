---
title: "UD01 · Teoría"
weight: 1
bookToc: true
---

# UD01 · Ficheros

## Resumen del tema

Un **fichero** es una secuencia de bytes con nombre que vive en un disco. Un programa que guarda datos en ficheros tiene que decidir tres cosas: **dónde** está el fichero (rutas y directorios), **cómo** se recorre (de principio a fin o saltando a una posición) y **qué formato** tienen los bytes (texto libre, binario, {{< g "csv" "CSV" >}}, XML o {{< g "json" "JSON" >}}). Java ofrece clases para todo ello en los paquetes `java.nio.file` y `java.io`, y bibliotecas estándar o muy extendidas para XML y JSON. En esta unidad las usas todas y aprendes a gestionar los errores que siempre aparecen al tocar el disco.

{{< ra "RA1" >}}

> [!TIP]
> **Desde cero.** Piensa en un fichero como en una cinta: puedes escucharla entera de principio a fin (**acceso secuencial**) o, si sabes en qué minuto está la canción, avanzar hasta ahí (**{{< g "aleatorio" "acceso aleatorio" >}}** o directo). El formato es el idioma en que está grabada: si no lo conoces, solo oyes ruido.

### Objetivos de aprendizaje

- Gestionar ficheros y directorios con `Path` y `Files`.
- Leer y escribir ficheros de texto y binarios con {{< g "flujo" "flujos" >}}.
- Comparar el acceso secuencial y el aleatorio y elegir el adecuado.
- Serializar objetos y conocer sus riesgos.
- Leer, crear y transformar documentos XML con {{< g "dom" "DOM" >}}, {{< g "sax" "SAX" >}}, {{< g "stax" "StAX" >}}, {{< g "jaxb" "JAXB" >}}, {{< g "xpath" "XPath" >}} y {{< g "xslt" "XSLT" >}}.
- Convertir objetos a JSON y de JSON a objetos.
- Prever y gestionar las excepciones de entrada/salida.

---

## 1. Rutas, ficheros y directorios

Desde Java 7 la forma moderna de trabajar con el sistema de ficheros es **{{< g "nio2" "NIO.2" >}}**: la interfaz `Path` representa una ruta y la clase `Files` tiene métodos estáticos para todo lo demás. La clase antigua `java.io.File` sigue existiendo y la verás en código heredado, pero sus métodos devuelven `false` en vez de explicar el error.

```java
Path datos = Path.of("datos");                 // ruta relativa al directorio de trabajo
Path socios = datos.resolve("socios.csv");     // datos/socios.csv
System.out.println(socios.toAbsolutePath());   // /home/ana/ludoteca/datos/socios.csv
System.out.println(socios.getFileName());      // socios.csv
System.out.println(socios.getParent());        // datos

Files.createDirectories(datos);                // crea la carpeta (y las intermedias) si no existe
boolean existe = Files.exists(socios);
long bytes = Files.size(socios);
Files.copy(socios, datos.resolve("socios.bak"), StandardCopyOption.REPLACE_EXISTING);
Files.move(datos.resolve("socios.bak"), Path.of("copias/socios.bak"));
Files.deleteIfExists(Path.of("copias/socios.bak"));
```

Para recorrer un directorio:

```java
try (Stream<Path> entradas = Files.list(datos)) {          // solo el primer nivel
    entradas.filter(p -> p.toString().endsWith(".csv"))
            .forEach(System.out::println);
}
try (Stream<Path> todo = Files.walk(datos)) {              // recursivo
    long total = todo.filter(Files::isRegularFile)
                     .mapToLong(p -> { try { return Files.size(p); } catch (IOException e) { return 0; } })
                     .sum();
}
```

> [!WARNING]
> `Files.list` y `Files.walk` devuelven un `Stream` que **mantiene abierto el directorio**. Úsalos siempre dentro de un *{{< g "trywith" "try-with-resources" >}}* o acabarás con el error «Too many open files».

Los **atributos** (tamaño, fechas, permisos, propietario) se leen con `Files.readAttributes(ruta, BasicFileAttributes.class)` o, en Linux, con `PosixFileAttributes`.

> [!TIP]
> **¿No encuentra el fichero?** Imprime `Path.of("datos.csv").toAbsolutePath()`. Verás desde qué carpeta busca tu programa. En el IDE suele ser la raíz del proyecto.

{{< practicas "1.1" >}}

## 2. Flujos: bytes y caracteres

Un **flujo** (*stream*) es un canal por el que pasan datos en un solo sentido. Java distingue dos familias:

| Familia | Unidad | Clases base | Ejemplos |
|---|---|---|---|
| Flujos de bytes | byte (8 bits) | `InputStream`, `OutputStream` | `FileInputStream`, `BufferedInputStream`, `DataOutputStream`, `ObjectOutputStream` |
| Flujos de caracteres | `char` (texto) | `Reader`, `Writer` | `FileReader`, `BufferedReader`, `InputStreamReader`, `PrintWriter` |

{{< ilustra id="ud01-bytes-caracteres" alt="La palabra año en un fichero UTF-8 son cuatro bytes: 61, C3, B1 y 6F. Un flujo de bytes entrega cuatro números; un flujo de caracteres junta C3 y B1 y entrega tres letras." pie="La ñ ocupa dos bytes: solo el flujo de caracteres sabe juntarlos." >}}

Los flujos se **encadenan**: uno abre el fichero y otro, por encima, añade un *{{< g "buffer" "buffer" >}}*, convierte a texto o lee tipos primitivos. Es el patrón *{{< g "decorator" "decorator" >}}*.

```mermaid
flowchart LR
    F[(socios.dat)] --> A[FileInputStream<br/>bytes] --> B[BufferedInputStream<br/>buffer] --> C[DataInputStream<br/>int, double, String]
```

### Ficheros de texto

Para texto, especifica **siempre la codificación**. Si no lo haces, Java usa la del sistema (desde Java 18 es {{< g "utf8" "UTF-8" >}} por defecto, pero no en versiones anteriores) y las tildes se rompen al cambiar de ordenador.

```java
// Leer línea a línea, sin cargar el fichero entero
try (BufferedReader in = Files.newBufferedReader(socios, StandardCharsets.UTF_8)) {
    String linea;
    while ((linea = in.readLine()) != null) {
        System.out.println(linea);
    }
}

// Escribir (crea o sobrescribe)
try (BufferedWriter out = Files.newBufferedWriter(socios, StandardCharsets.UTF_8)) {
    out.write("1;Ana Martí;ana@example.com");
    out.newLine();
}

// Atajos para ficheros pequeños
List<String> lineas = Files.readAllLines(socios);
Files.writeString(Path.of("nota.txt"), "Hola\n", StandardOpenOption.CREATE, StandardOpenOption.APPEND);
```

### Ficheros binarios

En un fichero binario los datos se guardan como en memoria: un `int` ocupa siempre 4 bytes, un `double` 8. Son más compactos y rápidos de leer, pero no se pueden abrir con un editor de texto y hay que conocer su estructura exacta.

```java
try (DataOutputStream out = new DataOutputStream(
        new BufferedOutputStream(Files.newOutputStream(Path.of("juegos.dat"))))) {
    out.writeInt(7);                 // id
    out.writeUTF("Carcassonne");     // título (2 bytes de longitud + UTF-8 modificado)
    out.writeInt(2);                 // jugadores mínimos
    out.writeInt(5);                 // jugadores máximos
}
```

Se lee con `DataInputStream` **en el mismo orden**. Si lees un `int` donde había un `UTF`, no hay error: obtienes basura.

{{< practicas "1.2" >}}

## 3. Acceso secuencial y acceso aleatorio

| | Secuencial | Aleatorio (directo) |
|---|---|---|
| **Cómo se recorre** | de principio a fin | se salta a una posición en bytes |
| **Clases** | flujos (`BufferedReader`, `DataInputStream`…) | `RandomAccessFile`, `FileChannel` |
| **Ventajas** | sencillo, válido para cualquier formato, ideal para procesar todo el fichero | leer o modificar un registro sin tocar el resto |
| **Inconvenientes** | para llegar al registro 10 000 hay que leer los 9 999 anteriores | exige **registros de longitud fija**; insertar en medio obliga a reescribir |
| **Uso típico** | registros, CSV, exportaciones, *logs* | índices, ficheros de base de datos, cachés |

{{< ilustra id="ud01-secuencial-aleatorio" alt="Cinco registros de 40 bytes. En acceso secuencial, para leer el cuarto hay que pasar por los tres anteriores. En acceso aleatorio se salta directamente a la posición 120, que es 3 por 40." pie="Todos los registros miden lo mismo, así que la posición del cuarto se calcula: 3 × 40 = 120." >}}

Con registros de longitud fija, la posición del registro *n* es `n × tamaño`. Por ejemplo, un socio con `int id` (4 bytes), un nombre de 30 caracteres (60 bytes en UTF-16) y un `boolean activo` (1 byte) ocupa 65 bytes:

```java
static final int TAM = 4 + 30 * 2 + 1;

try (RandomAccessFile raf = new RandomAccessFile("socios.dat", "rw")) {
    raf.seek((long) (idBuscado - 1) * TAM);   // salta al registro
    int id = raf.readInt();
    char[] nombre = new char[30];
    for (int i = 0; i < 30; i++) nombre[i] = raf.readChar();
    boolean activo = raf.readBoolean();

    raf.seek((long) (idBuscado - 1) * TAM + 4 + 60);
    raf.writeBoolean(false);                   // baja lógica sin reescribir el fichero
}
```

> [!NOTE]
> Así funcionaban las primeras bases de datos y así siguen funcionando por dentro: SQLite o PostgreSQL guardan las tablas en **páginas de tamaño fijo** y saltan a ellas con acceso directo.

{{< practicas "1.3" >}}

## 4. Serialización de objetos

La **{{< g "serializacion" "serialización" >}}** convierte un objeto (y todos los que referencia) en bytes. La clase tiene que implementar `Serializable`:

```java
public class Juego implements Serializable {
    @Serial private static final long serialVersionUID = 1L;
    private int id;
    private String titulo;
    private transient int vecesConsultado;   // transient: no se guarda
}

try (ObjectOutputStream out = new ObjectOutputStream(Files.newOutputStream(Path.of("juegos.ser")))) {
    out.writeObject(listaDeJuegos);
}
try (ObjectInputStream in = new ObjectInputStream(Files.newInputStream(Path.of("juegos.ser")))) {
    List<Juego> juegos = (List<Juego>) in.readObject();
}
```

Es cómodo, pero tiene tres problemas serios: el formato **solo lo entiende Java**, cualquier cambio en la clase puede romper la lectura (para eso está `serialVersionUID`) y, sobre todo, **deserializar datos que no controlas es peligroso**, porque `readObject` puede acabar ejecutando código.

> [!CAUTION]
> No deserialices nunca con `ObjectInputStream` un fichero que venga de fuera (una subida de un usuario, una petición de red). Para intercambiar datos usa formatos de texto como JSON o XML. Si no hay más remedio, limita las clases permitidas con un `ObjectInputFilter`.

{{< ilustra id="ud01-serializar" alt="Un objeto Juego en memoria, con id, título y veces consultado, se convierte en bytes en un fichero y después se reconstruye. El campo transient no se guarda y al volver vale cero." pie="El campo transient se queda por el camino." >}}

{{< practicas "1.4" >}}

## 5. CSV

CSV (*comma-separated values*) es texto con un registro por línea y los campos separados por comas (o por punto y coma, en las configuraciones regionales que usan la coma como separador decimal, como la española). Parece trivial, pero hay trampas: campos con el propio separador o con saltos de línea van **entre comillas**, y las comillas dentro de un campo se **duplican**. Lo describe la [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180).

```text
id;titulo;categorias
1;Catán;"estrategia;comercio"
2;"El juego ""bueno""";party
```

Para ficheros sencillos basta con `split`. Para ficheros reales, usa una biblioteca como **Apache Commons CSV** u **OpenCSV**, que resuelven las comillas por ti.

> [!WARNING]
> **Error típico:** separar una línea de CSV con `split(";")`. Falla en cuanto un campo contiene un punto y coma entre comillas. Usa una biblioteca como Commons CSV.

{{< practicas "1.5" >}}

## 6. XML

**XML** (*eXtensible Markup Language*) representa datos como un árbol de **elementos** con **atributos** y **texto**. Es más verboso que JSON, pero tiene ventajas que siguen siendo importantes: esquemas para validar (**{{< g "xsd" "XSD" >}}**), espacios de nombres, un lenguaje de consulta (**XPath**) y otro de transformación (**XSLT**). Lo usan {{< g "maven" "Maven" >}} (`pom.xml`), Android (*layouts*), las facturas electrónicas o los ficheros de Office por dentro.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<catalogo>
  <juego id="1" edad="10">
    <titulo>Catán</titulo>
    <jugadores min="3" max="4"/>
    <categoria>estrategia</categoria>
    <categoria>comercio</categoria>
  </juego>
</catalogo>
```

Java tiene cuatro formas de procesarlo. Elegir bien es parte del criterio:

| API | Modelo | Memoria | Lectura / escritura | Cuándo |
|---|---|---|---|---|
| **DOM** | carga el árbol entero | alta | ambas, con navegación libre | documentos pequeños que hay que modificar |
| **SAX** | eventos que te llegan (*push*) | mínima | solo lectura | ficheros enormes, una sola pasada |
| **StAX** | eventos que pides tú (*pull*) | mínima | ambas | ficheros grandes, código más legible que SAX |
| **JAXB** (Jakarta XML Binding) | enlaza clases y XML | según el documento | ambas | cuando el XML representa objetos de tu modelo |

### DOM

```java
DocumentBuilder db = DocumentBuilderFactory.newInstance().newDocumentBuilder();
Document doc = db.parse(Path.of("juegos.xml").toFile());
NodeList juegos = doc.getElementsByTagName("juego");
for (int i = 0; i < juegos.getLength(); i++) {
    Element j = (Element) juegos.item(i);
    String titulo = j.getElementsByTagName("titulo").item(0).getTextContent();
    int edad = Integer.parseInt(j.getAttribute("edad"));
}

// Crear y guardar
Element nuevo = doc.createElement("juego");
nuevo.setAttribute("id", "2");
doc.getDocumentElement().appendChild(nuevo);
Transformer t = TransformerFactory.newInstance().newTransformer();
t.setOutputProperty(OutputKeys.INDENT, "yes");
t.transform(new DOMSource(doc), new StreamResult(Path.of("juegos.xml").toFile()));
```

### StAX

```java
XMLStreamReader r = XMLInputFactory.newInstance()
        .createXMLStreamReader(Files.newInputStream(Path.of("juegos.xml")));
while (r.hasNext()) {
    if (r.next() == XMLStreamConstants.START_ELEMENT && r.getLocalName().equals("titulo")) {
        System.out.println(r.getElementText());
    }
}
```

{{< ilustra id="ud01-dom-stax" alt="DOM carga el documento entero en memoria como un árbol y permite ir adelante, atrás y modificarlo. StAX lee etiqueta a etiqueta con un cursor que solo avanza y casi no usa memoria." pie="DOM lo tiene todo a la vista; StAX solo ve la etiqueta por la que va." >}}

### JAXB

Con JAXB (hoy `jakarta.xml.bind`, que se añade como dependencia con su implementación de referencia, Glassfish JAXB) anotas las clases y la biblioteca hace el resto:

```java
@XmlRootElement(name = "catalogo")
@XmlAccessorType(XmlAccessType.FIELD)
public class Catalogo {
    @XmlElement(name = "juego") List<Juego> juegos = new ArrayList<>();
}

@XmlAccessorType(XmlAccessType.FIELD)
public class Juego {
    @XmlAttribute int id;
    @XmlAttribute int edad;
    String titulo;
    @XmlElement(name = "categoria") List<String> categorias;
}

JAXBContext ctx = JAXBContext.newInstance(Catalogo.class);
Catalogo c = (Catalogo) ctx.createUnmarshaller().unmarshal(Path.of("juegos.xml").toFile());   // XML → objetos
Marshaller m = ctx.createMarshaller();
m.setProperty(Marshaller.JAXB_FORMATTED_OUTPUT, true);
m.marshal(c, Path.of("copia.xml").toFile());                                                  // objetos → XML
```

### XPath y XSLT

**XPath** selecciona nodos con expresiones parecidas a rutas: `/catalogo/juego[@edad<=8]/titulo` devuelve los títulos de los juegos para menores de 9 años. **XSLT** es una hoja de transformación que convierte un XML en otro XML, en HTML o en texto: con ella **cambias de formato** sin escribir un parser.

```java
XPath xp = XPathFactory.newInstance().newXPath();
NodeList infantiles = (NodeList) xp.evaluate("/catalogo/juego[@edad<=8]/titulo", doc, XPathConstants.NODESET);

Transformer xslt = TransformerFactory.newInstance()
        .newTransformer(new StreamSource(Path.of("catalogo-html.xsl").toFile()));
xslt.transform(new StreamSource(Path.of("juegos.xml").toFile()),
               new StreamResult(Path.of("catalogo.html").toFile()));
```

> [!CAUTION]
> Los parsers XML de Java resuelven por defecto **entidades externas**: un XML malicioso puede hacer que tu programa lea `/etc/passwd` o llame a otra máquina (ataque **XXE**). Si procesas XML que no has generado tú, desactívalo: `dbf.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true)`.

{{< practicas "1.6" >}}

## 7. JSON

**JSON** es hoy el formato de intercambio más usado, sobre todo en APIs web. Solo tiene objetos `{}`, arrays `[]`, cadenas, números, booleanos y `null`. Java no trae un parser de JSON en el JDK estándar; la biblioteca más usada es **{{< g "jackson" "Jackson" >}}** (también existen Gson y la especificación Jakarta JSON-B).

```java
ObjectMapper om = new ObjectMapper().registerModule(new JavaTimeModule());

record Prestamo(int id, int socio, int juego, LocalDate salida, LocalDate devolucion) {}

List<Prestamo> lista = List.of(new Prestamo(1, 4, 7, LocalDate.now(), null));
om.writerWithDefaultPrettyPrinter().writeValue(Path.of("prestamos.json").toFile(), lista);    // objetos → JSON

List<Prestamo> leidos = om.readValue(Path.of("prestamos.json").toFile(),
        new TypeReference<List<Prestamo>>() {});                                              // JSON → objetos

JsonNode arbol = om.readTree(Path.of("prestamos.json").toFile());                            // sin clases, como DOM
```

| | CSV | XML | JSON |
|---|---|---|---|
| Estructura | tabla plana | árbol con atributos | árbol |
| Tamaño | mínimo | grande | medio |
| Validación | no | XSD | JSON Schema |
| Consulta y transformación | no | XPath, XQuery, XSLT | JSONPath, jq |
| Uso típico | hojas de cálculo, exportaciones | documentos, configuración, administración pública | APIs web, configuración, bases documentales |

{{< practicas "1.7" >}}

## 8. Excepciones y pruebas

Todo lo que toca el disco puede fallar: el fichero no existe, no hay permiso, el disco está lleno, el formato es incorrecto. En Java casi todo lanza `IOException` (comprobada) o alguna subclase: `NoSuchFileException`, `AccessDeniedException`, `FileAlreadyExistsException`. Los parsers lanzan además `SAXException`, `XMLStreamException`, `JAXBException` o `JsonProcessingException`.

Tres reglas:

1. **Cierra siempre los recursos** con *try-with-resources*. Se cierran aunque haya excepción y en orden inverso.
2. **No te tragues la excepción.** Un `catch (IOException e) {}` vacío esconde el error. Como mínimo, regístralo; si el método no sabe qué hacer, relánzalo o envuélvelo en una excepción propia con la causa.
3. **Distingue errores del usuario y del sistema.** «El fichero no tiene el formato esperado en la línea 12» es útil; «Error» no.

```java
public List<Socio> leerSocios(Path csv) throws LudotecaException {
    try (BufferedReader in = Files.newBufferedReader(csv)) {
        return in.lines().skip(1).map(this::parsear).toList();
    } catch (NoSuchFileException e) {
        return List.of();                                     // primera ejecución: no hay datos aún
    } catch (IOException | IllegalArgumentException e) {
        throw new LudotecaException("No se puede leer " + csv, e);
    }
}
```

Para **probar** código de ficheros con {{< g "junit" "JUnit" >}} 5 usa `@TempDir`: JUnit te da una carpeta temporal vacía y la borra al terminar, así las pruebas no dependen de lo que haya en tu disco.

```java
@Test
void escribeYLeeElMismoSocio(@TempDir Path dir) throws Exception {
    Path f = dir.resolve("socios.csv");
    repo.guardar(f, List.of(new Socio(1, "Ana", "ana@example.com")));
    assertEquals("Ana", repo.leerSocios(f).get(0).nombre());
}
```

Documenta las clases públicas con **{{< g "javadoc" "Javadoc" >}}** (`/** ... */`) y genera la documentación con `mvn javadoc:javadoc`.

{{< practicas "1.8" >}}

## Autoevaluación

{{< quiz >}}
- q: "Tienes que actualizar el campo «activo» del socio número 8 000 en un fichero binario de registros de 65 bytes. ¿Qué clase usas?"
  options: ["BufferedReader", "RandomAccessFile", "ObjectInputStream", "Files.readAllLines"]
  answer: 1
  explain: "Con registros de longitud fija, seek(7999 × 65) te lleva al registro sin leer los anteriores."
- q: "¿Qué API XML elegirías para contar los elementos de un fichero de 4 GB?"
  options: ["DOM", "JAXB", "SAX o StAX", "XSLT"]
  answer: 2
  explain: "DOM y JAXB cargan el documento entero en memoria; SAX y StAX lo recorren por eventos con memoria mínima."
- q: "¿Qué hace la palabra transient en un atributo de una clase Serializable?"
  options: ["Lo cifra", "Hace que no se guarde al serializar", "Lo hace inmutable", "Lo convierte en atributo XML"]
  answer: 1
  explain: "Los atributos transient se omiten y al deserializar toman su valor por defecto."
- q: "Un campo de un CSV contiene el texto: Dixit; edición 2. ¿Cómo debe escribirse si el separador es el punto y coma?"
  options: ["Dixit; edición 2", "\"Dixit; edición 2\"", "Dixit\\; edición 2", "No se puede guardar en CSV"]
  answer: 1
  explain: "Según la RFC 4180, un campo que contiene el separador va entre comillas dobles."
- q: "¿Por qué no hay que deserializar con ObjectInputStream un fichero subido por un usuario?"
  options: ["Porque es lento", "Porque solo funciona con ficheros pequeños", "Porque puede acabar ejecutando código del atacante", "Porque pierde las tildes"]
  answer: 2
  explain: "Las vulnerabilidades de deserialización permiten ejecutar código con clases presentes en el classpath."
- q: "¿Qué ventaja tiene Files.list dentro de try-with-resources?"
  options: ["Ordena las entradas", "Cierra el directorio aunque haya excepción", "Recorre subcarpetas", "Evita las IOException"]
  answer: 1
  explain: "El Stream mantiene un descriptor abierto; try-with-resources lo cierra siempre."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud01-ficheros/ud01-juego/): quiz, parejas y caza de errores.
