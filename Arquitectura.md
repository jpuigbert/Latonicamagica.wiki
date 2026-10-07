# Arquitectura

El projecte conté **dos productes** que comparteixen la lògica de joc:

1. Una **app macOS** gràfica (SwiftUI) a `LaTonicaEnCadena/`.
2. Un **CLI multiplataforma** (SwiftPM) a `Multiplataforma/`.

## Patró MVVM (versió macOS)

```
LaTonicaEnCadenaApp (escena App)
 ├── AppState                      ← estat global de la finestra (panells oberts)
 └── ContentView                   ← composa la pantalla i crea el @StateObject
      │
      ├── GameViewModel (ViewModel)  ← tota la lògica de joc i estat publicat
      │    ├── @Published players, currentPlayerIndex, currentWord
      │    ├── @Published selectedTipus, feedback, isAnswered, isLoading, useAPI
      │    ├── nextWord() / checkAnswer() / advanceTurn() / resetGame()
      │    └── afegeix/treu jugadors (1…6)
      │
      └── Services (capa de dades i perifèrics)
           ├── DictionaryService   ← decideix el TipusTonica (fonètica o heurística)
           │    └── DictionaryAPI  ← URLSession → dictionaryapi.dev (ca)
           ├── MusicService        ← AVFoundation: música de fons + 4 slots SFX
           │    └── BuiltinSounds  ← sintetitza WAV per defecte a Application Support
           └── WallpaperService     ← imatge de fons copiada a Application Support
```

### Models (`LaTonicaEnCadena/Models/`)
- **`Paraula`** — `id`, `text`, `tipus: TipusTonica`, `origen: .local | .api`.
- **`TipusTonica`** — enum de 4 casos amb `rawValue` (nom) i `explicacio` (text didàctic). És el **vocabulari compartit** entre app, CLI i nucli.
- **`Player`** — nom i puntuació.

### Vistes (`LaTonicaEnCadena/Views/`)
Cada tros de pantalla és una vista petita i sense lògica: `MarcadorView`,
`ParaulaView`, `ClassificacioView`, `FeedbackView`, `ControlsView`,
`MusicControlsView`, `MusicSettingsView`, `FonsView`. La paleta i tipografia de
contes de fades viuen a `Theme.swift`.

## Com funciona la classificació automàtica

`DictionaryService.fetchAndClassify(_:)`:
1. Mira la caché en memòria (paraules ja classificades).
2. Demana la paraula a `DictionaryAPI`.
3. Si la resposta porta **transcripció fonètica**, compta els separadors
   sil·làbics (`.`) que hi ha **després** del símbol d'accent principal (`ˈ`):
   0 → aguda, 1 → plana, 2 → esdrúixola, ≥3 → sobresdrúixola.
4. Si no hi ha fonètica útil, aplica una **heurística** (sufix `-ment`,
   recompte de vocals, terminació en a/e/o).

## Nucli compartit (`Multiplataforma/Sources/LaTonicaCore/`)

`Paraula`, `TipusTonica` i `DiccionariLocal` són **purs de Foundation** (sense
SwiftUI/AppKit). Així:
- El **CLI** (`laTonicaCLI`) i l'**app macOS** poden reutilitzar-los.
- Es pot compilar a **Linux i Windows** només amb el toolchain de Swift.

El codi porta `#if canImport(LaTonicaCore)` perquè funcioni tant quan es compila
com a mòdul SPM (Linux/Windows) com quan `swiftc` l'afegeix al mateix mòdul
principal (scripts del Mac).

## El diccionari local és generat (no escrit a mà)

`tools/genera_diccionari.py` (Python 3) llegeix les quatre llistes de
`tools/paraules/*.txt`, **re-classifica cada paraula de forma independent** amb
regles ortogràfiques del català i una sil·labificació heurística (difongs,
hiats, la «u» darrere de q/g, descart d'apòstrofs i guionets), i emet
`Data/DiccionariLocal.swift`. Si el diccionari canvia, es torna a generar amb:

```bash
python3 tools/genera_diccionari.py
```
