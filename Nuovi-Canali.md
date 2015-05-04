Grazie agli ultimi contributi è possibile trovare i palinsesti di nuovi programmi, non previsti nella configurazione originale della BlobBox.
Per rendere disponibili questi canali occorre inserire nel DB le informazioni per il riconoscimento del nuovo canale.
Occorre inizialmente recuperare dalla BB le informazioni:
- Nome Canale
- Tripletta di identificazione

e poi inserire nel DB il nuovo canale:

    $ unzip epg.v2.sqlite.zip
    $ sqlite3 epg.v2.sqlite
    sqlite > INSERT INTO channel VALUES(403,'Boing','272.905.145','',40,0,'Europe/Rome',0);
    sqlite > .exit
    $ zip -u epg.v2.sqlite.zip epg.v2.sqlite

La sequenza di valori è la seguente:
- id              : integer           : ID per il canale  
- name            : text              : Nome del canale  
- triplets        : text              : Una o più triplette che la BB usa per gestire i canali  
- twitter         : text              : Breve descritione ?  
- lcn             : integer           : Posizione LCN  
- is_hd           : integer           : Se 1 indica un canale HD  
- timezone        : text              : Fuso orario del canale ?  
- track_changes   : integer           : BOH ??  

id -- può essere inventato, solo non duplicare con ID già esistenti  
name -- Nome del canale - non so se libero o se deve corrispondere con il nome DTT visto dalla BB  
triplets -- stringa che identifica i canali nella BB  
lcn -- posizione da assegnare al canale. Seguire le impostazioni 'ufficiali' : http://www.dtti.it/lcn/  
