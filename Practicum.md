En este repositorio se lleva a cabo un proyecto de procesamiento de lenguaje natural (NLP) enfocado en discursos de personas famosas. El objetivo principal es procesar estos discursos, almacenarlos en una base de datos y finalmente visualizarlos en un dashboard interactivo.

## Descripción del Proyecto
El proyecto se divide en tres fases principales:

1. Procesamiento de Texto
2. Almacenamiento de Datos
3. Visualización de Datos
### 1. Procesamiento de Texto
Para el procesamiento de los discursos, se utilizaron varias librerías populares de NLP:

Spacy: Utilizado para tareas como tokenización, lematización, y extracción de entidades nombradas. Su rendimiento y facilidad de uso lo hacen ideal para manejar grandes volúmenes de texto.
Scikit-learn: Empleado para tareas de preprocesamiento y modelado, incluyendo vectorización de texto y clasificación.
NLTK (Natural Language Toolkit): Utilizado para una amplia gama de tareas NLP, incluyendo análisis sintáctico y procesamiento de lenguaje natural.
### 2. Almacenamiento de Datos
La información procesada se almacena en una base de datos relacional:

MySQL: Elegida por su robustez y fiabilidad, se configuró una base de datos MySQL para almacenar los datos procesados. Se diseñaron tablas específicas para guardar tanto los discursos originales como las transformaciones y análisis derivados del procesamiento NLP.
En este repositorio se lleva a cabo un proyecto de procesamiento de lenguaje natural (NLP) enfocado en discursos de personas famosas. El objetivo principal es procesar estos discursos, almacenarlos en una base de datos y finalmente visualizarlos en un dashboard interactivo.

Descripción del Proyecto
El proyecto se divide en tres fases principales:

Procesamiento de Texto
Almacenamiento de Datos
Visualización de Datos
1. Procesamiento de Texto
Para el procesamiento de los discursos, se utilizaron varias librerías populares de NLP:

Spacy: Utilizado para tareas como tokenización, lematización, y extracción de entidades nombradas. Su rendimiento y facilidad de uso lo hacen ideal para manejar grandes volúmenes de texto.
Scikit-learn: Empleado para tareas de preprocesamiento y modelado, incluyendo vectorización de texto y clasificación.
NLTK (Natural Language Toolkit): Utilizado para una amplia gama de tareas NLP, incluyendo análisis sintáctico y procesamiento de lenguaje natural.
2. Almacenamiento de Datos
La información procesada se almacena en una base de datos relacional:

MySQL: Elegida por su robustez y fiabilidad, se configuró una base de datos MySQL para almacenar los datos procesados. Se diseñaron tablas específicas para guardar tanto los discursos originales como las transformaciones y análisis derivados del procesamiento NLP.
3. Visualización de Datos
Para la visualización de los datos, se implementó un dashboard interactivo utilizando:

Apache Superset: Una moderna plataforma de visualización de datos que permite crear dashboards y gráficos interactivos de manera sencilla. Se configuraron varios charts y visualizaciones relevantes para mostrar los resultados del análisis de los discursos.
Estructura del Repositorio
/data: Contiene los conjuntos de datos utilizados en el proyecto.
/notebooks: Jupyter notebooks con el código de procesamiento y análisis de texto.
/scripts: Scripts Python para la carga y transformación de datos.
/sql: Archivos SQL para la creación y gestión de la base de datos.
/dashboards: Configuraciones y scripts relacionados con Apache Superset.
Librerías y Herramientas Utilizadas
[Spacy](https://spacy.io/): Herramienta avanzada para el procesamiento de lenguaje natural.
[Scikit-learn](https://scikit-learn.org/): Librería para aprendizaje automático en Python.
[NLTK](https://www.nltk.org/): Toolkit para el procesamiento de lenguaje natural.
[MySQL](https://www.mysql.com/): Sistema de gestión de bases de datos relacional.
[Apache Superset](https://superset.apache.org/): Plataforma de visualización de datos.
### 3. Visualización de Datos
Para la visualización de los datos, se implementó un dashboard interactivo utilizando:

Apache Superset: Una moderna plataforma de visualización de datos que permite crear dashboards y gráficos interactivos de manera sencilla. Se configuraron varios charts y visualizaciones relevantes para mostrar los resultados del análisis de los discursos.
Estructura del Repositorio
/data: Contiene los conjuntos de datos utilizados en el proyecto.
/notebooks: Jupyter notebooks con el código de procesamiento y análisis de texto.
/scripts: Scripts Python para la carga y transformación de datos.
/sql: Archivos SQL para la creación y gestión de la base de datos.
/dashboards: Configuraciones y scripts relacionados con Apache Superset.
Librerías y Herramientas Utilizadas
[Spacy](https://spacy.io/): Herramienta avanzada para el procesamiento de lenguaje natural.
[Scikit-learn](https://scikit-learn.org/): Librería para aprendizaje automático en Python.
[NLTK](https://www.nltk.org/): Toolkit para el procesamiento de lenguaje natural.
[MySQL](https://www.mysql.com/): Sistema de gestión de bases de datos relacional.
[Apache Superset](https://superset.apache.org/): Plataforma de visualización de datos.