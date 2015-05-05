Analogamente ai [[Nuovi Canali|Nuovi Canali]] è possibile inserire nella BB nuove categorie, anche se le informazioni derivabili dalle EPG non sono estremamente corrette.

Nella BB sono disponibili le categorie:  

      2  |  News  
      3  |  Intrattenimento  
      4  |  Mondo e tendenze  
      6  |  Film  
      7  |  Sport  
      9  |  Telefilm  
     10  |  Talent show  
     11  |  Talk show  
     12  |  Documentario  
     14  |  Game show  
     15  |  Soap opera  
     16  |  Cartone  
     17  |  Musica  
     18  |  Tv dei ragazzi  
     19  |  Reality Show  
     20  |  Fiction  
     21  |  Televendita  
     22  |  Sit-com  
     24  |  Cultura  
     25  |  Religione  
     26  |  Salute  
     27  |  Approfondimento  
     28  |  Teatro e Opera  
     29  |  Cucina e Sapori  

ed è quindi possibile inserire

      1 -
      5 -
      8 - Telenovelas
     13 -
     23 -
     30 -
        e seguenti

ad esempio per inserire la categoria 8 : Telenovelas

    $ sqlite3 epg.v2.sqlite
    sqlite> INSERT INTO type VALUES( 8, 'Telenovelas', 'Telenovelas', 24 ) ;
    sqlite> .exit

 