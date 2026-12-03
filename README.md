<p align="center"><img src="img/banner.png" alt="IC-7300MK2 Remote" width="640"></p>

# IC-7300MK2 Remote

**Comanda la tua ICOM IC-7300MK2 dal telefono Android, in casa o da internet.**
Ascolti la radio, trasmetti in fonia, CW e FT8, vedi il waterfall e decodifichi CW, RTTY, NAVTEX e fax meteo.
Basta il telefono: niente PC e niente RS-BA1.

L'app è gratuita e senza pubblicità. L'ha scritta un radioamatore, IU3MDI, e **cerco tester**: chi ha una IC-7300MK2 può provarla e dirmi cosa va e cosa no.

> Non è un prodotto ICOM e non è affiliata a ICOM Inc.

---

## Come provarla

### Strada 1 – Google Play (consigliata)

Ci si iscrive una volta sola e gli aggiornamenti arrivano da soli. Così mi aiuti anche a superare il test chiuso richiesto da Google per pubblicare l'app.

1. Iscriviti al gruppo dei tester: **https://groups.google.com/g/ic7300mk2-remote-tester**, tocca "Partecipa al gruppo". Usa lo stesso account Google del telefono.
2. Apri questo link e tocca **"Diventa un tester"**: https://play.google.com/apps/testing/it.icomremote.radio7300
3. Installa l'app da Google Play: si chiama **Icom7300Remote**.
4. **Lasciala installata per almeno 14 giorni**: per Google conta proprio questo.

### Strada 2 – Scarica l'APK

Nella pagina **[Releases](../../releases/latest)** scarica il file `.apk`, aprilo sul telefono e consenti l'installazione da "origini sconosciute".

Le due versioni sono firmate in modo diverso. Per passare dall'APK alla versione di Google Play devi prima disinstallare l'APK e poi rifare le impostazioni.

---

## Cosa fa

<p>
<img src="img/radio.png" width="200"> <img src="img/tx.png" width="200"> <img src="img/log.png" width="200"> <img src="img/cluster.png" width="200">
</p>

- **Audio della radio** sul telefono, anche con gli auricolari Bluetooth. Quando la rete è irregolare l'app ricupera i pacchetti persi.
- **Trasmissione**:
  - PTT sullo schermo o con i tasti del volume;
  - barre Po, ALC e ROS, con allarme ROS e stop automatico;
  - si trasmette solo dentro le bande radioamatoriali e per al massimo 3 minuti.
- **Waterfall** a colori: un tocco sintonizza, trascinando giri la manopola.
- **Comandi della radio**:
  - bande, modi (anche DATA), filtri e larghezza;
  - preamplificatore, ATT, NB, NR, AGC, RIT e split;
  - accordatore e TUNE.
- **CW**: decoder con CENTER e messaggi pronti (CQ, 5NN, TU…) trasmessi dal keyer della radio.
- **FT8**: decodifica ogni 15 secondi e QSO automatico come WSJT-X, trasmettendo dal telefono.
- **Log** con export ADIF e **DX Cluster**: tocchi uno spot e la radio si sintonizza.
- **Utility**:
  - RTTY, NAVTEX e fax meteo DWD;
  - calendario dei contest;
  - radiofari NCDXF.
- **Accensione e standby** della radio da remoto.

### In arrivo con la 2.1 (in prova)

- **SSTV** a colori.
- **Fax meteo automatico**: aspetta il segnale di inizio, poi salva la carta nella Galleria.
- **Programma delle carte DWD**: la sintonia parte da sola all'orario della carta.
- **NAVTEX** diviso per messaggi.
- **FT8**:
  - paese e distanza di ogni stazione;
  - invio facoltativo a PSK Reporter.
- **Propagazione**: dati NOAA e stima delle bande.
- **Frequenze preferite**.

---

## Cosa serve

- Una **ICOM IC-7300MK2** collegata alla rete di casa con il cavo LAN.
- Uno **smartphone Android 7.0 o successivo**.
- Sulla radio:
  - nel menu Network: **Network Control ON** e un **utente di rete** (nome utente e password);
  - per trasmettere dal telefono: **MOD Input** con sorgente **LAN**;
  - per accenderla da remoto: spegnimento per il controllo remoto impostato su **Standby**.
- Solo per l'uso **da internet**:
  - sul router, inoltro delle porte **UDP 50001, 50002 e 50003** verso l'IP della radio;
  - un nome DDNS se l'indirizzo di casa cambia;
  - un utente e una password lunghi e usati solo per la radio.

Al primo avvio si apre la pagina Impostazioni. Scrivi l'indirizzo della radio (IP o nome DDNS), la porta 50001, il nome utente e la password, poi tocca **Salva**.

**Nota:** la radio accetta un solo collegamento alla volta. Prima di usare l'app chiudi RS-BA1 e la Remote Utility.

---

## Segnalazioni e suggerimenti

Puoi aprire una segnalazione nella sezione **[Issues](../../issues)**, che richiede un account GitHub gratuito, oppure scrivere nel post del gruppo Facebook dove hai trovato questo link.

Per aiutarmi a capire il problema scrivi:
- il modello del telefono;
- la versione dell'app, che si legge nella schermata di connessione;
- cosa stavi facendo quando è successo.

Nome utente e password della radio restano solo sul telefono: l'app non li invia a nessuno e li esclude dai backup.

**Prima di trasmettere controlla sempre frequenza, potenza e i limiti della tua licenza.**

---

## Crediti

- Dati di propagazione: NOAA Space Weather Prediction Center.
- Programmi delle trasmissioni: © Deutscher Wetterdienst (DWD).
- Mappa delle stazioni: PSK Reporter.
- Calendario dei contest: WA7BNM Contest Calendar.

73 de **IU3MDI**
