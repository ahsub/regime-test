# Präregistrierung H20 – Regimeabhängigkeit systematischer Optionsschreibe-Strategien (Cboe PutWrite / BuyWrite)

**Status: ENTWURF · GEPARKT · Rev. H20.1** · 01.12.2026 · **nicht eingefroren · nicht freigegeben**
Nummer **vorläufig**: H20 ist am 01.12.2026 auf keinem Branch belegt (geprüft: `main`, `h5-saisonalitaet-entwurf`, `h19-financial-dynamics-entwurf`, `ludwig-praereg-entwurf`, `pcr-daily-loader`, `review-evalprotokoll-v1.0`, `review-evalprotokoll-nachtrag-1`, `docs/literatur-readme-marketstate-review`). Vor dem Commit nach `main` erneut prüfen.

**Forschungsentwurf. Keine Aussage über UIQ, keine Produktionsanforderung, keine UIQ-Integration, kein Public-Output.** Dieser Entwurf erzeugt keine Implementierungsfreigabe.

| Arbeit | Status |
|---|---|
| Track Record Runde 2 | laufend, unverändert; von H20 unberührt |
| Diese Präregistrierung | Vorbereitung erlaubt; Freeze nur nach Review und gesonderter Freigabe |
| Konfirmatorische Auswertung | **nicht freigegeben** |
| Options Decision Engine | **nicht freigegeben** |
| Produktionsänderungen | keine |

**Voraussetzung für Freeze und Auswertung:** Runde 2 ist abgeschlossen und ausgewertet. Die primäre h7/60-Auswertung ist frühestens um den 19.02.2027 möglich; der Termin um den 06.01.2027 betrifft nur die deskriptive h7/30-Auswertung und genügt nicht.

**Herkunft der Idee:** Reviewer-Einschätzung zur Weiterentwicklung von UIQ (01.12.2026) und Axels Entscheidung vom selben Tag: erst den Nutzen der Regimeklassifikation für die Wahl zwischen Optionsschreiben, Aktienhaltung und Cash nachweisen, dann gegebenenfalls darauf aufbauende Optionslogik entwickeln. **Aus dieser Einschätzung wird keine Zahl und kein Erfolgskriterium übernommen.**

Architektur analog H18/H19. Vor dem Einfrieren darf dieses Dokument überarbeitet werden, **solange keine Renditedaten von PUT, BXM, SPX-TR oder T-Bill im Evaluationsfenster nach Regimen ausgewertet wurden**. Nach dem Einfrieren: Änderungen nur als neue, separat nummerierte Hypothese (H20′ …), die bei n_trials mitzählt.

**Revisionen:**
- H20.0 (01.12.2026): Erstfassung.
- H20.1 (01.12.2026, Review ChatGPT vom 01.12.2026; ergänzt nach Axels Abnahmekriterien: Abgrenzung H18/H19 mit Belegstellen, ausdrückliches Verbot nachträglicher Auswahl, Abschnitt 6/7): (1) zweistufiges Prüfkonzept – Regimeabhängigkeit (Ebene 1) getrennt von geplanten Vergleichen innerhalb der Regime (Ebene 2) mit vorab festgelegtem risikoadjustiertem Erfolgskriterium, wirtschaftlicher Mindestgröße und eigener Mehrfachtestregel; Entscheidung „risikoadjustiert primär“ vor dem Freeze getroffen (Abschnitt 3); (2) GEX primär um einen Handelstag verzögert (Abschnitt 2); (3) n_trials-Stand vorher/nachher ausgewiesen, DSR-Zähler und Holm-Korrektur getrennt (Abschnitt 7); (4) Datenherkunft unverändert streng; (5) Definition „positives Ergebnis“ als einzige zulässige Grundlage für SUITE №79 (Abschnitt 8).

## 1. Fragestellung

