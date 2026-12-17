---
title: "Entorno de trabajo"
weight: 4
bookToc: true
---

# Entorno de trabajo

Todas las prácticas se hacen en **Java 21** con **Maven**. Los gestores de bases de datos de servidor se levantan con **Docker Compose**, así nadie instala PostgreSQL ni MongoDB «a mano» y todo el grupo trabaja con las mismas versiones.

## Lo que necesitas

| Herramienta | Versión | Para qué |
|---|---|---|
| **JDK** | Eclipse Temurin 21 (LTS) | compilar y ejecutar |
| **Maven** | 3.9 o superior | dependencias, compilación, pruebas y empaquetado |
| **IDE** | IntelliJ IDEA Community o VS Code con *Extension Pack for Java* | editar y depurar |
| **Docker** | Docker Engine o Docker Desktop con Compose v2 | PostgreSQL, MariaDB, MongoDB y BaseX |
| **Cliente de bases de datos** | DBeaver Community | ver las tablas y documentos que crea tu programa |
| **Git** | cualquiera reciente | entregar las prácticas (repaso en el curso [Git desde cero](https://lorenalresusta.github.io/Git/)) |

Comprueba la instalación:

```bash
java -version      # openjdk version "21..."
mvn -v             # Apache Maven 3.9...
docker compose version
```

## El proyecto Maven base

Cada práctica parte del mismo esqueleto. La parte importante del `pom.xml` es la versión de Java y las dependencias que se van añadiendo unidad a unidad:

```xml
<properties>
  <maven.compiler.release>21</maven.compiler.release>
  <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>

<dependencies>
  <!-- UD01: JSON -->
  <dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.18.2</version>
  </dependency>
  <!-- UD02: conectores JDBC -->
  <dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>2.3.232</version>
  </dependency>
  <dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <version>42.7.4</version>
  </dependency>
  <!-- Pruebas -->
  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.11.4</version>
    <scope>test</scope>
  </dependency>
</dependencies>
```

> [!NOTE]
> Las versiones de esta tabla son las de septiembre de 2026 o anteriores estables. Antes de empezar, mira la última versión de cada dependencia en [Maven Central](https://central.sonatype.com/): Maven no actualiza solo.

## Los servidores en Docker

Guarda este `compose.yaml` en una carpeta `servidores/` y arráncalo con `docker compose up -d`. Cada unidad usa solo los servicios que necesita.

```yaml
services:
  postgres:            # UD02, UD03 y UD04
    image: postgres:17
    environment:
      POSTGRES_USER: ludoteca
      POSTGRES_PASSWORD: ludoteca
      POSTGRES_DB: ludoteca
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]

  mariadb:             # UD02 (segundo gestor)
    image: mariadb:11
    environment:
      MARIADB_ROOT_PASSWORD: root
      MARIADB_DATABASE: ludoteca
      MARIADB_USER: ludoteca
      MARIADB_PASSWORD: ludoteca
    ports: ["3306:3306"]

  mongo:               # UD05
    image: mongo:8
    ports: ["27017:27017"]
    volumes: [mongodata:/data/db]

  basex:               # UD05 (base nativa XML)
    image: basex/basexhttp:latest
    ports: ["8984:8984", "1984:1984"]

volumes:
  pgdata:
  mongodata:
```

> [!WARNING]
> Las contraseñas de este fichero son **solo para el aula**. En un proyecto real nunca se escriben en el código ni en el repositorio: se leen de variables de entorno o de un gestor de secretos (lo verás en la UD02).

## Los gestores embebidos

**H2** y **SQLite** no necesitan servidor: son una biblioteca que se añade al `pom.xml` y la base de datos es un fichero (o vive en memoria). Son perfectos para empezar y para las pruebas automáticas. **ObjectDB** (UD04) también funciona embebido.

| Gestor | Tipo | Dónde se usa |
|---|---|---|
| H2 | relacional embebido o servidor | UD02, UD03 y pruebas |
| SQLite | relacional embebido | UD02 |
| PostgreSQL | relacional y objeto-relacional, servidor | UD02, UD03, UD04 |
| MariaDB | relacional, servidor | UD02 |
| ObjectDB | orientado a objetos, embebido | UD04 |
| BaseX | nativo XML, servidor o embebido | UD05 |
| MongoDB | documental, servidor | UD05, UD06 |

## Organización de las entregas

Cada alumno tiene un repositorio privado con una carpeta por práctica (`p1_1/`, `p1_2/`…) y una carpeta `ludoteca/` con el proyecto transversal. Cada entrega lleva un `README.md` con cómo se ejecuta y las capturas que pida el enunciado.
