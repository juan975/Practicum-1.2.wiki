Para almacenar la información que se obtuvo del procesamiento de datos, se prefirio el uso de una base de datos no relacional, para lo cual se opto por el uso de MongoDB. MongoDB es una base de datos NoSQL de código abierto. Como base de datos no relacional, puede procesar datos estructurados, semiestructurados y no estructurados. Utiliza un modelo de datos no relacional orientado a documentos y un lenguaje de consulta no estructurado.

Dentro de MongoDB, se creó una colección específica para almacenar los datos procesados por el script. Los datos se guardaron en formato JSON, permitiendo una estructura flexible y una fácil manipulación.

## Instalación de MongoDB en Windows

Para instalar MongoDB sigue estos pasos:

1. **Descargar el Instalador de MongoDB**:
   - Ve al [sitio oficial de MongoDB](https://www.mongodb.com/try/download/community) y descarga la versión más reciente del instalador para Windows.

2. **Ejecutar el Instalador**:
   - Ejecuta el archivo descargado (.msi) y sigue las instrucciones del asistente de instalación.
   - Durante la instalación, asegúrate de seleccionar la opción "Complete" para una instalación completa.
   - También puedes optar por instalar MongoDB como un servicio de Windows, lo que permitirá que MongoDB se ejecute automáticamente al iniciar el sistema.

3. **Configurar las Variables de Entorno**:
   - Añade la ruta de MongoDB (por ejemplo, `C:\Program Files\MongoDB\Server\{version}\bin`) a las variables de entorno del sistema para que puedas ejecutar comandos de MongoDB desde cualquier terminal.

4. **Verificar la Instalación**:
   - Abre una ventana de terminal (cmd o PowerShell) y escribe `mongod` para iniciar el servidor de MongoDB.
   - En otra ventana de terminal, escribe `mongo` para abrir la interfaz de línea de comandos de MongoDB y verificar que todo esté funcionando correctamente.

#### Instalación de MongoDB Compass

MongoDB Compass es una interfaz gráfica que permite explorar y manipular datos en MongoDB de manera intuitiva.

1. **Descargar MongoDB Compass**:
   - Ve al [sitio oficial de MongoDB Compass](https://www.mongodb.com/products/compass) y descarga el instalador para Windows.

2. **Ejecutar el Instalador**:
   - Ejecuta el archivo descargado (.exe) y sigue las instrucciones del asistente de instalación.

3. **Iniciar MongoDB Compass**:
   - Abre MongoDB Compass y conéctate a tu servidor de MongoDB local ingresando la URI de conexión (`mongodb://localhost:27017`).

#### Crear una Colección en MongoDB

1. **Abrir MongoDB Compass**:
   - Inicia MongoDB Compass y conéctate a tu servidor de MongoDB.

2. **Crear una Base de Datos y una Colección**:
   - Haz clic en el botón "Create Database".
   - Ingresa un nombre para tu base de datos (por ejemplo, `mydatabase`) y un nombre para tu primera colección (por ejemplo, `mycollection`).