**Trägt die UIQ-Regimeklassifikation `classify_regime_v2()` Information darüber, wann eine systematische Optionsschreibe-Strategie (Cash-Secured Put bzw. Covered Call auf den S&P 500) gegenüber Aktienhaltung oder Cash risikoadjustiert und wirtschaftlich relevant vorzuziehen ist?**

Gemessen an öffentlichen Referenzindizes von Cboe:

- **PUT** – Cboe S&P 500 PutWrite Index (systematisch verkaufte SPX-Puts, mit T-Bills besichert)
- **BXM** – Cboe S&P 500 BuyWrite Index (S&P 500 gehalten, systematisch verkaufte SPX-Calls)

**Was H20 ausdrücklich nicht leistet:**

- **Keine Nachbildung von UIQ-Strategien oder Axels Trades.** PUT und BXM sind regelgebundene Indexstrategien auf den Gesamtindex (monatlicher Roll, eigene Strike-Regeln). UIQ-Strategien wie `csp_wheel`, `atmna` oder `cc` arbeiten mit Einzeltiteln, anderen Strikes und Laufzeiten, Ereignisrisiken und Übernahmen. Ein Ergebnis für PUT/BXM ist **keine** Aussage über diese Strategien.
- **Keine Long Calls.** Sie haben eine andere Risikostruktur und bräuchten Optionshistorien, die PUT/BXM nicht abbilden.
- **Keine Handelsregel und keine Allokationsoptimierung.** Es wird nicht nach Regimen umgeschichtet. Ein positives Ergebnis beschreibt bedingte Eigenschaften der Indizes, keine umsetzbare Strategie.
- **Keine Kalibrierung:** Schwellen und Regeln von `classify_regime_v2()` bleiben unverändert (Abschnitt 2).
- **Klarstellung:** Ein Nachweis von Regimeabhängigkeit (Ebene 1) ist **kein** Nachweis einer profitablen regimeabhängigen Optionsstrategie. Nur das Kriterium in Abschnitt 3.3 kann als „positives Ergebnis“ gelten.

## 2. Regimezuordnung (vorab festgelegt, unverändert)

- Funktion `classify_regime_v2(vix, vix3m, gex)` wie in `compare_approaches_final_v2.py` (Stand `main` `2e060b0`): Verhältnis q = VIX3M/VIX; q < 0,98 → STRESS_UNSTABLE; 0,98 ≤ q < 1,05 → POST_PANIC_REVERSION; sonst BULL_FRAGILE bei VIX > 25, andernfalls BULL_QUIET; ist GEX < 0, wird BULL_* zu STRESS_UNSTABLE. Fehlt VIX oder VIX3M → NEUTRAL.
- **Primärdefinition (Temporal Integrity):** Regime von Tag t = `classify_regime_v2(VIX_t, VIX3M_t, GEX_(t−1))`, d. h. VIX- und VIX3M-Schlusskurs von Tag t (Cboe) und **GEX des vorangehenden Handelstags**. Begründung: Wann SqueezeMetrics den GEX-Wert für Tag t veröffentlicht, ist nicht belegt; solange nicht nachgewiesen ist, dass er vor Beginn des Handelstags t+1 verfügbar war, gilt die verzögerte Variante.
- **Timing:** Das Regime von Tag t gilt für die Renditen von Tag t+1.
- Eine Umstellung auf GEX_t als Primärdefinition ist nur **vor dem Freeze** und nur mit belegtem Veröffentlichungszeitpunkt zulässig; GEX_t bleibt sonst Sensitivität (Abschnitt 5).
- NEUTRAL-Tage werden ausgeschlossen und ihre Anzahl berichtet.
- **Herkunft der Schwellen:** 0,98 / 1,05 / 25 stammen nicht aus dem Optimierungsraster `optimize_classify_regime.py` (Bestwert dort 0,94 / 1,02 / 25). Ob sie in UIQ ursprünglich an Daten kalibriert wurden, die sich mit dem Evaluationsfenster überschneiden, ist ungeklärt (Übergabe 30.11.2026). Die Auswertung ist deshalb eine **Evaluation**, keine unabhängige Out-of-Sample-Validierung.
- **Unabhängigkeit von Runde 2:** H20 verwendet keine Track-Record-Daten, keine Signale und keine Inhalte aus `uiq-archive`. Das Evaluationsfenster endet vor dem Stichprobenbeginn von Runde 2 (Abschnitt 4).

