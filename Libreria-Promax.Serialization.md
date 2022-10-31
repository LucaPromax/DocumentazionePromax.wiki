Questa libreria permette la serializzazione dei dati in formato **Xml** oppure **Json**. L'utilizzo è molto semplice, ed i passi da seguire sono i seguenti:
* Creazione del gestore di serializzazione<br>
Per la creazione del gestore di serializzazione, si deve utilizzare la classe ** ** in questo modo:
`
    ...
    // Crea il gestore della serializzazione
    IPxSerializer<Container> ser = PxSerializerFactory.CreateSerializer<Container>("XML");
    ...
`