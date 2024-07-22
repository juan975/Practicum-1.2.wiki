Bienvenido a la Practicum-1.2 wiki!

En este repositorio se lleva a cabo un proyecto de procesamiento de lenguaje natural (NLP) enfocado en discursos de personas famosas. El objetivo principal es procesar estos discursos, almacenarlos en bases de datos y finalmente visualizarlos en un dashboard interactivo.

## Descripción del Proyecto

El proyecto se divide en tres fases principales:

1. **Procesamiento de Texto**
2. **Almacenamiento de Datos**
3. **Visualización de Datos**

### 1. Procesamiento de Texto

Para el procesamiento de los discursos, se utilizaron varias librerías populares de NLP:

- **Spacy:** Utilizado para tareas como tokenización, lematización, y extracción de entidades nombradas. Su rendimiento y facilidad de uso lo hacen ideal para manejar grandes volúmenes de texto.
- **Scikit-learn:** Empleado para tareas de preprocesamiento y modelado, incluyendo vectorización de texto y clasificación.
- **NLTK (Natural Language Toolkit):** Utilizado para una amplia gama de tareas NLP, incluyendo análisis sintáctico y procesamiento de lenguaje natural.

### 2. Almacenamiento de Datos

La información procesada se almacena en dos tipos de bases de datos:

- **MySQL:** Elegida por su robustez y fiabilidad, se configuró una base de datos MySQL para almacenar los datos procesados estructurados. Se diseñaron tablas específicas para guardar tanto los discursos originales como las transformaciones y análisis derivados del procesamiento NLP.
- **MongoDB:** Utilizada para almacenar datos no estructurados y semiestructurados. MongoDB facilita el almacenamiento de documentos JSON, permitiendo una mayor flexibilidad en la forma en que se almacenan y consultan los datos.

### 3. Visualización de Datos

Para la visualización de los datos, se implementó un dashboard interactivo utilizando:

- **Apache Superset:** Una moderna plataforma de visualización de datos que permite crear dashboards y gráficos interactivos de manera sencilla. Se configuraron varios charts y visualizaciones relevantes para mostrar los resultados del análisis de los discursos.

## Estructura del Repositorio

- `/data`: Contiene los conjuntos de datos utilizados en el proyecto.
- `/notebooks`: Jupyter notebooks con el código de procesamiento y análisis de texto.
- `/scripts`: Scripts Python para la carga y transformación de datos.
- `/sql`: Archivos SQL para la creación y gestión de la base de datos MySQL.
- `/mongodb`: Scripts y configuraciones para la gestión de la base de datos MongoDB.
- `/dashboards`: Configuraciones y scripts relacionados con Apache Superset.

## Librerías y Herramientas Utilizadas

- **[Spacy](Apache-Superset.md):** Herramienta avanzada para el procesamiento de lenguaje natural.
- **[Scikit-learn](https://scikit-learn.org/):** Librería para aprendizaje automático en Python.
- **[NLTK](https://www.nltk.org/):** Toolkit para el procesamiento de lenguaje natural.
- **[MySQL](https://www.mysql.com/):** Sistema de gestión de bases de datos relacional.
- **[MongoDB](https://www.mongodb.com/):** Base de datos NoSQL orientada a documentos.
- **[Apache Superset](https://superset.apache.org/):** Plataforma de visualización de datos.