## 3. Hypothesen, Prüfebenen und Erfolgskriterium

**Vergleichspaare** (X gegen Y), jeweils mit einfachen Tagesrenditen:

| Paar | X | Y |
|---|---|---|
| **H20a** PutWrite gegenüber Buy & Hold | PUT | SPX Total Return |
| **H20b** BuyWrite gegenüber Buy & Hold | BXM | SPX Total Return |
| **H20c-PUT** PutWrite gegenüber Cash | PUT | T-Bill (Tagesrate) |
| **H20c-BXM** BuyWrite gegenüber Cash | BXM | T-Bill (Tagesrate) |

Zulässige Regime nach Abschnitt 6 (mindestens 250 Handelstage); R_(t−1) = Regime des Vortags.

### 3.1 Ebene 1 – Regimeabhängigkeit (Interaktionstest)

Je Paar: d_t = r_X,t − r_Y,t, Modell d_t = Σ_R β_R · 1{R_(t−1) = R} + e_t, Newey-West-Standardfehler (Lag 10, endgültig beim Freeze). **Test:** Wald-Test H0: alle β_R gleich.

- 4 Tests (je Paar einer), Holm-Korrektur innerhalb von Ebene 1, α = 0,05.
- **Aussage:** Ablehnung bedeutet nur „die Renditedifferenz unterscheidet sich zwischen den Regimen“. Sie sagt **nichts** darüber, ob X in irgendeinem Regime besser ist als Y.

### 3.2 Ebene 2 – Geplante Vergleiche innerhalb der Regime (risikoadjustiert, primär für die Erfolgsentscheidung)

**Entscheidung vor dem Freeze (Review-Punkt aus H20.0):** Das Erfolgskriterium ist **risikoadjustiert**. Primärgröße je Paar und zulässigem Regime R:

ΔS_R = SR_X,R − SR_Y,R

mit SR = annualisierter Sharpe-Quotient der Überschussrendite über T-Bill auf den Tagen mit R_(t−1) = R. Für die Cash-Paare (Y = T-Bill, SR_Y ≡ 0) reduziert sich ΔS_R auf SR_X,R.

- **Inferenz:** stationärer Block-Bootstrap (Politis/Romano) über die gesamte Tagesreihe der Tupel (r_X, r_Y, r_f, Regime), sodass Regimezuordnung und Abhängigkeit erhalten bleiben; mittlere Blocklänge 20 Handelstage (Vorschlag, beim Freeze festzulegen), 10.000 Replikationen, fester Seed.
- **Test je Vergleich:** einseitig, H0: ΔS_R ≤ 0, Bootstrap-p-Wert.
- **Zahl der geplanten Vergleiche:** 4 Paare × Anzahl zulässiger Regime (höchstens 4) = höchstens 16; die genaue Zahl steht nach Abschnitt 6 vor dem Freeze fest.
- **Mehrfachtestregel Ebene 2:** Holm über **alle** geplanten Vergleiche von Ebene 2, α = 0,05; eigene Familie, getrennt von Ebene 1.
- Mittelwertdifferenzen (β_R mit HAC-Fehlern) werden je Vergleich mitberichtet, gehen aber nicht in die Erfolgsentscheidung ein.

### 3.3 Wirtschaftlich relevanter Vorteil („positives Ergebnis“)

Ein Vergleich (Paar, Regime) gilt nur dann als **positives Ergebnis**, wenn **alle** Bedingungen erfüllt sind:

