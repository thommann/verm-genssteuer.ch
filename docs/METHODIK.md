# Methodik — statistische Verfahren

> **Anspruch:** Jede Zahl auf der Seite ist exakt und reproduzierbar aus den
> ESTV-Klassendaten abgeleitet. Nichts ist fest verdrahtet oder geschätzt, ausser
> wo dies ausdrücklich als Näherung gekennzeichnet ist.
>
> **Beweis:** [`scripts/00_reproduce_statistics.py`](../scripts/00_reproduce_statistics.py)
> rechnet alle hier beschriebenen Verfahren allein aus den Eingabedaten nach und
> prüft sie gegen die publizierten Werte. Ausführen mit `python3 scripts/00_reproduce_statistics.py`
> — erwartet: *alle Prüfungen OK*.

Diese Datei dokumentiert das **Wie** (die Rechenverfahren). Das **Woher** (Beschaffung
und exakte Herkunft jeder Rohzahl) steht in [`docs/QUELLEN.md`](./QUELLEN.md).

---

## 1. Datengrundlage

Primärquelle ist die **ESTV-Vermögenssteuerstatistik**: für jedes Steuerjahr (2012–2022)
ein eigenes Workbook, daraus das Blatt `CH` mit der **Anzahl Steuerpflichtige** und dem
**steuerbaren Reinvermögen** je Vermögensklasse. `scripts/02_extract_estv.py` liest diese
11 Dateien direkt aus (Bezug und exakte Zellen: [`docs/QUELLEN.md`](./QUELLEN.md)).
Die Klassen sind fix:

| # | Klasse (CHF) | Untergrenze | Obergrenze | Breite |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 1 | > 0 – 50 000 | 0 | 50 000 | 50 000 |
| 2 | 50 000 – 100 000 | 50 000 | 100 000 | 50 000 |
| 3 | 100 000 – 200 000 | 100 000 | 200 000 | 100 000 |
| 4 | 200 000 – 500 000 | 200 000 | 500 000 | 300 000 |
| 5 | 500 000 – 1 Mio. | 500 000 | 1 000 000 | 500 000 |
| 6 | 1 – 2 Mio. | 1 000 000 | 2 000 000 | 1 000 000 |
| 7 | 2 – 3 Mio. | 2 000 000 | 3 000 000 | 1 000 000 |
| 8 | 3 – 5 Mio. | 3 000 000 | 5 000 000 | 2 000 000 |
| 9 | 5 – 10 Mio. | 5 000 000 | 10 000 000 | 5 000 000 |
| 10 | **> 10 Mio. (offen)** | 10 000 000 | — | ∞ |

Wichtig: Eine «Pflichtige» ist eine **Steuereinheit** (gemeinsam veranlagte Ehepaare =
eine Einheit). Reinvermögen = Bruttovermögen − Schulden zu **Steuerwerten**; 2./3. Säule
und Hausrat sind **nicht** enthalten. Das reale Marktvermögen der Spitze ist daher eher
noch konzentrierter. Die Kategorie **«unbeschränkt steuerpflichtig»** (CH-Wohnsitz, ab
2020 verfügbar) ist die sauberere Grösse für die Wohnbevölkerung und Standard auf der Seite.

Datendateien: `src/data/estv_distribution.json` (Anzahl + Reinvermögen je Klasse/Jahr).

---

## 2. Verfahren A — Verteilungs-Kennzahlen aus klassierten Daten

Sei eine Klasse *k* mit Anzahl `nₖ`, Reinvermögen `wₖ`, Untergrenze `aₖ`, Obergrenze `bₖ`,
Breite `Δₖ = bₖ − aₖ`. Gesamtzahl `N = Σ nₖ`, Gesamtvermögen `W = Σ wₖ`.

**Mittelwert** (exakt): `Mittel = W / N`.

**Median / Perzentile** — lineare Interpolation innerhalb der Klasse, in der das
Perzentil liegt:

```
Wert(p) = aₖ + (p·N − Σ_{j<k} nⱼ) / nₖ · Δₖ
```

wobei *k* die erste Klasse ist, in der die kumulierte Anzahl `p·N` erreicht. Robust für
Median (P50) und P90; P99 liegt in der offenen Top-Klasse und ist dort eine **Näherung**.

**Vermögensanteile:**
- Anteil **≥ 1 Mio.** und Anteil **≥ 10 Mio.** sind **exakt**, weil sie genau auf
  Klassengrenzen fallen: `Σ_{k≥6} wₖ / W` bzw. `w₁₀ / W`.
- Top 1 % / 5 % / 10 % (perzentilbasiert): das Vermögen der Schwellenklasse wird
  proportional zum Anzahl-Anteil aufgeteilt — **Näherung**, klar gekennzeichnet.

Reproduziert (unbeschränkt 2022): Median **CHF 45 078**, Anteil ≥ 10 Mio. **36,59 %**,
Anteil ≥ 1 Mio. **72,32 %**.

---

## 3. Verfahren B — Pareto-Tail der offenen Top-Klasse (> 10 Mio.)

Die oberste Klasse ist nach oben offen. Sie wird als **Pareto-Verteilung** modelliert:

```
P(X > x) = (x_min / x)^α   mit   x_min = 10 000 000
```

Kleineres α = dickerer Tail = höhere Konzentration. Zwei voneinander unabhängige
Schätzer für α:

1. **Aus dem Klassenmittel** der offenen Klasse, ungekappt:
   ```
   α₀ = m / (m − x_min)      mit   m = w₁₀ / n₁₀  (Mittelwert der > 10-Mio-Klasse)
   ```
   Für eine Pareto-Verteilung ohne Obergrenze gilt `E[X | X>x_min] = α·x_min/(α−1)`,
   nach α aufgelöst. Verwendet für die Gini-Zerlegung (Verfahren C), deren Formel eine
   ungekappte Pareto-Verteilung voraussetzt.

2. **Aus dem Klassenmittel, gemeinsam mit der Kappung bei `x_max`** (Rechner):
   Der Rechner schneidet den Tail beim Maximalvermögen `x_max = x_min · N^(1/α)` ab
   (erwartetes Maximum von N Pareto-Ziehungen). Wird α ungekappt geschätzt und danach
   gekappt, fehlt das Vermögen oberhalb von `x_max`: 2022 wären das rund 8 % des
   ESTV-Klassenvermögens (Mittel 37,5 statt 40,9 Mio.). Deshalb wird α im gekappten Modell
   geschätzt (Momentenschätzer der abgeschnittenen Pareto-Verteilung, vgl. Aban, Meerschaert
   & Panorska 2006): α wird per Bisektion so gelöst, dass der Mittelwert der auf
   `[x_min, x_max(α)]` abgeschnittenen und normierten Verteilung
   ```
   E[X] = α·x_min/(α−1) · (1 − r^(α−1)) / (1 − r^α),    r = x_min / x_max = N^(−1/α)
   ```
   genau dem ESTV-Klassenmittel `m` entspricht. Damit stimmen **Anzahl und Vermögen** der
   Klasse exakt mit der ESTV überein.

