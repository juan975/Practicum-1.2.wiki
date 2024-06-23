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
`db.createCollection('clients')`

### Mostrar colecciones:
`show collections`

### Insertar registro:
`db.clients.insert(documentoJSON)`
`db.clients.insert({"Name": "Jhon Wick", "age": 42, "Adress": {"Street": "Pablo Alto St", "Numbre": 9}})`

### Consultar coleecion:
`db.clients.find()`
si se le agrega al final de la consulta el método `.pretty` muestra la coleccion con un mejor formato
Para generar una consulta más específica se le coloca e parametro a tomar en cuenta dentro del método find
`db.clients.find({"age": 42})`

### Actualizar ragistros de la collecion 
db.clients.update({"age": 42}, {$set: {"age": 42}})

### Elmiminar un registro de una coleccion
`db.clients.deleteOne({"Name": "Jhon Wick"})`