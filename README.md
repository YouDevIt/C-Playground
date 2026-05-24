# `</>` C Playground EXE

> **IDE C completo nel browser** — interprete istantaneo + compilatore nativo x86-64 che genera eseguibili Windows reali. Zero server, zero dipendenze, un solo file HTML.

---

## ✨ Cos'è

**C Playground EXE** è un ambiente di sviluppo C interamente client-side che integra in un'unica pagina HTML due engine distinti:

| Engine | Descrizione |
|---|---|
| 🟢 **Interprete JS** | Esegue il codice C istantaneamente nel browser — ideale per sviluppo, test e debug interattivo |
| 🟣 **Compilatore EXE** | Genera file `.exe` Windows x64 autentici (PE32+), scaricabili e lanciabili su qualsiasi macchina Windows |

Entrambi operano sullo stesso sorgente C nell'editor. Il flusso consigliato è: **scrivere e testare con ESEGUI → generare il binario finale con → EXE**.

---

## 🚀 Come usarlo

Non richiede installazione. Scarica i due file e aprili con qualsiasi browser moderno:

```
c-playground.html       ← applicazione principale
c-playground-docs.html  ← documentazione tecnica integrata
```

> **Requisiti:** browser moderno con supporto ES2020+ (Chrome 90+, Firefox 88+, Edge 90+). Nessuna connessione internet necessaria dopo il primo caricamento.

---

## 🎛️ Funzionalità principali

### Editor

- **Syntax highlighting C** — CodeMirror 5 con tema Dracula
- **Diagnostica in tempo reale** — pannello errori con numero di riga
- **Autocompletamento parentesi** e match brackets
- **Indicatore posizione cursore** (Ln / Col)
- **Drag & drop** di file `.c` sull'editor

### 🟢 Interprete (ESEGUI)

- Esecuzione **asincrona e non bloccante** — la UI resta reattiva
- **`scanf` interattivo** — input inline nel pannello output, senza popup
- **Grafica 2D** via `#include <gfx.h>` — finestra Canvas ridimensionabile con API di alto livello
- **Tastiera** rilevabile nei programmi grafici (`gfx_key_pressed()`)
- **60+ funzioni C built-in**: `printf`, `scanf`, `malloc`, `free`, `strlen`, `sin`, `sqrt`, `rand`, e molte altre
- Protezione contro loop infiniti (limite ~50M operazioni, interruzione con STOP)

**Costrutti C supportati dall'interprete:**

`int` `char` `float` `double` `void` · array statici · puntatori · `struct` · `typedef` · funzioni utente · ricorsione · variabili globali · `if/else` · `while` · `do-while` · `for` · `switch/case` · `break/continue` · operatori bit · pre/post `++`/`--` · cast · `sizeof` · operatore ternario `?:`

### 🟣 Compilatore → EXE

- Genera file **PE32+ (Windows x64)** scaricabili direttamente dal browser
- **Nessun server coinvolto** — tutto avviene in JS nel browser
- Segue la **calling convention Microsoft x64 ABI** (RCX, RDX, R8, R9 + shadow space)
- Floating-point via **SSE2/XMM** per `float` e `double`
- Import da `msvcrt.dll` e `kernel32.dll` — nessuna dipendenza aggiuntiva
- Entry point sintetico `_entry` che chiama `main()` e poi `ExitProcess()`
- Supporto **variabili globali** nella sezione `.rdata`
- **Output grafico Win32** (modalità limitata)

**Funzioni C importate nell'EXE:**

`printf` `scanf` `puts` `putchar` `getchar` `strlen` `strcpy` `strcmp` `sprintf` `rand` `malloc` `free` `ExitProcess` + funzioni matematiche via `msvcrt`

### 📋 Viewer Assembly

Dopo ogni compilazione EXE il pannello **Assembly** mostra il codice x86-64 generato con:

- Annotazioni al sorgente C originale (quale istruzione corrisponde a quale riga)
- Offset, byte hex e mnemonica per ogni istruzione
- Colorazione registri / immediati / indirizzi di memoria

### 💾 Salva & Carica

- **Salvataggio in locale** (localStorage) — i programmi sopravvivono alla chiusura del browser
- Gestore file integrato con caricamento e cancellazione (con conferma)
- **Esporta** il sorgente come file `.c`
- **Importa** file `.c` / `.h` dal filesystem

### 📚 Libreria esempi

Esempi integrati divisi per categoria:

| Categoria | Contenuto |
|---|---|
| Fondamenti | Hello World, variabili, cicli, funzioni |
| Algoritmi | Ricerca binaria, quicksort, algoritmi classici |
| Grafica `gfx.h` | Forme, animazioni, frattali (solo interprete) |
| EXE demo | Programmi ottimizzati per la compilazione Windows |

---

## ⚖️ Confronto funzionalità

| Funzionalità C | 🟢 Interprete | 🟣 Compilatore EXE |
|---|:---:|:---:|
| `int`, `char`, `void` | ✅ | ✅ |
| `float`, `double` | ✅ | ✅ SSE2/XMM |
| Array statici | ✅ | ✅ |
| Stringhe (`char[]`) | ✅ | ✅ |
| Puntatori | ✅ | ⚠️ parziale |
| `struct` / `union` | ✅ | ❌ |
| `typedef` | ✅ | ⚠️ ignorato |
| Funzioni utente | ✅ | ✅ |
| Ricorsione | ✅ | ✅ |
| Variabili globali | ✅ | ✅ |
| `if` / `else` | ✅ | ✅ |
| `while` / `do-while` | ✅ | ✅ |
| `for` | ✅ | ✅ |
| `switch` / `case` | ✅ | ❌ |
| `break` / `continue` | ✅ | ✅ |
| `printf` / `scanf` | ✅ | ✅ msvcrt |
| `math.h` | ✅ | ✅ msvcrt |
| `string.h` | ✅ | ⚠️ parziale |
| `malloc` / `free` | ✅ | ✅ msvcrt |
| Grafica `gfx.h` | ✅ Canvas HTML5 | ⚠️ Win32 GDI |
| Input interattivo | ✅ inline | ✅ console Win |
| Operatori bit | ✅ | ✅ |
| Viewer Assembly | — | ✅ |

