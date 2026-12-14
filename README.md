# Vermögen & Steuern — Schweiz

Eine interaktive, quellenbasierte Vue-Anwendung, die die Schweizer Vermögensverteilung
sichtbar macht und eine **progressive Vermögenssteuer auf das reichste 1 %**
erlebbar/experimentierbar macht.

> Die Daten sind belegt und exakt aus den Originalquellen reproduziert.
> Die Schlussfolgerung ist politisch, die Zahlen sind es nicht.

## Was die Seite zeigt

Die Inhalte sind in drei Themen plus Transparenz gegliedert. Die Startseite (`/`) erklärt
die Themen kurz und verlinkt sie; jedes Thema ist eine eigene Seite (Route).

**Thema 1: Wie ungleich ist die Schweiz? (`/verteilung`)**

- **Verteilung**: wer in der Schweiz wie viel Vermögen besitzt (ESTV 2012–2022).
- **International**: Vermögenskonzentration im Zeitverlauf (WID) und im Ländervergleich (WID/UBS-Gini).
- **UBS-Studie**: der UBS Global Wealth Report (vormals Credit Suisse) mit Vermögens-Gini,
  der Lücke zwischen Durchschnitts- und Median-Vermögen und der globalen Vermögenspyramide.
- **Pauschalbesteuerung**: der statistische blinde Fleck an der Spitze (FDK).

**Thema 2: Was bringt eine Steuer? (`/rechner`)**

- **Rechner**: baue per Regler deine eigene progressive Vermögenssteuer und sieh das
  Jahresaufkommen in Echtzeit (statisch, auf echten ESTV-Daten + Pareto-Tail).
- **Dynamik**: ehrliche Hochrechnung, Einmaleffekt gegen dauerhaft tragbares Niveau.
- **Verwendung**: dieselben Einnahmen als *Einkommenssteuer-Senkung*, *Übernahme von
  Krankenkassenprämien*, *Pro-Kopf-Dividende* oder *Schuldentilgung*, live aus dem Rechner.

**Thema 3: Welche Modelle gibt es? (`/modelle`)**

- **WIR 2022 & 2026**: die Steuermodelle des World Inequality Report (progressive Staffel
  gegen Mindeststeuer), kurz verglichen und verlinkt, dazu der interaktive *Global Wealth Tax
  Simulator* und ein Video mit Gabriel Zucman. Die progressive Staffel von 2022 ist im
  Rechner als Preset; die Mindeststeuer von 2026 (keine Vermögenssteuer) steht im Abschnitt
  «Zucman-Steuer».
- **Zucman-Steuer**: die 2-Prozent-Mindeststeuer auf das Vermögen und ihre Wirkung in der Schweiz.

**Quellen & Methodik (`/quellen`)**: alle Quellen, transparent verlinkt.

## Stack

- **Vue 3** (`<script setup>`, Composition API) + **Vite**
- **vue-router** für die Themen als eigene Seiten (History-Mode, Seiten unter `src/pages/`)
- **vue-i18n** für die zentrale Textverwaltung (alle Oberflächentexte über Schlüssel)
- Eigene, abhängigkeitsfreie **SVG-Charts** (`LineChart`, `BarChart`)
- Reine, getestete Rechen-Logik in `src/lib/taxModel.js`
- Schlanke Laufzeit-Abhängigkeiten: nur Vue, vue-router und vue-i18n

Das Routing läuft im History-Mode (saubere URLs wie `/rechner`). Da GitHub Pages keinen
SPA-Fallback kennt, kopiert der Build `dist/index.html` zusätzlich nach `dist/404.html`,
damit Direktaufrufe der Routen funktionieren.

## Texte & i18n

Sämtliche sichtbaren Texte der Oberfläche liegen zentral in einer Locale-Datei und
werden in den Komponenten nur noch über Schlüssel referenziert; kein deutscher Text
steht mehr direkt im Template oder Skript.

- Zentrale Texte: [`src/i18n/locales/de.js`](src/i18n/locales/de.js) (nach Abschnitten
  gruppiert: `nav`, `hero`, `calculator`, `spend`, …).
