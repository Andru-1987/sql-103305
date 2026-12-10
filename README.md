### [Módulo 1: Fundamentos de Bases de Datos y PostgreSQL](https://github.com/)
- **Enfoque**: Diagnóstico e instalación del ecosistema cliente-servidor de PostgreSQL.
- **Hitos de aprendizaje**: Modelo Entidad-Relación (ER), cardinalidades (1:1, 1:N, N:M), normalización básica (1NF, 2NF) y el comando `CREATE DATABASE`.
- **Herramientas**: pgAdmin 4, DBeaver, psql CLI.

### [Módulo 2: Diseño y Manipulación de Datos (DDL & DML)](https://github.com/)
- **Enfoque**: Diseño y modificación de esquemas robustos aplicando restricciones estrictas.
- **Hitos de aprendizaje**: Definición de tablas (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`), restricciones de integridad (`PRIMARY KEY`, `FOREIGN KEY`, `CHECK`, `NOT NULL`, `UNIQUE`) e ingesta manual y masiva (`INSERT`, `COPY` de archivos CSV).
- **Seguridad**: Control de transacciones robustas mediante atomicidad (`BEGIN`, `COMMIT`, `ROLLBACK`).

### [Módulo 3: Consultas Esenciales y Filtrado de Datos](https://github.com/)
- **Enfoque**: Extracción precisa y depuración de colecciones en tablas individuales.
- **Hitos de aprendizaje**: Filtros lógicos complejos (`WHERE`, `AND`, `OR`, `NOT`, `LIKE` / `ILIKE`), ordenamiento y paginación (`ORDER BY`, `LIMIT`, `OFFSET`) y gestión de valores ausentes (`IS NULL`, `COALESCE`).
- **Métricas**: Agregaciones directas con `COUNT`, `SUM`, `AVG`, `MIN` y `MAX`.

### [Módulo 4: Relaciones, JOINS y Agrupaciones Avanzadas](https://github.com/)
- **Enfoque**: Conexión de múltiples orígenes y consolidación de conjuntos de datos fragmentados.
- **Hitos de aprendizaje**: Álgebra relacional de uniones (`INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `FULL OUTER JOIN`), resolución de ambigüedades mediante alias, segmentación (`GROUP BY`) y filtrado posterior a la agrupación (`HAVING`).
- **Multicapa**: Subconsultas anidadas y teoría de conjuntos (`UNION`, `INTERSECT`, `EXCEPT`).

### [Módulo 5: SQL Avanzado para Análisis de Datos](https://github.com/)
- **Enfoque**: Procesamiento analítico complejo y reestructuración lógica secuencial.
- **Hitos de aprendizaje**: Expresiones de Tabla Comunes (`WITH` CTEs), CTEs recursivas para estructuras jerárquicas y funciones de ventana para clasificaciones competitivas y acumulados (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `PARTITION BY`, `SUM() OVER`).
- **Lógica temporal**: Extracción de componentes de fecha con `EXTRACT`, intervalos y lógica condicional sobre la marcha con `CASE WHEN`.

### [Módulo 6: Optimización y Rendimiento en PostgreSQL](https://github.com/)
- **Enfoque**: Diagnóstico e ingeniería de rendimiento interno para consultas a gran escala.
- **Hitos de aprendizaje**: El planificador secreto (`EXPLAIN`, `EXPLAIN ANALYZE`), ineficiencias de lectura (*Sequential Scan* vs *Index Scan*), control de concurrencia multiversión (MVCC) y el proceso físico de mantenimiento (`VACUUM`).
- **Indexación**: Estructuras físicas B-Tree, Hash e Índices Invertidos Generalizados (GIN).
- **Caché**: Implementación de Vistas Materializadas para reportes analíticos masivos.