---

## 🏗️ Architettura interna

Entrambi gli engine ricevono lo stesso sorgente C dall'editor e operano in pipeline completamente separate.

```
sorgente .c (CodeMirror)
        │
        ├─── 🟢 INTERPRETE ──────────────────────────────────────
        │         tokenize()  →  Parser/AST  →  Interp.run()
        │         callBuiltin() · Gfx (Canvas)
        │         output → pannello console
        │
        └─── 🟣 COMPILATORE EXE ─────────────────────────────────
                  lex()  →  ExeParser/AST  →  CodeGen + X64
                  buildRdata()  →  buildPE()  →  link() + fixup
                  output → file .exe scaricabile
```

### Interprete — pipeline

- **`tokenize()`** — lexer multi-token: `KW` `ID` `NUM` `STR` `CHAR` `OP` `PUNCT` `PREP`
- **`Parser` (class)** — recursive descent, 12 livelli di precedenza degli operatori
- **`Interp.run()`** — valutatore AST ricorsivo-asincrono con classi signal (`ReturnSignal`, `BreakSignal`, `ContinueSignal`) invece di eccezioni JS native

### Compilatore EXE — pipeline

- **`lex()`** — lexer dedicato al codegen x86 (token con campo `t`, separato dall'interprete)
- **`ExeParser` (class)** — AST orientato alla generazione di codice
- **`CodeGen` + `X64`** — emitter bytecode x86-64 puro JS con REX prefix, ModRM, SIB, displacement, immediate
- **`buildRdata()`** — costruisce la sezione `.rdata`: stringhe NUL-terminate, variabili globali, IDT/ILT/IAT/HintName
- **`buildPE()`** — assembla il PE32+ completo in `Uint8Array` (DOS stub, COFF header, Optional Header, section headers, `.text`, `.rdata`)
- **`link()`** — risolve tutti i fixup RIP-relativi (`lea_str`, `call_import`, `call_fn`, `load_global`)

### Formato PE32+ generato

```
0x0000  DOS Header + Stub      (MZ magic, e_lfanew → 0x40)
0x0040  PE Signature + COFF    (Machine=0x8664 AMD64, 2 sezioni)
0x0058  Optional Header PE32+  (Magic=0x020B, ImageBase=0x400000)
0x0148  Section Headers        (.text · .rdata)
0x0200  .text                  (bytecode x86-64 generato)
0x0200+ .rdata                 (stringhe · globali · IDT · IAT)
```

---

## ⚠️ Limiti noti

### Interprete
- **Limite di passi** (~50M operazioni) — previene il freeze del browser su loop infiniti; cliccare STOP e ridurre i dati di input
- **Comportamento undefined** più permissivo del C reale: accesso out-of-bounds non genera segfault, variabili non inizializzate valgono `0`

### Compilatore EXE
- **Solo Windows x64** — Vista+ a 64 bit con `msvcrt.dll` (incluso su tutte le versioni Windows moderne)
- **Subset C** — `struct`, `union`, `enum`, `switch/case`, preprocessore reale e librerie non in `IMP_DLLS` non sono supportati
- **Antivirus** — alcuni AV potrebbero segnalare il file come sospetto perché generato dinamicamente nel browser. Il PE prodotto non contiene codice malevolo: è compilato direttamente dal sorgente aperto nell'editor

> 💡 **Workflow consigliato:** sviluppa e testa la logica con **ESEGUI** (interprete, istantaneo, con grafica e scanf interattivo), poi genera il binario finale con **→ EXE**.

---

## 📁 File inclusi

```
c-playground.html        IDE principale (self-contained)
c-playground-docs.html   Documentazione tecnica con sidebar navigabile
README.md                Questo file
```

---

## 🔧 Tecnologie usate

- [CodeMirror 5](https://codemirror.net/) — editor con syntax highlighting C (Dracula theme)
- [JetBrains Mono](https://www.jetbrains.com/legalnotice/fonts/) + [Rajdhani](https://fonts.google.com/specimen/Rajdhani) — font
- **Web APIs** — `Canvas 2D`, `Blob`, `URL.createObjectURL`, `localStorage`
- Tutto il resto è **vanilla JS** — nessun framework, nessun bundler

---

## 📄 Licenza

Questo progetto è distribuito sotto licenza **GNU General Public License v3.0**.

Puoi usarlo, modificarlo e redistribuirlo liberamente, a condizione che le versioni derivate vengano anch'esse rilasciate sotto GPL v3 con il codice sorgente disponibile.

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

> Per il testo completo della licenza consulta il file [`LICENSE`](LICENSE) o visita [gnu.org/licenses/gpl-3.0](https://www.gnu.org/licenses/gpl-3.0).

---

<div align="center">
  <sub>Realizzato da <a href="https://youdev.it">YouDev</a> · Leonardo Boselli · con <a href="https://claude.ai">Claude</a></sub>
</div>
