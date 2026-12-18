---
title: "UD06 · Prácticas"
weight: 2
bookToc: true
---

# UD06 · Prácticas

{{< ra "RA6" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [6.1 Un JavaBean de verdad](#práctica-61--un-javabean-de-verdad) | Guiada | ●○○ | 2 | RA6: a, b |
| [6.2 Componente de ficheros](#práctica-62--componente-de-ficheros) | Guiada | ●●○ | 2,5 | RA6: c |
| [6.3 Un repositorio, cinco almacenes](#práctica-63--un-repositorio-cinco-almacenes) | Guiada | ●●● | 4 | RA6: d, e, f, g |
| [6.4 Pruebas de contrato con Testcontainers](#práctica-64--pruebas-de-contrato-con-testcontainers) | Guiada | ●●● | 2,5 | RA6: h |
| [6.5 De proyecto a biblioteca](#práctica-65--de-proyecto-a-biblioteca) | Autónoma | ●●○ | 2,5 | RA6: h, i |
| [Tarea final del proyecto · La ludoteca enchufable](#tarea-final-del-proyecto--la-ludoteca-enchufable) | Proyecto | ●●● | 0,5 | RA6: c a i |
| **Total** | | | **14 h** | |

---

## Práctica 6.1 · Un JavaBean de verdad

{{< practica num="6.1" tipo="Guiada" duracion="2 h" nivel="1" ra="RA6: a, b" entorno="Java 21 · IDE" entrega="p6_1/ + README.md" >}}

{{< teoria "6.1" >}}

#### Objetivo

Programar un {{< g "javabean" "JavaBean" >}} con eventos y razonar las ventajas de los componentes.

#### Desarrollo

{{% steps %}}

1. Programa el bean `ConfigAlmacen` (tipo, url, usuario, carpeta) con `PropertyChangeSupport`.
2. Haz que se cargue y guarde con `XMLEncoder` / `XMLDecoder` y comprueba el XML que genera.
3. Escribe un oyente que muestre un aviso cada vez que cambia el tipo de almacén.
4. Usa `Introspector.getBeanInfo` para listar sus propiedades sin conocer la clase.
5. En el README: tabla de ventajas e inconvenientes de la programación por componentes aplicada a la ludoteca, y qué herramienta del curso usarías para cada fase (diseño, compilación, pruebas, documentación, distribución).

{{% /steps %}}

#### Lista de comprobación

- [ ] Bean con eventos funcionando.
- [ ] Persistencia con `XMLEncoder`.
- [ ] Propiedades listadas por introspección.
- [ ] Tabla de ventajas y herramientas.

---

## Práctica 6.2 · Componente de ficheros

{{< practica num="6.2" tipo="Guiada" duracion="2,5 h" nivel="2" ra="RA6: c" entorno="Java 21 · Jackson" entrega="p6_2/" >}}

{{< teoria "6.2" >}}

#### Objetivo

Convertir el código de ficheros de la UD01 en un componente con interfaz.

#### Desarrollo

{{% steps %}}

1. Define las interfaces `SocioRepositorio`, `JuegoRepositorio` y `PrestamoRepositorio` y la excepción `AlmacenException`.
2. Implementa las tres en un paquete `ficheros` usando los formatos de la UD01.
3. Garantiza que ningún método deja escapar `IOException` ni `JsonProcessingException`.
4. Haz la implementación segura frente a dos hilos que guardan a la vez (`synchronized` o `ReentrantReadWriteLock`).

{{% /steps %}}

#### Lista de comprobación

- [ ] Interfaces y excepción propias.
- [ ] Implementación de ficheros completa.
- [ ] Ninguna excepción técnica en la interfaz.

---

## Práctica 6.3 · Un repositorio, cinco almacenes

{{< practica num="6.3" tipo="Guiada" duracion="4 h" nivel="3" ra="RA6: d, e, f, g" entorno="JDBC · Hibernate · ObjectDB · MongoDB" entrega="p6_3/ (multimódulo Maven)" >}}

{{< teoria "6.3" >}}

#### Objetivo

Programar componentes que gestionan los mismos datos con conectores, {{< g "orm" "ORM" >}}, base de objetos y base documental.

#### Desarrollo

{{% steps %}}

1. Organiza un proyecto {{< g "maven" "Maven" >}} multimódulo: `ludoteca-api` (interfaces y modelo), `ludoteca-ficheros`, `ludoteca-jdbc`, `ludoteca-jpa`, `ludoteca-objectdb`, `ludoteca-mongo` y `ludoteca-app`.
2. Reutiliza el código de cada unidad para implementar `JuegoRepositorio` en cada módulo.
3. Escribe una factoría que elija la implementación según `almacen.properties`.
4. Cambia la factoría por `ServiceLoader`: cada módulo declara su proveedor en `META-INF/services`.
5. Comprueba que `ludoteca-app` **no depende** en compilación de ningún módulo de almacén (solo en ejecución, con `<scope>runtime</scope>`).

{{% /steps %}}

#### Lista de comprobación

- [ ] Cinco implementaciones de la misma interfaz.
- [ ] Almacén elegido por configuración sin recompilar.
- [ ] `ServiceLoader` funcionando.
- [ ] La aplicación solo conoce la API.

---

## Práctica 6.4 · Pruebas de contrato con Testcontainers

{{< practica num="6.4" tipo="Guiada" duracion="2,5 h" nivel="3" ra="RA6: h" entorno="JUnit 5 · Testcontainers · Docker" entrega="p6_3/ con pruebas" >}}

{{< teoria "6.4" >}}

#### Objetivo

Probar todas las implementaciones con la misma batería de pruebas.

#### Desarrollo

{{% steps %}}

1. Escribe la clase abstracta `JuegoRepositorioContrato` con al menos ocho pruebas (alta, búsqueda por id, inexistente, para *n* jugadores, por categoría, modificación, borrado, título duplicado).
2. Crea una subclase por implementación. Usa `@TempDir` para ficheros y {{< g "objectdb" "ObjectDB" >}}, y {{< g "testcontainers" "Testcontainers" >}} para PostgreSQL y {{< g "mongodb" "MongoDB" >}}.
3. Prueba `PrestamoServicioImpl` con Mockito, sin base de datos: la regla de los tres préstamos y el juego ya prestado.
4. Mide la cobertura con JaCoCo y documenta qué no está cubierto.

{{% /steps %}}

#### Lista de comprobación

- [ ] Contrato de ocho pruebas o más.
- [ ] Las cinco implementaciones pasan el contrato.
- [ ] Servicio probado con dobles.
- [ ] Informe de cobertura.

---

## Práctica 6.5 · De proyecto a biblioteca

{{< practica num="6.5" tipo="Autónoma" duracion="2,5 h" nivel="2" ra="RA6: h, i" entorno="Maven · Javadoc" entrega="p6_5/ + otra aplicación que la usa" >}}

{{< teoria "6.5" >}}

#### Objetivo

Documentar, versionar e integrar el componente en una aplicación distinta.

#### Desarrollo

Documenta con {{< g "javadoc" "Javadoc" >}} la API completa y escribe un `README.md` de la biblioteca (instalación, configuración, ejemplo) y un `CHANGELOG.md`. Publica la versión `1.0.0` en tu repositorio local con `mvn install`. Crea **otra** aplicación (por ejemplo, un pequeño servidor HTTP con `com.sun.net.httpserver` que devuelve el catálogo en {{< g "json" "JSON" >}}) que use la biblioteca como dependencia. Después cambia la interfaz de forma incompatible, publica la `2.0.0` y comprueba qué le pasa a la aplicación.

#### Lista de comprobación

- [ ] Javadoc, README y CHANGELOG.
- [ ] Biblioteca instalada y usada por una segunda aplicación.
- [ ] Cambio de versión mayor razonado.

---

## Tarea final del proyecto · La ludoteca enchufable

{{< practica etiqueta="Proyecto" num="UD06" tipo="Proyecto" duracion="0,5 h" nivel="3" ra="RA6: c, d, e, f, g, h, i" entorno="Todo el curso" entrega="ludoteca/ con etiqueta ud06" >}}

{{< teoria "6.P" >}}

Cierra la [Ludoteca Turia](/guia/proyecto-ludoteca/): la aplicación de consola usa solo `LudotecaRepositorio` y `PrestamoServicio`, y el almacén se elige en `almacen.properties` entre ficheros, H2, PostgreSQL ({{< g "jdbc" "JDBC" >}} o {{< g "jpa" "JPA" >}}), {{< g "objectdb" "ObjectDB" >}} y {{< g "mongodb" "MongoDB" >}}. Todas las implementaciones pasan el mismo contrato de pruebas. Añade una opción de menú para **migrar** todos los datos de un almacén a otro usando solo la interfaz. El README explica cómo cambiar de almacén y cómo añadir uno nuevo.
