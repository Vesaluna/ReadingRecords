**Language / 语言:** [English](../README.md) · [简体中文](README.zh-CN.md) · **Italiano** · [日本語](README.ja.md) · [한국어](README.ko.md)

# Reading Records — Documentazione del Progetto

Questo progetto è uno strumento digitale per la gestione della lettura sviluppato per la piattaforma iOS. È progettato per offrire agli utenti una soluzione efficiente e privata per il monitoraggio dei progressi di lettura e la gestione dei dati. Il sistema è basato sul framework SwiftUI di Apple e sul motore di persistenza SwiftData, seguendo rigorosamente il pattern architetturale MVVM.

### 1. Panoramica del Progetto
* **Data di Sviluppo**: 18 aprile 2026 – 25 aprile 2026
* **Obiettivo Core**: Risolvere le difficoltà nella quantificazione dei progressi e il rischio di perdita dei dati durante la lettura di più libri contemporaneamente.

### 2. Stack Tecnologico e Requisiti

#### 2.1 Specifiche Tecniche
* **Linguaggio**: Swift 5.10
* **Framework UI**: SwiftUI
* **Livello di Persistenza**: SwiftData (evoluzione di Core Data)
* **Formato di Esportazione**: JSON (JavaScript Object Notation)
* **Comunicazione**: MessageUI (per il sistema di feedback via email)

#### 2.2 Ambiente di Esecuzione
* **IDE**: Xcode 17.0 o superiore
* **Sistema Operativo**: iOS 17.0 o superiore
* **Hardware Consigliato**: Simulatore o dispositivo fisico iPhone 15 Pro o superiore

### 3. Moduli Funzionali

#### 3.1 Gestione Libri e Progressi
* **Archiviazione Strutturata**: Memorizza i metadati dei libri, inclusi titolo, autore, editore e informazioni relative all'ISBN.
* **Registrazione Atomica**: Ogni progresso di lettura viene registrato come un oggetto `ReadingLog` indipendente. Il sistema calcola il numero di pagina corrente e la percentuale di avanzamento in tempo reale tramite algoritmi di aggregazione.
* **Gestione a Cascata**: Utilizza `@Relationship(deleteRule: .cascade)` per garantire che i log di lettura associati vengano distrutti automaticamente alla cancellazione di un libro.

#### 3.2 Portabilità dei Dati (Backup e Ripristino)
* **Logica di Esportazione**: Serializza l'intero grafo di oggetti `[Book]` in una stringa JSON, supportando la condivisione tra dispositivi tramite `UIActivityViewController`.
* **Logica di Importazione**: Supporta `.fileImporter` per la selezione dei file a livello di sistema, integrando la gestione dei permessi di accesso sicuro.

#### 3.3 Internazionalizzazione (i18n)
* **Cambio Dinamico**: Logica di cambio lingua in-app indipendente dalle impostazioni di sistema, con supporto per **Cinese Semplificato**, **Inglese**, **Italiano**, **Giapponese** e **Coreano**.
* **Gestione Risorse**: Localizzazione implementata tramite String Catalogs (`.xcstrings`).

### 4. Struttura della Directory del Progetto

```text
./
├── 阅读记录/                 # Directory Principale
│   ├── ____App.swift       # Punto di Ingresso
│   ├── Models/             # Modelli Dati Core
│   ├── Views/              # Livello di Presentazione UI
│   │   ├── ContentView.swift & MainTabView.swift
│   │   ├── Book/           # Gestione Libri
│   │   ├── History/        # Cronologia Lettura
│   │   ├── Profile/        # Profilo Utente
│   │   └── Statistics/     # Statistiche e Badge
│   ├── Managers/           # Logica di Business
│   ├── Resources/          # Stringhe Localizzate (.xcstrings)
│   └── Assets.xcassets/    # Risorse Statiche
└── 阅读记录.xcodeproj        # File di Progetto Xcode
```

### 5. Guida all'Installazione e all'Uso
1. **Clonare il Repository**:
   ```bash
   git clone https://github.com/Vesaluna/ReadingRecords.git
   ```
2. **Avvio Progetto**: Fare doppio clic sul file `阅读记录.xcodeproj` nella directory principale.
3. **Configurazione Ambiente**: Selezionare un simulatore iOS 17+ adatto dalla barra degli strumenti di Xcode.
4. **Compilazione ed Esecuzione**: Premere `Command + R` per avviare l'applicazione.

### 6. Sintesi degli Standard di Sviluppo
* **Ottimizzazione delle Prestazioni**: Implementa il recupero reattivo dei dati tramite `@Query`.
* **Sicurezza**: Applica una stretta validazione dei tipi e la gestione delle eccezioni durante il processo di importazione.
* **Standard di Interazione**: Integra `UIImpactFeedbackGenerator` per il feedback aptico.

### 7. Riferimenti e Ringraziamenti

#### 7.1 Documentazione Tecnica e Standard
* **[Documentazione Swift (Cinese)](https://swift.readthedocs.io/zh-cn/latest/)**: Riferimento principale per la logica di base e l'architettura del progetto.
* **[Apple Developer Documentation](https://developer.apple.com/documentation/)**: Approfondimento sul framework SwiftUI, SwiftData e le API di sistema iOS.

#### 7.2 Collaborazione con IA
* **[Google Gemini](https://gemini.google.com/)**: Come **Assistente alla Programmazione**, Gemini ha fornito supporto per il refactoring del codice, la localizzazione, il debugging e la stesura della documentazione.
* **[Nano Banana 2 (Gemini 3 Flash Image)](https://gemini.google.com/)**: Ha assistito nella generazione di asset visivi, concept design della UI e bozzetti per l'icona dell'App.

### 8. Licenza e Dichiarazioni

#### 8.1 Licenza Open Source
* Questo progetto è rilasciato sotto la licenza **[MIT License](../LICENSE)**. Sei libero di utilizzare, copiare, modificare e distribuire questo software, a condizione che vengano inclusi l'avviso di copyright e la licenza originale.

#### 8.2 Dichiarazione Accademica
* Questo progetto è destinato esclusivamente allo **scambio accademico** e alla **consegna di compiti scolastici**.
* Gli sviluppatori non sono responsabili per eventuali perdite dirette o indirette derivanti dall'uso di questo software.