### [Módulo 7: PostgreSQL Moderno: JSONB y Extensiones AI](https://github.com/)
- **Enfoque**: Extensibilidad, almacenamiento híbrido de documentos e integración de inteligencia artificial.
- **Hitos de aprendizaje**: Manipulación de datos semiestructurados con `JSONB` en formato binario descompuesto, operadores de extracción (`->`, `->>`) e indexación GIN de claves internas.
- **Búsqueda avanzada**: Búsqueda de Texto Completo (*Full-Text Search*) nativa con reducción lingüística (`to_tsvector`, `to_tsquery`, `@@`, `ts_rank`) y almacenamiento de embeddings vectoriales para búsquedas semánticas con la extensión `pgvector`.
- **Gobernanza**: Roles sin login, herencia de privilegios y control de acceso basado en roles (RBAC) bajo el principio de menor privilegio.

### [Módulo 8: Proyecto Final Capstone (Análisis Exploratorio de Datos)](https://github.com/)
- **Enfoque**: Simulación completa del flujo de trabajo de un Analista o Ingeniero de Datos senior.
- **Hitos de aprendizaje**: Definición de infraestructuras limpias, procesos de extracción, transformación y carga (ETL), limpieza estricta de outliers/nulos y comunicación de insights estratégicos accionables para la toma de decisiones.

---

## Estructura Recomendada del Repositorio

Para mantener un orden metodológico y profesional, se estructura el espacio de trabajo en las siguientes carpetas y archivos clave:

```bash
├── .gitignore
├── README.md                           <-- Este documento descriptivo y técnico
├── capstone_project/                   <-- Entregable de la integración de final de carrera
│   ├── estructura.sql                  <-- Scripts de DDL de creación de base de datos y carga
│   ├── analisis.sql                    <-- Consultas analíticas, subconsultas y window functions
│   └── README.md                       <-- Interpretación de negocio de los datos limpios
├── modulo_1_fundamentos/               <-- Diagramas ER, laboratorios de instalación y meta-comandos
├── modulo_2_ddl_dml/                   <-- Scripts SQL de creación de tablas, llaves y transacciones
├── modulo_5_analisis_avanzado/          <-- Reportes avanzados estructurados con CTEs y ventanas
└── modulo_7_moderno/                   <-- Prácticas con campos JSONB, FTS y esquemas de roles (RBAC)

```

---

## Conectividad Local de Referencia

Para interactuar con la base de datos a través de cualquier interfaz gráfica (DBeaver, pgAdmin) o entorno de programación externa (Python, BI tools), los parámetros de comunicación son:

* **Host**: `localhost` (para conexiones locales)
* **Puerto**: `5432` (puerto predeterminado del motor)
* **Base de Datos**: `capstone_project` (o `postgres` para acceso maestro inicial)
* **Usuario**: `postgres` (o tu usuario personalizado con rol heredado)
* **Contraseña**: *La contraseña de administrador configurada durante la instalación*

---

## Recomendacion con Neon (Opcional en la nube)

[Neon DB](https://neon.com/)
Conexion directamente con DBeaver en el sector de conexiones.

---

## Convenciones y Buenas Prácticas del Código

* **Sintaxis**: Escribir todas las palabras clave y comandos reservados de SQL en **MAYÚSCULAS** (`SELECT`, `FROM`, `WHERE`).
* **Nomenclatura**: Nombrar tablas y campos de forma consistente en **minúsculas** y con estilo **snake_case** (ej. `id_cliente`). Las entidades lógicas de diseño deben ir siempre en **singular**.
* **Seguridad DML**: Nunca ejecutar un `UPDATE` o `DELETE` sin un filtro `WHERE` asociado. Utilizar siempre bloques transaccionales manuales (`BEGIN ... COMMIT / ROLLBACK`) para modificaciones masivas.
* **Rendimiento**: Evitar el uso descontrolado de `SELECT *` en entornos de producción y automatización. Especificar explícitamente las columnas necesarias para no sobrecargar el Buffer Pool.