1. **Statistisch:** Der Holm-korrigierte Test aus 3.2 lehnt H0: ΔS_R ≤ 0 ab.
2. **Wirtschaftliche Mindestgröße:** Punktschätzer ΔS_R ≥ 0,20 (annualisiert; Vorschlag, beim Freeze festzulegen, vor jeder Renditeeinsicht).
3. **Kostenabschlag:** Die Bedingungen 1 und 2 halten auch, wenn von r_X ein pauschaler Abschlag von 1,0 Prozentpunkt p. a. (gleichmäßig je Handelstag) für Umsetzungskosten abgezogen wird (Vorschlag, beim Freeze festzulegen). PUT und BXM enthalten keine Transaktionskosten.
4. **Kein offensichtlicher Tausch von Rendite gegen Extremrisiko:** Das 1-%-Quantil der Tagesrendite von X im Regime R ist nicht schlechter als das von Y (Punktschätzer). Für die Cash-Paare entfällt diese Bedingung; stattdessen wird das 1-%-Quantil berichtet.
5. **Robustheit:** Das Vorzeichen von ΔS_R bleibt in der Sensitivität „Regime ohne GEX-Regel“ (Abschnitt 5) erhalten (nur Vorzeichen, keine erneute Signifikanzprüfung).

**H20 insgesamt gilt als positiv**, wenn für mindestens einen Vergleich alle fünf Bedingungen erfüllt sind. Das Ergebnis von Ebene 1 wird mitberichtet, ist aber keine Bedingung: Ein Vorteil in einem Regime kann auch ohne signifikante Regimeabhängigkeit bestehen; dann ist er jedoch ausdrücklich **nicht** als regimespezifisch zu bezeichnen. Nur wenn zusätzlich Ebene 1 für dasselbe Paar ablehnt, darf von einem **regimeabhängigen** Vorteil gesprochen werden.

**Ergebnisformulierungen:**

- Alle Bedingungen erfüllt und Ebene 1 ablehnend: „regimeabhängiger, wirtschaftlich relevanter Vorteil von X gegenüber Y im Regime R (Indexebene, vor Umsetzung)“.
- Alle Bedingungen erfüllt, Ebene 1 nicht ablehnend: „Vorteil von X gegenüber Y im Regime R; Regimespezifität nicht nachgewiesen“.
- Sonst: „kein belastbarer Nachweis eines wirtschaftlich relevanten Vorteils“ (ausdrücklich nicht „widerlegt“).

## 4. Daten, Zeitfenster und Grenzen der Evidenz

**Evaluationsfenster (Vorschlag, beim Freeze festzulegen):** 03.05.2011 (erster Handelstag mit GEX des Vortags; erster GEX-Wert in `data/DIX.csv` am 02.05.2011) bis **06.11.2026** (letzter Handelstag vor dem Stichprobenbeginn von Runde 2 am 09.11.2026). Das Fenster wird vor jeder Sichtung von Renditen nach Regimen festgelegt und nicht verschoben.

**Datenquellen (Freeze-Voraussetzung, unverändert streng):**

| Reihe | Quelle | Stand im Repo | Vor dem Freeze zu klären |
|---|---|---|---|
| PUT | Cboe, Tagesschluss | `data/PUT_History.csv` (täglich erst ab 2007, davor vereinzelte Punkte; keine Herkunftsdatei) | Abrufweg (Cboe-Schema `daily_prices/PUT_History.csv`, aus der Session nicht erreichbar), Nutzungsbedingungen, Revisionen, neuer Snapshot |
| BXM | Cboe, Tagesschluss | `data/BXM_History.csv` (täglich ab 22.03.2002; keine Herkunftsdatei) | wie PUT |
| SPX Total Return | z. B. S&P 500 Total Return Index | nicht vorhanden | Quelle und Indexidentität; muss zur Berechnungsbasis von PUT/BXM passen |
| T-Bill | FRED DTB3 (Konstruktion wie H6 Abschnitt 3) | — | Übernahme der H6-Regeln |
| VIX, VIX3M | Cboe | `data/VIX_History.csv`, `data/VIX3M_History.csv` (VIX3M ab 18.09.2009) | neuer Snapshot mit Herkunft |
| GEX | SqueezeMetrics `DIX.csv` | `data/DIX.csv` (ab 02.05.2011) | Nutzungsbedingungen; Veröffentlichungszeitpunkt (bestimmt, ob GEX_t statt GEX_(t−1) zulässig wäre) |

