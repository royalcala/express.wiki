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


## ¿Cómo y cuando se elimina un documento permanente?
## ¿Cómo se elimina definitivamente sin ir a papelera?