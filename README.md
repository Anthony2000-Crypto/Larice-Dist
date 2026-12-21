# Larice Dist

Pacchetti delle **7 applicazioni desktop freeware Larice** e del **launcher**. Le app open source (MPL-2.0) si scaricano dai rispettivi repository dedicati: https://github.com/Anthony2000-Crypto/password-italtech, https://github.com/Anthony2000-Crypto/device-manager-larice. Questo repository contiene solo distribuzioni: nessun sorgente, nessun cloud, nessuna telemetria.

## Download

| Tool | Versione | Linux | Android | Windows |
|---|---:|---|---|---|
| [Password](https://github.com/Anthony2000-Crypto/password-italtech/releases) | 2.3.4 | AppImage, DEB, RPM, Arch | APK | EXE |
| [Device Manager Larice](https://github.com/Anthony2000-Crypto/device-manager-larice/releases) | 0.6.1 | AppImage, DEB, RPM | APK | EXE |
| [Notes](tools/notes-italtech/) | 2.3.2 | AppImage, DEB, RPM, Arch | APK | EXE |
| [Anonymizer](tools/anonymizer-italtech/) | 2.4.1 | AppImage, DEB, RPM, Arch | APK | EXE |
| [Recorder](tools/recorder-italtech/) | 2.3.4 | AppImage, DEB, RPM, Arch | APK | EXE |
| [The Offline Rebellion](tools/gioco-italtech/) | 1.0.11 | AppImage, DEB, RPM, Arch | APK | EXE |
| [Meridiana](tools/meridiana-italtech/) | 2.0.5 | AppImage, DEB, RPM, Arch | — | EXE |
| [Send](tools/send-italtech/) | 0.3.5 | AppImage, DEB, RPM, Arch | APK | EXE |
| [Video Editor Larice](tools/video-editor-larice/) | 5.6.4 | DEB, RPM, Arch | APK | EXE |

## Launcher

| Versione | Piattaforme |
|---|---|
| 1.2.5 | [AppImage](launcher/latest/italtech-launcher-1.2.5.AppImage) · [DEB](launcher/latest/italtech-launcher_1.2.5_amd64.deb) · [RPM](launcher/latest/italtech-launcher-1.2.5.x86_64.rpm) · [Arch](launcher/latest/italtech-launcher-1.2.5-1-x86_64.pkg.tar.zst) · [APK](launcher/latest/italtech-launcher-1.2.5-universal.apk) · [EXE](launcher/latest/italtech-launcher-1.2.5-setup.exe) |

I link dei tool puntano a `tools/<tool>/latest/`, quello del launcher a `launcher/latest/`; le app open source puntano alle release del rispettivo repository dedicato. Ogni tool e il launcher hanno il proprio README breve e la propria licenza freeware; le app open source sono sotto MPL-2.0.

## Catalogo per il launcher

[`catalog.json`](catalog.json) elenca versioni, piattaforme, dimensioni, icone, repository e SHA-256 di ogni pacchetto, compreso il launcher. Gli installer Windows MSI/EXE vengono compilati dalla pipeline di release e aggiunti qui automaticamente.

URL pubblico del catalogo: `https://raw.githubusercontent.com/Anthony2000-Crypto/Larice-Dist/main/catalog.json`

## Verifica i pacchetti

Il catalogo e ogni elenco `SHA256SUMS` sono firmati con la chiave Ed25519 di
release Larice (`keys/italtech-release-signing.asc`, impronta
`CB4AE0CF82A1DA039C70EE36E82DE487D84FD484`). Verifica prima la firma, poi l'hash:
se un passaggio fallisce, il file non è quello pubblicato.

```bash
# una volta sola
gpg --import keys/italtech-release-signing.asc

# catalogo (firma GPG legacy; il launcher usa la catena TUF)
gpg --verify catalog.json.asc catalog.json
```

Il launcher verifica la catena TUF (`metadata/root.json`, `timestamp.json`,
`snapshot.json`, `targets.json`) con la root incorporata: versioni arretrate,
metadati scaduti e hash diversi vengono rifiutati.

```bash
# pacchetto, dalla cartella del tool (esempio: Notes)
cd tools/notes-italtech/latest
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum -c SHA256SUMS
```

Password e Device Manager Larice non sono in questo repository: i loro
pacchetti sono tra gli asset delle release nei repository dedicati
(`https://github.com/Anthony2000-Crypto/password-italtech/releases`, `https://github.com/Anthony2000-Crypto/device-manager-larice/releases`),
con gli stessi file `SHA256SUMS` e `SHA256SUMS.asc`.

Su Android gli APK sono firmati con il certificato di release (SHA-256
`49:0A:7B:27:1A:1E:FF:EB:C2:A1:51:F3:9B:B6:18:1B:3B:CA:07:20:10:C5:8F:97:EE:4F:C3:1E:AF:17:69:A5`):
`apksigner verify --print-certs <file>.apk` deve mostrare sempre la stessa
impronta. Gli installer Windows non hanno una firma Authenticode: per loro
valgono la firma del catalogo e l'hash.

## Licenza

Ogni applicazione e il launcher in questo repository sono freeware: i termini
d'uso (EULA) sono nella `LICENSE.md` della rispettiva cartella. Le app open
source (Password e Device Manager Larice) sono sotto Mozilla Public License 2.0
nei rispettivi repository dedicati: https://github.com/Anthony2000-Crypto/password-italtech, https://github.com/Anthony2000-Crypto/device-manager-larice.
