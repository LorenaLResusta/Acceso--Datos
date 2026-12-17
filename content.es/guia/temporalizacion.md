---
title: "Temporalización"
weight: 3
bookToc: true
---

# Temporalización

El módulo tiene **120 horas** en 2.º DAM. En la Comunitat Valenciana el segundo curso se concentra en los dos primeros trimestres, antes de la formación en empresa, así que el ritmo habitual es de **6 horas semanales durante unas 20 semanas**. Las horas de cada unidad son orientativas: el profesorado las ajusta al calendario del centro.

| Unidad | Teoría | Prácticas | Total | Semanas | Evaluación |
|---|--:|--:|--:|:-:|:-:|
| [UD01 Ficheros](/ud01-ficheros/) | 7 | 15 | **22** | 1 a 4 | 1.ª |
| [UD02 Conectores: JDBC](/ud02-conectores/) | 8 | 16 | **24** | 5 a 8 | 1.ª |
| [UD03 Mapeo objeto-relacional](/ud03-orm/) | 7 | 15 | **22** | 9 a 12 | 1.ª / 2.ª |
| [UD04 Bases de datos de objetos](/ud04-bd-objetos/) | 5 | 9 | **14** | 13 a 14 | 2.ª |
| [UD05 Bases de datos documentales](/ud05-bd-documentales/) | 6 | 12 | **18** | 15 a 17 | 2.ª |
| [UD06 Componentes de acceso a datos](/ud06-componentes/) | 6 | 14 | **20** | 18 a 20 | 2.ª |
| **Total** | **39** | **81** | **120** | | |

```mermaid
gantt
    dateFormat  X
    axisFormat  %s
    title Semanas del curso
    section 1.ª evaluación
    UD01 Ficheros            :a1, 0, 4
    UD02 JDBC                :a2, after a1, 4
    UD03 ORM                 :a3, after a2, 4
    section 2.ª evaluación
    UD04 Objetos             :a4, after a3, 2
    UD05 Documentales        :a5, after a4, 3
    UD06 Componentes         :a6, after a5, 3
```

> [!TIP]
> Cada unidad termina con una **tarea del proyecto**: la Ludoteca Turia cambia de almacén (ficheros → JDBC → JPA → objetos → MongoDB) y en la UD06 todas esas versiones se esconden detrás de un mismo componente. Si llevas el proyecto al día, la última unidad es casi un repaso.
