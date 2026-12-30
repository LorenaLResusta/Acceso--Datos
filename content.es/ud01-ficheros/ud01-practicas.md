---
title: "UD01 · Prácticas"
weight: 2
bookToc: true
---

# UD01 · Prácticas

{{< ra "RA1" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [1.1 Explorador de carpetas](#práctica-11--explorador-de-carpetas) | Guiada | ●○○ | 2 | RA1: a, f |
| [1.2 Texto contra binario](#práctica-12--texto-contra-binario) | Guiada | ●○○ | 1,5 | RA1: b, f |
| [1.3 Fichero de socios con acceso directo](#práctica-13--fichero-de-socios-con-acceso-directo) | Guiada | ●●○ | 2,5 | RA1: b, f |
| [1.4 Importar un CSV con errores](#práctica-14--importar-un-csv-con-errores) | Autónoma | ●●○ | 1,5 | RA1: f |
| [1.5 El catálogo en XML con DOM y StAX](#práctica-15--el-catálogo-en-xml-con-dom-y-stax) | Guiada | ●●○ | 2,5 | RA1: c, d, f |
| [1.6 De objetos a XML con JAXB](#práctica-16--de-objetos-a-xml-con-jaxb) | Guiada | ●●○ | 1,5 | RA1: d |
| [1.7 Cambiar de formato: XSLT y JSON](#práctica-17--cambiar-de-formato-xslt-y-json) | Guiada | ●●● | 2 | RA1: e |
| [1.8 Pruebas y documentación](#práctica-18--pruebas-y-documentación) | Autónoma | ●●○ | 1 | RA1: g |
| [Tarea del proyecto · La ludoteca en ficheros](#tarea-del-proyecto--la-ludoteca-en-ficheros) | Proyecto | ●●○ | 0,5 | RA1: a, d, e, g |
| **Total** | | | **15 h** | |

---

## Práctica 1.1 · Explorador de carpetas

{{< practica num="1.1" tipo="Guiada" duracion="2 h" nivel="1" ra="RA1: a, f" entorno="Java 21 · Maven" entrega="p1_1/ (proyecto Maven)" >}}

{{< teoria "1.1" >}}

#### Objetivo

Recorrer, crear, copiar y borrar ficheros y directorios con `Path` y `Files`.

#### Desarrollo

{{% steps %}}

1. **Proyecto.** Crea un proyecto {{< g "maven" "Maven" >}} `p1_1` con `maven.compiler.release` 21 y una clase `Explorador` con `main`.
2. **Listar.** El programa recibe una ruta como argumento y muestra su contenido en forma de árbol (sangría por nivel), con el tamaño de cada fichero y la fecha de última modificación. Usa `Files.walk` dentro de un *{{< g "trywith" "try-with-resources" >}}*.
3. **Resumen.** Al final muestra el número de ficheros, de carpetas, el tamaño total y las tres extensiones más frecuentes.
4. **Operaciones.** Añade un menú: crear carpeta, copiar un fichero, mover, borrar (pidiendo confirmación) y buscar por nombre con comodines (`PathMatcher` con `glob:*.csv`).
5. **Errores.** Prueba con una ruta que no existe, con una carpeta sin permiso de lectura (`chmod 000`) y con un destino que ya existe. Cada caso debe dar un mensaje claro, distinto y sin traza de pila.

{{% /steps %}}

#### Lista de comprobación

- [ ] Árbol con tamaños y fechas.
- [ ] Resumen con extensiones más frecuentes.
- [ ] Menú con las cinco operaciones.
- [ ] Tres errores provocados con su mensaje (captura en el `README.md`).

---

## Práctica 1.2 · Texto contra binario

{{< practica num="1.2" tipo="Guiada" duracion="1,5 h" nivel="1" ra="RA1: b, f" entorno="Java 21" entrega="p1_2/ + tabla en README.md" >}}

{{< teoria "1.2" >}}

#### Objetivo

Comparar el tamaño y la velocidad de un mismo conjunto de datos guardado como texto y como binario.

#### Desarrollo

{{% steps %}}

1. Genera 100 000 juegos aleatorios (id, título de 20 letras, jugadores mínimos y máximos, precio `double`).
2. Guárdalos en `juegos.txt` (una línea por juego, campos con `;`) con `BufferedWriter`, y en `juegos.dat` con `DataOutputStream`.
3. Mide con `System.nanoTime()` el tiempo de escritura y de lectura completa de cada uno, y el tamaño con `Files.size`.
4. Repite la escritura binaria **sin** `BufferedOutputStream`. Anota la diferencia.
5. Abre los dos ficheros con un editor y con `hexdump -C juegos.dat | head`. Explica en el README qué ves.

{{% /steps %}}

#### Lista de comprobación

- [ ] Tabla con tamaño y tiempos de los tres casos.
- [ ] Explicación de por qué el *{{< g "buffer" "buffer" >}}* cambia tanto el tiempo.
- [ ] Captura del volcado hexadecimal con un registro señalado.

---

## Práctica 1.3 · Fichero de socios con acceso directo

{{< practica num="1.3" tipo="Guiada" duracion="2,5 h" nivel="2" ra="RA1: b, f" entorno="Java 21" entrega="p1_3/" >}}

{{< teoria "1.3" >}}

{{< ilustra id="ud01-p-registro" alt="Un registro de tamaño fijo dividido en campos: id, 4 bytes; nombre, 40 bytes; y activo, 1 byte. El registro siguiente empieza justo después." pie="Con campos de tamaño fijo se sabe dónde empieza cada registro. Las medidas son de ejemplo: calcula las tuyas." >}}

#### Objetivo

Construir un fichero de registros de longitud fija y consultarlo y modificarlo con `RandomAccessFile`.

#### Desarrollo

{{% steps %}}

1. Define el registro: `int id`, nombre de 30 caracteres, email de 40, `int` año de alta y `boolean activo`. Calcula su tamaño en bytes y escríbelo como constante.
2. Programa `escribir(Socio s)`, que coloca el socio en la posición `(id − 1) × TAM`, rellenando con espacios los textos cortos y recortando los largos.
3. Programa `leer(int id)`, `darDeBaja(int id)` (cambia solo el `boolean`) y `listarActivos()`.
4. ¿Qué pasa si escribes el socio 50 en un fichero que solo tiene 3? Mira el tamaño del fichero y explica el resultado.
5. Añade un fichero índice `socios.idx` que guarde pares (email, número de registro) para buscar por email sin recorrer el fichero.

{{% /steps %}}

#### Lista de comprobación

- [ ] Tamaño del registro calculado y justificado.
- [ ] Lectura y baja de un registro sin reescribir el fichero.
- [ ] Respuesta razonada al paso 4.
- [ ] Búsqueda por email usando el índice.

---

## Práctica 1.4 · Importar un CSV con errores

{{< practica num="1.4" tipo="Autónoma" duracion="1,5 h" nivel="2" ra="RA1: f" entorno="Java 21 · Apache Commons CSV" entrega="p1_4/ + informe de errores" >}}

{{< teoria "1.4" >}}

#### Objetivo

Leer un {{< g "csv" "CSV" >}} real, con comillas, campos vacíos y líneas mal formadas, sin que el programa se detenga.

#### Desarrollo

Te damos `juegos_donados.csv`, 300 juegos que ha recibido la ludoteca, exportados de una hoja de cálculo. Tiene títulos con punto y coma entre comillas, edades escritas como «8+», líneas con columnas de más y alguna línea en blanco. Programa la importación con Apache Commons CSV de forma que:

- importe las líneas correctas a una lista de `Juego`;
- escriba en `errores.txt` cada línea rechazada con su número y el motivo;
- muestre al final «N importados, M rechazados».

#### Lista de comprobación

- [ ] Ninguna excepción sin capturar con el fichero de prueba.
- [ ] `errores.txt` con número de línea y motivo.
- [ ] Los títulos con separador dentro se leen completos.

---

## Práctica 1.5 · El catálogo en XML con DOM y StAX

{{< practica num="1.5" tipo="Guiada" duracion="2,5 h" nivel="2" ra="RA1: c, d, f" entorno="Java 21 · DOM · StAX" entrega="p1_5/ + juegos.xml" >}}

{{< teoria "1.5" >}}

#### Objetivo

Leer, modificar y escribir el catálogo de juegos en XML con {{< g "dom" "DOM" >}}, y leerlo de nuevo con {{< g "stax" "StAX" >}}.

#### Desarrollo

{{% steps %}}

1. Escribe a mano `juegos.xml` con cinco juegos siguiendo la estructura de la teoría (atributos `id` y `edad`, elementos `titulo`, `jugadores`, `categoria`).
2. **Lectura con DOM.** Muestra una tabla con título, jugadores y categorías.
3. **Modificación con DOM.** Añade un juego, cambia la edad de otro y borra un tercero. Guarda el resultado con sangría.
4. **Consulta con {{< g "xpath" "XPath" >}}.** Lista los juegos para 2 jugadores (`jugadores[@min<=2 and @max>=2]`).
5. **Lectura con StAX.** Cuenta cuántos juegos hay por categoría sin cargar el árbol.
6. **Validación.** Escribe un `juegos.xsd` y valida el documento con `SchemaFactory` antes de leerlo. Rompe el XML a propósito y comprueba el mensaje.

{{% /steps %}}

#### Lista de comprobación

- [ ] Tabla de juegos leída con DOM.
- [ ] XML modificado y guardado con sangría.
- [ ] Consulta XPath correcta.
- [ ] Recuento por categoría con StAX.
- [ ] {{< g "xsd" "XSD" >}} y validación con un error provocado.

---

## Práctica 1.6 · De objetos a XML con JAXB

{{< practica num="1.6" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA1: d" entorno="Java 21 · Jakarta XML Binding 4" entrega="p1_6/" >}}

{{< teoria "1.6" >}}

#### Objetivo

Enlazar las clases del modelo con el XML del catálogo mediante anotaciones.

#### Desarrollo

{{% steps %}}

1. Añade al `pom.xml` `jakarta.xml.bind-api` y su implementación `org.glassfish.jaxb:jaxb-runtime`.
2. Anota `Catalogo` y `Juego` para que lean **exactamente** el `juegos.xml` de la práctica anterior (atributos como atributos, listas de categorías).
3. Lee el catálogo, añade un juego desde Java y guárdalo. Compara el XML con el que generaste con {{< g "dom" "DOM" >}}.
4. Usa un `XmlAdapter` para guardar una fecha de alta con formato `dd/MM/yyyy`.

{{% /steps %}}

#### Lista de comprobación

- [ ] Lectura del XML de la 1.5 sin cambiarlo.
- [ ] Escritura con el juego añadido.
- [ ] Adaptador de fecha funcionando.

---

## Práctica 1.7 · Cambiar de formato: XSLT y JSON

{{< practica num="1.7" tipo="Guiada" duracion="2 h" nivel="3" ra="RA1: e" entorno="Java 21 · XSLT 1.0 · Jackson" entrega="p1_7/ + catalogo.html + juegos.json" >}}

{{< teoria "1.7" >}}

#### Objetivo

Convertir la información del catálogo XML a otros formatos: HTML con {{< g "xslt" "XSLT" >}} y {{< g "json" "JSON" >}} con {{< g "jackson" "Jackson" >}}.

#### Desarrollo

{{% steps %}}

1. Escribe `catalogo-html.xsl`, que genere una página HTML con una tabla de juegos ordenada por título (`xsl:sort`) y la edad mínima destacada si es menor de 8.
2. Aplica la transformación desde Java y abre el HTML en el navegador.
3. Lee el XML con {{< g "jaxb" "JAXB" >}} y escribe los mismos objetos en `juegos.json` con Jackson.
4. Haz el camino inverso: lee `juegos.json` y genera `juegos2.xml`. Comprueba con un `diff` que el contenido coincide.
5. Exporta además a {{< g "csv" "CSV" >}}. Rellena en el README una tabla con el tamaño de los cuatro ficheros.

{{% /steps %}}

#### Lista de comprobación

- [ ] HTML generado con XSLT, ordenado y con edades destacadas.
- [ ] Conversión XML → JSON → XML sin pérdidas.
- [ ] Tabla comparativa de tamaños.

---

## Práctica 1.8 · Pruebas y documentación

{{< practica num="1.8" tipo="Autónoma" duracion="1 h" nivel="2" ra="RA1: g" entorno="JUnit 5 · Javadoc" entrega="p1_7/ con pruebas y docs" >}}

{{< teoria "1.8" >}}

#### Objetivo

Probar automáticamente las conversiones de la práctica anterior y documentarlas.

#### Desarrollo

Escribe al menos **seis pruebas** {{< g "junit" "JUnit" >}} con `@TempDir`: lectura de un XML válido, de uno inválido (debe lanzar tu excepción), ida y vuelta XML → {{< g "json" "JSON" >}} → XML, {{< g "csv" "CSV" >}} con comillas, fichero inexistente y fichero vacío. Documenta con {{< g "javadoc" "Javadoc" >}} las clases públicas y genera la documentación con `mvn javadoc:javadoc`.

#### Lista de comprobación

- [ ] `mvn test` en verde con seis pruebas o más.
- [ ] Javadoc generado sin avisos.

---

## Tarea del proyecto · La ludoteca en ficheros

{{< practica etiqueta="Proyecto" num="UD01" tipo="Proyecto" duracion="0,5 h" nivel="2" ra="RA1: a, d, e, g" entorno="Java 21 · Jackson · JAXB" entrega="ludoteca/ con etiqueta ud01" >}}

{{< teoria "1.P" >}}

Construye la primera versión de la [Ludoteca Turia](/guia/proyecto-ludoteca/): socios en `socios.csv`, juegos en `juegos.xml` ({{< g "jaxb" "JAXB" >}}) y préstamos en `prestamos.json` ({{< g "jackson" "Jackson" >}}), todo en una carpeta `datos/` que se crea si no existe. El menú tiene todas las opciones del proyecto; la opción 5 exporta el catálogo a HTML con tu {{< g "xslt" "XSLT" >}}. Al salir se guardan los cambios; si algo falla al guardar, el programa avisa y **no pierde** los datos anteriores (escribe en un temporal y luego usa `Files.move` con `ATOMIC_MOVE`).
