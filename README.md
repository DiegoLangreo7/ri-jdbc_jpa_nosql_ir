```text
+--------------------------------------------------------------+
|                                                              |
|    .-------.    ____   ___    JDBC  : HSQLDB                 |
|   /_________\  |  _ \ |_ _|   JPA   : EclipseLink            |
|   |---------|  | |_) | | |    NoSQL : Neo4j & Cypher         |
|   |---------|  |  _ <  | |    IR    : BM25 & Embeddings      |
|   \_________/  |_| \_\|___|                                  |
|                                                              |
|     > Repositorios de Informacion: JDBC, JPA, NoSQL e IR     |
|                                                              |
+--------------------------------------------------------------+
```

---

## Qué es

Colección de cuatro proyectos prácticos de **Repositorios de Información**, cubriendo persistencia relacional, bases de datos de grafos y recuperación de información:

- **JDBC (`jdbc/`):** Sistema de gestión de taller (*Car Workshop System*) con acceso directo a base de datos relacional HSQLDB y arquitectura en capas (UI, negocio, persistencia).
- **JPA (`jpa/`):** Servicios de persistencia ORM del *Car Workshop System* con Jakarta Persistence (EclipseLink), mapeo `orm.xml` y suite de tests unitarios con JUnit 5 y Mockito.
- **NoSQL (`nosql-neo4j/`):** Base de datos de grafos en Neo4j modelando el universo de *Attack on Titan* (personajes, titanes, regiones y eventos), junto con una aplicación CLI en Java para poblar el grafo y ejecutar consultas Cypher.
- **Information Retrieval (`information-retrieval/`):** Cinco cuadernos Jupyter sobre indexación, variantes de BM25, expansión de consultas, evaluación y comparación con búsqueda semántica mediante embeddings.

```text
ri-jdbc_jpa_nosql_ir/
|-- jdbc/                   # Car Workshop System (JDBC + HSQLDB)
|-- jpa/                    # Car Workshop System (JPA / EclipseLink + JUnit 5)
|-- nosql-neo4j/            # Grafo Attack on Titan (Neo4j + CLI Java/Maven)
+-- information-retrieval/  # 5 notebooks de recuperacion de informacion
```

---

## Tecnologías

![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![HSQLDB](https://img.shields.io/badge/HSQLDB-2.7.2-003B57?style=flat-square)
![EclipseLink](https://img.shields.io/badge/JPA-EclipseLink-2C2255?style=flat-square)
![Neo4j](https://img.shields.io/badge/Neo4j-Cypher-008CC1?style=flat-square&logo=neo4j&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?style=flat-square&logo=jupyter&logoColor=white)

---

## Cómo probarlo

```bash
git clone https://github.com/DiegoLangreo7/ri-jdbc_jpa_nosql_ir.git
cd ri-jdbc_jpa_nosql_ir
```

- **NoSQL (Neo4j):** arranca una instancia local de Neo4j, actualiza `nosql-neo4j/data/neo4j/credentials.txt` con tu contraseña y ejecuta el proyecto Maven (`AoT.AoT.App`). La aplicación carga automáticamente `instructions.txt` y ofrece el menú interactivo de consultas de `queries.txt`.
- **Information Retrieval:** abre cualquiera de los 5 archivos `.ipynb` en `information-retrieval/` con Jupyter o Google Colab (instalan sus dependencias en las primeras celdas).
- **JDBC y JPA:** proyectos del dominio *Car Workshop System* que requieren una instancia local de HSQLDB (`jdbc:hsqldb:hsql://localhost`) y el módulo auxiliar del curso (`cws_util` y el POM padre `uo.ri:cws_2024` en el caso de `jpa/`).

---

## Autores

- **Diego García González** ([@DiegoLangreo7](https://github.com/DiegoLangreo7)) — todos los módulos.
- **Óscar Cervero**, **Aitor Gómez** y **Yeray Rodríguez** — coautores del proyecto de **NoSQL (Neo4j)**.
