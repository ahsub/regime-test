# Präregistrierung H20 – Regimeabhängigkeit systematischer Optionsschreibe-Strategien (Cboe PutWrite / BuyWrite)

**Status: ENTWURF · GEPARKT · Rev. H20.7** · 01.12.2026 · **nicht eingefroren · nicht freigegeben**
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
- H20.7 (01.12.2026, siebtes Review ChatGPT vom 01.12.2026): (1) Tagesverzinsung der T-Bill-Rate auf **einfache Abgrenzung** festgelegt, passend zur einfach annualisierten Investment Yield; die zuvor aus H6 übernommene Potenzform ist nur noch Sensitivität. Befund: Der H6-Entwurf (Branch `h5-saisonalitaet-entwurf`, Abschnitt 3) verwendet dieselbe Potenzform; Korrektur dort beim H6-Review, H6 hier unverändert (§2). (2) Gültigkeitsbedingung für Standardabweichungen getrennt nach Nicht-Cash- und Cash-Paaren und symmetrisch für T̂ und T*_b formuliert (§3.2.1 Nr. 8). H20.6 bleibt über Commit `5cf9f44` erhalten.
- H20.6 (01.12.2026, sechstes Review ChatGPT vom 01.12.2026): (1) Indexstände und T-Bill-Rate getrennt; eigene, aus H6 übernommene Konstruktion der täglichen risikofreien Rendite mit Zinsabgrenzungsregel (§2); (2) Mindestzahl paarweise vollständiger Beobachtungen je Paar und Regime für T̂ und T*_b (§3.2.1 Nr. 8); (3) Abbruchregel auf die verwendeten Renditereihen bezogen, Rohdatenlücken zusätzlich dokumentiert, Ausweis nach Regime und Paar (§§2, 9). Keine konzeptionelle Erweiterung. H20.5 bleibt über Commit `342ec01` erhalten.
- H20.5 (01.12.2026, fünftes Review ChatGPT vom 01.12.2026): (1) NYSE-Handelskalender unabhängig von der Datenvollständigkeit definiert; fehlende Renditewerte als fehlend markiert, ohne Auffüllen und ohne Kalenderverkürzung; Behandlung in Regression und Bootstrap festgelegt; Dokumentations- und Abbruchregel für Lücken (§§2, 3.1, 3.2.1, 9); (2) DSR-Formulierung bei m < 2 von der deskriptiven Berichterstattung abgegrenzt (§7). H20.4 bleibt über Commit `46628e0` erhalten.
- H20.4 (01.12.2026, viertes Review ChatGPT vom 01.12.2026): (1) Regime-Datenbeginn und erster auswertbarer Renditetag getrennt (Abschnitt 4); (2) Handelskalender, „Vortag“ und fehlende Eingaben definiert – fehlendes GEX des Vortags ergibt NEUTRAL statt stiller Klassifikation ohne GEX-Regel (Abschnitt 2); (3) Rolle der NEUTRAL-Tage in §2 mit §§3.1/3.2.1 in Einklang gebracht; (4) Ebene-1-Tests ausdrücklich nur bei m ≥ 2 (§§3.1, 7); (5) DSR-Zählkonvention präzisiert (Abschnitt 7). H20.3 bleibt über Commit `10406f8` erhalten.
- H20.3 (01.12.2026, drittes Review ChatGPT vom 01.12.2026): (1) NEUTRAL-Tage und nicht zulässige Regime bleiben in der chronologischen Tagesreihe – im Bootstrap (3.2.1) und in der HAC-Regression von Ebene 1 (3.1) –, sie gehen nur nicht in die Teststatistiken ein; (2) H19 nicht im DSR-Zähler, solange keine Sharpe-Auswahlkomponente präregistriert ist; Hypothesenfamilie und DSR-Zähler getrennt aufgeführt (Abschnitt 7); (3) Bedeutung von ΔS_R · σ_X,R präzisiert (3.3). H20.2 bleibt über Commit `b1acc30` erhalten.
- H20.2 (01.12.2026, zweites Review ChatGPT vom 01.12.2026): (A) DSR-Zählung neu gefasst – Holm-Tests, Vergleichspaare und DSR-Kandidaten getrennt definiert; Untergrenze konsistent mit Abschnitt 9; naive Preis-Regime-Baseline abgegrenzt (Abschnitt 7); (B) Bootstrap-Test unter H0 vollständig und reproduzierbar spezifiziert (Abschnitt 3.2.1); (C) Begründung der Mindestgröße ΔS_R ≥ 0,20 und monetäres Äquivalent (Abschnitt 3.3). H20.1 bleibt über Commit `7c5c042` erhalten.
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
- **Handelskalender (exogen):** Handelstage sind die **NYSE-Handelstage laut einem von den Datenreihen unabhängigen Kalender**: Vorschlag `pandas_market_calendars`, Kalender „XNYS“, mit beim Freeze festgehaltener Bibliotheksversion; vor dem Freeze stichprobenartig gegen die NYSE-Feiertagsübersicht der betroffenen Jahre geprüft (Abweichungen dokumentiert). Ob für einen Tag Indexwerte vorliegen, ändert den Kalender **nicht**.
- **„Vortag“** (t−1, t+1) bezieht sich ausschließlich auf diesen Kalender, nicht auf die Zeilen einzelner Quelldateien oder den vorhergehenden verfügbaren Datensatz. GEX_(t−1) ist der GEX-Wert des vorhergehenden NYSE-Handelstags; liegt für genau diesen Tag kein Wert vor, gilt die NEUTRAL-Regel (nächster Punkt). Zeilen von Quelldateien an Nicht-Handelstagen (in `VIX_History.csv` im Fenster 32 Tage, z. B. 30.05.2022) werden verworfen.
- **Fehlende Renditewerte (nur Indexstände PUT, BXM, SPX-TR):** Die Tagesrendite r_t = P_t / P_(t−1) − 1 einer Indexreihe an Tag t setzt deren Stände an t und am vorhergehenden NYSE-Handelstag voraus. Fehlt einer davon, ist die Rendite dieser Reihe an Tag t **fehlend** (und wegen des fehlenden Niveaus ggf. auch an t+1). Fehlende Werte werden weder aufgefüllt (kein ffill/bfill, keine Interpolation) noch durch Weglassen des Kalendertags überbrückt; Renditen werden nie über mehr als einen Handelstag zusammengefasst. Der Tag bleibt mit seinem Regime-Label in der Zeitreihe.
- **Risikofreie Tagesrendite r_f (T-Bill, eigene Regel, nicht die Indexstand-Regel):** FRED DTB3 ist ein annualisierter 3-Monats-T-Bill-Satz in Prozent auf **Diskontbasis**, kein Indexstand. Konstruktion wie im H6-Entwurf (Branch `h5-saisonalitaet-entwurf`, Abschnitt 3), hier verbindlich übernommen:
  - d_t = DTB3_t / 100; Umrechnung in die Anlagerendite (91 Tage): i_t = 365 · d_t / (360 − 91 · d_t).
  - Zuordnung zum Renditeintervall (**einfache Abgrenzung**): r_f,t = i_(t−1) · Δ_t / 365, Δ_t = Kalendertage zwischen dem vorhergehenden NYSE-Handelstag und t. Der Satz des vorhergehenden NYSE-Handelstags gilt über die gesamte Haltedauer einschließlich Wochenenden und Feiertagen. Begründung: i ist eine **einfach** annualisierte Rendite auf Basis von 365 Tagen (Coupon Equivalent / Investment Yield); eine lineare Abgrenzung verwendet damit dieselbe Konvention wie die Umrechnung. Die Potenzform (1 + i_(t−1))^(Δ_t/365) − 1 würde i als effektive Jahresrendite behandeln und ist nur Sensitivität (Abschnitt 5).
  - Abweichung vom H6-Entwurf: H6 (Branch `h5-saisonalitaet-entwurf`, Abschnitt 3) verwendet die Potenzform. H20 übernimmt sie bewusst nicht; die Frage wird beim Review von H6 geklärt. H20 ist in dieser Regel eigenständig und hängt nicht vom H6-Entwurf ab.
  - **Zinsabgrenzungsregel bei fehlendem DTB3-Wert** an einem NYSE-Handelstag (typisch: Anleihemarkt-Feiertag bei geöffneter Börse): Es gilt der zuletzt veröffentlichte DTB3-Wert. Begründung: Der Zins läuft auch an Tagen ohne Veröffentlichung weiter; eine Rendite von null wäre falsch, ein Weglassen würde die Zeitachse verkürzen. Dies ist die **einzige** zulässige Fortschreibung in H20; sie ist auf höchstens 5 aufeinanderfolgende NYSE-Handelstage begrenzt. Liegt länger kein Wert vor, ist r_f für die folgenden Tage **fehlend**. Anzahl und Lage fortgeschriebener Tage werden berichtet.
  - r_f geht in **alle** Vergleichspaare ein (Überschussrenditen für SR_X,R und SR_Y,R), nicht nur in die Cash-Paare.