- Je Quelle vor dem Freeze: Abrufdatum, SHA-256, `PROVENIENZ.md` unter `data/raw/<quelle>/<datum>/`.
- **Indexmethodik vor dem Freeze aus den Cboe-Methodikdokumenten belegen:** ob BXM Dividenden enthält und wie die T-Bill-Verzinsung im PUT berechnet wird. Davon hängt die faire Vergleichsreihe (Total Return statt Preisindex) ab.
- **Nicht verwenden:** `data/market_data.csv` und alle daraus abgeleiteten Dateien. `prepare_data.py` füllt mit `ffill().bfill()`; VIX3M (ab 18.09.2009) und DIX/GEX (ab 02.05.2011) stehen dort mit rückwärts aufgefüllten Werten bis 1990 (Befund 01.12.2026, zu K10).
- **Kosten:** PUT und BXM enthalten keine Transaktionskosten; deshalb der Kostenabschlag in 3.3. Aussagen über die Umsetzbarkeit einzelner Trades bleiben ausgeschlossen.
- **Stressphasen** (z. B. 2020, 2022): rein deskriptiv, kein Entscheidungskriterium.
- **Kapitalbasis:** PUT ist voll besichert (Kapital = Nominal), BXM und SPX-TR sind voll investiert, Cash ist die T-Bill-Reihe. Alle Reihen stehen damit auf derselben Kapitalbasis ohne Hebel; Abweichungen aus der Indexmethodik werden vor dem Freeze dokumentiert.

## 5. Sekundäre und deskriptive Auswertungen (ändern die Entscheidung nicht)

Vorab festgelegt, je Regime und für PUT, BXM, SPX-TR und T-Bill:

- Anzahl Tage und Regime-Episoden; mittlere Episodenlänge
- annualisierte Rendite und Volatilität; Sharpe- und Sortino-Quotient je Regime mit Bootstrap-Intervallen (Verfahren wie 3.2)
- Mittelwertdifferenzen β_R je Paar mit HAC-Fehlern (aus 3.1)
- Verteilung der Tagesrenditen (Quantile 1 %, 5 %, 50 %, 95 %, 99 %), Anteil positiver Tage
- maximaler Drawdown der aneinandergehängten Regimetage (ausdrücklich als Hilfsgröße gekennzeichnet, da Episoden zerschnitten werden)
- Sensitivitäten: GEX_t statt GEX_(t−1); Regime ohne GEX-Regel (nur VIX3M/VIX und VIX; zugleich Robustheitsbedingung 5 in 3.3); Fenster ab 2009-09-18 nur mit VIX3M/VIX-Regel (GEX fehlt dort); Kostenabschlag 0 / 0,5 / 2,0 Prozentpunkte p. a.

## 6. Zulässigkeit einzelner Regime (vor dem Freeze anwendbar ohne Renditeeinsicht)

**Keine nachträgliche Auswahl:** Jedes Regime, das die 250-Tage-Regel erfüllt, wird in Ebene 1 und Ebene 2 mit allen vier Paaren ausgewertet und berichtet, unabhängig vom Ergebnis. Es werden keine Regime, Paare, Kennzahlen, Fenster oder Schwellen nach Sichtung von Renditen ausgewählt, zusammengelegt oder weggelassen. Ebene-2-Kennzahl ist ausschließlich ΔS_R; alle anderen Kennzahlen sind deskriptiv.

