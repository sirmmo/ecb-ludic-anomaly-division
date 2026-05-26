# ECB — Ludic Anomaly Division

> *External Containment Bureau.*
> *Operazione: L'Ultimo Turno Non Arriva Mai.*
> *Livello di Classificazione: ULTRAVIOLETTO.*

TTRPG multi-tavolo a tema SCP: gli agenti dell'**External Containment Bureau**
contengono *anomalie ludiche* — quattro giochi da tavolo che hanno smesso
di comportarsi come dovrebbero. Ogni tavolo è una containment cell di un
gioco anomalo; i giocatori vestono Form 10-7X (schede agente
pre-compilate, dattiloscritte e stampate "redacted").

## I quattro contenimenti

| Sigla | Anomalia | Sistema base anomalizzato |
|---|---|---|
| **TI** | Twilight Imperium | strategia 4X galattica |
| **TM** | Terra Mystica | civiltà su griglia esagonale |
| **Agricola** | Agricola | gestionale rurale |
| **Risiko** | Risiko (Risk) | conquista territoriale |

Più:
- **`killing_games.tex`** — manifesto operativo della Divisione
- **`sheets/`** — Form 10-7X per i 6 agenti pre-compilati (Petra, Rodrigo,
  Nadia, Felix, Ingrid, Omar)

## Struttura

```
ecb-ludic-anomaly-division/
├── main_ti.tex                ← entry point per la cell TI
├── main_tm.tex                ← cell TM
├── main_agricola.tex          ← cell Agricola
├── main_risiko.tex            ← cell Risiko
├── killing_games.tex          ← manifesto operativo
├── layout.tex                 macro condivise (intestazione Form 10-7X)
├── chars.tex                  registro condiviso degli agenti
├── ti/    tm/    agricola/    risiko/
│   ├── 00-copertina-*.tex     copertina classificata
│   ├── 01-manuale-gm-*.tex    briefing GM
│   ├── 02-personaggi-*.tex    profili agente per la cell
│   └── 03-handout-*.tex       documenti operativi
├── sheets/                    Form 10-7X compilati
│   ├── main.tex               entry point delle schede
│   └── a01..a06_*.tex         singoli agenti
└── .github/workflows/build-pdf.yml    CI: build PDF su ogni push e release
```

## Compilazione locale

```bash
# Ognuna delle cell + manifesto (singolo passaggio mostrato; il CI fa 2 passate)
lualatex main_ti.tex
lualatex main_tm.tex
lualatex main_agricola.tex
lualatex main_risiko.tex
lualatex killing_games.tex

# Schede agente
cd sheets && lualatex main.tex
```

## Build automatica

GitHub Actions (`.github/workflows/build-pdf.yml`) compila tutti e 6 i
documenti su `texlive/texlive:latest` con `lualatex` × 2 passate, li
pubblica come artefatti su ogni push, e su `release: published` li
allega al GitHub release **e** li pusha a itch.io
(https://sirmmo.itch.io/ecb-ludic-anomaly-division) su 6 canali separati:
`ti`, `tm`, `agricola`, `risiko`, `manifesto`, `sheets`.

## Crediti

- **Autore**: Marco Montanari
- **Concept**: External Containment Bureau (ispirato a SCP Foundation,
  CC BY-SA)
- **Giochi originali**: Twilight Imperium (Fantasy Flight), Terra Mystica
  (Feuerland), Agricola (Lookout), Risiko (versione italiana di Risk)
  — sono usati come **soggetti d'anomalia** in fiction, non vengono
  ridistribuiti