- **Dokumentation vor dem Freeze (nur Vorhandensein geprüft, keine Renditewerte gesichtet), im Laufprotokoll:**
  - Rohdatenlücken: fehlende Indexstände je Reihe und fehlende DTB3-Werte, jeweils Anzahl und Lage;
  - abgeleitete Lücken: fehlende Tagesrenditen je Reihe (eine fehlende Indexbeobachtung macht in der Regel zwei Tagesrenditen unbrauchbar) und fortgeschriebene bzw. fehlende r_f-Tage;
  - je Paar und Regime: Zahl der Regimetage und Zahl der paarweise vollständigen Beobachtungen (r_X, r_Y, r_f), ohne deren Werte.
  Abbruchregel in Abschnitt 9.
- **Fehlende Eingaben:** Fehlt für einen Handelstag t VIX_t, VIX3M_t **oder** GEX_(t−1), ist das Regime von Tag t **NEUTRAL**. `classify_regime_v2()` selbst würde bei fehlendem GEX nur die GEX-Regel weglassen; diese stille Klassifikation ohne GEX-Regel ist in H20 ausgeschlossen. Es wird nichts aufgefüllt (kein ffill/bfill) und kein Tag verschoben. Die Anzahl solcher Tage wird berichtet.
- Eine Umstellung auf GEX_t als Primärdefinition ist nur **vor dem Freeze** und nur mit belegtem Veröffentlichungszeitpunkt zulässig; GEX_t bleibt sonst Sensitivität (Abschnitt 5).
- **Rolle der NEUTRAL-Tage (und der Tage nicht zulässiger Regime):** Sie sind **keine Zielregime-Beobachtungen**, und ihre Koeffizienten sind **nicht Teil der Wald-Restriktion**. Sie bleiben aber **Bestandteil der Schätz- und Resampling-Basis**: In Ebene 1 gehen sie mit eigenem Dummy in die Regression ein und beeinflussen damit die HAC-Kovarianz und den Wald-Test; im Bootstrap sind sie Teil der Resampling-Reihe und prägen die zeitliche Struktur der Resamples, gehen aber nicht in die Sharpe-Berechnung des untersuchten Regimes ein. Ihre Anzahl wird berichtet.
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

