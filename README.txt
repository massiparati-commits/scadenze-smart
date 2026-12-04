SCADENZE SMART — PACCHETTO PWA

CONTENUTO
- index.html: applicazione
- manifest.webmanifest: configurazione installazione
- sw.js: service worker, cache offline e gestione eventi push
- icon.svg: icona

COME PUBBLICARLA
1. Carica TUTTI i file di questa cartella su un hosting statico che supporti HTTPS.
2. Apri l'indirizzo HTTPS dal browser del telefono.
3. Usa il comando del browser "Aggiungi alla schermata Home" / "Installa app".
4. Consenti le notifiche quando richiesto.

IMPORTANTE SULLE NOTIFICHE
La PWA può mostrare notifiche push tramite il service worker, ma gli avvisi programmati
quando l'app è chiusa richiedono anche un backend che pianifichi e invii i messaggi push.
Questo pacchetto NON include un server push, né registra automaticamente notifiche
future lato server. I promemoria della versione corrente vengono controllati mentre
la pagina dell'app è aperta. Per completare le notifiche in background occorre collegare
un servizio push e conservare le scadenze su un database/server.

DATI
La versione corrente conserva i dati nel localStorage del browser/dispositivo.
Per sincronizzare tra dispositivi serve un database e un account o sistema di backup.
