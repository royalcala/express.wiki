# Delete

## ¿Cómo recuperar 1 elemento en papelera?

> Para recuperar un elemento borrado se requiere el ID del documento y open_revs=all devolvera la información del elemento junto con el atributo _deleted: true

http://127.0.0.1:3005/not_a_todo_list/6?open_revs=all
[{"ok":{"nombre":"6","complete":false,"_id":"6","_rev":"2-c860c7642802dd847331d874deabe819","_deleted":true}}]

> Cambiar el atributo _deleted a falso para cambiar su estado [0].ok._deleted = false y volver a insertar cómo nuevo elemento remoteDatabase.put([0].ok)

{"ok":true,"id":"6","rev":"3-6d5f847a2ef21de51818eba62993eca3"}

Ejemplo:

`
remoteDatabase.get(this.state.docID, { open_revs: 'all' })
  .then(function (data) {
    if (data[0].ok._deleted) {
        data[0].ok._deleted = false
        remoteDatabase.put(data[0].ok)
    }
  });
`

## ¿Cómo ver todos los elementos de papelera?

> Se buscan todos los cambios realizado de 0 a 25

http://127.0.0.1:3005/not_a_todo_list/_changes?include_docs=true&since=0&limit=25

`{"results":[{"id":"4","changes":[{"rev":"1-d27e4b771c0372093c3617a322f732cb"}],"doc":{"nombre":"4","complete":false,"_id":"4","_rev":"1-d27e4b771c0372093c3617a322f732cb"},"seq":4},{"id":"5","changes":[{"rev":"1-8ab9ed3b1767935304025b7fa3dd30e0"}],"doc":{"nombre":"5","complete":false,"_id":"5","_rev":"1-8ab9ed3b1767935304025b7fa3dd30e0"},"seq":5},{"id":"7","changes":[{"rev":"3-3720d8d8cf6a61499ba249802c282140"}],"doc":{"keys":["13","14"],"_id":"7","_rev":"3-3720d8d8cf6a61499ba249802c282140"},"seq":11},{"id":"8","changes":[{"rev":"3-878f7bfae1bb9a7b3983550dfa499194"}],"doc":{"_id":"8","_rev":"3-878f7bfae1bb9a7b3983550dfa499194"},"seq":12},{"id":"3","changes":[{"rev":"2-55a667e1419ee7d43c06430f97f86185"}],"doc":{"nombre":"3","complete":true,"_id":"3","_rev":"2-55a667e1419ee7d43c06430f97f86185"},"seq":26},{"id":"6","changes":[{"rev":"3-6d5f847a2ef21de51818eba62993eca3"}],"doc":{"nombre":"6","complete":false,"_id":"6","_rev":"3-6d5f847a2ef21de51818eba62993eca3"},"seq":1064},{"id":"1","changes":[{"rev":"1009-bb1c22d42c8e41a6f1156a6fc5663c07"}],"doc":{"_id":"1","_rev":"1009-bb1c22d42c8e41a6f1156a6fc5663c07","_deleted":true},"deleted":true,"seq":1065},{"id":"2","changes":[{"rev":"44-0e673b046bcb958622df831367e6880b"}],"doc":{"_id":"2","_rev":"44-0e673b046bcb958622df831367e6880b","_deleted":true},"deleted":true,"seq":1066}],"last_seq":1066}
`

> Se pasan por un filtro para solamente tomar en cuenta los que tiene _deleted = true

Ejemplo:

`remoteDatabase.changes({
                        filter: function (doc) {
                            return doc._deleted;
                        }
                    }).on('change', function (change) {
                        console.log(change);
                    })`

## ¿Cómo y cuando se elimina un documento permanente?

> Los elementos eliminados agregan una etiqueta _deleted = true, CouchDB de esta manera permite recuperar los elementos

> Un documento si tiene X cantidad de revisiones por default aparecen available, al compactar el documento lo que se hace es cambiar todos estas revisiones a missing, por lo tanto al querer ver esa revisión del documento ya no es accesible

`
remoteDatabase.compact().then(function (info) {
                        console.log(info)
                    }).catch(function (err) {
                        console.log(err)
                    });
`

## ¿Cómo se elimina definitivamente sin ir a papelera?