3. **Log-Log-Regression** über die kumulierten Überschreitungswahrscheinlichkeiten an
   den Klassengrenzen 1 / 2 / 3 / 5 / 10 Mio. (Steigung von `log P(X>x)` über `log x`).
   Dient als Quervalidierung: 2022 ergibt sie α ≈ 1,26.

2. **Log-Log-Regression** über die kumulierten Überschreitungswahrscheinlichkeiten an
   den Klassengrenzen 1 / 2 / 3 / 5 / 10 Mio. (Steigung von `log P(X>x)` über `log x`).
   Dient als Quervalidierung.

Reproduziert für 2020 / 2021 / 2022:

| | 2020 | 2021 | 2022 |
|---|---|---|---|
| α₀ ungekappt (Gini) | 1,3443 | 1,3313 | 1,3235 |
| α gekappt (Rechner) | 1,3008 | 1,2872 | 1,2778 |
| x_max (Rechner) | 23,29 Mrd. | 26,92 Mrd. | 27,69 Mrd. |

Das gekappte α liegt nahe an der unabhängigen Log-Log-Regression (1,26). Das Aufkommen
reagiert empfindlich auf α, weil ein grosser Teil davon von wenigen Milliardären stammt
(siehe Abschnitt 10).

---

## 4. Verfahren C — Gini-Koeffizient (exakt zerlegt)

Weil sich die Klassen nicht überlappen, lässt sich der Gini exakt zerlegen in einen
**Zwischen-Klassen-** und einen **Innerklassen-Anteil**:

```
G = G_zwischen + Σₖ pₖ · sₖ · Gₖ
```

mit Anzahl-Anteil `pₖ = nₖ/N` und Vermögens-Anteil `sₖ = wₖ/W`.

**Zwischen den Klassen** (Brown-Formel über kumulierte Anteile `Xₖ`, `Yₖ` von arm nach
reich):
```
G_zwischen = 1 − Σₖ (Xₖ − Xₖ₋₁) · (Yₖ + Yₖ₋₁)
```

**Innerhalb einer Klasse** `Gₖ`:
- begrenzte Klasse → Annahme Gleichverteilung: `Gₖ = (bₖ − aₖ) / (3·(aₖ + bₖ))`
- offene Top-Klasse → Pareto: `Gₖ = 1 / (2α − 1)` (mit α aus dem Klassenmittel)

**Validierung:** Offizieller ESTV-Vermögens-Gini 2015 = **0,860**. Unsere Reproduktion:
Brown allein **0,8541**, verfeinert **0,8606** — exakt im erwarteten Band. Das ist der
strengste Test der gesamten Verteilungsrechnung.

---

## 5. Verfahren D — Populationsmodell des Rechners (170 Bins)

Für den interaktiven Rechner wird die Vermögensverteilung **ab 5 Mio.** in **170
geometrisch gestufte Bins** zerlegt — fein genug, um die stark nichtlineare Tarifkurve
exakt zu integrieren.

```
Anzahl Bins   NB = 170
Untergrenze   LO = 5 000 000          Obergrenze   HI = 50 000 000 000
Stufenfaktor  r  = (HI/LO)^(1/NB) = 1.055673…
Bandgrenzen   eᵢ = LO · rⁱ            Bandmitte    midᵢ = √(eᵢ · eᵢ₊₁)  (geometrisches Mittel)
```

**Besetzung je Bin** (Personen), aus den ESTV-Jahresparametern:

- **5 – 10 Mio.**: `f` Personen (ESTV-Anzahl der 5–10-Mio-Klasse), verteilt nach einer
  **auf [5, 10] Mio. abgeschnittenen Pareto-Dichte** `g(x) ∝ x^-(β+1)`:
  ```
  cnt[a,b] = f · (a'^-β − b'^-β) / (5 Mio.^-β − 10 Mio.^-β)     a' = max(a, 5 Mio.), b' = min(b, 10 Mio.)
  ```
  Der Exponent `β` wird je Jahr so gelöst (Bisektion), dass der Mittelwert der Dichte genau
  dem ESTV-Klassenmittel `w₅₋₁₀ / f` entspricht. Damit stimmen **Anzahl und Vermögen** der
  Klasse mit der ESTV überein, analog zum Klassenmittel-Schätzer des Tails (Verfahren B).
  `β = −1` wäre die Gleichverteilung; sie ergäbe ein Klassenmittel von 7,5 Mio. statt der
  beobachteten 6,86–6,88 Mio. und überschätzte Vermögen und Aufkommen dieser Klasse.
  Die gelösten `β ≈ 1,20–1,25` liegen nahe beim `α` des Tails, was die Pareto-Form
  bereits ab 5 Mio. bestätigt.

- **> 10 Mio.**: Pareto-Tail (Verfahren B, gekapptes α), **auf `[10 Mio., x_max]`
  abgeschnitten und normiert**, sodass alle N Personen im Tail liegen:
  ```
  cnt[a,b] = N · ( (10 Mio./max(a, 10 Mio.))^α − (10 Mio./min(b, x_max))^α ) / (1 − 1/N)
  ```
  (`(10 Mio./x_max)^α = 1/N` nach Definition von `x_max`.)
  mit `N` = ESTV-Anzahl > 10 Mio. **plus** `M` Pauschalbesteuerte (Annahme: sie folgen
  demselben Tail; siehe Abschnitt 7). Beispiel 2022: `N = 20 479 + 4 557 = 25 036`.

Genau diese Konstruktion erzeugt `scripts/02_extract_estv.py` als `calculator_bins.json`;
`scripts/00_reproduce_statistics.py` baut sie unabhängig nach und stimmt **bis auf
0,000000 Personen** überein — und damit das Aufkommen exakt (siehe Validierungstabelle).

Jahresparameter (`src/data/calculator_params.json`):

