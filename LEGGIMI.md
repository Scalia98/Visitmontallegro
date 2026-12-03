# Visit Montallegro Bovo Marina

App ufficiale di Montallegro, Bovo Marina e della Riserva di Torre Salsa, per iPhone e Android. Un progetto del Comune di Montallegro e della Pro Loco Montallegro APS, realizzato da Disegna il tuo sito (disegnailtuosito.it).

Tenendo premuta l'icona compaiono le scorciatoie **Spiagge**, **Visit Torre Salsa** e **Visit**, con Condividi app ed Elimina app aggiunte dal telefono, come in Agrigento InfoApp.

Dentro l'app trovi, come in Agrigento InfoApp:
- **Home**: foto a scorrimento, meteo e mare adesso, le sezioni a riquadri, da non perdere, prossimi eventi, itinerari; in fondo «App realizzata da Disegna il tuo sito»
- **Visit Torre Salsa**: pagina dedicata con galleria di foto, numeri della riserva ed escursione guidata prenotabile su WhatsApp
- **Spiagge**: Torre Salsa, Bovo Marina, Eraclea Minoa, Scala dei Turchi, lidi e regole per il mare
- **Cosa vedere** (tab Visit): natura e riserve, storia e cultura, dintorni, con la distanza da te
- **Esperienze**: escursioni Seacily, a cavallo con L'operAmmare e la Scuderia Ranch Todaro, visite WWF, birdwatching al Laghetto Gorgo, SUP e kayak, museo
- **Itinerari**: una giornata di mare e a piedi nella pineta del Platani fino a Capo Bianco; con più di 4 itinerari compaiono i filtri per tipo
- **Mangiare e bere** (23 locali) e **Dove dormire** (37 strutture), con filtri per tipo, orari con «aperto adesso», prenotazioni, social e numeri
- **Sapori e prodotti** (formaggi, olio, vino, miele, pane, carne) e **Servizi utili** (farmacia, salute, trasporti, spesa, negozi, uffici)
- **Nei dintorni**: Siculiana, Siculiana Marina, Giallonardo, Villa Romana di Durrueli, Porto Empedocle, Agrigento, Sciacca, Caltabellotta e altro
- **Cerca**: una ricerca unica su luoghi, locali, strutture e servizi, in italiano e inglese
- **Come arrivare** (auto, autobus Lumia e FlixBus, treno, aereo)
- **Meteo** con previsioni a 7 giorni, onde e temperatura dell'acqua
- **Mappa** con i luoghi e la tua posizione, **Eventi**, **Info utili** con emergenze e numeri
- **Notizie**: gli ultimi articoli del portale Visit Montallegro, da soli, con foto e categoria (anche in home e in Eventi)
- Italiano e inglese; funziona anche senza connessione (tranne mappa e meteo; le foto online vengono salvate nell'app quando la compila Codemagic)

---

## Com'è fatta

| Cartella | Cosa contiene |
|---|---|
| `www/` | L'app vera e propria (HTML, CSS, JavaScript). Uguale per iPhone, Android e web |
| `www/data/contenuti.json` | **Tutti i testi**: luoghi, locali, strutture, esperienze, eventi, itinerari, trasporti, contatti, in italiano e inglese |
| `www/img/foto/` | Le foto vere dentro l'app |
| `www/js/config.js` | Impostazioni: aggiornamento online dei contenuti, chiave mappa, link agli store |
| `ios/` | Progetto Xcode (solo iPhone). Scorciatoie in `ios/App/App/Info.plist`, gestite in `SceneDelegate.swift` |
| `android/` | Progetto Android Studio. Scorciatoie in `android/app/src/main/res/xml/shortcuts.xml` |
| `strumenti/scarica-foto.mjs` | Scarica dentro l'app le foto online (portale Visit Montallegro e Wikimedia Commons) e le riduce a 1400 px: lo fa Codemagic a ogni compilazione |
| `risorse/` | Logo ufficiale (originale, tondo e solo disegno), icona 1024, schermata di avvio, icona e grafica 1024 × 500 per Google Play |
| `screenshot-store/` | Schermate per App Store e Google Play, italiano e inglese |
| `codemagic.yaml` | Compilazione nel cloud per pubblicare **senza Mac** |

Tecnologia: Capacitor 8 (Ionic). Identificativo app: `it.visitmontallegrobovomarina.infoapp`. Sotto l'icona del telefono il nome è **Montallegro** (i nomi più lunghi vengono tagliati); sugli store il nome è **Visit Montallegro Bovo Marina**.

---

## Modificare i contenuti

Apri `www/data/contenuti.json` con un editor di testo (VS Code va benissimo).

- **Schede**: ogni luogo, locale, struttura o esperienza è una «scheda». Le `"categorie"` decidono dove compare: `spiagge`, `natura`, `cultura`, `dintorni`, `esperienze`, `mangiare`, `dormire`, `sapori`, `servizi`. Il campo `"sotto"` sceglie il filtro dentro la sezione (per esempio `ristoranti`, `bb`, `olio`, `salute`, `dintorni`): l'elenco dei filtri è in `"sottocategorie"`.
- **Testi**: ogni campo ha `"it"` e `"en"`. Le schede prese dal portale hanno i testi solo in italiano: chi usa l'app in inglese li legge in italiano finché non aggiungi `"en"`.
- **Orari**: blocco `"orari"` con i giorni `lun` … `dom`, per esempio `"mar": "19:00-22:30"`, `"sab": "12:30-15:00, 19:00-23:00"` oppure `"lun": "chiuso"`. L'app raggruppa i giorni uguali e scrive «Aperto adesso» o «Chiuso adesso» (ora italiana).
- **Zona**: `"zona"` (`paese`, `bovo`, `torre-salsa`, `campagna`, `eraclea`) oppure, per i posti fuori Montallegro, `"localita"` con il nome del paese.
- **Foto**: metti l'immagine in `www/img/foto/` (orizzontale, circa 1600 px di lato, JPG) e scrivi il percorso nel campo `"foto"`, per esempio `"foto": "img/foto/bovo-marina.jpg"`, con l'autore in `"credito"`. Senza foto si vede un fondo colorato con l'icona della categoria.
- **Contatti di una scheda**: blocco `"contatti"` con `"tel"`, `"whatsapp"` (con il 39 davanti), `"web"`, `"email"`. Compaiono da soli i tasti Chiama, WhatsApp, Sito.
- **Posizione sulla mappa**: campi `"lat"` e `"lng"`. In Google Maps tieni premuto sul punto esatto e copia i due numeri. Senza coordinate la scheda non compare sulla mappa (ma Indicazioni funziona lo stesso con il nome in `"mappe"`).
- **Prezzi**: nell'app non ci sono prezzi. Al posto del prezzo metti una riga `{"tipo": "telefono", "it": "Per maggiori info", "en": "For more info", "tel": "3201234567"}`: il numero diventa un tasto per chiamare.
- **Eventi**: aggiungi un blocco in `"eventi"` con date `"inizio"` e `"fine"` (formato `2026-12-19`). Gli eventi passati spariscono da soli. Facoltativi: `"quando"` (date scritte a mano, se non sono di seguito), `"gruppo"` (l'id del programma di cui fa parte: l'evento con `"programma": true` elenca i suoi), `"evidenza": true` con `"occhiello"` e `"breve"` (card «In evidenza» in home e in Eventi fino al giorno dell'evento), `"contatto"` (tasti WhatsApp e Chiama; `"messaggio"` è il testo già scritto), `"mappe"` (indicazioni), `"scheda"` (collega il luogo alla sua scheda), `"info"` (righe come nelle schede), `"ora"` (testo dell'orario, accanto alla data), `"locandina"` (immagine della locandina in `www/img/foto/`: compare intera sotto il testo e si ingrandisce con un tocco), `"daConfermare": true` (etichetta «Da confermare» finché l'appuntamento non è confermato), `"programmaNota"` (nell'evento con `"programma": true`: riquadro sotto il programma, e in Eventi, per dire che arrivano altri appuntamenti). Una slide della home con `"fino"` sparisce dopo quella data. Il Natale 2026 (19 dicembre – 6 gennaio) è fatto così, con lo Spettacolo di Natale del 23 in evidenza.
- **Itinerari**: blocco in `"itinerari"` con `"titolo"`, `"intro"`, `"durata"`, `"foto"` e le `"tappe"` (ognuna con il testo e, se c'è, la `"scheda"` del luogo). `"tipo"` (`piedi`, `bici`, `cavallo`, `mare`, `natura`, `cultura`, `sapori`) decide il filtro e l'etichetta; `"dati"` (lunghezza, dislivello, difficoltà), `"traccia"` (link al percorso GPS) e `"consigli"` sono facoltativi.
- A ogni modifica aggiorna `"versione"`: data e numero a due cifre, es. `"2026-12-01.01"`, poi `"2026-12-01.02"`.

Poi, per portare le modifiche nelle app: `npx cap sync`.

### Da dove vengono i dati
- **Scopri il territorio** (portale): Riserva Torre Salsa, Bovo Marina, Monte Suso, Laghetto Gorgo, le calcare di gesso e il Museo della Civiltà Contadina hanno i testi e le **gallerie di foto** delle pagine «Scopri il territorio» di visitmontallegrobovomarina.it (62 foto). In home sono il carosello «Scopri il territorio» e in Cosa vedere la prima sezione. Dove il portale e le schede verificate della guida non coincidono (date, numeri, direzioni) vale la guida verificata; alcune parti generiche del portale (eventi di Bovo Marina, punti panoramici e sentieri con nomi non verificabili) non sono state riportate.
- **Portale** (`"fonte": "portale"`, 95 schede): locali, strutture, produttori, esperienze e servizi della guida di visitmontallegrobovomarina.it, con i dati verificati dalla Pro Loco a novembre 2026. Le schede in bozza e le note interne del portale **non** sono state pubblicate.
- **Dintorni** (`"fonte": "ricerca"`, 16 schede): luoghi e ristoranti fuori Montallegro presi da fonti pubbliche (italia.it, siti ufficiali, guide). In **Dove dormire** ci sono solo le strutture registrate all'imposta di soggiorno di Montallegro (elenco del portale impostamontallegro.it, 16 novembre 2026): gli alloggi dei paesi vicini e quelli non registrati sono stati tolti; Villa del Poeta resta su indicazione della Pro Loco. Le strutture registrate che mancavano sono state aggiunte (`"fonte": "imposta"`), con descrizione, servizi e link di Booking o Tripadvisor presi dagli annunci online; Bovo Marina Suites e Caretta Caretta (affittacamere, nuovo filtro `"camere"`) sono della gestione di Luna Minoica e ne usano i contatti. Foto e numeri vanno chiesti ai gestori. Quando una struttura si registra, aggiungila. Prima di pubblicare sugli store fai una telefonata di controllo ai locali e alle strutture: orari e numeri cambiano.
- Le altre schede (riserva, spiagge, chiese, Seacily, eventi, trasporti) sono quelle dell'app originale. L'itinerario della pineta del Platani, il birdwatching e l'Azienda Agricola Calogero Caruana sono stati aggiunti a novembre 2026 da fonti pubbliche (Balarm, komoot, schede dei produttori).

### Da completare
- **Foto mancanti**: la guida del portale ha le foto solo per 11 schede; locali, strutture, servizi e posti dei dintorni per ora hanno il fondo colorato con l'icona. Aggiungi le foto sul portale o in `www/img/foto/`.
- **Coordinate mancanti**: molte schede del portale e dei dintorni non hanno `"lat"` e `"lng"`, quindi non compaiono sulla mappa (Indicazioni funziona lo stesso con l'indirizzo).
- **Natale**: nell'app ci sono solo gli appuntamenti confermati (19, 20 e 23 dicembre) e il riquadro «Tanti altri eventi stanno arrivando» (`"programmaNota"`). Gli altri si aggiungono quando sono confermati; gli orari con `"ora"` in ogni evento (es. `{"it": "ore 20:30", "en": "8:30 pm"}`). Le copertine (`natale-2026.jpg`, `natale-libro.jpg`, `natale-concerto.jpg`, `natale-spettacolo.jpg`) sono illustrazioni originali, senza testo.
- Foto di Torre Salsa in `www/img/foto/` e foto di Seacily: verifica di poterle usare (se sono tue, nessun problema).
- Azienda Agricola Calogero Caruana: manca la foto.

### Aggiornare i contenuti senza ripubblicare sugli store
L'app, a ogni apertura, scarica `www/data/contenuti.json` dal repository GitHub `Scalia98/Visitmontallegro` (indirizzo in `www/js/config.js`, voce `DATA_URL`; il repository deve essere **pubblico**).
1. Modifica `www/data/contenuti.json` su GitHub (eventi, luoghi, orari, foto, contatti, siti) e aumenta `"versione"`.
2. Salva (Commit): alla prossima apertura tutti i telefoni vedono i contenuti nuovi. Le foto già salvate dentro l'app continuano a funzionare anche senza rete. Se hai aggiunto eventi, parte da sola la notifica agli iscritti (vedi «Notifiche»).
3. Grafica e funzioni nuove (sezioni, pulsanti, colori) invece richiedono una nuova versione: avvia di nuovo il workflow su Codemagic e carica l'aggiornamento sugli store.

### Notizie dal portale (automatiche)
L'app mostra da sola gli ultimi 10 articoli pubblicati sul portale (WordPress → Articoli): in home la fila «Notizie», in Eventi «Notizie dal portale» e la pagina Notizie con l'articolo intero, la data, la categoria e la foto in evidenza.
- Nell'app non c'è niente da fare: basta pubblicare l'articolo sul portale. L'app lo legge con l'API di WordPress (`NOTIZIE_URL` in `www/js/config.js`, con **www**: senza, il reindirizzamento del sito blocca la lettura dai browser).
- Le notizie si aggiornano all'apertura dell'app e ogni 30 minuti (nella pagina Notizie ogni 5); l'ultima copia resta nel telefono e si legge anche senza rete.
- Dal testo dell'articolo l'app tiene titoli, paragrafi, elenchi, citazioni, link e immagini; i link con lo sfondo (es. «Scarica il modulo») restano bottoni. Script, moduli e contenuti incorporati non passano.
- Solo alcune categorie: `NOTIZIE_CATEGORIE` con gli id separati da virgola (Eventi 48, Cultura 45, Attualità 1, Comunità 62, Sport 46, Territorio 47, Turismo 60, Enogastronomia 61). Vuoto = tutte.
- Link diretti a un articolo: `#notizia-<id>` nella web app, `visitmontallegro://notizia/<id>` nell'app installata (l'id è il numero dell'articolo in WordPress).
- Le notifiche automatiche partono per gli eventi di `contenuti.json` (vedi «Notifiche»): un articolo che annuncia un evento va messo anche lì, così arriva l'avviso.

### Partner e soci
- In home (riquadri «Pro Loco Montallegro»), in Info e in fondo a Mangiare, Dormire, Sapori, Servizi ed Esperienze ci sono **Diventa socio** e **Diventa partner**: pagine con WhatsApp, Chiama ed Email alla Pro Loco, con il messaggio già scritto.
- **Prezzi**: l'app non mostra quote né prezzi. Nelle pagine c'è «Per maggiori info» con il numero della Pro Loco. `"moduloSocio"` nel blocco `"proloco"` (facoltativo): indirizzo https di un modulo di iscrizione online, compare come tasto «Modulo online».
- **Attivare un partner**: nella sua scheda aggiungi `"partner": true`, oppure la data di fine `"partner": "2027-09-30"` (scaduta la data, il bollino sparisce da solo). Il partner ha il bollino ★ Partner, sta in cima alla sua sezione e ai filtri, compare in home tra i «Consigliati dalla Pro Loco» (ogni giorno apre la fila un partner diverso) e nell'elenco della pagina Diventa partner.
- Con il repository GitHub pubblico basta modificare il file e aumentare `"versione"`: il bollino compare a tutti senza aggiornare l'app.
- **Niente pagamenti nell'app**: quote e spazi partner si incassano fuori dall'app (bonifico, contanti, ricevuta della Pro Loco). L'app resta gratuita e senza acquisti, che è una delle condizioni dell'esonero Apple.
- Per ora nessuna attività è segnata come partner.

---

## Versione web (online subito, gratis)

L'app è online anche come web app su **https://scalia98.github.io/Visitmontallegro/** (GitHub Pages). Il link da far girare è **visitmontallegrobovomarina.it/app**: su WordPress il plugin «Redirection» (di John Godley) lo rimanda alla web app con un reindirizzamento 302. Lo usano il QR da stampare (`risorse/qr-web-app.png`, solo il codice in `risorse/qr-web-app-solo.png`) e il tasto «Condividi l'app». Le notifiche e i link alle singole pagine usano invece l'indirizzo GitHub, perché solo con quello si apre l'app installata.
- **Attivarla, una volta sola**: su GitHub apri il repository → Settings → Pages → Build and deployment → Source «Deploy from a branch» → Branch `gh-pages`, cartella `/ (root)` → Save. Dopo un paio di minuti l'indirizzo funziona.
- **Aggiornamenti**: i contenuti arrivano da soli da `contenuti.json`; quando cambia il codice in `www/`, il workflow «Versione web» (`.github/workflows/versione-web.yml`) ricopia la cartella sul ramo `gh-pages`.
- **Dominio vostro (facoltativo)**: per usare `app.visitmontallegrobovomarina.it`, nel DNS del dominio aggiungi un record CNAME `app` → `scalia98.github.io` e scrivi lo stesso indirizzo in Settings → Pages → Custom domain. Il vecchio indirizzo rimanda da solo a quello nuovo. Va fatto prima di attivare le notifiche: le iscrizioni restano legate all'indirizzo dell'app e cambiandolo si perdono.
- **iPhone**: Safari → Condividi → Aggiungi alla schermata Home. Funziona tutto tranne il menu a pressione prolungata, che Apple concede solo alle app dello store.
- **Android**: Chrome → Installa app. Qui anche la versione web ha le scorciatoie.
- In alternativa puoi caricare la cartella `www/` sul vostro hosting (per esempio SiteGround, con HTTPS).
- La privacy (`privacy.html`) è online su https://scalia98.github.io/Visitmontallegro/privacy.html: è l'indirizzo da dare agli store.

### Apertura della home nelle feste

- In `home.apertura` di `contenuti.json` c'è la grafica di apertura di Natale: al posto del carosello la home mostra la scena «Natale a Montallegro» disegnata nell'app (funzione `scenaNatale` in `app.js`). Ci sono le luminarie che si accendono a turno, la stella cometa, Monte Suso con i ruderi, il paese, il mare di Bovo Marina con Capo Bianco e i fichi d'India.
- Campi: `tema` (per ora solo `natale`), `fino` (ultimo giorno: dopo torna da solo il carosello), `link` (pagina che apre), `occhiello`, `titolo`, `sottotitolo`, `bottone` in italiano e inglese.
- Con «Riduci movimento» attivo sul telefono le luci restano accese ferme.
- La pagina del programma usa la stessa scena come immagine fissa: `img/foto/natale-2026-luminarie.jpg`.

### Notifiche (OneSignal, gratis)
Le persone le attivano con un tocco: riquadro in home, Info → Notifiche, tasto «Avvisami» sotto il programma di Natale. Su iPhone arrivano solo con l'app aggiunta alla schermata Home (iOS 16.4 o successivo). Il servizio si carica solo per chi le attiva; finché `ONESIGNAL_APP_ID` in `www/js/config.js` è vuoto, tutto resta nascosto.
- **Creare l'app su OneSignal, una volta sola**: account su onesignal.com (meglio con la mail della Pro Loco) → New App «Visit Montallegro Bovo Marina» → piattaforma **Web** → integrazione **Custom Code** → Site URL `https://scalia98.github.io` → icona `https://scalia98.github.io/Visitmontallegro/icons/icon-256.png` (256 × 256, come chiede OneSignal). L'App ID (Settings → Keys & IDs) va in `ONESIGNAL_APP_ID`. Il service worker di OneSignal è già in `www/push/`.
- **Mandare una notifica**: Messages → New Push. Pubblico: tutti gli iscritti, oppure un segmento per lingua (filtro sul tag `lingua` = `it` o `en`). Titolo e testo, immagine se serve, e come **Launch URL** la pagina da aprire, per esempio `https://scalia98.github.io/Visitmontallegro/#evento-spettacolo-natale-2026` (gli indirizzi delle pagine sono `#evento-<id>` e `#luogo-<id>`). Si può mandare subito o programmare.
- **Automatiche per gli eventi**: a ogni salvataggio di `contenuti.json` su GitHub il workflow «Notifiche nuovi eventi» (`.github/workflows/notifiche.yml`, script `strumenti/notifica-eventi.mjs`) cerca gli eventi nuovi e quelli passati da «da confermare» a confermati, e avvisa tutti gli iscritti nella lingua dell'app (tag `lingua`).
  - Un evento: titolo, data, ora e luogo; il tocco apre la sua pagina. Più eventi nello stesso salvataggio: un solo avviso con i titoli, che apre il loro programma (per esempio Natale a Montallegro) oppure Eventi. Meglio quindi aggiungere gli eventi insieme, in un solo salvataggio.
  - Parte circa 6 minuti dopo il salvataggio, quando il programma nuovo è già online (raw di GitHub tiene la copia vecchia fino a 5 minuti). Tra le 21 e le 9 aspetta le 9:30.
  - Niente avviso per bozze, eventi già finiti o ancora da confermare. Per non mandarlo: `"notifica": false` nell'evento. Per scrivere tu il testo: `"notifica": {"it": "…", "en": "…"}`.
  - Se il workflow riparte, OneSignal non manda due volte lo stesso avviso (`idempotency_key`, vale 30 giorni).
  - **Una volta sola**: OneSignal → Settings → API keys and IDs → Add key (nome «GitHub», IP allowlist spento) → Create, e copia la chiave (si vede una volta sola); GitHub → Settings → Secrets and variables → Actions → New repository secret, nome `ONESIGNAL_API_KEY`, incolla la chiave. Senza la chiave il workflow non manda niente e lo scrive nel riepilogo.
  - **Prova o annuncio a mano**: GitHub → Actions → «Notifiche nuovi eventi» → Run workflow. Con «Solo prova» spuntato arriva solo al telefono scritto in «telefono» (id dell'iscrizione: OneSignal → Users & subscriptions → Test subscriptions), con il prossimo evento o quelli scritti in «eventi». Senza spunta e con gli id degli eventi, l'avviso va a tutti: serve per annunciare di nuovo un evento, per esempio quando si conosce l'orario.
  - Ogni esecuzione in Actions ha un riepilogo (testo, link, orario di invio); le notifiche mandate sono anche in OneSignal → Messages.
- **Piano gratuito**: per la web app gli iscritti sono illimitati (10.000 per invio). Per le app degli store si aggiungono Android e iOS nella stessa app OneSignal quando ci sono gli account; il gratuito copre fino a 1.000 utenti attivi al mese.

---

## Pubblicare su App Store e Google Play

### 1. Gli account (a nome della Pro Loco)
Conviene pubblicare a nome della **Pro Loco Montallegro APS**, come ha fatto la Pro Loco Agrigento con Agrigento InfoApp: sullo store compare l'ente, non una persona.

- **D-U-N-S**: numero identificativo gratuito che Apple e Google chiedono alle organizzazioni. Cerca la Pro Loco su [developer.apple.com/enroll/duns-lookup](https://developer.apple.com/enroll/duns-lookup/) (meglio da Safari) con nome legale esatto, indirizzo della sede e un tuo contatto; se non c'è, invia la richiesta gratuita da lì. Dun & Bradstreet può chiamarti: tieni pronti statuto, codice fiscale e iscrizione al RUNTS. Arriva entro 5 giorni lavorativi, poi Apple impiega fino a 2 giorni lavorativi a riceverlo. Lo stesso numero serve per Google Play (chiedendolo direttamente a Dun & Bradstreet, Google avvisa che possono servire fino a 30 giorni: meglio il modulo di Apple). Nome, indirizzo e sito devono essere identici in D-U-N-S, Apple e Google.
- **Apple Developer Program**: 99 USD l'anno. Le organizzazioni non profit riconosciute che pubblicano solo app gratuite, senza acquisti in app, possono chiedere l'**esonero dalla quota** (disponibile anche in Italia): durante l'iscrizione come organizzazione scegli l'opzione per richiedere l'esonero. Servono: Apple Account con autenticazione a due fattori e il tuo nome e cognome veri, un'**email di lavoro sul dominio dell'ente** (per esempio `proloco@visitmontallegrobovomarina.it`: Apple non accetta un indirizzo gmail; la crea chi gestisce l'hosting Aruba del portale), il nome legale dell'ente (sarà il «venditore» sullo store), il D-U-N-S, sede e telefono, il sito su un dominio dell'ente (visitmontallegrobovomarina.it) e il contatto di una persona che confermi che puoi firmare per la Pro Loco. Apple valuta ogni richiesta.
- **Google Play Console**: 25 USD una tantum. Con un account **organizzazione** non serve il test chiuso obbligatorio (12 tester per 14 giorni) richiesto agli account personali nuovi. Prima di pubblicare Google chiede di **verificare il sito** con Search Console: registra visitmontallegrobovomarina.it in [Search Console](https://search.google.com/search-console) con lo stesso account Google della Play Console (con il solo accesso a WordPress va bene il metodo «tag HTML», per esempio con il plugin Site Kit di Google), poi invia la richiesta da Play Console → Dettagli account.
- **Lettera del Comune**: l'app dice di essere un progetto del Comune, quindi tieni pronta una lettera su carta intestata, firmata dal Sindaco, che autorizza la Pro Loco Montallegro APS a pubblicare «Visit Montallegro Bovo Marina» su App Store e Google Play e a usare il nome del Comune. Su Apple va allegata nelle note per la revisione; su Google, nella dichiarazione «App governative», può essere chiesto che la mandi il Comune da un suo indirizzo ufficiale.

### 2a. iPhone senza Mac (Codemagic)
1. Il progetto è su GitHub nel repository pubblico [`Scalia98/Visitmontallegro`](https://github.com/Scalia98/Visitmontallegro): pubblico perché l'app ne scarica i contenuti aggiornati.
2. Su [codemagic.io](https://codemagic.io) accedi con GitHub e aggiungi il repository. Il piano gratuito per account personali include 500 minuti al mese su Mac.
3. Su [App Store Connect](https://appstoreconnect.apple.com) crea l'app con l'identificativo `it.visitmontallegrobovomarina.infoapp`.
4. Sempre su App Store Connect: Utenti e accesso → Integrazioni → crea una chiave API (ruolo App Manager) e scarica il file `.p8`.
5. In Codemagic: Settings → Integrations → Developer Portal → aggiungi la chiave e chiamala **App Store Connect**.
6. In Settings → Code signing identities genera il certificato di distribuzione iOS e recupera il profilo App Store per `it.visitmontallegrobovomarina.infoapp`: Codemagic lo fa da solo con la chiave API.
7. Avvia il workflow **iPhone → TestFlight**: scarica le foto, compila, firma e carica l'app su TestFlight. Da lì la provi sul tuo iPhone e la invii in revisione.

### 2b. iPhone con un Mac
```
npm install
npm run foto
npx cap sync ios
npx cap open ios
```
In Xcode: scheda Signing & Capabilities → scegli il team della Pro Loco → Product → Archive → Distribute App.

### 3. Android
Con Android Studio: `npm run foto`, `npx cap sync android`, `npx cap open android` → Build → Generate Signed App Bundle → carica il file `.aab` su Play Console.
Con Codemagic: carica il keystore in Settings → Code signing identities con il nome `montallegro_keystore` e avvia **Android → App Bundle firmato**.

**Per provarla subito su un telefono Android** (senza Play Store né keystore): in Codemagic avvia **Android → APK da installare sul telefono**. Dopo circa 15 minuti scarichi `app-debug.apk` dalla pagina della build, lo apri sul telefono e confermi l'installazione (Android chiede di consentire le app da questa fonte).
Il keystore va conservato con cura: senza, non potrai più aggiornare l'app.

### 4. Cosa chiedono gli store
- **Privacy**: l'informativa è già online su https://scalia98.github.io/Visitmontallegro/privacy.html (si aggiorna da sola con `www/privacy.html`); la pagina di assistenza è https://scalia98.github.io/Visitmontallegro/assistenza.html. Nel questionario Apple sulla privacy la risposta è «Dati non raccolti» finché nell'app degli store non ci sono le notifiche; con le notifiche vanno dichiarati gli identificativi del dispositivo e i dati d'uso, come indica OneSignal.
- **Screenshot**: in `screenshot-store/iphone` le immagini per iPhone 6,9" (1320 × 2868) e in `screenshot-store/android` quelle per Google Play (1080 × 2040), 8 per lingua in italiano e inglese, senza contenuti di stagione. Per rifarle con i contenuti aggiornati: GitHub → Actions → **Schermate per gli store** → Run workflow; le nuove finiscono nel ramo `schermate-store`.
- **Categoria**: Viaggi. **Età**: nel questionario Apple i riferimenti all'alcol (degustazioni di vino, pub) vanno segnati come «rari»: l'app risulta 13+.

### Testi per la scheda
- **Nome**: Visit Montallegro Bovo Marina
- **Sottotitolo** (Apple): Torre Salsa, spiagge ed eventi · in inglese: Torre Salsa, beaches & events
- **Parole chiave** (Apple): agrigento,sicilia,riserva,eraclea minoa,capo bianco,scala dei turchi,mare,escursioni,guida,pro loco · in inglese: agrigento,sicily,nature reserve,eraclea minoa,capo bianco,scala dei turchi,beach,sea,hiking,guide
- **Descrizione breve** (Google Play): La guida di Montallegro e Bovo Marina: Torre Salsa, spiagge, esperienze, eventi
- **Descrizione** (la stessa su Apple e Google; la versione inglese è nel documento con i testi per gli store):
  Visit Montallegro Bovo Marina è la guida di Montallegro e Bovo Marina, in provincia di Agrigento: un progetto del Comune di Montallegro e della Pro Loco Montallegro APS, voluto dal Sindaco e dal Vicesindaco e realizzato dalla web agency Disegna il tuo sito.

  SPIAGGE E RISERVA
  La Riserva Naturale Torre Salsa, oasi WWF con chilometri di costa senza lidi, falesie bianche e dune. La spiaggia di Bovo Marina, Eraclea Minoa e Capo Bianco.

  COSA VEDERE
  Il paese, i ruderi del borgo antico su Monte Suso, le chiese e il Museo della Civiltà Contadina. Nei dintorni la Scala dei Turchi, la Valle dei Templi e altre mete della provincia, con itinerari già pronti.

  ESPERIENZE
  Escursioni nella riserva, passeggiate a cavallo, SUP e kayak, birdwatching al Laghetto Gorgo e visite guidate: molte si prenotano su WhatsApp con un tocco.

  MANGIARE, DORMIRE, SAPORI
  Ristoranti, pizzerie, lidi e bar con orari e numeri di telefono, gli alloggi del paese, i prodotti tipici e i produttori locali.

  INFO UTILI
  La mappa con la tua posizione, il meteo e lo stato del mare, come arrivare, gli eventi, i numeri di emergenza, la farmacia e i servizi del paese.

  Salva i posti che ti piacciono nei preferiti. L'app è in italiano e in inglese, senza registrazione e senza pubblicità.

---

## Mappa, meteo e foto
- **Sfondo mappa**: senza chiave la mappa usa OpenStreetMap, che funziona anche nelle app installate (provato nell'app iPhone sul simulatore, 30 novembre 2026) e regge il traffico di un'app locale: la regola di OpenStreetMap blocca solo l'uso pesante. Se l'app crescesse molto, chiedi la chiave gratuita CARTO su [carto.com/basemaps/apikey](https://carto.com/basemaps/apikey) (uso non commerciale) e mettila in `CARTO_KEY` dentro `www/js/config.js`.
- **Meteo**: Open-Meteo, gratuito per uso non commerciale e senza chiave.
- **Foto Wikimedia Commons**: i luoghi di «Cosa vedere» hanno la loro galleria (Scala dei Turchi, Valle dei Templi, Eraclea Minoa, Kolymbethra, Museo Griffo, Caltabellotta, Sciacca…). Solo foto con licenza libera verificata (pubblico dominio, CC0, CC BY, CC BY-SA): autore e licenza compaiono su ogni foto e nella sezione Info → Crediti c'è il link alla pagina di ciascun file. `npm run foto` (e Codemagic a ogni compilazione) le scarica dentro l'app. Per aggiungere altre foto a un luogo basta aggiungere voci al campo `galleria` della sua scheda in `www/data/contenuti.json` (foto, credito, didascalia).
- **Siti web**: ogni luogo ha il link al sito ufficiale (Parco Valle dei Templi, FAI, Farm Cultural Park, comuni) o alla sua pagina sul portale; le attività di Montallegro senza un sito proprio rimandano alla pagina del portale che le elenca (Dove mangiare, Dove dormire, Sapori, Cosa fare).
- **Foto di repertorio**: ogni scheda ha una foto. Dove non c'è una foto libera del posto c'è un'immagine di repertorio, segnata nel credito con «Immagine di repertorio»: appena la Pro Loco o i titolari danno foto loro, si sostituiscono in `www/data/contenuti.json`.
- **Foto del portale**: `npm run foto` scarica anche le foto delle schede e delle gallerie prese da visitmontallegrobovomarina.it e le riduce con `sharp`, così nell'app installata ci sono anche senza rete; se il sito non risponde restano online e l'app le carica quando c'è rete. Le gallerie si aprono a tutto schermo; una foto che non si riesce a caricare sparisce dalla galleria invece di lasciare un riquadro vuoto.
- **Anteprima su Claude**: l'anteprima pubblicata su claude.ai non può caricare immagini da altri siti, quindi lì le foto del portale non si vedono (si vedono le foto già dentro l'app). Nell'app installata e nella versione web caricata sul tuo hosting si vedono tutte.

## Logo e colori
L'icona, la schermata di avvio e il marchio nella home nascono dal logo ufficiale in `risorse/logo-originale.png`. I titoli usano Fraunces, lo stesso carattere del portale (licenza SIL OFL, file in `www/fonts/`). I colori dell'app vengono dal logo: blu `#015199`, arancio sole `#F6A100`, verde oliva `#7F8302` (in `www/css/app.css`, variabili `--blu`, `--sole`, `--oliva`).
Per Google Play: icona `risorse/play-icona-512.png` e grafica in evidenza `risorse/play-grafica-1024x500.png`.

## Scorciatoie e link
L'app risponde ai link `visitmontallegro://`:
`visitmontallegro://spiagge` · `visitmontallegro://torre-salsa` · `visitmontallegro://visit` · `visitmontallegro://esperienze` · `visitmontallegro://eventi` · `visitmontallegro://luogo/birdwatching-gorgo` · `visitmontallegro://itinerario/mare`

Per cambiare le scorciatoie dell'icona: titolo, icona (nome di un simbolo SF Symbols) e link in `ios/App/App/Info.plist`; su Android in `res/xml/shortcuts.xml` e `res/values/strings.xml`. iPhone ne mostra al massimo quattro.