- Ein Regime geht nur in Ebene 1 und Ebene 2 ein, wenn es im Evaluationsfenster mindestens **250 Handelstage** umfasst. Kleinere Regime werden nur deskriptiv berichtet.
- Die Regimehäufigkeiten dürfen vor dem Freeze berechnet werden, weil sie nur aus VIX, VIX3M und GEX entstehen und keine Renditen von PUT, BXM, SPX-TR oder T-Bill enthalten. Ihre Berechnung wird mit Datum im Laufprotokoll vermerkt. Damit steht auch die genaue Zahl der Vergleiche von Ebene 2 vor dem Freeze fest.

## 7. Mehrfachtest-, n_trials- und DSR-Regel

**Zwei verschiedene Korrekturfragen, nicht austauschbar:**

1. **Holm-Korrektur innerhalb von H20** kontrolliert die familienweise Fehlerrate der konfirmatorischen Tests: Ebene 1 (4 Tests) und Ebene 2 (höchstens 16 Vergleiche) als zwei getrennte Familien, je α = 0,05.
2. **n_trials für den Deflated Sharpe Ratio (DSR)** erfasst den Selektionskontext über alle in `regime-test` geprüften Kandidaten hinweg. Er dient der Einordnung berichteter Sharpe-Quotienten, nicht der Testentscheidung in H20.

**n_trials-Stand:**

| Stand | Wert | Beleg |
|---|---|---|
| vor H20 | 42 | `docs/preregistration/H4_makro_achse.md`, Z. 82 (5 + 16 + 16 + 5 = 42, konservative Obergrenze) |
| H20 Ebene 1 | + 4 | Abschnitt 3.1 |
| H20 Ebene 2 | + höchstens 16 (genaue Zahl nach Abschnitt 6) | Abschnitt 3.2 |
| **nach H20** | **mindestens 46, höchstens 62** | |

**Abgrenzung H18/H19:** Beide sind geparkte Entwürfe und im Stand 42 nicht enthalten.

| Entwurf | eigene Angabe | zählt ab |
|---|---|---|
| H18 Vol-Skalierung | 1 Kandidat (`H18_vol_skalierung_ENTWURF.md`, Abschnitt 8, Z. 76) | ihrem Freeze |
| H19 Kursregime-Benchmark | 1 Kandidat (`H19_financial_dynamics_benchmark_ENTWURF.md`, Abschnitt 8, Branch `h19-financial-dynamics-entwurf`) | ihrem Freeze |

Werden H18 und H19 vor H20 eingefroren, beträgt der Stand nach H20 mindestens 48 und höchstens 64. Maßgeblich ist der zum Freeze-Zeitpunkt von H20 tatsächlich eingefrorene Bestand; er wird im Freeze-Commit mit Belegstellen dokumentiert. Hinweis: Der H19-Entwurf nennt als Quelle für den Stand 42 `docs/literatur/README.md`; richtig ist `H4_makro_achse.md`, Z. 82 (Korrektur beim Review von H19).
- Varianten (andere Indizes wie PUTY/BXMD, andere Fenster, andere Regimeschwellen, Monats- statt Tagesrenditen, andere Schwellen in 3.3) sind **keine** freien Alternativen, sondern nur als neue, separat nummerierte Hypothesen zulässig.

## 8. Was aus einem Ergebnis folgen darf

- **„Positives Ergebnis“ im Sinne von SUITE №79 ist ausschließlich das Kriterium in Abschnitt 3.3.** Ein signifikanter Ebene-1-Test allein ist kein positives Ergebnis.
- **Positives Ergebnis:** begründet nur, ein Konzept für eine „Options Decision Engine“ zu entwerfen – ausschließlich im separaten Options-Modul, ausschließlich EIC, ohne Orderempfehlung und ohne automatische Ausführung. Es begründet keine Aussage über einzelne UIQ-Strategien und keine Public-Ausgabe. Jede darauf aufbauende Logik braucht eine eigene Präregistrierung.
- **Kein positives Ergebnis:** keine regimebasierte Strategieauswahl zwischen Optionsschreiben, Aktienhaltung und Cash auf dieser Grundlage.
- In beiden Fällen bleibt Runde 2 unberührt.

