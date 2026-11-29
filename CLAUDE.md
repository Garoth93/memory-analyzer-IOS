# CLAUDE.md — regole di lavoro per questa repo

Repo di app iOS **native (Swift + SwiftUI)** personali, sviluppate senza Mac:
il codice viene scritto su Linux (Claude Code) e compilato **solo** su GitHub
Actions con runner macOS. Le app non vanno su App Store: l'utente le installa
da **TestFlight** (account Apple a pagamento, firma automatica in CI); il
`.ipa` non firmato per Sideloadly resta come ripiego.

Stessa impostazione delle repo `Garoth93/tessere-IOS`, `Garoth93/montagna-360`,
`Garoth93/home-alarm-IOS` e `Garoth93/LTIDI-Last-Time-I-Did-It-IOS`.

## Vincoli fissi

- Nativo vero: Swift/SwiftUI. Niente WebView, niente framework cross-platform,
  salvo richiesta esplicita dell'utente.
- Nessun `.xcodeproj` committato: il progetto è generato in CI da
  `apps/<app>/project.yml` con XcodeGen. `.gitignore` lo esclude.
- La repo è **pubblica**: mai committare segreti, chiavi API, certificati,
  profili di provisioning, dati personali, Team ID reali.
- Firma solo in `testflight.yml` (automatica, chiave API App Store Connect).
  Mai certificati, profili o `.p8` nella repo; Team ID solo nei secrets.
- **PRIVACY**: mai committare dati dell'utente (analisi salvate, nomi di file
  o foto reali); i test usano solo dati sintetici generati nel codice.
- Non modificare impostazioni della repo o secrets: spiegare all'utente cosa
  configurare.

## Struttura repo

```
apps/<NomeApp>/            un'app per cartella
  project.yml              spec XcodeGen (target, bundle id, deployment target)
  Sources/                 codice SwiftUI dell'app (solo strato UI + glue)
  Resources/               Assets.xcassets e altre risorse
  Info.plist               GENERATO da XcodeGen (git-ignored)
packages/<NomePackage>/    Swift Package con la logica NON grafica
  Package.swift            tools-version 5.9, nessuna dipendenza da UIKit/SwiftUI
  Sources/<NomePackage>/   modelli, regole, persistenza (Foundation only)
  Tests/<NomePackage>Tests/ XCTest, eseguiti anche su Linux
.github/workflows/         CI (vedi sotto)
.github/actions/setup-xcode/ composite action: seleziona Xcode, installa XcodeGen, genera il progetto
scripts/                   asc_bundle_ids.py (diagnostica App ID), asc_revoke_certs.py (usati da testflight.yml)
```

App presenti:

| App            | Package logica | Bundle ID                       | Deployment target |
|----------------|----------------|---------------------------------|-------------------|
| MemoryAnalyzer | StorageCore    | `com.garoth93.memoryanalyzer`   | iOS 26.0 |

MemoryAnalyzer ("Memoria" sulla Home): analizzatore dello spazio in stile
**WizTree**, con mappa a blocchi (treemap squarified) e grafica Material 3.

- **Panoramica**: capacità del volume (`volumeTotalCapacity` /
  `volumeAvailableCapacityForImportantUsage`), anello e barra a segmenti,
  mappa dell'iPhone (`DeviceMap`): Libero, Foto e video, Cartelle analizzate
  locali, Questa app, "Sistema, app e altri dati" (resto). Le parti note sono
  limitate allo spazio usato (gli originali iCloud possono superarlo).
- **Foto**: PhotoKit, `PHAssetResource` (somma di `fileSize` di tutte le
  risorse: originale, modifiche, video delle Live Photo; `fileSize` è KVC non
  pubblica ma stabile). Albero Anno → Mese o Tipo → Anno (`PhotoTreeBuilder`),
  miniature nei blocchi, anteprima/video, eliminazione con conferma di sistema.