Je Paar: d_t = r_X,t − r_Y,t über **alle** Handelstage des Evaluationsfensters in chronologischer Reihenfolge, Modell d_t = Σ_R β_R · 1{R_(t−1) = R} + e_t mit je einem Dummy für **jedes** vorkommende Regime einschließlich NEUTRAL und nicht zulässiger Regime (Abschnitt 6), ohne Konstante; Newey-West-Standardfehler (Lag 10, endgültig beim Freeze). **Fehlende d_t** (Abschnitt 2) gehen nicht in die Schätzgleichungen ein; im HAC-Schätzer wird ihr Beitrag zur Score-Reihe auf null gesetzt, **ohne die Zeitachse zu verkürzen**: Lags werden in NYSE-Handelstagen gezählt, nicht in verfügbaren Beobachtungen. **Test:** Wald-Test H0: alle β_R der **zulässigen** Regime gleich; die Koeffizienten von NEUTRAL und nicht zulässigen Regimen sind Störparameter und nicht Teil der Restriktion. So bleibt die Zeitreihe für den HAC-Schätzer lückenlos.

- **Nur bei m ≥ 2 zulässigen Regimen** (Abschnitt 6): 4 Tests (je Paar einer, Wald-Statistik mit m − 1 Freiheitsgraden), Holm-Korrektur innerhalb von Ebene 1, α = 0,05.
- **Bei m < 2** gibt es keine Gleichheitsrestriktion zwischen zulässigen Regimen: keine Ebene-1-Tests, keine Ebene-2-Tests, nur deskriptive Ergebnisse (Abschnitt 9).
- **Aussage:** Ablehnung bedeutet nur „die Renditedifferenz unterscheidet sich zwischen den Regimen“. Sie sagt **nichts** darüber, ob X in irgendeinem Regime besser ist als Y.

### 3.2 Ebene 2 – Geplante Vergleiche innerhalb der Regime (risikoadjustiert, primär für die Erfolgsentscheidung)

**Entscheidung vor dem Freeze (Review-Punkt aus H20.0):** Das Erfolgskriterium ist **risikoadjustiert**. Primärgröße je Paar und zulässigem Regime R:

ΔS_R = SR_X,R − SR_Y,R

mit SR = annualisierter Sharpe-Quotient der Überschussrendite über T-Bill auf den Tagen mit R_(t−1) = R. Für die Cash-Paare (Y = T-Bill, SR_Y ≡ 0) reduziert sich ΔS_R auf SR_X,R.

- **Inferenz:** stationärer Block-Bootstrap (Politis/Romano), nicht studentisiert, zentriert unter H0; vollständige Konstruktion in 3.2.1.
- **Test je Vergleich:** einseitig, H0: ΔS_R ≤ 0, Bootstrap-p-Wert nach 3.2.1.
- **Zahl der geplanten Vergleiche:** 4 Paare × Anzahl zulässiger Regime (höchstens 4) = höchstens 16; die genaue Zahl steht nach Abschnitt 6 vor dem Freeze fest.
- **Mehrfachtestregel Ebene 2:** Holm über **alle** geplanten Vergleiche von Ebene 2, α = 0,05; eigene Familie, getrennt von Ebene 1.
- Mittelwertdifferenzen (β_R mit HAC-Fehlern) werden je Vergleich mitberichtet, gehen aber nicht in die Erfolgsentscheidung ein.

