En el proyecto, se utilizó Apache Superset, una aplicación nativa de la nube y de código abierto, diseñada para la exploración y visualización de datos. Esta potente herramienta nos permitió explorar y visualizar los datos obtenidos mediante scripts de procesamiento de lenguaje natural (NLP).

Apache Superset ofrece una interfaz intuitiva y funcionalidades avanzadas que facilitan la creación de dashboards interactivos y gráficos dinámicos. Estas características fueron esenciales para analizar de manera efectiva los resultados del procesamiento de lenguaje natural, permitiendo identificar patrones y tendencias clave en los datos.

Además, la capacidad de Superset para integrarse con múltiples fuentes de datos y su escalabilidad en entornos de nube lo convierten en una opción ideal para proyectos que manejan grandes volúmenes de información. En resumen, Apache Superset jugó un papel crucial en el análisis y visualización de los datos, proporcionando una visión clara y accionable a partir de los resultados obtenidos con los scripts de NLP.

## Inicializar Superset
Para utilizar Superset, se leyó la [documentación oficial](https://superset.apache.org/docs/quickstart) para ejecutarlo de manera local. Es importante considerar que se necesitará la herramienta Docker para poder levantar Superset.

Pasos para Inicializar Superset
### Instalar Docker:

Asegúrate de tener Docker instalado en tu sistema. Puedes descargarlo e instalarlo desde [aquí](https://www.docker.com/).

### Clonar el Repositorio de Superset:

* Clona el repositorio oficial de Superset utilizando el siguiente comando:

`git clone https://github.com/apache/superset.git`

### Navegar al Directorio de Superset:

* Dirígete al directorio clonado:

`cd superset`

### Levantar los Contenedores con Docker Compose:

* Usa Docker Compose para levantar los servicios necesarios:

`docker compose -f docker-compose-image-tag.yml up`

Una vez completada la inicialización, Superset estará disponible en http://localhost:8088.

### Inicia sesión en Superset

* Para ingresar introduce las siguientes credenciales:

`Username: admin`

`Password: admin`

Estos pasos te permitirán tener Apache Superset funcionando localmente, listo para explorar y visualizar tus datos de procesamiento de lenguaje natural.

