# Device Manager Larice

Collega uno smartphone Android al computer con ADB: elenco dispositivi, dati del telefono, app installate e modifiche sicure con registro e ripristino.

- Versione: 0.6.1
- Licenza: [LICENSE.md](LICENSE.md) — Mozilla Public License 2.0 (MPL-2.0)
- Avvio web: `npm start`
- Test: `npm test`
- Build web: `node build.mjs --web`
- Build desktop: `npm run desktop:linux` oppure `npm run desktop:win` (in `desktop/`: `npx tauri build`)

## Cosa fa

- Trova `adb` sul computer (variabile `ADB`, cartelle dell'SDK, poi il PATH) e mostra la versione.
- Elenca i dispositivi collegati via cavo USB e via Wi-Fi, con lo stato: pronto, da autorizzare, offline, senza permessi.
- Associa e collega un telefono via Wi-Fi (Android 11 o successivo, Debug wireless).
- Legge scheda del dispositivo: modello, produttore, versione Android, SDK, batteria, spazio occupato e libero.
- Elenca le app installate, divise tra utente e sistema e da quelle rimosse per l'utente, con ricerca e filtro; segnala le app disattivate.
- Disattiva un'app (`pm disable-user --user 0`), la riattiva (`pm enable`), la rimuove per questo utente (`pm uninstall --user 0`) o ripristina un'app di sistema rimossa (`pm install-existing`).
- Disattiva e rimozione chiedono conferma con due clic; **Riattiva** e **Ripristina** agiscono con un clic solo.
- **Liste debloat pronte per marca** (Google/Pixel, Samsung, Xiaomi MIUI/HyperOS, Huawei/Honor, Oppo/Realme/OnePlus ColorOS, Vivo, Motorola) più due profili generali (App Google extra, Social e video).
- Ogni lista apre un'**anteprima** con le app trovate sul telefono: si toglie la spunta a quelle da tenere e si conferma. Si disattivano una per una nel registro, quindi sono sempre reversibili. Le app non installate vengono saltate e i componenti critici non entrano nelle liste.
- **Profili guidati** per anziani, bambini e dumb phone: mostrano in anteprima le app da disattivare e le impostazioni da cambiare (dimensione del testo, icone, tempo di spegnimento dello schermo, animazioni), con i valori attuali letti dal telefono. Si applicano dopo un secondo clic di conferma e ogni modifica finisce nel registro: anche le impostazioni tornano al valore di prima con Ripristina.
- **App compagna**: l'APK del launcher Device Manager Compagna è incluso nell'app desktop e si installa sul telefono con un pulsante (ADB). Il pannello permette di collegare l'app, vedere livello (Semplice o Compagno/Device Owner), profilo attivo, app nascoste e blocchi attivi, attivare il livello Compagno con conferma, applicare un profilo con PIN obbligatorio del caregiver (contatti preferiti per Anziani, limite di tempo giornaliero per Bambini) e le impostazioni collegate, esportare una fotografia JSON, ripristinare o uscire dal profilo. Ogni operazione finisce nel registro.
- **Larice Low**: l'APK del launcher leggero per dispositivi low end (tablet e telefoni vecchi, da Android 5 in su) è incluso nell'app desktop e si installa con un pulsante (ADB). Il pannello permette di collegare l'app con un token di 128 bit (broadcast esplicito protetto dal permesso `DUMP`), leggere e cambiare la configurazione via ADB: città del meteo (cercata da Larice Low via Wi-Fi con Open-Meteo), avvio automatico della schermata di riposo (Mai, 1, 3, 5, 10 minuti), PIN di uscita di 4 cifre (anche per toglierlo) e intervallo delle foto (10, 15, 30, 60 secondi). Ogni modifica finisce nel registro. Progetto in [docs/APP-LOWEND.md](docs/APP-LOWEND.md).
- **Installatore di app open source** da file locale: scarichi l'APK dal sito ufficiale dell'app (per esempio F-Droid) sul computer, poi premi «Scegli APK…». Device Manager Larice legge il file senza usare la rete, mostra pacchetto, versione, dimensione e impronta **SHA-256** da confrontare con quella pubblicata dalla fonte, e installa solo dopo un secondo clic di conferma. I pacchetti protetti (sistema, launcher, tastiere, WebView, installatore, gestore permessi) sono rifiutati anche come aggiornamento.
- Ogni azione finisce in un **registro modifiche** salvato sul computer, con il pulsante Ripristina per annullarla (disattivazioni, app di sistema rimosse e impostazioni dei profili; un'app utente eliminata non si ripristina). Anche le installazioni sono registrate.
- I pacchetti critici sono protetti sia nell'interfaccia sia nel backend: sistema, impostazioni, telefonia, launcher, tastiere, installatore di pacchetti, gestore permessi e WebView. Il backend controlla anche i ruoli reali del telefono (launcher attivo, tastiere abilitate, WebView in uso).
- Interfaccia in italiano e inglese. Tutto in locale: nessun account, nessuna telemetria, nessuna rete.

L'app compagna Android è in `android-compagna/`: un launcher leggero con home a riquadri grandi, solo per le app ammesse, contatti preferiti e 112 per Anziani, limite di tempo giornaliero per Bambini e fotografia esportabile. Dal telefono si apre con l'icona nell'elenco app e si configurano Dumb phone, Anziani o Bambini, PIN, contatti, limite e app visibili; si esce dal profilo con il PIN del caregiver. Legge anche il profilo inviato da Device Manager Larice; con il livello Compagno (Device Owner) nasconde le app non ammesse, blocca installazioni, account, reset e cambio launcher. Progetto in [docs/APP-COMPAGNA.md](docs/APP-COMPAGNA.md).

## Requisiti

- Il programma `adb` (Android platform-tools) installato sul computer. Se non è nel PATH, imposta la variabile `ADB` con il percorso completo. La licenza Google non permette di includere `adb` dentro l'app.
- Sul telefono: Opzioni sviluppatore attive e Debug USB acceso. Al primo collegamento il telefono chiede di accettare «Consenti debug USB».
- Linux: regole udev per il telefono dell'utente. Windows: driver USB del produttore.

## Sicurezza e privacy

- Nessuna connessione a Internet: l'interfaccia non contiene URL esterni e non carica risorse remote.
- L'unico processo avviato è `adb`, con argomenti controllati e un timeout: un comando bloccato viene terminato.
- I comandi che modificano il telefono sono: disattiva, riattiva/ripristina, rimuovi per questo utente, installa un APK scelto dall'utente dal computer e cambia una delle impostazioni ammesse dai profili guidati (`font_scale`, `screen_off_timeout`, animazioni, densità dello schermo). Nomi dei pacchetti, identificativi dei dispositivi, percorsi, chiavi e valori sono validati; i pacchetti critici sono rifiutati anche in installazione.
- L'installatore legge solo il file APK scelto dall'utente: nessun download, nessuna rete. Estrae il manifest binario per mostrare pacchetto e versione, calcola SHA-256 e passa il percorso ad `adb install -r`; l'esito viene verificato con `pm list packages`.
- Gli APK inclusi nell'app (app compagna e Larice Low) si installano con un pulsante e vengono controllati per nome del pacchetto. La configurazione di Larice Low viaggia con un broadcast esplicito protetto dal permesso `android.permission.DUMP` (che la shell ADB ha) e da un token di 128 bit scambiato al primo collegamento; i valori sono validati sia nell'interfaccia sia in Rust sia nell'app.
- I dati del telefono restano in memoria sul computer e nel registro modifiche locale; nessun dato viene inviato in rete.

## Struttura

```
index.html, css/, js/, fonts/   interfaccia web e logica
  js/presets.js                 liste debloat e profili guidati
  js/i18n.js                    italiano/inglese
desktop/                        shell Tauri (Linux, Windows) e comandi Rust
  src/adb.rs                    strato ADB: ricerca di adb, comandi con timeout, parser
  src/lib.rs                    guscio Tauri e comandi
  tests/emulatore_reale.rs      test ADB su dispositivo (ignorato)
android-compagna/               launcher e app compagna Android (Kotlin)
android-lowend/                 Larice Low: launcher leggero per dispositivi low end (Kotlin)
crates/                         librerie Rust condivise incluse nel repository
docs/APP-COMPAGNA.md            progetto del launcher e dell'app compagna
docs/APP-LOWEND.md              progetto di Larice Low
test/                           test automatici
```

## Test e build

```bash
node --check js/app.js
node test/i18n.mjs
node test/presets.mjs
node build.mjs --web
cargo test --manifest-path desktop/Cargo.toml
```

La build desktop richiede Rust, Cargo e le dipendenze di sistema di Tauri.
La build dell'app compagna richiede JDK 17 o successivo e Android SDK:

```bash
cd android-compagna
./gradlew testDebugUnitTest assembleRelease
```

L'APK firmato va in `desktop/resources/device-manager-compagna.apk` (oppure si
passa con `COMPAGNA_APK=<file.apk> node build.mjs --web` prima della build
desktop): Tauri lo include nell'app come risorsa e il pannello App compagna lo
installa sul telefono con ADB.

La build di Larice Low usa lo stesso SDK:

```bash
cd android-lowend
./gradlew testDebugUnitTest assembleDebug
```

L'APK va in `desktop/resources/larice-low.apk` (oppure si passa con
`LARICE_LOW_APK=android-lowend/app/build/outputs/apk/debug/app-debug.apk node
build.mjs --web` prima della build desktop): Tauri lo include come risorsa e il
pannello Larice Low lo installa sul telefono con ADB.

Gli APK sono pubblicati tra gli asset delle release di questo repository,
insieme a `SHA256SUMS` e `SHA256SUMS.asc`.

## Licenza

Mozilla Public License 2.0 (MPL-2.0). Vedi [LICENSE.md](LICENSE.md) e
[NOTICE.md](NOTICE.md).