| Jahr | f (5–10 Mio.) | Ø 5–10 Mio. (CHF) | β | ESTV > 10 Mio. | M Pauschal | N (Tail) | α | x_max (CHF) |
|---|---|---|---|---|---|---|---|---|
| 2020 | 27 593 | 6 864 014 | 1,2471 | 19 436 | 4 557 | 23 993 | 1,3008 | 23,29 Mrd. |
| 2021 | 29 797 | 6 870 613 | 1,2227 | 21 457 | 4 557 | 26 014 | 1,2872 | 26,92 Mrd. |
| 2022 | 28 522 | 6 875 646 | 1,2041 | 20 479 | 4 557 | 25 036 | 1,2778 | 27,69 Mrd. |

---

## 6. Verfahren E — Steuermodell (Tarif, Aufkommen, Dynamik)

Implementiert in [`src/lib/taxModel.js`](../src/lib/taxModel.js).

**Marginaler Tarif** (Grenzsatz auf den nächsten Franken), gedeckelt bei `Cap`:
```
τ(W) = min( Cap, Basis · (W / Schwelle)^k )
```

**Steuerbetrag** = Integral des Grenzsatzes über das Vermögen oberhalb der Schwelle:
```
Steuer(W) = ∫_Schwelle^W min(Cap, Basis·(x/Schwelle)^k) dx
```
Geschlossen lösbar, mit der Cap-Grenze `W_cap = Schwelle · (Cap/Basis)^(1/k)`:
```
Steuer(W) = Basis·Schwelle/(k+1) · ((W/Schwelle)^(k+1) − 1)                  für Schwelle < W ≤ W_cap
          = Steuer(W_cap) + Cap·(W − W_cap)                                  für W > W_cap
```

**`Basis` (Grenzsatz an der Schwelle)** ist eine direkte Modell-Komponente und wird
so in `calculator_params.json` hinterlegt. Der Default-Wert ist so gewählt, dass der
Ø-Satz beim Anker-Vermögen `A` den Zielwert `τ̄` trifft (gilt, solange der Cap
unterhalb von A nicht greift):
```
Basis = τ̄ · A · (k+1) / ( Schwelle · ((A/Schwelle)^(k+1) − 1) )
```
Default (Schwelle 5 Mio., k = 0,9, A = 100 Mio., τ̄ = 2 %): **Basis = 0,00257231…**,
Cap = 1,0, Cap-Grenze = **3 770 402 679 CHF**. `taxModel.js` (Frontend), die
JSON-Defaults und das Prüfskript verwenden denselben `Basis`-Wert direkt.

**Statisches Jahresaufkommen** = Summe über die Bins:
```
Aufkommen = Σ_bins  cntᵢ · Steuer(midᵢ)
```
Statisch heisst: **keine** Abwanderung, **kein** Verhalten, **kein** Vermögenszuwachs.

**Dynamische Projektion** (rein mechanisch, je Kohorte):
```
W(t+1) = W(t) · (1 + r) − Steuer(W(t))
```
Zeigt den Einmaleffekt im Startjahr und das danach stabile, dauerhaft tragbare Niveau.
Das Gleichgewichts-Vermögen `W*` (Ø-Satz = r) ist der Punkt, an dem ein Vermögen genau
seine Rendite abgibt — darüber schrumpft es, darunter wächst es.

### 6a. Voreingestellte Modelle (Presets)

Die Presets in [`src/composables/useCalculator.js`](../src/composables/useCalculator.js)
gliedern sich in drei Zeilen:

- **«Progressiv»** (Tief / Moderat / Hoch): Startpunkte des Potenzkurven-Modells aus
  Verfahren E. Alle drei teilen Freibetrag (5 Mio.), Grenzsatz an der Schwelle (2 %) und
  Cap (100 %); variabel ist nur die Progression (Exponent k = 0,3 / 0,5 / 0,9). Die Regler
  bleiben verstellbar.
- **«Flach»** (2 % / 3 % / 5 %): flache Vermögenssteuer auf das Vermögen über demselben
  Freibetrag (5 Mio.). Im Potenzmodell entspricht das Exponent 0 (konstanter Grenzsatz),
  also Steuer(W) = Satz · (W − 5 Mio.). Eigene Probier-Presets ohne Quellenbezug, die Regler
  bleiben verstellbar. **Nicht** zu verwechseln mit der WIR-2026-Mindeststeuer (Aufstockung
  ab 100 Mio., siehe unten).
- **«WIR 2022»** (Tief / Moderat / Hoch): bildet das Steuermodell des World Inequality Report
  **exakt** ab, über eine eigene Funktion in `taxModel.js` (`makeBracketModel`), **nicht**
  über die Potenzkurve. Die Stufen Tief / Moderat / Hoch entsprechen den Report-Szenarien
  «moderate / high / very high» (Tabelle 7.2). Solange ein WIR-Preset aktiv ist, steuern die
  Regler das angezeigte Modell nicht (im Rechner abgedunkelt).

Der WIR 2026 schlägt keine progressive Vermögenssteuer mehr vor, sondern eine flache
**Mindeststeuer** auf Centi-Millionäre und Milliardäre (nach Zucman 2024 / G20). Weil dieser
Rechner die Bemessungsgrundlage einer Vermögenssteuer zeigt, ist der WIR 2026 bewusst **kein
Preset**; das Mindeststeuer-Argument steht im eigenen Abschnitt «Zucman-Steuer».

**Warum nicht die Potenzkurve?** Die Kurve `τ(W)=min(Cap, Basis·(W/Schwelle)^k)` ist stetig
und besteuert nur den Anteil *über* der Schwelle. Das WIR-2022-Modell hat eine andere Form:
eine **Stufenfunktion** (sprunghafte Grenzsätze je Band). Diese lässt sich mit einer glatten
Potenzkurve nur annähern, nicht exakt treffen, daher der dedizierte Modelltyp.

**WIR 2022 — exakte Grenzsatz-Staffel** (`makeBracketModel`, Marginalsätze aus Tabelle 7.2):

| Vermögensband        | Tief (moderate) | Moderat (high) | Hoch (very high) |
|----------------------|---------|-------|-----------|
| 1–10 Mio.            | 1 %     | 1 %   | 1 %       |
| 10–100 Mio.          | 1,5 %   | 1,5 % | 1,5 %     |
| 100 Mio.–1 Mrd.      | 2 %     | 3 %   | 7 %       |
| 1–10 Mrd.            | 2,5 %   | 5 %   | 15 %      |
| 10–100 Mrd.          | 3 %     | 7 %   | 50 %      |
| > 100 Mrd.           | 3,5 %   | 10 %  | 90 %      |