- Einrichtung: [`src/i18n/index.js`](src/i18n/index.js) richtet `vue-i18n` ein
  (Composition API, `globalInjection`), eingebunden in `src/main.js`.
- Nutzung in Templates: `{{ $t('hero.eyebrow') }}` bzw. mit Werten
  `{{ $t('spend.title', { revenue }) }}`. In `<script setup>` über `const { t } = useI18n()`.
- Texte mit Inline-Markup (`<strong>`, Links, `&nbsp;`) werden per `v-html="$t(...)"`
  gerendert; Platzhalter (`{name}`) füllen die bereits formatierten Zahlenwerte.

Eine weitere Sprache lässt sich ergänzen, indem man eine zusätzliche Locale-Datei
(z. B. `src/i18n/locales/fr.js`) mit denselben Schlüsseln anlegt und in
`src/i18n/index.js` registriert. Datenbezogene Texte (Quellenangaben in
`src/data/sources.json`, Ländernamen als Datenschlüssel) bleiben bewusst bei den Daten.
Reine Zahlenformatierung (CHF/%/Mio.) liegt weiterhin in `src/lib/format.js` (`de-CH`).

## Entwicklung

```bash
npm install
npx playwright install chromium   # einmalig: Browser für Tests und Prerendering
npm run dev      # Entwicklungsserver
npm run build    # Produktions-Build nach dist/ inkl. Prerendering und Sitemap
npm run preview  # Build lokal ansehen
```

### Suchmaschinen (Prerendering)

GitHub Pages kennt kein serverseitiges Rendering; eine reine SPA wäre für Suchmaschinen
fast unsichtbar (leere `index.html`, Unterseiten mit Status 404 über den SPA-Fallback).
Darum rendert `scripts/prerender.mjs` nach jedem Build alle Routen aus
`src/router/routes.js` mit einem Headless-Browser zu statischen HTML-Dateien
(`dist/rechner.html` usw.; Pages liefert `/rechner` daraus mit Status 200) und erzeugt
`dist/sitemap.xml` (mit `lastmod` aus dem Datum des letzten Commits, der Seiteninhalte
berührt). Titel, Meta-Description, Canonical und Open-Graph-Tags je Route setzt
`src/lib/head.js` (Texte unter `seo.descriptions` in `src/i18n/locales/de.js`); beim
Prerendern werden sie statisch ins HTML eingebacken. `public/robots.txt` verweist auf die
Sitemap. Die leere App-Shell bleibt als `404.html` der Fallback für unbekannte Pfade.

## Datenherkunft & Reproduzierbarkeit

Alle Daten unter `src/data/*.json` werden **direkt aus den Primärquellen** erzeugt — kein
Zwischen-Workbook, keine Handarbeit. Die Skripte liegen in `scripts/` (Bash + Python mit
`openpyxl`; PDF-Quellen über `pdftotext`/`poppler-utils`):

| Skript | Inhalt |
| --- | --- |
| `fetch_sources.sh` | Lädt **alle Rohquellen** (ESTV-XLSX ×11, WID-CSV ×14, FDK-PDF, UBS-PDF, BFS-PXWeb, BFS-HABE-XLSX) nach `data/raw/` und schreibt SHA256-Prüfsummen |
| `01_extract_fdk.py` | FDK-Medienmitteilung → `pauschal.json` (Anzahl/Ertrag Pauschalbesteuerte) |
| `02_extract_estv.py` | ESTV-Verteilung, Kennzahlen, Rechner-Parameter, 170 Bins, 30 Kohorten |
| `03_extract_wid_ubs.py` | WID-Zeitreihen + Ranking, UBS-Gini, Ø/Median, Vermögenspyramide |
| `04_extract_spend_reference.py` | BFS-Bevölkerung (live, PXWeb) + kuratierte EFV/BAG-Bezugsgrössen → `spend_reference.json` |
| `05_extract_habe.py` | BFS-HABE nach Einkommensklasse (Tabelle T20.02.01.00.12) → `habe.json` (Arbeiter-/Mittelstandshaushalt, Jahre/Tage bis Jahressteuer verdient) |
| `00_reproduce_statistics.py` | **Rechnet alle statistischen Verfahren unabhängig nach** und prüft sie (extern gegen den offiziellen ESTV-Gini, intern gegen die Skript-Ausgabe) |

