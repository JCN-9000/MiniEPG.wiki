Grazie agli ultimi contributi: 
[CutAndPasta] (Dead Link : http://www.cutandpasta.it/xmltvita/epg.xml)
[Clouditaly]  (Dead Link : http://www.clouditaly.tk/)
è possibile trovare i palinsesti di nuovi programmi, non previsti nella configurazione originale della BlobBox.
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

**id** -- può essere inventato, solo non duplicare con ID già esistenti  
**name** -- Nome del canale - non so se libero o se deve corrispondere con il nome DTT visto dalla BB  
**triplets** -- stringa che identifica i canali nella BB  
**lcn** -- posizione da assegnare al canale. Seguire le impostazioni 'ufficiali' : http://www.dtti.it/lcn/  

### Lista dei nuovi canali
    INSERT INTO channel VALUES(401,'Giallo','29.516.16','',38,0,'Europe/Rome',0);  
    INSERT INTO channel VALUES(402,'TOPcrime','272.905.2150','',39,0,'Europe/Rome',0);  
    INSERT INTO channel VALUES(403,'Boing','272.905.145','',40,0,'Europe/Rome',0);  
    INSERT INTO channel VALUES(404,'Cartoonito','272.905.147','',46,0,'Europe/Rome',0);  
    INSERT INTO channel VALUES(405,'Super!','29.514.106','',47,0,'Europe/Rome',0);  
    INSERT INTO channel VALUES(406,'LaEFFE','8572.31000.5','',50,0,'Europe/Rome',0);  
    INSERT INTO channel VALUES(407,'TGCOM24','272.940.4014','',51,0,'Europe/Rome',0);  
    INSERT INTO channel VALUES(408,'DMAX','29.516.50','',52,0,'Europe/Rome',0);  
    INSERT INTO channel VALUES(409,'Focus TV','8572.31000.25','',56,0,'Europe/Rome',0);  
    INSERT INTO channel VALUES(410,'Fine Living','272.905.154','',49,0,'Europe/Rome',0);  
    INSERT INTO channel VALUES(411,'Marco Polo','29.514.102/29.514.75','',61,0,'Europe/Rome',0);  
    INSERT INTO channel VALUES(412,'Nuvolari','29.514.101/29.514.85','',65,0,'Europe/Rome',0);  
    INSERT INTO channel VALUES(413,'Alice','29.514.70','',221,0,'Europe/Rome',0);  
    INSERT INTO channel VALUES(414,'Leonardo','29.514.105/29.514.80','',222,0,'Europe/Rome',0);  
    INSERT INTO channel VALUES(415,'HSE24','29.516.22','',37,0,'Europe/Rome',0);  
    INSERT INTO channel VALUES(416,'Agon','29.516.10','',33,0,'Europe/Rome',0);  
    INSERT INTO "channel" VALUES(417,'RTL 102.5 TV','29.516.21','',36,0,'Europe/Rome',0);
    INSERT INTO "channel" VALUES(418,'Gazzetta TV','29.514.50','',59,0,'Europe/Rome',0);
    INSERT INTO "channel" VALUES(419,'Rai Scuola','318.2.8564','',146,0,'Europe/Rome',0);

Aggiornare la tabella 'triplet' con le stesse informazioni.



