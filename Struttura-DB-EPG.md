    ---- SQLite DB Structure for BB EPG ----

    CREATE TABLE channel        I Canali della EPG
       (id integer,         ID per cross ref
        name text,          Nome
        triplets text,          ??
        twitter text,       NotUsed
        lcn integer,        Posizione LCN
        is_hd integer,      Flag HD
        timezone text,      Fuso Orario
        track_changes integer);     ??

    CREATE TABLE triplet
        (channel_id integer,    Canale: -> channel.id
        triplet text);          ??

    CREATE TABLE type       Tipi di Programmi
        (id integer,        ID
        it text,            Categoria in IT
        en text,            Categoria in EN
        ord integer);       Posizione nel Menu

    CREATE TABLE parental   Classificazione Programma per Controllo Minori
        (id integer,        ID
        type text,          Descrizione
        ord integer);       Posizione Menu

    CREATE TABLE serie      Gestione Programmi Ripetibili x risparmiare
                            le descrizioni sempre uguali ??
        (serie_id integer,  ID
        channel integer,    Canale: -> channel.id
        title text,         Titolo Prog
        subtitle text,      Sottotitolo/NULL
        description text,   Descrizione ( Info Page )
        twitter text,       Desc. Breve ?? NotUsed
        parental integer,   Codice Protezione: -> parental.id
        type integer,       Tipo Prog: -> type.id
        thumbnail_url text);    URL Immagine ( Info Page )

    CREATE TABLE show       La Programmazione !!
        (id integer,        ID Progressivo, tiene conto anche del passato!
        channel integer,    Canale: -> channel.id
        end_date integer,   Data e Ora in Minuti da 1.1.1970 : GG*24*60+HH*24+MM GMT??
                            Unix Timestamp / 60 : Timestamp in minuti.
        title text,         Titolo
        subtitle text,      Sottotitolo
        description text,   Descrizione
        type integer,       Tipo Prog: -> type.id
        year text,          Anno di produzione
        country text,       NULL / paese
        bid text,           NULL ??
        parental text,      NULL ??
        serie integer,      ??
        replica integer,    NULL
        is_premiere integer,    0
        is_hd integer,          0
        is_premium integer,     0
        is_live integer,        0
        is_lis integer,         0
        is_subtitled integer,   0
        subtitle_page integer,  NULL
        imdb_id integer,    NULL
        twitter text,       NULL
        season integer,     NULL
        episode integer,    NULL
        thumbnail_url text, NULL
        duration integer);  durata in minuti

    CREATE INDEX "show_idx" ON show (channel ASC, end_date ASC, type ASC);