## 9. Abbruchkriterien

- PUT, BXM, SPX-TR, T-Bill, VIX, VIX3M oder GEX nicht mit dokumentierter Herkunft und geklärten Nutzungsbedingungen beschaffbar → kein Freeze.
- Indexmethodik von PUT/BXM nicht belegbar (Dividenden, Verzinsung) → kein Freeze.
- Weniger als zwei Regime erfüllen die 250-Tage-Regel → H20 nur deskriptiv, keine konfirmatorischen Tests.
- Runde 2 nicht abgeschlossen und ausgewertet → kein Freeze.

## 10. Abgrenzung

- **Runde 2:** keine gemeinsamen Daten, kein Einfluss auf Stichprobe, Hypothesen oder Auswertung.
- **Phase 4:** H20 ist keine Prognosefrage zur Volatilität und setzt den Phase-4-VIX-Benchmark nicht voraus.
- **H18** (Vol-Skalierung) und **H19** (Kursregime-Benchmark): andere Fragestellungen; keine gemeinsamen Tests.
- **SUITE.md-Backlog №79** „UIQ Options Decision Engine – Evidenzprüfung“: H20 ist dessen einzige vorgesehene Evidenzgrundlage.

## 11. Freeze- und Freigabe-Checkliste

- [ ] Runde 2 abgeschlossen und ausgewertet
- [ ] Datenquellen nach Abschnitt 4 belegt; Snapshots + SHA-256 + `PROVENIENZ.md`
- [ ] Indexmethodik PUT/BXM belegt; SPX-TR-Vergleichsreihe festgelegt
- [ ] GEX-Veröffentlichungszeitpunkt geprüft; Primärdefinition GEX_(t−1) bestätigt oder belegt geändert
- [ ] Evaluationsfenster festgelegt
- [ ] Regimehäufigkeiten berechnet (Abschnitt 6), zulässige Regime und Zahl der Ebene-2-Vergleiche festgelegt
- [ ] Newey-West-Lag, Bootstrap-Blocklänge, Replikationen und Seed festgelegt
- [ ] Schwellen in 3.3 (Mindestgröße ΔS_R, Kostenabschlag) festgelegt
- [ ] n_trials-Stand inkl. H18/H19 aktualisiert
- [ ] Externes Review (ChatGPT)
- [ ] Status auf „eingefroren“ gesetzt, Commit **vor** jeder Auswertung

## Quellen

- Cboe Factsheet PUT Index (Stand 30.09.2025): Tagesschlusswerte ab 03.01.2007; Beschreibung als SPX-Short-Puts über T-Bills, https://cdn.cboe.com/resources/indices/factsheet/CboeGlobalIndices_PUT-Index.pdf (abgerufen 01.12.2026)
- Cboe Index Dashboard PUT: Portfolio aus ein- und dreimonatigen T-Bills und einer Short-Position in at-the-money SPX-Puts, https://www.cboe.com/us/indices/dashboard/PUT (via Suche, 01.12.2026)
- Repo-Befunde: `compare_approaches_final_v2.py` (Z. 29–41), `prepare_data.py` (Z. 185), `data/DIX.csv`, `data/VIX3M_History.csv`, `data/PUT_History.csv`, `data/BXM_History.csv` (Stand `2e060b0`)

## Literatur (Suchhinweise, vor dem Freeze gegen die Originale prüfen)

- Newey, W. K. & West, K. D. (1987). Heteroskedasticity and autocorrelation consistent covariance matrix.
- Politis, D. N. & Romano, J. P. (1994). The Stationary Bootstrap.
- Holm, S. (1979). A Simple Sequentially Rejective Multiple Test Procedure.
- Bailey, D. H. & López de Prado, M. (2014). The Deflated Sharpe Ratio.
- Methodikdokumente von Cboe zu PUT und BXM (Indexberechnung, Roll, Dividenden, Verzinsung).