Die Steuer beginnt **ab 1 Mio.** wie im Original. Dafür ist das Populationsmodell des
Rechners um die ESTV-Klassen 1–5 Mio. erweitert (drei zusätzliche Bins; `mid` = mittleres
Klassenvermögen 2022). Diese Klassen liegen vollständig im 1-%-Band, daher ist der
Klassenmittel-Punkt für die lineare Steuer exakt. WIR 2022 erfasst damit rund **324 000**
Pflichtige mehr als die eigenen Modelle («Progressiv» / «Flach», die beim 5-Mio-Freibetrag
bleiben).

**Verbleibende Näherungen (explizit):**

1. **Währung (CHF vs. USD):** Die WIR-Sätze (%) sind währungsunabhängig — übertragen wird
   die Satz-Struktur. Die Vermögens-Schwellen (USD im WIR) werden ohne Wechselkurs-Umrechnung
   in CHF behandelt (≈ Parität). Folge: Die angezeigten CHF-Beträge sind **nicht** mit den
   globalen USD-/BIP-Erträgen des WIR vergleichbar.
2. **Statisches Aufkommen** wird auf den ESTV-Bins gerechnet, für WIR 2022 ab **1 Mio.**
   (Bins 1 Mio.–50 Mrd.). Die **dynamische Projektion** bleibt
   bewusst auf ≥ 5 Mio.-Kohorten: sonst würden 1–5-Mio-Kohorten über die Jahre ins
   Steuernetz hineinwachsen und die Referenz-Projektion (Verfahren E) verfälschen.

Quellen: WIR 2022, Tabelle 7.2. Vgl. Quellen-ID `wir2022` in `src/data/sources.json`.
Derselbe Hinweis erscheint im Rechner als Box bei aktivem WIR-2022-Preset.

---

## 7. Pauschalbesteuerte (Aufwandbesteuerung)

Aufwandbesteuerte werden nach Lebenshaltungskosten veranlagt; ihr Vermögen wird **nie
erhoben** und fehlt daher in der ESTV-Vermögensstatistik. Quelle für ihre Anzahl ist die
**FDK-Erhebung** (Stand 31.12.2018: `M = 4 557` Personen schweizweit). Modellannahme:
sie liegen im selben > 10-Mio-Pareto-Tail und werden zu `N` addiert. Diese Annahme ist
explizit gekennzeichnet und betrifft nur den Tail.

---

## 8. Bezugsgrössen «Was tun mit dem Geld?»

Diese Makrozahlen stammen **nicht** aus den Steuer-Workbooks, sondern aus offiziellen
Bundesquellen, und dienen nur als Einordnung (`src/data/spend_reference.json`):

| Grösse | Wert | Jahr | Quelle |
|---|---|---|---|
| Einkommenssteuern nat. Personen (Bund + Kantone + Gemeinden) | ~ 62,7 Mrd. | 2023 | EFV/ESTV |
| Direkte Bundessteuer nat. Personen | ~ 13,5 Mrd. | 2023 | EFV |
| Krankenkassenprämien OKP (von Versicherten finanziert) | ~ 36 Mrd. | 2023 | BAG |
| Individuelle Prämienverbilligung (Bund + Kantone) | ~ 5,9 Mrd. | 2023 | BAG |
| Ständige Wohnbevölkerung | 9 051 029 | 2024 | BFS |

Rechnung: Einkommenssteuer-Senkung = Aufkommen / Einkommenssteuer-Total; Prämienanteil =
Aufkommen / (OKP-Prämien − Prämienverbilligung), also auf der noch selbst getragenen
Prämienlast (die bereits bestehende Prämienverbilligung wird nicht erneut übernommen);
Pro-Kopf-Dividende = Aufkommen / Bevölkerung.

---

## 9. Validierungstabelle (reproduziert vs. publiziert)

Geprüft wird gegen **zwei** Arten von Referenz: (a) der einzige *externe* Test ist der
offizielle ESTV-Vermögens-Gini 2015 (0,860); (b) die übrigen Zeilen prüfen die *interne*
Konsistenz — `00_reproduce_statistics.py` rechnet die Verfahren unabhängig von
`02_extract_estv.py` nach und muss dieselben Werte liefern (kein Zirkelschluss zu einer
externen Zahl, sondern Schutz gegen Implementierungsfehler).

| Grösse | Reproduziert | Referenz | Art der Referenz |
|---|---|---|---|
| Basis-Satz (Default) | 0,00257231435969 | 0,00257231435969 | Modell-Definition |
| Cap-Grenze | 3 770 402 678,61 | 3 770 402 678,61 | Modell-Definition |
| Aufkommen statisch 2020 | 100,9134 Mrd. | 100,9134 Mrd. | Modell-Referenz (Skript) |
| Aufkommen statisch 2021 | 121,9094 Mrd. | 121,9094 Mrd. | Modell-Referenz (Skript) |
| Aufkommen statisch 2022 | 124,0097 Mrd. | 124,0097 Mrd. | Modell-Referenz (Skript) |
| Projektion 2022 → 2032 | 125,00 → 35,84 Mrd. | 125,00 → 35,84 Mrd. | Modell-Referenz (Skript, Default-Rendite 7 %) |
| Bin-Besetzung (alle Jahre) | Abw. < 1e-6 Personen | `calculator_bins.json` | interne Konsistenz |
| α Klassenmittel 2022 (ungekappt / gekappt) | 1,32352 / 1,27782 | 1,32352 / 1,27782 | `calculator_params.json` |
| Median unbeschränkt 2022 | CHF 45 078 | — | eigene Rechnung |
| **Gini «alle» 2015** | **0,8606** | **0,860** | **ESTV (offiziell, extern)** |

---

## 10. Grenzen & Ehrlichkeit

- **Steuerbares Vermögen ≠ Marktvermögen.** ESTV ohne 2./3. Säule, Liegenschaften zum
  Steuerwert → reale Konzentration eher höher.
- **Annahmen statt Prognose.** Wegzug (Wegzugs-Schwelle) und Vermögensdynamik (Rendite)
  fliessen über den geteilten Rechner-Zustand in alle ausgewiesenen Zahlen ein, sind aber
  gesetzte Annahmen, keine geschätzten Verhaltens-Elastizitäten. Der Rechner zeigt die
  Empfindlichkeit des Aufkommens, keine Einnahmeprognose.
- **Pareto-Extrapolation** im > 1-Mrd-Bereich beruht auf sehr wenigen, hochsensiblen
  Vermögen; `x_max` ist eine Schätzung. Weil der Default-Tarif ab 3,77 Mrd. den
  Grenzsatz-Cap erreicht, hängt das Aufkommen stark von diesem Bereich ab: Der Wechsel vom
  ungekappten zum gekappten α (1,3235 → 1,2778, 2022) verschiebt rund 86 Mrd. Vermögen
  zurück in den Tail und hebt das statische Aufkommen 2022 von 91,5 auf 124,0 Mrd.
