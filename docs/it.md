# SkyAtlas Map: una guida al cielo a portata di mano

[Torna alla panoramica del progetto](../README.md)

La tua posizione e l’ora determinano **quali oggetti si trovano sopra il tuo orizzonte**. I sensori del telefono rilevano **in che direzione lo stai puntando**. Puoi anche esplorare la mappa a mano, senza bussola né fotocamera.

> **Osservare il Sole in sicurezza:** Non guardare mai direttamente il Sole. Non puntare mai verso il Sole un binocolo, un telescopio o una fotocamera senza un’adeguata protezione solare progettata per quello strumento. Non usare mai il Sole per allineare la mappa. Le immagini sovrapposte in realtà aumentata (AR) non proteggono gli occhi.

## 1. Primi passi sul telefono

Apri [SkyAtlas Map](https://skyatlasmap.web.app/) e tocca **Apri la mappa celeste**. Per attivare il tracciamento automatico, consenti l’accesso alla posizione e ai sensori di movimento. Rivolgi il retro del telefono verso il cielo e confronta le stelle più luminose con quelle sullo schermo.

Puoi continuare a usare il browser oppure toccare **Installa l’app** nella pagina iniziale. Se il browser non ti propone automaticamente l’installazione:

- **Android:** In Chrome, apri il menu **⋮** e scegli **Installa e crea scorciatoia**, **Installa app** o **Aggiungi a schermata Home**, a seconda della versione. Conferma l’installazione.
- **iPhone:** In Safari, tocca **Condividi → Aggiungi alla schermata Home**. Se compare l’opzione **Apri come app web**, attivala, poi tocca **Aggiungi**.

**Controlla il nome del luogo.** Se accanto a Greenwich leggi *Posizione di esempio*, non si tratta di una posizione rilevata dal GPS. Tocca il nome per scegliere **Usa la mia posizione**, cercare una città o inserire le coordinate in gradi decimali. Usa valori positivi per nord ed est, negativi per sud e ovest. Sul computer puoi salvare il luogo di osservazione in locale.

Sul telefono, il simbolo **≈** indica la città più vicina tra quelle in elenco nel raggio di 30 km dalla posizione rilevata automaticamente. La mappa usa la posizione rilevata, non il centro della città.

La mappa usa la quota fornita dal telefono, se disponibile. È una misura approssimativa rispetto all’ellissoide WGS84 e può differire dalla quota sul livello medio del mare. In assenza di questo dato, la mappa usa 0 m, anche se compare **≈**. Se scegli una città, la mappa usa la quota approssimativa indicata da GeoNames o una stima ricavata da un modello digitale di elevazione (DEM), in base ai dati disponibili.

Tocca di nuovo il nome del luogo per inserire o correggere la quota in metri. Puoi usare valori negativi o lasciare il campo vuoto per indicare 0 m. Poi applica le modifiche alla mappa.

## 2. Trova un oggetto e seguilo nel cielo

Trascina la mappa per esplorarla a mano e tocca **Bussola** per riprendere il tracciamento. Sulla tastiera usa le frecce e tieni premuto **Maiusc** per spostarti a piccoli passi. Per regolare lo zoom, avvicina o allontana due dita sullo schermo, usa la rotellina del mouse oppure i tasti **+ / −**. Tocca il valore dello zoom o premi **0** per ripristinarlo.

Prova **Cerca → M31** (la Galassia di Andromeda, nota anche come **NGC 224**). Puoi cercare per nome, per numero di stella del catalogo Hipparcos (HIP), per numero del catalogo Messier (M) o per sigla NGC.

1. Apri un risultato o tocca un simbolo sulla mappa per vedere la direzione, l’altezza e gli eventuali dati sulla luminosità o sulla distanza.
2. Tocca il segnalibro per salvare l’oggetto nei **Preferiti** sul dispositivo. Se vuoi, puoi accedere al tuo account per sincronizzare i preferiti quando il servizio è disponibile.
3. Scegli **Trova nel cielo**. In vista manuale la mappa si orienta verso l’oggetto. Se il tracciamento è attivo, segui l’indicatore di direzione. Un’altezza negativa indica che l’oggetto è sotto l’orizzonte.

Gli angoli visualizzati si riferiscono **all’oggetto selezionato**. Deselezionalo per leggere la direzione in cui punti il telefono.

## 3. Organizza una serata di osservazione o cambia l’ora

Apri **Osserva → Il cielo di stasera → In evidenza**. Controlla l’**Ora di osservazione**. Se è giorno, l’app mostra il cielo come apparirà un’ora dopo che il Sole sarà sceso a −12° di altezza. Se il Sole raggiunge prima il punto più basso, l’app sceglie quel momento. Suggerisce fino a sei oggetti ad almeno 10° sopra l’orizzonte: pianeti, stelle con un nome proprio e, se il cielo è più buio, oggetti del profondo cielo. In ogni gruppo hanno la precedenza gli oggetti più alti e luminosi.

- **Viaggio nel tempo:** In **Osserva**, vai avanti di un’ora e scegli **Applica alla mappa** per vedere come si sposta M31. Gli orari seguono **il fuso orario del dispositivo**, anche per le città lontane. Tocca **Tempo reale** per tornare all’ora attuale.
- **La mia notte:** Scegli la strumentazione e la durata dell’osservazione. Se vuoi, dai la precedenza agli oggetti nei preferiti, poi guarda l’anteprima delle tappe sulla mappa. I **Tour guidati** includono solo tappe ad almeno 15° sopra l’orizzonte e aggiornano l’ora della mappa a ogni tappa.
- **Prossimi eventi:** Scegli un orario per vedere l’anteprima dell’evento o tocca la campanella per impostare un promemoria. Gli avvisi funzionano solo con l’app aperta e possono arrivare in ritardo se l’app è in background. Per riceverli anche ad app chiusa, importa il file `.ics` nel calendario.
- **Assistente del cielo:** Prova a chiedere «Dov’è Giove?». Le risposte si basano sul luogo e sull’ora indicati sulla mappa quando apri l’assistente. Le domande digitate e i calcoli restano sul dispositivo. Le spiegazioni facoltative dell’IA possono richiedere il download di un file di grandi dimensioni e possono contenere errori.

## 4. Dalle coordinate di catalogo alla direzione in cui guardare

L’**ascensione retta (RA)** e la **declinazione** sono l’equivalente celeste della longitudine e della latitudine. L’ascensione retta aumenta verso est: 24 ore corrispondono a 360°, quindi 6 ore equivalgono a 90°. La declinazione varia da −90° a +90° rispetto all’equatore celeste.

Per le stelle, le linee delle costellazioni e gli oggetti del profondo cielo, la mappa usa coordinate in gradi nel sistema di riferimento **J2000**. Astronomy Engine trasforma queste coordinate in direzioni per il luogo e l’ora di osservazione, tenendo conto della rotazione terrestre e dei lenti cambiamenti di orientamento e delle oscillazioni dell’asse terrestre (precessione e nutazione). La mappa non calcola come si spostano nello spazio le singole stelle nel corso del tempo, perciò la precisione è limitata su intervalli di secoli.

La mappa usa la quota del luogo in metri per calcolare le posizioni dal tuo punto di osservazione. Non tiene conto dei rilievi e degli edifici che nascondono l’orizzonte.

L’**altezza** di un astro è un angolo: 0° sull’orizzonte geometrico e 90° allo zenit, il punto esattamente sopra la tua testa. L’**azimut** si misura dal nord geografico e aumenta verso est: est 90°, sud 180°, ovest 270°.

**Esempio di calcolo:** Immagina di osservare il cielo a 40° di latitudine nord. Supponiamo che, per la data scelta, una stella abbia ascensione retta 6 h e declinazione +10°. Quando il tempo siderale locale (l’ascensione retta che in quel momento transita sul tuo meridiano) raggiunge le 6 h, l’angolo orario della stella è 6 h − 6 h = 0. In questo passaggio al meridiano, detto culminazione superiore, la stella si trova esattamente a sud, con azimut **180°** e altezza **90° − |40° − 10°| = 60°**.

Se scomponi una direzione nelle tre componenti verso est, verso nord e verso l’alto, l’altezza è `atan2(alto, √(est² + nord²))` e l’azimut è `atan2(est, nord)`. Converti entrambi gli angoli in gradi e riporta l’azimut nell’intervallo 0–360°. Allo zenit l’azimut è indefinito.

## 5. Perché la mappa e l’immagine della fotocamera sono diverse

Come una fotocamera, la mappa proietta le direzioni su uno schermo piatto. La distanza orizzontale dal centro si ottiene moltiplicando il fattore di scala focale per il rapporto tra le componenti della direzione `destra / avanti`. Nella vista normale, se raddoppi lo zoom della mappa, raddoppia anche questa distanza e vedi una porzione di cielo più piccola.

In **Impostazioni cielo → Prospettiva con bussola**, lo zoom iniziale è di 2,25× per la vista **Naturale** e di 1× per la vista **Ampia**. La vista **Personalizzata** tiene conto della lunghezza del lato corto dello schermo e della distanza tra gli occhi e lo schermo. Le simulazioni di binocolo e telescopio partono da un campo visivo rispettivamente di 7° e 1,5°. Mostrano l’inquadratura, non i dettagli che potresti distinguere con uno strumento specifico.

La **Fotocamera AR** sovrappone le posizioni previste al video in diretta, ma non riconosce le stelle nell’immagine. Usa il campo visivo della fotocamera e tiene conto del ritaglio dell’immagine. Se al centro le posizioni coincidono ma verso i bordi i simboli sono troppo distanti tra loro, aumenta il valore di **Campo visivo della fotocamera**. Disattiva la modalità AR per usare lo zoom della mappa e simulare gli strumenti ottici.

## 6. Bussola, movimento e nord geografico

Il browser comunica l’orientamento del dispositivo. SkyAtlas Map calcola in che direzione punta la fotocamera posteriore, tenendo conto anche dell’inclinazione del telefono e della rotazione dello schermo. Un filtro adattivo attenua i tremolii. Su Android, se mentre ti giri la lettura del nord si blocca, **Bussola + movimento** può combinare il movimento relativo con una lettura precedente del nord. Il giroscopio può seguire una rotazione, ma da solo non può individuare il nord e può accumulare errori nel tempo.

Con **Riferimento della bussola → Automatico**, l’app considera riferite al nord magnetico sia le direzioni fornite dalla bussola di WebKit sia le letture assolute di Chromium su Android. Per stimare la direzione rispetto al nord geografico, l’app somma alla lettura magnetica la declinazione magnetica locale. Per esempio, 85° rispetto al nord magnetico più 5° di declinazione est danno 90° rispetto al nord geografico. Il modello WMM2025 usa la data reale, non quella del viaggio nel tempo, ed è valido solo per il periodo 2025–2029 e nelle zone in cui la componente orizzontale del campo magnetico è sufficientemente intensa. Scegli **Nord geografico** se il dispositivo corregge già la direzione.

**Per allineare la mappa:** Tocca **Tempo reale**, imposta il luogo di osservazione e attiva **Bussola**. In **Impostazioni cielo → Calibrazione della direzione**, scegli la Luna o una delle stelle luminose in elenco, poi tocca **Punta sulla mappa**. Porta al centro del campo visivo *l’oggetto reale*, tieni fermo il telefono e tocca **Allinea**. La nuova correzione della direzione sostituisce quella precedente. L’allineamento non risolve i problemi dovuti a un sensore bloccato o a una scala errata dell’immagine della fotocamera.

## 7. Come leggere le previsioni e il punteggio di osservazione

Apri **Meteo → Vedi previsioni** per richiedere a Open-Meteo le previsioni per tre giorni. La richiesta invia latitudine e longitudine arrotondate a 0,1°. L’app conserva i risultati in memoria e li riutilizza per un massimo di un’ora. Tocca un orario per confrontare le condizioni. Per calcolare il punteggio, l’app usa la previsione oraria più vicina se lo scarto non supera i 30 minuti, altrimenti esclude il meteo.

**Il punteggio di qualità dell’osservazione indica quanto sono favorevoli le condizioni, non la probabilità in percentuale che il cielo sia sereno.** Per calcolarlo, moltiplica tra loro i fattori seguenti, moltiplica il prodotto per 100 e arrotonda il risultato. Limita ogni rapporto all’intervallo 0–1.

- **Buio:** Dividi per 18° il numero di gradi di cui il Sole è sotto l’orizzonte ed eleva al quadrato il rapporto. Di giorno il fattore è zero; a −9° è 0,25; a −18° o più in basso è 1.
- **Luna:** Moltiplica la frazione illuminata del disco lunare per la radice quadrata del seno dell’altezza della Luna. Se la Luna è sotto l’orizzonte, usa zero. Arrotonda il disturbo così calcolato al punto percentuale più vicino. Il fattore è `1 − 0,65 × disturbo`, con il disturbo espresso come frazione.
- **Luce artificiale:** Se è disponibile l’indice di luminosità locale, compreso tra 0 e 1, moltiplica per `1 − 0,75 × indice di luminosità locale`. Le immagini del 2016 del progetto Black Marble della NASA forniscono una stima indiretta, non una misurazione attuale né una classe della scala di Bortle.
- **Meteo:** Moltiplica per la frazione di cielo sereno e per `1 − 0,6 × probabilità di pioggia`. Se la visibilità è inferiore a 15 km, moltiplica il punteggio per il rapporto tra la visibilità e 15 km. Per un’umidità dal 75 al 100% la riduzione arriva al 20%; per un vento da 15 a 50 km/h arriva al 30%. In entrambi i casi la riduzione cresce in modo lineare.

Per esempio, con il cielo completamente buio, la Luna sotto l’orizzonte, nessuna penalità per la luce artificiale, nuvolosità del 20%, probabilità di pioggia del 10% e nessun’altra penalità, il punteggio è **100 × 0,80 × 0,94 = 75,2 → 75**.

La sezione **Ore migliori per osservare** seleziona fino a tre orari con i punteggi più alti nelle prossime 24 ore a partire da adesso e li elenca in ordine cronologico. Il Sole deve trovarsi a un’altezza pari o inferiore a −12°, il punteggio deve essere almeno 20 e né la nuvolosità né la probabilità di pioggia devono raggiungere il 100%.

## 8. Come interpretare le previsioni astronomiche

**Stelle e profondo cielo.** Più bassa è la magnitudine, più luminoso appare l’oggetto. Con lo zoom compaiono anche le stelle più deboli. La luce del giorno, il chiarore della Luna e il maggiore spessore di atmosfera che la luce attraversa vicino all’orizzonte riducono il contrasto. La magnitudine 3,4 di M31 tiene conto di tutta la luce distribuita sulla galassia, quindi aspettati di vedere una macchia tenue. I dati sulle stelle e sulle costellazioni provengono da D3-Celestial di Olaf Frohn. Il catalogo HYG v4.1 di David Nash aggiunge altre stelle e dati sulle distanze. L’elenco delle città proviene da GeoNames.

**Pianeti e Luna.** Astronomy Engine calcola le posizioni per la data scelta dal tuo punto di osservazione, anziché dal centro della Terra. Questa differenza di posizione apparente, detta parallasse, è particolarmente importante per la Luna, che è molto vicina a noi. La percentuale di illuminazione indica la frazione illuminata del disco lunare. Le altezze sulla mappa non tengono conto della rifrazione atmosferica. Per calcolare gli orari in cui il Sole e la Luna sorgono e tramontano, l’app considera il bordo superiore del disco e applica una correzione per la rifrazione atmosferica. Il calcolo non tiene conto di colline ed edifici.

**Eventi.** I suggerimenti per osservare gli sciami meteorici tengono conto del picco annuale previsto, del buio e dell’altezza del radiante, il punto del cielo da cui sembrano provenire le meteore. Non prevedono il passaggio delle singole meteore. Le congiunzioni planetarie in elenco corrispondono al momento in cui i pianeti hanno la stessa longitudine eclittica e una separazione angolare non superiore a 6°, non necessariamente al momento del massimo avvicinamento apparente. La ricerca delle eclissi solari si basa sul luogo di osservazione. Per le eclissi lunari, l’app verifica se al momento del massimo la Luna è sopra il tuo orizzonte.

**Satelliti.** I satelliti sono attivi per impostazione predefinita. Puoi attivarli o disattivarli in **Osserva**. Apri **Il cielo di stasera → Passaggi ISS** per programmare un avvistamento. Satellite.js usa i dati orbitali di CelesTrak per calcolare le posizioni nel futuro o nel passato. Se l’ora scelta dista più di 48 ore dall’istante di riferimento dell’orbita, l’app segnala che i dati non sono aggiornati. Oltre sette giorni non mostra le posizioni. La ricerca dei passaggi della ISS copre fino a 72 ore e richiede che la stazione sia interamente illuminata dal Sole e ad almeno 10° sopra l’orizzonte, con il Sole almeno 6° sotto il tuo orizzonte. Non è garantito che la stazione sia abbastanza luminosa da essere visibile.

**Comete, asteroidi e Cerere.** Per il periodo 2025–2031 (UTC), la mappa usa i dati di posizione e velocità forniti da NASA/JPL Horizons per stimare le posizioni negli intervalli tra un campione e l’altro. Con **Aggiornamenti orbitali** puoi ottenere stime recenti dal servizio Miriade dell’IMCCE senza inviare la tua posizione. La mappa corregge sul dispositivo le posizioni riferite al centro della Terra per adattarle al tuo luogo di osservazione. Un simbolo sulla mappa indica la direzione prevista, non la luminosità di una cometa o la lunghezza della sua coda.

## 9. Uso offline, privacy e risoluzione dei problemi

Prima di partire, carica la mappa mentre sei online e prova a usarla in modalità aereo. La mappa salvata nella cache e i calcoli integrati possono funzionare offline. Per caricare le foto e le immagini delle superfici dei globi la prima volta potrebbe servire una connessione. Per aggiornare il meteo, scaricare i dati orbitali e sincronizzare i preferiti è necessario l’accesso a Internet.

La condivisione dei dati di utilizzo a fini statistici è facoltativa. La ricerca vocale potrebbe inviare l’audio al servizio di riconoscimento vocale del browser. **Osserva → Istantanea** esporta la mappa senza l’immagine della fotocamera, il nome del luogo o le note del diario.

- **La mappa non corrisponde al cielo?** Controlla il luogo di osservazione e l’orologio del dispositivo, poi tocca **Tempo reale**. Confronta la posizione di un oggetto luminoso ben alto sull’orizzonte con quella sulla mappa.
- **Il tracciamento si è bloccato?** Deseleziona l’oggetto e attiva **Diagnostica della mappa in tempo reale**. Tieni il telefono in verticale, puntato verso l’orizzonte. Fai un quarto di giro verso destra con tutto il corpo, portando con te il telefono senza cambiarne l’inclinazione. L’azimut dovrebbe aumentare di circa 90° (da 320° passa a 50°). Non limitarti a ruotare lo schermo in orizzontale. Se la variazione è corretta ma rimane uno scarto costante, prova ad allineare la mappa. Se l’azimut cambia poco, potrebbe esserci un problema con un sensore. Allontana il telefono da oggetti metallici e custodie magnetiche, controlla i permessi di accesso ai sensori di movimento e riavvia **Bussola**.
- **Fotocamera non disponibile?** Controlla il permesso di accesso alla fotocamera e chiudi le altre app che la usano. La vista manuale funziona anche senza accesso ai sensori.

[Fai una domanda](https://github.com/userbox020/skyatlasmap/issues/new?template=question-it.yml) o [segnala un problema](https://github.com/userbox020/skyatlasmap/issues/new?template=bug-it.yml). Per pubblicare su GitHub devi accedere al tuo account e le segnalazioni sono **pubbliche**. Indica il modello del dispositivo, il browser e i passaggi per riprodurre il problema. Non condividere mai coordinate o informazioni private, nemmeno nelle immagini dello schermo.
