---
title: "Prácticas y evaluación"
weight: 6
bookToc: true
---

# Cómo son las prácticas y la evaluación

## Tipos de práctica

| Tipo | Cómo es | Qué se valora |
|---|---|---|
| **Guiada** | pasos detallados; aprendes la técnica | que funcione y que entiendas lo que has hecho |
| **Autónoma** | un enunciado y unos requisitos; decides tú cómo | diseño, código limpio y pruebas |
| **Reto** | un problema abierto, a veces con errores escondidos | razonamiento y explicación de la solución |
| **Proyecto** | la tarea de la Ludoteca Turia de cada unidad | integración con lo anterior |

Cada práctica tiene una ficha con su duración, dificultad (●○○ a ●●●), los criterios de evaluación que trabaja y qué se entrega.

## Qué debe tener una entrega

- Un proyecto Maven que **compila con `mvn package`** sin errores.
- Un `README.md` con cómo se ejecuta y, si hace falta, qué servicios de Docker usa.
- Las **excepciones gestionadas**: ningún `catch` vacío, recursos cerrados con *try-with-resources*.
- **Pruebas** (JUnit) cuando el enunciado las pide, y siempre a partir de la UD03.
- Código y comentarios en castellano o en inglés, pero sin mezclar.

> [!CAUTION]
> Si una entrega no compila, se devuelve sin corregir. Comprueba `mvn clean package` en una carpeta limpia antes de entregar.

## Evaluación

La nota de cada RA sale de las prácticas y de una prueba práctica por evaluación. El peso de cada RA es proporcional a sus horas:

| RA | Unidad | Peso |
|---|---|--:|
| RA1 · Ficheros | UD01 | 18 % |
| RA2 · Conectores | UD02 | 20 % |
| RA3 · ORM | UD03 | 18 % |
| RA4 · Bases de datos de objetos | UD04 | 12 % |
| RA5 · Bases de datos documentales | UD05 | 15 % |
| RA6 · Componentes | UD06 | 17 % |

Dentro de cada RA: **prácticas 40 %**, **tarea del proyecto 20 %** y **prueba práctica 40 %**. Para superar el módulo hay que tener aprobados todos los RA. El uso de asistentes de IA está permitido si se declara en el `README.md` y se sabe explicar cada línea en la revisión.