- **WID/UBS vs. ESTV** messen Verschiedenes (Gesamt- vs. steuerbares Vermögen);
  Vergleiche sind indikativ, nicht zellengenau.

---

## 11. Zucman-Mindeststeuer — eigene Herleitung (Schätzung, ausserhalb der ESTV-Pipeline)

> Anders als die Verfahren 1–8 ist dieser Abschnitt **keine** exakt reproduzierbare
> Rechnung aus den ESTV-Klassendaten, sondern eine **eigene Schätzung** auf Basis
> externer, belegter Eingangsgrössen. Sie ist statisch und ausdrücklich als Schätzung
> deklariert. Sie speist den Seitenabschnitt «Zucman-Steuer», nicht den Rechner.

**Bezugsgrösse:** Marktvermögen (Verkehrswerte), nicht das tiefere steuerbare Vermögen.
Zucmans 2 % zielen auf das Gesamtvermögen, daher ist die Marktbasis korrekt.

**Belegte Eingangsgrössen** (Quellen-IDs in `src/data/sources.json`):

| Grösse | Wert | Quelle |
|---|---|---|
| Basis `B` (Marktvermögen der 300 Reichsten) | 851,5 Mrd. | `bilanz300` |
| Vermögenssteuer-Aufkommen | ~11 Mrd./Jahr ≈ 0,25 % des Vermögens | `reichensteuer_studie` |
| Ø Vermögenssteuersatz (steuerbare Basis) | 0,28 % (2025), von 0,35 % (1990) | `nzz_vermoegenssteuer` |
| Persönliche Einkommenssteuer auf Ausschüttungen | ~25–30 % auf steuerbare Dividenden (privilegiert), **ohne** Unternehmenssteuern | `reichensteuer_studie_ch` |
| Steuer-Design | 2 % ab 100 Mio., Aufstockung bei < 2 %, Befreiung bei ≥ 2 % | `woz_zucman` |

> **Quervergleich, nicht Eingangsgrösse:** Die kursierende Schlagzeile ~32 % (Milliardäre)
> bzw. ~19 % (Multimillionäre) aus `reichensteuer_studie` **enthält die Gewinnsteuern der
> Unternehmen** und fliesst **nicht** in `t₀` ein. Die Zucman-Mindeststeuer trifft die
> natürliche Person; Unternehmenssteuern sind dafür irrelevant. `t₀` ergibt sich allein aus
> Vermögens- und persönlicher Einkommenssteuer (Schritte 1 und 2), gerechnet direkt am
> Marktvermögen.

**Schritt 1 — Vermögenssteuer am Marktvermögen `v`.** Der Ø-Satz 0,28 % gilt auf der
*steuerbaren* Basis. Weil Markt > steuerbar und die kantonale Steuerbremse die Spitze
deckelt, am Marktvermögen geschätzt:
```
v ≈ 0,3 %        (Bandbreite 0,25–0,45 %)
```

**Schritt 2 — Einkommenssteuer auf Vermögenserträge am Marktvermögen `e`.** Kapitalgewinne
sind steuerfrei, nur Ausschüttungen werden erfasst:
```
e ≈ (steuerbare Ausschüttungsrendite ~2 %) × (effektiver Satz ~25–30 %) ≈ 0,5 %   (0,4–0,8 %)
```

**Schritt 3 — heutige Effektivlast `t₀` am Marktvermögen:**
```
t₀ = v + e ≈ 0,3 % + 0,5 % = rund 0,8 %        (Bandbreite 0,7–1,3 %)
```
Quervergleich: ~32 % auf ein klein deklariertes Einkommen entspricht nur ~1 % des
Vermögens — konsistent mit `t₀`.

**Einordnung der 32 %/19 % (Personenanteil).** Die Schlagzeile 32 % (Milliardär) bzw.
19 % (Multimillionär) enthält die Gewinnsteuern der Unternehmen. Die Detail-Länderstudie
`reichensteuer_studie_ch` (Martínez 2024) schlüsselt das auf: Beim Beispiel-Milliardär
(Roche-Erbe, Standardszenario, bezogen auf das wirtschaftliche Einkommen von 95,2 Mio.)
entfallen rund 18 % auf die persönliche Einkommenssteuer und rund 10 % (0,69 % des
Vermögens) auf die Vermögenssteuer; die anteilige Gewinnsteuer der Beteiligung macht
rund 15 % aus. Die 32 % sind Einkommens- plus Gewinnsteuer, die Gesamtlast inkl.
Vermögenssteuer beträgt 42,25 %. Beim Mustermillionär (Zug/Baar) liegt die reine
Personensteuer aus Einkommens- plus Vermögenssteuer bei rund 16 % des Bruttoeinkommens.
Für `t₀` ist nur dieser Personenanteil relevant; die Schritte 1 und 2 rechnen ihn direkt
am Marktvermögen und benutzen die Schlagzeilenquote nicht.

**Schritt 4 — Aufkommen, zwei Szenarien:**
```
Szenario A (brutto, ohne Anrechnung):   A     = 2 % · B = 0,02 · 851,5         = 17,0 Mrd.
Szenario B (Mindeststeuer):             B_zus = (2 % − t₀) · B
                                              = (0,02 − 0,007…0,013) · 851,5
                                              ≈ 6–11 Mrd. zusätzlich
```
Die kursierende Schlagzeile «bis zu 20 Mrd.» (`workzeitung_reiche`) entspricht Szenario A,
nicht der Mindeststeuer.

**Schritt 5 — Mehrbelastung je Vermögen** (sofern heute < 2 %):
```
pro 100 Mio.:  2,0 Mio. − ~0,8 Mio. ≈ ~1,2 Mio./Jahr
pro 1 Mrd.:    ~7–13 Mio./Jahr
```

**Direkter Vergleich — Spitze gegenüber normalem Haushalt.** Beide Seiten gemessen an der
*ganzen* Jahressteuer, nicht nur an der Mehrbelastung.

*Superreiche, passiv:* Bei ~7,1 % realem Vermögenszuwachs ist die ganze Mindeststeuer von
2 % des Vermögens wieder verdient in `(0,02 ÷ 0,071) × 365 ≈ 103 Tagen` (`zucman_g20`).

