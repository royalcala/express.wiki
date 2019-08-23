# Revisiones
## ¿Cómo veo los datos de revisiones pasadas?

Para ver los datos de una revisión 

`
remoteDatabase.get(this.state.docID, { rev: '2-55a667e1419ee7d43c06430f97f86185' })
    .then(function (data) {
        console.log(data)
    });
`

## ¿Cómo elimino todas las revisiones?
## ¿Cómo recupero cierta revisión?
## ¿Cómo decidir cuantas revisiones puedo guardar?
## ¿Se puede decidir por documento número de revisiones a guardar / por base de datos / por instancia?