#### 3.2.1 Bootstrap-Test unter H0 (verbindliche Konstruktion)

Ziel: Zwei unabhängige Implementierungen liefern bei gleichen Daten, gleichem Seed und gleicher Software-Bibliothek denselben p-Wert.

1. **Datenbasis:** die **vollständige chronologische** NYSE-Handelstagsreihe (exogener Kalender, Abschnitt 2), auch Tage mit fehlenden Renditewerten, des Evaluationsfensters, t = 1 … T, als Tupel z_t = (r_PUT,t, r_BXM,t, r_SPXTR,t, r_f,t, R_(t−1)), **einschließlich NEUTRAL-Tagen und Tagen nicht zulässiger Regime**. Kein Tag wird vor dem Resampling entfernt; das Regime-Label reist mit dem Tupel. Erst bei der Berechnung der Statistik (Schritte 2 und 5) werden nur die Tage des jeweils untersuchten Regimes R verwendet. Alle vier Paare und alle Regime werden **aus denselben Resamples** berechnet (gemeinsame Indexziehung).
2. **Statistik:** Für Paar (X, Y) und Regime R sei e_X,t = r_X,t − r_f,t (beim Kostenlauf r_X,t abzüglich Abschlag, Abschnitt 3.3 Nr. 3). SR_X,R = √252 · mean(e_X | R) / sd(e_X | R) mit Stichproben-Standardabweichung (Nenner n − 1); analog SR_Y,R, für Y = T-Bill gilt SR_Y,R ≡ 0. T̂ = ΔŜ_R = SR_X,R − SR_Y,R aus den Originaldaten.
3. **Resampling:** stationärer Bootstrap mit zirkulärer Fortsetzung (Index T+1 ≙ 1). Startindex gleichverteilt auf {1 … T}; nach jedem gezogenen Tag mit Wahrscheinlichkeit p = 1/L ein neuer gleichverteilter Startindex, sonst der Folgetag; L = 20 Handelstage (mittlere Blocklänge). Jede Replikation hat Länge T.
4. **Replikationen und Zufallszahlen:** B = 10.000; Generator `numpy.random.Generator(PCG64)` mit Seed 20261201; Reihenfolge der Ziehungen: Replikation 1 … B, innerhalb einer Replikation erst Startindex, dann je Schritt ein gleichverteilter Wert in [0, 1) für die Neustart-Entscheidung und bei Neustart ein Startindex. Die Bibliotheksversion wird im Freeze-Commit festgehalten.
5. **Bootstrap-Statistik:** Für jede Replikation b wird T*_b wie in Schritt 2 auf den Tagen mit Regime R in der Replikation berechnet (das Regime reist mit dem Tupel).
6. **Zentrierung unter H0 (Verschiebungsmethode):** Die Nullverteilung ist T*_b − T̂ (Bootstrap-Verteilung um den Stichprobenwert auf den Rand der Nullhypothese ΔS_R = 0 verschoben).
7. **Einseitiger p-Wert:** p = (1 + #{b : T*_b − T̂ ≥ T̂}) / (1 + B_gültig).
7a. **Fehlende Werte im Resample:** Fehlende Renditen reisen als fehlend mit dem Tupel. Die Statistik eines Paares in Regime R wird auf den Tagen des Regimes R berechnet, an denen **beide** Reihen des Paares und r_f vorliegen (paarweise Verfügbarkeit); dieselbe Regel gilt für T̂ in den Originaldaten.
8. **Mindestzahl gültiger Beobachtungen und ungültige Replikationen:** Maßgeblich ist je **Paar und Regime** die Zahl der **paarweise vollständigen Beobachtungen** (r_X, r_Y und r_f vorhanden) an Tagen mit Regime R – nicht die Zahl der Regimetage. Für die Cash-Paare zählen Tage mit r_X und r_f. **Gültigkeitsbedingung (für T̂ und jedes T*_b gleich):** Ein Schätzer ist gültig, wenn (a) mindestens 30 paarweise vollständige Beobachtungen vorliegen und (b) die benötigten Standardabweichungen positiv sind:
   - **Nicht-Cash-Paare** (PUT bzw. BXM gegen SPX-TR): sd(e_X | R) > 0 **und** sd(e_Y | R) > 0, da beide Sharpe-Quotienten geschätzt werden.
   - **Cash-Paare** (PUT bzw. BXM gegen T-Bill): nur sd(e_X | R) > 0. SR_Y,R ≡ 0 ist definitionsgemäß festgelegt und wird nicht geschätzt; die Y-Seite hat keine eigene Standardabweichung, die geprüft würde.
   Ist **T*_b** ungültig, wird die Replikation für diesen Vergleich ausgeschlossen. Ist **T̂** ungültig, wird der Vergleich nur deskriptiv berichtet und geht mit p = 1 in die Holm-Korrektur ein. Die 250-Tage-Regel für die Regimezulässigkeit (Abschnitt 6) ersetzt diese Prüfung nicht; B_gültig = Zahl gültiger Replikationen. Liegt der Anteil ungültiger Replikationen für einen Vergleich über 1 %, wird dieser Vergleich nur deskriptiv berichtet und geht mit p = 1 in die Holm-Korrektur ein.
9. **Nicht studentisiert:** bewusst ohne Studentisierung (keine innere Varianzschätzung je Replikation), weil das Verfahren damit ohne zusätzliche Wahlparameter (Kern, Bandbreite, innere Replikationen) vollständig festgelegt ist. Als **Sensitivität** (deskriptiv, ändert die Entscheidung nicht) wird der studentisierte Test von Ledoit/Wolf (2008) für Sharpe-Differenzen berichtet; für die Cash-Paare entfällt er.
10. **Weitere Sensitivitäten (deskriptiv):** mittlere Blocklänge L = 10 und L = 40.
11. **Reproduzierbarkeit:** Das Auswertungsskript schreibt T̂, B_gültig, p und die ersten zehn T*_b je Vergleich in die Ergebnisdatei; der Freeze-Commit enthält den SHA-256 des Skripts.

### 3.3 Wirtschaftlich relevanter Vorteil („positives Ergebnis“)

Ein Vergleich (Paar, Regime) gilt nur dann als **positives Ergebnis**, wenn **alle** Bedingungen erfüllt sind:

1. **Statistisch:** Der Holm-korrigierte Test aus 3.2 lehnt H0: ΔS_R ≤ 0 ab.
2. **Wirtschaftliche Mindestgröße:** Punktschätzer ΔS_R ≥ 0,20 (annualisiert; Vorschlag, beim Freeze festzulegen, vor jeder Renditeeinsicht). **Begründung:** ΔS_R ist eine risikoadjustierte Effektgröße, kein Geldbetrag. Ihr monetäres Äquivalent ist ΔS_R · σ_X,R (σ_X,R = annualisierte Volatilität der Überschussrendite von X im Regime R). **Bei den Paaren gegen SPX-TR** ist das der Abstand der Überschussrendite p. a. zwischen X und einer auf die Volatilität von X skalierten Position in Y (Y mit Gewicht σ_X,R / σ_Y,R, Rest T-Bill), **nicht** die beobachtete Renditedifferenz der beiden Indizes. **Bei den Cash-Paaren** (SR_Y ≡ 0) ist ΔS_R · σ_X,R einfach die mittlere Überschussrendite von X gegenüber Cash p. a. Bei einer Volatilität von 10 bis 15 % p. a. (rechnerisches Beispiel, keine Annahme über die Indizes) entspricht ΔS_R = 0,20 rund 2 bis 3 Prozentpunkten p. a. und damit dem Zwei- bis Dreifachen des Kostenabschlags aus Nr. 3. Die Schwelle ist eine Konvention, nicht aus Daten abgeleitet. Das monetäre Äquivalent ΔS_R · σ_X,R wird je Vergleich mitberichtet; eine Absenkung der Schwelle nach Renditeeinsicht ist ausgeschlossen.
3. **Kostenabschlag:** Die Bedingungen 1 und 2 halten auch, wenn von r_X ein pauschaler Abschlag von 1,0 Prozentpunkt p. a. (gleichmäßig je Handelstag) für Umsetzungskosten abgezogen wird (Vorschlag, beim Freeze festzulegen). PUT und BXM enthalten keine Transaktionskosten.
4. **Kein offensichtlicher Tausch von Rendite gegen Extremrisiko:** Das 1-%-Quantil der Tagesrendite von X im Regime R ist nicht schlechter als das von Y (Punktschätzer). Für die Cash-Paare entfällt diese Bedingung; stattdessen wird das 1-%-Quantil berichtet.
5. **Robustheit:** Das Vorzeichen von ΔS_R bleibt in der Sensitivität „Regime ohne GEX-Regel“ (Abschnitt 5) erhalten (nur Vorzeichen, keine erneute Signifikanzprüfung).

**H20 insgesamt gilt als positiv**, wenn für mindestens einen Vergleich alle fünf Bedingungen erfüllt sind. Das Ergebnis von Ebene 1 wird mitberichtet, ist aber keine Bedingung: Ein Vorteil in einem Regime kann auch ohne signifikante Regimeabhängigkeit bestehen; dann ist er jedoch ausdrücklich **nicht** als regimespezifisch zu bezeichnen. Nur wenn zusätzlich Ebene 1 für dasselbe Paar ablehnt, darf von einem **regimeabhängigen** Vorteil gesprochen werden.

**Ergebnisformulierungen:**

- Alle Bedingungen erfüllt und Ebene 1 ablehnend: „regimeabhängiger, wirtschaftlich relevanter Vorteil von X gegenüber Y im Regime R (Indexebene, vor Umsetzung)“.
- Alle Bedingungen erfüllt, Ebene 1 nicht ablehnend: „Vorteil von X gegenüber Y im Regime R; Regimespezifität nicht nachgewiesen“.
- Sonst: „kein belastbarer Nachweis eines wirtschaftlich relevanten Vorteils“ (ausdrücklich nicht „widerlegt“).

## 4. Daten, Zeitfenster und Grenzen der Evidenz

**Evaluationsfenster (Vorschlag, beim Freeze festzulegen)** – Regimetage und Renditetage werden getrennt geführt:

| Grenze | Regimetag (t) | Renditetag (t+1) | Begründung |
|---|---|---|---|
| Beginn | **03.05.2011** | **04.05.2011** | Erster GEX-Wert in `data/DIX.csv` am 02.05.2011. Das Regime vom 03.05.2011 verwendet GEX vom 02.05.2011 und klassifiziert die Rendite vom 04.05.2011. Für die Rendite vom 03.05.2011 wäre das Regime vom 02.05.2011 nötig, dafür fehlt GEX vom 29.04.2011. |
| Ende | **05.11.2026** | **06.11.2026** | 06.11.2026 ist der letzte Handelstag vor dem Stichprobenbeginn von Runde 2 am 09.11.2026. |

Erster Datensatz der HAC-Regression und der Bootstrap-Reihe ist der Renditetag 04.05.2011 mit dem Regime-Label vom 03.05.2011; kein Datensatz ohne Regime-Label. Das Fenster wird vor jeder Sichtung von Renditen nach Regimen festgelegt und nicht verschoben. Die derzeitigen Repo-Dateien enden am 28.08.2026; ein neuer Snapshot ist ohnehin Freeze-Voraussetzung.

**Datenquellen (Freeze-Voraussetzung, unverändert streng):**

| Reihe | Quelle | Stand im Repo | Vor dem Freeze zu klären |
|---|---|---|---|
| PUT | Cboe, Tagesschluss | `data/PUT_History.csv` (täglich erst ab 2007, davor vereinzelte Punkte; keine Herkunftsdatei) | Abrufweg (Cboe-Schema `daily_prices/PUT_History.csv`, aus der Session nicht erreichbar), Nutzungsbedingungen, Revisionen, neuer Snapshot |
| BXM | Cboe, Tagesschluss | `data/BXM_History.csv` (täglich ab 22.03.2002; keine Herkunftsdatei) | wie PUT |
| SPX Total Return | z. B. S&P 500 Total Return Index | nicht vorhanden | Quelle und Indexidentität; muss zur Berechnungsbasis von PUT/BXM passen |
| T-Bill | FRED DTB3 (Diskontbasis, % p. a.; Konstruktion der Tagesrendite nach Abschnitt 2, übernommen aus H6) | — | Snapshot mit Herkunft; Anleihemarkt-Feiertage im Fenster |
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
- Sensitivitäten: GEX_t statt GEX_(t−1); Regime ohne GEX-Regel (nur VIX3M/VIX und VIX; zugleich Robustheitsbedingung 5 in 3.3); Fenster ab 2009-09-18 nur mit VIX3M/VIX-Regel (GEX fehlt dort); Kostenabschlag 0 / 0,5 / 2,0 Prozentpunkte p. a.; r_f mit Potenzform statt einfacher Abgrenzung (Abschnitt 2).

## 6. Zulässigkeit einzelner Regime (vor dem Freeze anwendbar ohne Renditeeinsicht)

**Keine nachträgliche Auswahl:** Jedes Regime, das die 250-Tage-Regel erfüllt, wird in Ebene 1 und Ebene 2 mit allen vier Paaren ausgewertet und berichtet, unabhängig vom Ergebnis. Es werden keine Regime, Paare, Kennzahlen, Fenster oder Schwellen nach Sichtung von Renditen ausgewählt, zusammengelegt oder weggelassen. Ebene-2-Kennzahl ist ausschließlich ΔS_R; alle anderen Kennzahlen sind deskriptiv.

- Ein Regime geht nur in Ebene 1 und Ebene 2 ein, wenn es im Evaluationsfenster mindestens **250 Handelstage** umfasst. Kleinere Regime werden nur deskriptiv berichtet.
- Die Regimehäufigkeiten dürfen vor dem Freeze berechnet werden, weil sie nur aus VIX, VIX3M und GEX entstehen und keine Renditen von PUT, BXM, SPX-TR oder T-Bill enthalten. Ihre Berechnung wird mit Datum im Laufprotokoll vermerkt. Damit steht auch die genaue Zahl der Vergleiche von Ebene 2 vor dem Freeze fest.

## 7. Mehrfachtest-, n_trials- und DSR-Regel

**Zwei verschiedene Korrekturfragen, nicht austauschbar:**

1. **Holm-Korrektur innerhalb von H20** kontrolliert die familienweise Fehlerrate der konfirmatorischen Tests: Ebene 1 (4 Tests) und Ebene 2 (4 · m Vergleiche, m = Zahl zulässiger Regime) als zwei getrennte Familien, je α = 0,05 – **beide nur bei m ≥ 2**; bei m < 2 entfallen alle konfirmatorischen Tests.
2. **n_trials für den Deflated Sharpe Ratio (DSR)** erfasst den Selektionskontext über alle in `regime-test` geprüften Kandidaten hinweg. Er dient der Einordnung berichteter Sharpe-Quotienten, nicht der Testentscheidung in H20.

**Was gezählt wird (drei verschiedene Größen):**

| Größe | Definition | Anzahl in H20 |
|---|---|---|
| Hypothesentests Ebene 1 | Wald-Tests auf Regimeabhängigkeit je Paar | 4 bei m ≥ 2, sonst 0 (Holm-Familie 1) |
| Geplante Vergleiche Ebene 2 | (Paar, zulässiges Regime) mit Test auf ΔS_R | 4 · m bei m zulässigen Regimen (Holm-Familie 2) |
| **DSR-Kandidaten** | Kombinationen, deren Sharpe-Quotient als Ergebnis ausgewählt und berichtet werden kann | **4 · m** (eine je geplantem Vergleich; konservativ, da sich die Vergleiche Instrumente und Tage teilen) |

- Ebene-1-Tests erzeugen keinen Sharpe-Quotienten, der ausgewählt werden könnte, und zählen deshalb **nicht** als DSR-Kandidaten.
- **Zählkonvention (vor dem Freeze ausdrücklich zu bestätigen):** 4 · m zählt **geplante Paar-Regime-Vergleiche**, nicht die Zahl unterschiedlicher zugrunde liegender Sharpe-Schätzer. PUT, BXM und SPX-TR kommen in mehreren Paaren vor; je Regime gibt es nur drei verschiedene Sharpe-Schätzer der Instrumente (PUT, BXM, SPX-TR). Die Konvention ist damit bewusst konservativ. Der DSR-Zähler ersetzt keine der beiden Holm-Familien.
- Sensitivitäten (Abschnitt 5) zählen nicht als Kandidaten, weil sie die Entscheidung nicht ändern dürfen.
- Ist m < 2 (Abschnitt 9: nur deskriptiv), entstehen **keine konfirmatorischen DSR-Kandidaten** für die H20-Auswertung; der Zähler bleibt unverändert. Die Sharpe- und übrigen Kennzahlen werden trotzdem nach Abschnitt 5 **deskriptiv berechnet und berichtet**; sie sind nicht Gegenstand einer Auswahl und keine Erfolgsaussage.

**n_trials-Stand (DSR):**

| Fall | Ebene-2-Kandidaten | Stand nach H20 | mit H18 (1 Kandidat, falls vorher eingefroren) |
|---|---|---|---|
| vor H20 | – | 42 (`docs/preregistration/H4_makro_achse.md`, Z. 82: 5 + 16 + 16 + 5 = 42, konservative Obergrenze) | 43 |
| m < 2, nur deskriptiv | 0 | 42 | 43 |
| m = 2 (Untergrenze konfirmatorisch) | 8 | **50** | 51 |
| m = 3 | 12 | 54 | 55 |
| m = 4 (Obergrenze) | 16 | **58** | 59 |

Damit ist die Untergrenze konsistent mit Abschnitt 9: Eine konfirmatorische Auswertung setzt m ≥ 2 voraus und erzeugt mindestens 8 Kandidaten. Die Holm-Korrektur (Familien 1 und 2) und der DSR-Zähler sind getrennte Größen und werden nicht miteinander verrechnet.

**Hypothesenfamilie und DSR-Zähler getrennt:** Zur übergeordneten Hypothesenfamilie von `regime-test` gehören alle präregistrierten und eingefrorenen Hypothesen. In den DSR-Zähler gehen nur Kandidaten ein, deren **Sharpe-Quotient** ausgewählt und berichtet werden kann. Beide sind im Stand 42 nicht enthalten und zählen erst ab ihrem eigenen Freeze.

| Entwurf | Hypothesenfamilie | DSR-Zähler | Begründung |
|---|---|---|---|
| H18 Vol-Skalierung | ja, ab Freeze | **1 Kandidat** (`H18_vol_skalierung_ENTWURF.md`, Abschnitt 8, Z. 76) | Sharpe-Vergleich gegen Kontrollen ist Primärkriterium |
| H19 Kursregime-Benchmark | ja, ab Freeze | **0** | Primär Prognosegüte und Prognoseverlust gegenüber dem VIX-Benchmark, keine Sharpe-Auswahl; zählt erst, wenn eine Sharpe-Auswahlkomponente präregistriert und ausgewertet wird. Die Angabe „1 Kandidat“ im H19-Entwurf (Abschnitt 8) bezieht sich auf die Hypothesenfamilie und wird beim Review von H19 entsprechend präzisiert |
| Naive Preis-Regime-Baseline (vorgemerkt 18.10.2026, in H19 Abschnitt 8 als verwandter Kandidat genannt) | erst nach Präregistrierung und Freeze | nach der dort festgelegten Rolle | ohne Nummer, ohne Präregistrierung, nicht im Repo |

Maßgeblich ist der zum Freeze-Zeitpunkt von H20 tatsächlich eingefrorene Bestand; er wird im Freeze-Commit mit Belegstellen dokumentiert. Hinweis: Der H19-Entwurf nennt als Quelle für den Stand 42 `docs/literatur/README.md`; richtig ist `H4_makro_achse.md`, Z. 82 (Korrektur beim Review von H19).

- Varianten (andere Indizes wie PUTY/BXMD, andere Fenster, andere Regimeschwellen, Monats- statt Tagesrenditen, andere Schwellen in 3.3) sind **keine** freien Alternativen, sondern nur als neue, separat nummerierte Hypothesen zulässig.

## 8. Was aus einem Ergebnis folgen darf

- **„Positives Ergebnis“ im Sinne von SUITE №79 ist ausschließlich das Kriterium in Abschnitt 3.3.** Ein signifikanter Ebene-1-Test allein ist kein positives Ergebnis.
- **Positives Ergebnis:** begründet nur, ein Konzept für eine „Options Decision Engine“ zu entwerfen – ausschließlich im separaten Options-Modul, ausschließlich EIC, ohne Orderempfehlung und ohne automatische Ausführung. Es begründet keine Aussage über einzelne UIQ-Strategien und keine Public-Ausgabe. Jede darauf aufbauende Logik braucht eine eigene Präregistrierung.
- **Kein positives Ergebnis:** keine regimebasierte Strategieauswahl zwischen Optionsschreiben, Aktienhaltung und Cash auf dieser Grundlage.
- In beiden Fällen bleibt Runde 2 unberührt.

## 9. Abbruchkriterien

- **Lücken in den verwendeten Renditereihen:** Bezugsgröße sind die **abgeleiteten Tagesrenditen**, die tatsächlich in die Auswertung eingehen: r_PUT, r_BXM, r_SPXTR (nach der Indexstand-Regel) und r_f (nach der T-Bill-Regel, fortgeschriebene Tage zählen **nicht** als fehlend). Fehlen bei einer dieser Reihen im Fenster mehr als 0,5 % der NYSE-Handelstage oder an mehr als 5 aufeinanderfolgenden Handelstagen Werte → kein Freeze, bis die Lücke aus einer dokumentierten Quelle geschlossen oder als unschließbar begründet ist. Rohdatenlücken und die Aufschlüsselung nach Regime und Paar werden zusätzlich nach Abschnitt 2 dokumentiert. Schwellen als Vorschlag, beim Freeze festzulegen; Prüfung nur auf Vorhandensein, ohne Renditeeinsicht.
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
- [ ] Evaluationsfenster festgelegt (Regimetage 03.05.2011–05.11.2026, Renditetage 04.05.2011–06.11.2026); exogener NYSE-Kalender (Quelle, Version) festgelegt; NEUTRAL-Regel bei fehlenden Regime-Eingaben bestätigt; fehlende Renditewerte je Reihe dokumentiert
- [ ] DSR-Zählkonvention (Paar-Regime-Vergleiche, konservativ) bestätigt
- [ ] Regimehäufigkeiten berechnet (Abschnitt 6), zulässige Regime und Zahl der Ebene-2-Vergleiche festgelegt
- [ ] Newey-West-Lag festgelegt; Bootstrap nach 3.2.1 (L, B, Seed, Bibliotheksversion) bestätigt; Skript-SHA-256 im Freeze-Commit
- [ ] Schwellen in 3.3 (Mindestgröße ΔS_R, Kostenabschlag) festgelegt
- [ ] Hypothesenfamilie und DSR-Zähler (H18 ja, H19 nur mit Sharpe-Auswahlkomponente) aktualisiert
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
- Ledoit, O. & Wolf, M. (2008). Robust performance hypothesis testing with the Sharpe ratio.
- Methodikdokumente von Cboe zu PUT und BXM (Indexberechnung, Roll, Dividenden, Verzinsung).
