# WIKI DEL FRAMEWORK AMB EXTRACCIO DE DADES DE LA BBDD

## Funcions del sys/model.php

### function query($sql)

La següent funció basicament el que realitza es una preparació del codi que es fara servir en la consulta que es realitzara en la base de dades, fa falta la sentencia que utilitzarem que estara quedara guardada dins el $stmt.

### function bind($param,$value,$type=null)

La següent funció el que busca es cambiar de la $sql les variables que pasin de php a una sentencia sql entendible.

### function execute()

La funcio retorna el que retorna la consulta sql realitzada.

### function resultset()

Te com a funcio poder retorna tot el contingut que retorni la consulta sempre i quan sigui mes de un sol grup de valors. Es a dir mes de un resultat, tot el contrari a la següent funció

### function single()

Retorna aquelles sentencies que nomes tenen una sola resposta o la primera de totes.

### function countRow()

Retorna el numero de files que hi ha en la consulta realitzada.

### function lastInsertId()

Retorna la ultima id agregada a la base de dades

### function beginTransaction()

Comença una transaccio a la base de dades per si hi ha algun error, aquesta es combina amb les dues seguents.

### function endTransaction()

Acaba la transaccio i fa un commit de la sentencia ja que no te cap error.

### function cancelTransaction()

Fa un rollback a abans de la beginTransaction()

### function debugDumpParams()

La seguent funció mostra el pasar el contingut que te el array amb parametre: valor pero no pasara ningun extra.

