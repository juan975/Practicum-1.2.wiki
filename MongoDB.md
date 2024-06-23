MongoDB es una base de datos no relacional que no que almacena documentos de tipo JSON.
Cada registro de la base de datos son documentos que estan compuestos por pares (campo/valor respectivamente), los cuales son similares a los objetos JSON, incluso los documentos pueden tener valores tipo documento dentro o arreglos de documentos. 
Mongo almacena los codumentos en colecciones los cuales son los equivalentes a las tablas en las base de datos relacionales. 

## Comandos
### Seleccionar un bd o crear una bd:
`use NombreBD`

### Saber en que bd estamos:
`db`

### Crea una coleccion:
`db.createCollection('NombreColeccion')`

### Mostrar colecciones:
`show collections`