- **Cartelle**: `fileImporter` su `.folder` → bookmark security-scoped
  (`FolderAccess`), scansione ricorsiva con `DirectoryScanner` (package,
  Foundation, testato su Linux) con dimensione logica e allocata. Anteprima
  Quick Look, condivisione, eliminazione di file e cartelle.
  Le cartelle dei File Provider (iCloud Drive, "Sul mio iPhone", Drive…)
  possono avere valori mancanti o non essere ancora "materializzate": lo
  scanner ricade su `attributesOfItem`/`fileExists` per capire se una voce è
  una cartella, e l'app gli passa `FolderLister` che, se l'elenco diretto
  fallisce o è vuoto, rilegge dentro `NSFileCoordinator`. Le cartelle che
  restano illeggibili sono marcate (`DirectoryScanner.unreadableDetail`) e
  contate in `FolderScanRecord.unreadable` (avviso nell'app).
- **Esploratore** (`ExplorerView`, comune a Foto e Cartelle): breadcrumb,
  intestazione con dimensione e percentuali, mappa `TreemapView` (Canvas,
  fino a 4 livelli annidati, effetto cuscino, etichette, colori per tipo o per
  cartella) con zoom animato al tocco su un blocco e zoom-out sul breadcrumb;
  sotto: Contenuto / Tipi (estensioni, come "Vista file" di WizTree) /
  Più grandi (top 100). Menu: colori, livelli, etichette, doppioni, rianalisi.
- **Doppioni** (`Analysis.duplicates`): stessa dimensione + nome (file) o
  dimensione + risoluzione (foto); tiene la copia più vecchia.
- Limite di iOS: nessuna app può leggere lo spazio delle altre app; è spiegato
  in app e finisce nel blocco "Sistema, app e altri dati".
- Persistenza in Application Support/MemoryAnalyzer: `settings.json`,
  `photos.json` (elementi, l'albero si ricostruisce), `folders/<uuid>.json`
  (albero completo + bookmark). JSON compatto per i file grandi.
- **Nessun backup iCloud** (scelta voluta): le impostazioni sono poche e
  grafiche, le analisi si rifanno in pochi secondi, gli identificativi delle
  foto e i bookmark delle cartelle valgono solo su quel dispositivo e i nomi
  di foto/file sono dati personali. Quindi niente capability iCloud, niente
  container, niente `.entitlements`. Se in futuro si aggiungono dati non
  ricostruibili (storico dello spazio, cartelle escluse) seguire la
  procedura "Backup iCloud Drive" di `Garoth93/tessere-IOS` (container
  condiviso `iCloud.com.garoth93.backup`, sottocartella `Memoria`).
- `Resources/PrivacyInfo.xcprivacy`: API "required reason" usate (spazio
  disco 85F4.1; date dei file DDA9.1, 3B52.1, C617.1), nessun tracciamento né
  dato raccolto. Va aggiornato se si usano altre API dell'elenco Apple.
- Tema: `M3Theme` generato dal colore seme (`MaterialScheme` del package),
  font rounded, card tonali, segmented button, FAB; colori dei blocchi da
  `TileColorizer` (palette tonali per categoria `FileCategory`).

Per aggiungere un'app: creare `apps/<Nome>/project.yml` + `Sources/` +
`Resources/`; i workflow scoprono automaticamente le cartelle in `apps/`
e i `Package.swift` in `packages/`. Il nome della cartella deve coincidere
con `name`, target e scheme nel `project.yml`.

## Convenzioni di codice

- Swift 5 language mode (`SWIFT_VERSION: 5.0` nel project.yml), tools-version
  5.9 nei package, in modo che Linux (`swift:6.0`) e Xcode 26 compilino lo
  stesso codice. Il package dichiara `.iOS(.v17)` come minimo: è solo il suo
  minimo, l'app può avere un target più alto.
- Logica, modelli e persistenza nel package: tipi `struct` value-type,
  `Codable`, `Equatable`, `Sendable`, senza `import SwiftUI`/`UIKit`.
  Tutto ciò che è testabile va lì e ha un test.
- Nell'app: `@Observable` (framework Observation) + `@MainActor`, iniettato
  con `.environment(...)` e letto con `@Environment(Tipo.self)`; viste piccole,
  una per file; stringhe UI in italiano. Target iOS 26.0: si possono usare
  le API SwiftUI di iOS 26 senza `#available`.
- Formattazione numeri/date in italiano con `Fmt` del package (indipendente
  dal locale, così i test su Linux danno le stesse stringhe dell'app).
- Nessuna dipendenza esterna salvo necessità motivata.
- Commit piccoli e descrittivi; un commit per argomento. Niente identificatori
  di modello AI nei commit.

## Xcode e runner

- Runner: `macos-26`. Xcode fissato con `XCODE_VERSION: "26.6"` (SDK iOS 26.5)
  (env in ogni workflow) e selezionato con `xcode-select`. Se GitHub ritira la
  versione, la composite action fallisce elencando le Xcode disponibili:
  aggiornare il valore in tutti i workflow e qui.
- Toolchain Linux per i test: immagine Docker `swift:6.0-noble`.
- XcodeGen e xcbeautify installati con Homebrew a ogni run.

## CI (GitHub Actions)

| Workflow | Trigger | Cosa fa |
|----------|---------|---------|
| `build-simulator.yml` | push su ogni branch, PR, manuale | `xcodebuild build` per iOS Simulator, senza firma. Serve a vedere gli errori di compilazione. |
| `build-ipa.yml` | push su `main` e `claude/**`, manuale | ripiego Sideloadly: build Release per dispositivo con `CODE_SIGNING_ALLOWED=NO`, impacchetta `Payload/<App>.app` in `<App>-unsigned.ipa` e lo carica come artifact (30 giorni). |
| `test-linux.yml` | push su ogni branch, PR, manuale | `swift test` su ogni package in `packages/`. |
| `testflight.yml` | manuale, push su `main` e `claude/**` (solo `apps/`, `packages/`, `scripts/`), ogni ~60 giorni (1° dei mesi dispari) | archive firmato + export App Store + upload su TestFlight (vedi sotto). |

### TestFlight

Configurazione manuale (già fatta per Memoria):

1. developer.apple.com › Identifiers: App ID esplicito
   `com.garoth93.memoryanalyzer`, **nessuna capability aggiuntiva** (né
   iCloud, né App Groups, né Background Modes).
2. App Store Connect: scheda app con lo stesso ID pacchetto (sulla Home il
   nome resta `CFBundleDisplayName` = "Memoria"), SKU `memoryanalyzer`,
   gruppo TestFlight interno con distribuzione automatica; per gli esterni
   le informazioni per i test (privacy policy = sezione Privacy del README).
3. Secrets della repo: `APPLE_TEAM_ID`, `ASC_KEY_ID`, `ASC_ISSUER_ID`,
   `ASC_KEY_P8` (testo del `.p8`, anche in base64), chiave API con ruolo
   **Admin** (la stessa delle altre app).

Come funziona: `xcodebuild archive` con firma automatica
(`-allowProvisioningUpdates` + chiave API: crea App ID/profilo se mancano e
un certificato di sviluppo sul runner, revocato dallo step finale con
`scripts/asc_revoke_certs.py`), `-exportArchive` con
`method=app-store-connect`, `destination=upload` (firma di distribuzione
gestita nel cloud da Apple e upload diretto). Build number =
`github.run_number` del workflow; `MARKETING_VERSION` nel `project.yml` va
alzato a mano per le nuove versioni. La build compare in TestFlight dopo
5-30 minuti di elaborazione. TestFlight fa scadere le build dopo 90 giorni:
la schedulazione ogni ~60 giorni le rinnova (gira sul branch di default della
repo, oggi `claude/focused-thompson-6xc0v9`). Requisiti dell'upload già nel
`project.yml`: `ITSAppUsesNonExemptEncryption: false`,
`UIRequiresFullScreen: true` (app solo verticale, altrimenti errore 90474),
icona 1024 senza trasparenza. Log di archive/export nell'artifact
`testflight-logs`; lo step "App ID capabilities and profiles" stampa
capability e profili dell'App ID.

### Come leggere i log di CI

Con gli strumenti GitHub MCP disponibili a Claude Code: `actions_list` con
`list_workflow_runs` per trovare il run, `list_workflow_jobs` per i job,
`get_job_logs` con `failed_only=true` e `return_content=true` per i log dei
job falliti. I log raw di `xcodebuild` sono anche caricati come artifact
`xcodebuild-*-log-<App>`. Gli errori Swift compaiono come annotazioni
`::error file=...` grazie a `xcbeautify --renderer github-actions`.

## Regole di lavoro (per Claude)

1. Dopo **ogni push** controllare l'esito della CI e correggere da soli gli
   errori di compilazione fino a build verde. Mai dichiarare "funziona" se la
   CI non è verde: riportare l'esito reale con il link al run.
2. Non si può vedere l'interfaccia: nelle scelte grafiche ambigue usare il
   comportamento standard e dire all'utente cosa verificare sul telefono.
3. Commit piccoli e descrittivi. Mai segreti. Mai toccare impostazioni repo o
   secrets: indicare all'utente cosa configurare.
4. I test del package si possono eseguire in locale con Docker:
   `docker run --rm -v "$PWD":/src -w /src swift:6.0-noble swift test --package-path packages/StorageCore`
   (avviare `dockerd` se non è attivo). L'app SwiftUI si compila solo in CI.
