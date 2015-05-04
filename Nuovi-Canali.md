Grazie agli ultimi contributi è possibile trovare i palinsesti di nuovi programmi, non previsti nella configurazione originale della BlobBox.
Per rendere disponibili questi canali occorre inserire nel DB le informazioni per il riconoscimento del nuovo canale.
Occorre inizialmente recuperare dalla BB le informazioni:
- Nome Canale
- Tripletta di identificazione

e poi inserire nel DB il nuovo canale:

    $ sqlite3 epg.v2.sqlite
    sqlite > INSERT INTO table VALUES(403,'Boing','272.905.145','',40,0,'Europe/Rome',0);
    .exit