*Normaler Haushalt* (einkommensbasiert, Quelle `bfs_habe`, HABE-Tabelle «nach
Einkommensklasse» T20.02.01.00.12, neueste Periode 2015–2017). Die fünf Einkommensklassen
sind gleich grosse Quintile (je 20 % der Haushalte, Note 8 der Tabelle); das **mittlere
Quintil enthält den Median**. Fetchbar und reproduzierbar: `scripts/fetch_sources.sh` lädt
die Tabelle (Asset 10867300) nach `data/raw/bfs/habe-einkommensklasse.xlsx`,
`scripts/05_extract_habe.py` liest je Spalte die Zeilen «Bruttoeinkommen», «Einkommen aus
Vermögen und Vermietung» und «Steuern» und schreibt `src/data/habe.json`. Das Bruttoeinkommen
kürzt sich heraus:
```
Arbeiterhaushalt = mittleres Fünftel (Median), Bruttoeinkommen 8573 CHF/Monat
Einkommen aus Vermögen und Vermietung   = 219 CHF/Monat = 2,6 % des Bruttoeinkommens
Steuern (Einkommen und Vermögen)        = 868 CHF/Monat = 10,1 % des Bruttoeinkommens

Zeit, die ganze Jahressteuer allein aus dem Vermögenseinkommen zu verdienen:
   10,1 % ÷ 2,6 % ≈ 868 ÷ 219 ≈ 4,0 Jahre
Zeit, dieselbe Steuersumme aus dem gesamten Einkommen (v. a. Arbeit) zu verdienen:
   10,1 % × 365 ≈ 37 Tage

Mittelständischer Haushalt = Durchschnitt aller Haushalte (Spalte «Sämtliche»),
Bruttoeinkommen 9951 CHF/Monat: Steuern 1166 CHF/Monat = 11,7 %,
Vermögenseinkommen 444 CHF/Monat = 4,5 % des Bruttoeinkommens
   aus dem Vermögenseinkommen:  11,7 % ÷ 4,5 % ≈ 2,6 Jahre
   aus dem gesamten Einkommen:  11,7 % × 365   ≈ 43 Tage
```
Der Durchschnitt holt das Vermögenseinkommen scheinbar schneller herein (2,6 statt 4,0 Jahre),
weil die Vermögensspitze den Schnitt nach oben zieht; der Median ist der typische Haushalt.
Zum Vergleich: oberstes Quintil 6,9 % des Bruttoeinkommens. Die HABE rechnet keinen
Eigenmietwert als Einkommen ein, es ist also echtes Vermögens- und Vermietungseinkommen. Die
Querschnittstabellen erscheinen nur als Mehrjahres-Pool; 2015–2017 ist die aktuellste.
Kontrast: ganze 2 %-Steuer der Spitze passiv in ~103 Tagen, Arbeiterhaushalt ~4,0 Jahre, also
rund vierzehnmal so lange.

**Deklaration und Grenzen:**

- Eigene Schätzung, **keine amtliche Zahl** und **nicht** aus der ESTV-Pipeline reproduzierbar.
- **Statisch:** keine Abwanderung, kein Verhalten. Die Steuer trifft die mobilste Gruppe;
  reale Reaktionen würden das Aufkommen mindern.
- Was angerechnet wird, verschiebt Szenario B erheblich: nur `e` angerechnet → ~12–13 Mrd.,
  `e + v` angerechnet → ~6–11 Mrd.
- Basis `B` ist eine belegte **Untergrenze** (diskrete Vermögen fehlen; plausibel bis ~1000 Mrd.).

Diese Herleitung erscheint zusammengefasst und als Schätzung deklariert auch im Abschnitt
«Zucman-Steuer» der Seite.

---

## 12. Wegzug-Szenario — Netto-Fiskaleffekt (Schätzung)

> Anders als die Verfahren 1–8 ist dieser Abschnitt **keine** exakt reproduzierbare
> Rechnung aus den ESTV-Klassendaten, sondern eine **Schätzung** auf Basis belegter
> Durchschnittssätze aus externen Quellen. Die Sätze sind ausdrücklich als
> Näherungen deklariert. VST_RATE ist ein gut belegter Durchschnittssatz; EST_RATE
> ist der Mittelwert einer empirisch gestützten Bandbreite.

### Fragestellung

Wenn Steuerpflichtige ab einer Vermögensschwelle die Schweiz verlassen, verliert
der Staat nicht nur die neue Vermögenssteuer, sondern auch deren heutige Steuerbeiträge
(kantonale Vermögenssteuer und Einkommenssteuer auf Kapitalerträge). Der
**Netto-Fiskalgewinn** ist:

```
nettoStatisch  = staticRevenue(mit Wegzug)  − (VST_RATE + EST_RATE) · Σ cnt[i] · mid[i]
nettoDauerhaft = sustainableRevenue(mit Wegzug) − (VST_RATE + EST_RATE) · Σ cnt[i] · mid[i]
```

wobei die Summe über alle Bins läuft, deren `mid >= wegzugSchwelle`. Pauschalbesteuerte
sind bereits modellhaft im Pareto-Tail eingerechnet (Verfahren D, §5); kein
zusätzlicher Term.

### VST_RATE = 0,28 % — Vermögenssteuer auf das steuerbare Vermögen

**Quelle:** NZZ (`nzz_vermoegenssteuer`): «Der durchschnittliche Vermögenssteuersatz
ist von 0,35 % (1990) auf rund 0,28 % (2025) gesunken.»

Der kantonale Steuersatz wird auf das **steuerbare Reinvermögen** berechnet — genau
dieselbe Basis wie die ESTV-Bins. VST_RATE = 0,0028 ist daher direkt auf `mid`
anwendbar. Der Wert stimmt mit dem Fallbeispiel des Mustermillionärs (Zug/Baar, 83 Mio.)
in der Martínez-Studie überein (0,26 %, `reichensteuer_studie_ch`), und liegt unterhalb
des Basler Satzes (0,49 %), was den Schweizer Durchschnitt plausibel macht.

**Bandbreite:** 0,25–0,49 % je Kanton.

### EST_RATE = 0,90 % — Einkommenssteuer auf Kapitalerträge

**Herleitung:** Basis ist die Martínez-Länderstudie (`reichensteuer_studie_ch`), konkret
das Duschmalé-Beispiel (Roche-Erbe, Kanton Waadt, wirtschaftliches Einkommen 95,2 Mio.):

- Persönliche Einkommenssteuer: 16,8 Mio. CHF
- Vermögenssteuerbetrag: 9,5 Mio. CHF, daraus steuerbares Vermögen ~1,4–2,4 Mrd.
  (je nach kantonalem Steuerfuss, zurückgerechnet aus dem Vermögenssteuerbetrag)
- Einkommenssteuer als Anteil des steuerbaren Vermögens: **0,7–1,2 %**

