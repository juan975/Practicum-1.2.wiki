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

- `/Base de datos Relacional`: Contiene un SQL script para crear la base de datos en MySQL.
- `/Ejemplos Spacy`: En esta se encuentra el codigo que se uso para hacer el procesamiento del lenguaje natural con la libreria Spacy respectivamente, también con esta librería se conecto con las bases de datos MySQL y MongoDB.
- `/Ejemplos nltk`: En esta se encuentra el codigo que se uso para hacer ejemplos de procesamiento del lenguaje natural con la libreria nltk respectivamente.
- `/Ejemplos scikit-learn`: En esta se encuentra el codigo que se uso para hacer ejemplos de procesamiento del lenguaje natural con la libreria scikit-learn respectivamente.

## Librerías y Herramientas Utilizadas

- **[Spacy](Spacy):** Herramienta avanzada para el procesamiento de lenguaje natural.
- **[Scikit-learn](Scikit-learn):** Librería para aprendizaje automático en Python.
- **[NLTK](NLTK):** Toolkit para el procesamiento de lenguaje natural.
- **[MySQL](MySQL):** Sistema de gestión de bases de datos relacional.
- **[MongoDB](MongoDB):** Base de datos NoSQL orientada a documentos.
- **[Apache Superset](Apache-Superset):** Plataforma de visualización de datos.



## Librerías y Herramientas Utilizadas

- **[Spacy](Spacy):** Herramienta avanzada para el procesamiento de lenguaje natural.
- **[Scikit-learn](Scikit-learn):** Librería para aprendizaje automático en Python.
- **[NLTK](NLTK):** Toolkit para el procesamiento de lenguaje natural.
- **[MySQL](MySQL):** Sistema de gestión de bases de datos relacional.
- **[MongoDB](MongoDB):** Base de datos NoSQL orientada a documentos.
- **[Apache Superset](Apache-Superset):** Plataforma de visualización de datos.