Ausführliche Dokumentation:

- **[`docs/METHODIK.md`](docs/METHODIK.md)** — alle statistischen Verfahren exakt und
  reproduzierbar (Perzentil-Interpolation, Pareto-Tail, Gini-Zerlegung, Populationsmodell,
  Steuermodell) inkl. Validierungstabelle.
- **[`docs/QUELLEN.md`](docs/QUELLEN.md)** — Provenance-Runbook: woher jede Rohzahl stammt
  und wie man sie Schritt für Schritt von den Originalquellen beschafft (exakte URLs,
  Blatt-/Spaltenpositionen, Prüfsummen).

```bash
bash    scripts/fetch_sources.sh          # Rohdaten laden -> data/raw/
python3 scripts/01_extract_fdk.py
python3 scripts/02_extract_estv.py
python3 scripts/03_extract_wid_ubs.py
python3 scripts/04_extract_spend_reference.py
python3 scripts/05_extract_habe.py
python3 scripts/00_reproduce_statistics.py   # erwartet: alle Prüfungen OK
```

> **Pflicht:** Jeder Zugriff auf Quellendaten wird exakt und reproduzierbar dokumentiert.
> Keine handgetippten Zahlen aus Quellen im Code. Eine Zahl, die aus einer Quelle stammt,
> kommt über die Pipeline (`fetch_sources.sh` → `scripts/NN_extract_*.py` → `src/data/*.json`)
> und ist in [`docs/QUELLEN.md`](docs/QUELLEN.md) mit Download-URL, Datei, Blatt sowie
> Zeilen-/Spaltenposition belegt; die Rohdatei steht mit SHA256 in `data/CHECKSUMS.txt`.

Die Rohdateien (`data/raw/`) sind bewusst **nicht eingecheckt** (Umfang); ihre Integrität
ist über [`data/CHECKSUMS.txt`](data/CHECKSUMS.txt) belegt.

### Validierung des Steuermodells

`src/lib/taxModel.js` und das Prüfskript teilen sich dieselben Formeln. Mit den
Default-Parametern ergibt das Modell das Referenz-Aufkommen reproduzierbar:

- Statisches Aufkommen: **100,9134 / 121,9094 / 124,0097 Mrd. CHF** (2020/21/22)
- Dynamische Projektion: **125,00 → 35,84 Mrd. CHF** (2022 → 2032, Default-Rendite 7 %)
- Kalibrierter Basis-Satz `0,00257231`, Cap-Grenze bei `3 770 402 679 CHF`

## Quellen

- **ESTV** — Gesamtschweizerische Vermögenssteuerstatistik 2012–2022
- **WID.world** — net personal wealth (`shwealj992`), 1995–2024
- **UBS** Global Wealth Report 2025 — Vermögens-Gini
- **World Inequality Report 2022 & 2026** — Steuermodelle (WIR-Abschnitt; 2022 zusätzlich als Rechner-Preset)
- **FDK** — Erhebung zur Aufwandbesteuerung (Stand 31.12.2018)
- **EFV/ESTV, BAG, BFS** — Bezugsgrössen für das «Was tun»-Modul

Vollständige Angaben und Hinweise in `src/data/sources.json` bzw. im Abschnitt
*Quellen & Methodik* der Seite.

## Methodische Ehrlichkeit

Wegzug und Rendite sind im Rechner einstellbar und fliessen über den geteilten Zustand
in alle ausgewiesenen Zahlen ein, sie sind aber gesetzte Annahmen, keine geschätzten
Verhaltens-Elastizitäten. Der Rechner zeigt, wie stark das Aufkommen davon abhängt, keine
fertige Einnahmeprognose. Steuerbares Vermögen (ESTV) ist nicht dasselbe wie Marktvermögen
(WID/UBS), Vergleiche sind indikativ. Diese Hinweise stehen bewusst direkt an den
jeweiligen Zahlen.