Der Mittelwert der Bandbreite 0,7–1,2 % beträgt 0,95 %; gerundet auf **0,9 %** (leicht
zur Untergrenze hin verschoben, da das Duschmalé-Beispiel einen Hochsteuerkanton darstellt
und der schweizweite Durchschnitt tiefer liegen dürfte).

**Kontrolle mit §11-Proxy:**

```
e ≈ (Ausschüttungsrendite ~2 %) × (effektiver Einkommenssteuersatz ~25 %) ≈ 0,5 %
```

Dieser Proxy bezieht sich auf das Marktvermögen und erfasst nur ausgeschüttete Dividenden;
thesaurierte Gewinne und nicht realisierte Kapitalgewinne bleiben aussen vor. Er bildet
deshalb die Untergrenze. Das Duschmalé-Beispiel liegt mit 0,7–1,2 % erwartungsgemäss
darüber.

**Bandbreite:** 0,7–1,2 % des steuerbaren Vermögens (Duschmalé-Beispiel,
`reichensteuer_studie_ch`).

### Gesamtbild und Deklaration

| Rate | Wert | Basis | Quelle | Charakter |
|---|---|---|---|---|
| VST_RATE | 0,28 % | steuerbares Vermögen (ESTV) | NZZ (`nzz_vermoegenssteuer`) | gut belegt, Ø-Satz |
| EST_RATE | ~0,9 % | steuerbares Vermögen | Martínez/KOF (`reichensteuer_studie_ch`), Mittelwert 0,7–1,2 % | Mittelwert |
| **VST + EST** | **~1,18 %** | steuerbares Vermögen | — | Mittelwert |

Zum Vergleich: Die Zucman-Herleitung (§11) kommt am Marktvermögen auf ~0,8 %
(Bandbreite 0,7–1,3 %). Die 1,18 % auf ESTV-Basis liegen am oberen Ende dieser Spanne,
was plausibel ist: das Duschmalé-Beispiel stammt aus Kanton Waadt, einem Hochsteuerkanton,
und die schweizweite effektive Last dürfte etwas tiefer liegen.

**Nicht enthalten:** AHV/IV-Beiträge, Kirchensteuern, Erbschafts- und Schenkungssteuern,
Unternehmenssteuern (auf Ebene der juristischen Person). Diese sind bewusst
ausgeschlossen, weil das Wegzug-Szenario nur die direkte Personensteuer der natürlichen
Person modelliert — analog zur Zucman-Herleitung in §11.

**Konstanten im Code:** `VST_RATE` und `EST_RATE` in
`src/composables/useCalculator.js`; keine separate Datendatei (Begründung: die Sätze
sind keine Tabellenwerte, sondern belegte Näherungskonstanten aus externen Studien).

---

## 13. Verkehrs-/Infrastrukturausgaben (EFV-Finanzstatistik)

Quelle und Beschaffung: [`docs/QUELLEN.md`](./QUELLEN.md) §8. Skript:
`06_extract_infrastruktur.py`. Datengrundlage: EFV-Finanzstatistik (FS-Modell), Datei
`fir_art_funk.csv`, konsolidierter Sektor Staat (`hh = staat`, `model = fs`).

Ausgaben je Funktion und Jahr (brutto):

```
A(funk, jahr) = Σ value  über alle arten mit erster Ziffer ∈ {3, 5}
                (Sachgruppe 3 = laufende Ausgaben, 5 = Investitionsausgaben)

Strassenverkehr      = A(61)                              = 9,363 Mrd. (2023)
Öffentlicher Verkehr = A(62)                              = 9,600 Mrd.
Verkehr gesamt       = A(61)+A(62)+A(63)+A(64)+A(68)      = 19,58 Mrd. (HRM2-Gruppe 6)
Bildung gesamt       = Σ A(2x) (21,22,23,25,26,27,28,29)  = 45,49 Mrd. (HRM2-Gruppe 2)
Staat total          = A(V1)                              = 252,07 Mrd. (amtliche Total-Zeile)
Verkehrsanteil       = Verkehr gesamt / Staat total       = 7,8 %
Bildungsanteil       = Bildung gesamt / Staat total       = 18,0 %
```

Konsistenzprüfungen im Skript: Summe der zweistelligen Funktions-Leaves = `V1`
(Toleranz 0,1 %); Total ∈ [240; 265] Mrd.; Verkehr ∈ [18; 21] Mrd. Kontrollgruppen (2023)
reproduzieren die EFV-Publikation: Bildung (funk 2x) 18,0 %, Soziale Sicherheit (funk 5x)
39,6 %. NAF/BIF sind kuratiert aus der EFV-Staatsrechnung 2024 (QUELLEN.md §8b) und nicht
mit der Funktion 61 (alle Staatsebenen) zu addieren.

---

## 14. «Wem gehört die Schweiz?» — Anteile und Faktor

Die Sektion «Wem gehört die Schweiz?» (Verteilungs-Seite, Anker `#eigentum`) zeigt direkt aus
den Quellen gelesene Grössen, keine Modellrechnung. Erzeugt von
`scripts/07_extract_ownership.py` → `src/data/ownership.json`.

**Die Reichsten (Feld `reichste`, kuratiert).** Aus «Bilanz – Die 300 Reichsten» (Quelle
`bilanz300`): Liste 2022, `auslaender = 145` von `total = 300` sind Ausländer mit Wohnsitz in
der Schweiz, der Rest Schweizer bzw. Liechtensteiner.

```
schweizer        = total − auslaender = 155
auslaender_share = auslaender / total = 145 / 300 = 0,483
schweizer_share  = schweizer  / total = 155 / 300 = 0,517
```

Belegter, kuratierter Publikationswert (`bezug = "kuratiert"`, Konstante `BILANZ_REICHSTE` im
Skript), analog zu den EFV/BAG/LITRA-Grössen in §8; keine fetchbare Datei. Selbstprüfung:
`0 < auslaender < total`. Abgrenzung: betrifft die 300 Reichsten, nicht das gesamte reichste
1 %; eine amtliche Aufschlüsselung des Top 1 % nach Nationalität existiert nicht.

Vermögensanteil derselben 300 am gesamten Privatvermögen (Felder `vermoegen_300_mrd`,
`privatvermoegen_mrd`, `anteil_privatvermoegen`): Zähler = 851,5 Mrd. (Bilanz-Liste 2025,
kuratiert), Nenner = Reinvermögen aller Haushalte aus dem SNB-Cube `frsekgevehup`, Code `RVM`,
neuestes Jahr (fetchbar, Quelle `snb_haushalte`):

