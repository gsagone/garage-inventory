# Garage Inventory – versione cloud e Android

Questa cartella contiene la tua applicazione Garage Inventory adattata per:

- uso da computer tramite browser;
- installazione come app web (PWA);
- confezionamento in APK Android tramite Trusted Web Activity (TWA);
- sincronizzazione bidirezionale con Google Drive, mantenendo una copia locale per l'uso offline.

La planimetria 4 × 10 m, gli scaffali, l'inventario, le cassette/contenitori e le foto degli oggetti provengono dall'HTML fornito. I dati continuano ad avere la struttura `shelves`, `items`, `boxes`.

## Stato della sincronizzazione

La sincronizzazione usa un singolo file `garage-inventory.json` nell'area privata `appDataFolder` di Google Drive. Per condividere lo stesso archivio tra PC e APK, entrambe le versioni devono essere servite dallo stesso indirizzo HTTPS e usare lo stesso progetto OAuth Google.

- Le modifiche vengono salvate subito sul dispositivo.
- Dopo una modifica, l'app tenta di inviarla a Drive quando è online.
- Quando si torna online o si riapre la pagina, l'app controlla le modifiche remote.
- Se il dispositivo è offline, i dati restano sul dispositivo e verranno sincronizzati successivamente.
- Se rileva che sia il cloud sia il dispositivo sono stati modificati dall'ultima sincronizzazione, chiede quale versione mantenere. La scelta di caricare la versione locale sostituisce il file cloud: prima di confermare, assicurati che sia la versione che vuoi conservare.

## 1. Configurazione Google Drive (necessaria)

1. Apri [Google Cloud Console](https://console.cloud.google.com/).
2. Crea un progetto Google Cloud.
3. Nella sezione API e servizi, abilita **Google Drive API**.
4. Configura la schermata di consenso OAuth e aggiungi il tuo account tra gli utenti di test se l'app è in modalità test.
5. Crea un ID client OAuth di tipo **Applicazione web**.
6. Inserisci il dominio HTTPS sul quale pubblicherai l'app tra le origini JavaScript autorizzate (ad esempio `https://tuodominio.it`).
7. Copia il Client ID e sostituisci in `index.html` il testo:

   `INSERISCI_QUI_IL_CLIENT_ID_WEB_GOOGLE`

   nella variabile `DRIVE_CLIENT_ID`.
8. Pubblica nuovamente la cartella su un hosting HTTPS.
9. Apri il sito, premi **Collega Google Drive** e autorizza l'accesso. Usa lo stesso account Google su PC e smartphone.

L'app richiede il solo ambito `drive.appdata`, destinato ai dati privati dell'applicazione; non richiede accesso generale ai tuoi file Drive.

## 2. Pubblicazione web

Pubblica il contenuto di questa cartella nella root di un sito HTTPS. I file principali sono:

- `index.html`
- `manifest.webmanifest`
- `sw.js`
- `icon-192.png`
- `icon-512.png`

Il sito deve essere raggiungibile via HTTPS. La PWA può essere installata dal menu del browser compatibile.

## 3. Creazione dell'APK Android (TWA)

Una TWA apre il sito HTTPS in una finestra Android a schermo intero, con Chrome come runtime. È adatta qui perché l'accesso Google avviene nel browser e PC e APK usano la stessa origine web e lo stesso archivio Drive.

Prerequisiti: Node.js, Java JDK e Android SDK. Dopo aver pubblicato il sito:

```bash
npm install -g @bubblewrap/cli
bubblewrap init --manifest https://TUO-DOMINIO/manifest.webmanifest
bubblewrap build
```

Durante `bubblewrap init` imposta un identificativo applicazione univoco (ad esempio `it.tuonome.garageinventory`) e completa i dati richiesti. Il comando `bubblewrap build` genera il pacchetto Android. Per distribuire l'app serve firmare l'APK/AAB con una chiave che devi conservare in sicurezza.

Per rendere la TWA verificata, pubblica sul dominio il file `/.well-known/assetlinks.json` con il package name e l'impronta SHA-256 del certificato di firma Android. Bubblewrap mostra i valori e i passaggi necessari. L'host TWA deve corrispondere esattamente al dominio autorizzato nel client OAuth.

## Importante prima di usare dati reali

Questo è il progetto sorgente predisposto, non un APK già firmato e pronto all'installazione: per produrre un APK funzionante servono il dominio HTTPS, il Client ID OAuth, il package name e la chiave di firma. Non inserire password Google nel codice. Esegui prima una prova con dati di test e conserva un backup JSON.
