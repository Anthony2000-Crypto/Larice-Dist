# Password

Password è un gestore di password open source: vault cifrato AES-256-GCM,
generatore di password e codici 2FA. Tutto resta sul dispositivo.

- Versione: 2.3.4
- Licenza: [LICENSE.md](LICENSE.md) — Mozilla Public License 2.0 (MPL-2.0)
- Avvio web: `npm start`, poi apri <http://localhost:8084>
- Test: `npm test` oppure `npm run test:all`
- Build web: `node build.mjs --web`
- Build desktop: `cd desktop && npm install && npm run build`

La build desktop richiede Rust, Cargo e le dipendenze di sistema di Tauri.
La build Android usa gli stessi comandi Tauri con il relativo SDK.

## Struttura

- `index.html`, `css/`, `js/`, `fonts/` — interfaccia web e logica del vault.
- `desktop/` — shell Tauri per Linux, Windows, macOS e Android.
- `crates/italtech-platform/` — ponte nativo Rust usato dalla shell desktop
  (salvataggio file, archivio nei dati dell'app, notifiche).
- `test/` — test automatici.

## Modello di sicurezza

- PBKDF2-HMAC-SHA256 a 600.000 iterazioni produce 512 bit: i primi 256 sono la
  chiave AES-256-GCM (solo in memoria), i secondi 256 il verificatore salvato.
  **Il verificatore non è la chiave** e non permette di decifrare il vault.
- I vault creati con il vecchio schema (hash = chiave) vengono ri-cifrati al
  primo sblocco con un salt nuovo e la derivazione separata. Conserva un backup
  prima di aprire un vault molto vecchio.
- I backup usano una passphrase e un salt indipendenti dal vault; non sono
  decifrabili con il verificatore del vault.
- Nel browser i dati restano in IndexedDB e sopravvivono al reload; su Tauri il
  documento vive in `app_data_dir/italtech-state.json`.

## Rete e sincronizzazione

La **sync LAN è stata rimossa**: questo tool non apre server, non cerca altri
dispositivi e non invia dati in rete. Vault, backup e codici 2FA restano sul
dispositivo.