```
anteil_privatvermoegen = vermoegen_300_mrd / privatvermoegen_mrd = 851,5 / 5132 = 0,166
```

Selbstprüfung: `3000 ≤ privatvermoegen_mrd ≤ 8000` und `0,1 ≤ anteil ≤ 0,3`.

**Firmen (Feld `firmen`).** Aus der STAGRE-Tabelle T 6.6.3 nach Sitzland (Quelle
`bfs_stagre`), je Blatt (Unternehmen, Beschäftigte, Umsatz, Gruppen) das neueste Jahr mit
Werten. «Schweiz» = inländisch kontrolliert, Auslandskontrolle = Rest:

```
ch_share      = Schweiz / Total
ausland_share = (Total − Schweiz) / Total
```

Belegwerte: Unternehmen 2024 `ausland_share = 29,4 %`, Beschäftigte 2024 `27,0 %`, Umsatz
2023 `62,7 %`. Selbstprüfung: der Umsatzanteil der Auslandskontrolle liegt über ihrem
Firmenanteil (wenige grosse Konzerne, viel Umsatz).

**Gebäude (Feld `gebaeude`).** Aus der BFS-Tabelle «Gebäude nach Eigentümertyp» (Quelle
`bfs_gebaeude`), Blatt 2022, Zeile «Total (Schweiz ohne ZH und VS)». Top-Level-Eigentümertypen
geteilt durch das Total: natürliche Personen 67,0 %, juristische Personen 11,9 %,
Gemeinschaften 14,4 %, gemischt/unbekannt 6,7 %. Selbstprüfung: Summe der Typen ≈ Total,
Anteil natürlicher Personen zwischen 0,6 und 0,75.

**Mietwohnungen (Feld `mietwohnungen`, kuratiert).** Eigentümeranteile am Mietwohnungsbestand
aus Raiffeisen «Immobilien Schweiz Q4/20» (Quelle `raiffeisen_immo`, Datenbasis Wüest Partner):
Privatpersonen 49 %, institutionelle Anleger 33 %, Genossenschaften 8 %, Immobilienfirmen 7 %,
öffentliche Hand 4 %. Kuratierte Konstante `MIETWOHNUNGEN`; Selbstprüfung: Anteile summieren auf
~100 %. Modellbasierte Schätzung, keine amtliche Vollerhebung (so deklariert).

**Boden (Feld `boden`).** Der Boden-Kontext ist kuratiert: BlackRocks indirekter Anteil
(`blackrock_immo`). Ebenfalls kuratiert: Mietwohnungseigentum nach Bauperiode (`wohnungen_bfs`,
BFS 2023: vor 1946 65 % → nach 2000 32 % privat), Pachtanteil-Reihe der Landwirtschaft
(`boden.pacht`, 1980–2020) und die grössten einzelnen Eigentümer (`boden.groesste`,
Medienrecherchen). Fetchbar dagegen die Wohneigentumsquote (Feld `wohneigentum`): aus der
BFS-Tabelle T 09.03.02.01.03 je Jahr die Schweiz-Quote (Spalte «Anteil in %», nur Werte
20–50 % übernommen), Höchststand 2015 (38,4 %), 2024 = 35,7 %. Eine amtliche Statistik des
Bodeneigentums nach Nationalität existiert nicht; das Grundbuch ist kantonal und kennt kein
zentrales Register.

**Verläufe (Felder `…serie`).** Zwei Zeitreihen zeigen die Veränderung der
Besitzverhältnisse: Auslandskontroll-Anteil je STAGRE-Kennzahl über alle Jahre mit Werten
(`firmen.<kennzahl>.serie`, 2014–2024) sowie der WID-Top-1-%-Vermögensanteil der Schweiz (aus
`wid_timeseries.json`, §-Verfahren wie in der International-Sektion). Keine zusätzlichen
Rohzahlen, nur Aggregation der bereits dokumentierten Quellen.

Zwei Verläufe setzen Vermögen ins Verhältnis zum nominalen BIP (Weltbank `worldbank_gdp`,
NY.GDP.MKTP.CN, in Mrd. CHF):

```
Privatvermögen ÷ BIP (Feld vermoegen_bip_serie) = RVM(jahr) / BIP(jahr)   # 2000–2024
   2000 ≈ 4,3×   →   2024 ≈ 6,0×
300 ÷ BIP (Feld top300_bip_serie) = Bilanz-Gesamtvermögen(jahr) / BIP(jahr) # 2022–2024 ≈ 1,0
```

`RVM` = SNB-Reinvermögen (§oben); die Bilanz-Gesamtwerte (2022 = 821, 2023 = 795, 2024 = 833,5
Mrd.) sind kuratiert (`BILANZ_SERIE`), frei belegt aus der jährlichen Berichterstattung.
Selbstprüfung: Vermögen/BIP-Reihe ≥ 10 Punkte und zuletzt ≥ 4×; 300/BIP-Reihe ≥ 2 Punkte.

---

## 15. Reproduktion

```bash
# 1. Rohdaten direkt von ESTV/WID/FDK/UBS/BFS/EFV/SNB laden (benötigt curl):
bash scripts/fetch_sources.sh

# 2. Aus den Rohdaten alle JSON erzeugen (benötigt openpyxl + pdftotext/poppler-utils):
python3 scripts/01_extract_fdk.py        # -> pauschal.json
python3 scripts/02_extract_estv.py       # -> Verteilung, Kennzahlen, Rechner-Parameter/Bins/Kohorten
python3 scripts/03_extract_wid_ubs.py    # -> WID-Zeitreihen, Ranking, UBS-Gini/Ø-Median/Pyramide
python3 scripts/04_extract_spend_reference.py  # -> spend_reference.json (BFS live + EFV/BAG kuratiert)
python3 scripts/05_extract_habe.py       # -> habe.json (Arbeiter-/Mittelstandshaushalt)
python3 scripts/06_extract_infrastruktur.py    # -> infrastruktur.json (EFV-Verkehr skript + NAF/BIF kuratiert)
python3 scripts/07_extract_ownership.py  # -> ownership.json (Reichste, Firmen, Gebäude, Mietwohnungen, Boden)

# 3. Alle Verfahren unabhängig nachrechnen und prüfen:
python3 scripts/00_reproduce_statistics.py   # erwartet: alle Prüfungen OK
```

Der vollständige Live-Bezug inkl. exakter Download-URLs, Blatt-/Spaltenpositionen und
SHA256-Prüfsummen ist in [`docs/QUELLEN.md`](./QUELLEN.md) dokumentiert.
