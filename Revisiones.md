# Revisiones
## ¿Cómo veo los datos de revisiones pasadas?

> Para ver los datos de una revisión espicifica

http://127.0.0.1:3005/not_a_todo_list/3?rev=8-e1af65d3aa77fb3c7b7a91225faa3d8f

`
remoteDatabase.get(this.state.docID, { rev: '8-e1af65d3aa77fb3c7b7a91225faa3d8f' })
    .then(function (data) {
        console.log(data)
    });
`

## ¿Cómo elimino todas las revisiones?

> Las revisiones aparecen en estado missing cuando son borradas, esto sucede cuando son compactadas

http://127.0.0.1:3005/not_a_todo_list/_compact

`
remoteDatabase.compact().then(function (info) {
                        console.log(info)
                    }).catch(function (err) {
                        console.log(err)
                    });
`

## ¿Cómo recupero cierta revisión?

Con el uso de [Cómo veo los datos de revisiones pasadas](https://github.com/royalcala/express/wiki/Revisiones/_edit#c%C3%B3mo-veo-los-datos-de-revisiones-pasadas)
y con la data recibida 

`remoteDatabase.put(data)`

## ¿Cómo decidir cuantas revisiones puedo guardar?

Usando PouchDB desde el cliente en options revs_limit: Int, limita a la cantidad, desde el servidor la cantidad son 1000 al hacerse sync sólo se considera el cambio del que hace la replica 

const db = new PouchDB('not_a_todo_list',  { revs_limit: 1 });

/{db}/_revs_limit no está disponible en pouchdb_express

Si los cambios de versión se hacen directamente en el servidor al tener limite de 1000 se crearan hasta esa cantidad

## ¿Se puede decidir por documento número de revisiones a guardar / por base de datos / por instancia?

Se aplica a la base de datos.