Se si riscontrano differenze di orario tra la Guida Programmi e l'effettiva messa in onda degli stessi, è possibile che vi sia un disallineamento tra i dati recuperati su internet ed il fuso orario utilizzato dalla BB.  
Non è detto che tutte le fonti forniscano l'elenco dei programmi con lo stesso orario ( GMT/UTC/DST ).  
Se la differenza è di una/due ore in più/meno, è possibile operare sul programma per spostare tutti i programmi in avanti/indietro di una o più ore, come si fa con gli orologi :)  

Cercare il file **XMLTV_EPG.py** e trovare la seguente sezione:  
>     # Ora Solare  
>     #    return ((sometime - epoch).total_seconds() - 60*60) / 60  
>     # Ora Legale  
>     #    return ((sometime - epoch).total_seconds() - 120*60) / 60  
>     # GMT  
>         return (sometime - epoch).total_seconds() / 60    

Spostare il '#' liberando la linea che fornisce il risultato desiderato.
