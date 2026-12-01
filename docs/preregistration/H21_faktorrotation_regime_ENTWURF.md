# Präregistrierung H21 – Regimegesteuerte Gewichtung zwischen Total-Shareholder-Yield und Momentum (mit sekundären Erweiterungen Small Caps und Schwellenländer)

**Status: ENTWURF · GEPARKT · Rev. H21.1** · 01.12.2026 · **nicht eingefroren · nicht freigegeben · nicht committet**
Nummer **vorläufig**: H21 ist am 01.12.2026 auf keinem Branch belegt (geprüft: `main` `2e060b0`, `h5-saisonalitaet-entwurf`, `h19-financial-dynamics-entwurf`, `h20-optionsstudie-cboe-entwurf`, `ludwig-praereg-entwurf`, `pcr-daily-loader`, `review-evalprotokoll-v1.0`, `review-evalprotokoll-nachtrag-1`, `docs/literatur-readme-marketstate-review`). Vor jedem Commit erneut prüfen.

**Forschungsentwurf. Keine Aussage über UIQ, keine Produktionsanforderung, keine UIQ-Integration, kein Public-Output, keine Anlageempfehlung.** Dieser Entwurf erzeugt keine Implementierungsfreigabe.

| Arbeit | Status |
|---|---|
| Track Record Runde 2 | laufend, unverändert; von H21 unberührt |
| Diese Präregistrierung | methodisches Review läuft; **kein Commit, kein Freeze-Termin, keine Datenbeschaffung** vor Abschluss des Reviews |
| Konfirmatorische Auswertung | **nicht freigegeben** |
| Produktionsänderungen | keine |

**Voraussetzung für Freeze und Auswertung:** methodisches Review abgeschlossen; Morningstar-Historie nach Abschnitt 4.2 belegt; Runde 2 abgeschlossen und ausgewertet (wie H20). Die Reihenfolge gegenüber H5/H6, H18, Phase 4, H19 und H20 legt Axel fest.

**Herkunft der Idee:** Chat vom 01.12.2026 zu einem WELT-Artikel über Total-Shareholder-Yield-Strategien und zum Morningstar US Dividend and Buyback Index. Axels Entscheidung vom selben Tag: die Kombination Total-Shareholder-Yield + Momentum als eigene Testregel anlegen, **gewichtet über das Regime-Signal statt über feste Quoten**; Small Caps und Schwellenländer als zusätzliche Tests. Der Informationsstand bei Abfassung ist in Abschnitt 4.4 vollständig offengelegt.

Architektur analog H18/H20. Vor dem Einfrieren darf dieses Dokument überarbeitet werden, **solange keine Tagesrenditen der Reihen aus Abschnitt 4 nach Regimen oder nach Regelportfolios ausgewertet wurden** und unter Beachtung der Sperrregel in Abschnitt 4.4. Nach dem Einfrieren: Änderungen nur als neue, separat nummerierte Hypothese (H21′ …), die bei n_trials mitzählt.

**Revisionen:**
- H21.0 (01.12.2026): Erstfassung (lokal, nicht committet).
- H21.1 (01.12.2026, erstes Review ChatGPT vom 01.12.2026): (A) H21a einziger Primärtest; H21b und H21c sekundäre, getrennt definierte Erweiterungen mit eigener Holm-Familie; Kombination beider ist ausdrücklich nicht Teil von H21 (§§1, 5, 7). (B) Vollständige Gewichtstabellen je Regime für H21a, H21b, H21c (§3). (C) Kontrolle B mathematisch definiert, zeitgewichtet nach Handelstagen, mit identischer Umschichtungs- und Kostenregel (§3.4); Rechenbeispiel 45 % bei gleich häufigen Regimen. (D) Morningstar-Historie: vier Nachweispflichten, sonst kein Test von H21a mit dieser Reihe (§§4.2, 9). (E) Stichtag, Entscheidungs- und Umsetzungszeitpunkt ohne Look-ahead festgelegt (§3.3). (F) Kostenregel für beide Portfolios identisch (§5.3). (G) Bootstrap-Blocklänge an den Monatstakt angepasst, zusätzliche Monatsdaten-Sensitivität (§5.2). (H) Begründung der Mindestgröße ΔS (§5.3). (I) Sperrregel für bereits gesichtete Daten und vollständige Offenlegung des Informationsstands (§4.4). (J) Kernfrage um die zeitgerechte, reproduzierbare Nutzbarkeit der Regimeklassifikation präzisiert (§1).

## 1. Fragestellung

**Macht die Regimeklassifikation `classify_regime_v2()` Unterschiede im Verhalten von Total-Shareholder-Yield (TSY) und Momentum (MOM) rechtzeitig und reproduzierbar nutzbar – d. h. liefert eine vorab festgelegte, nur mit zum Entscheidungszeitpunkt bekannten Regimen gesteuerte Gewichtung nach Kosten ein höheres risikoadjustiertes Ergebnis als eine statische Mischung mit gleichem durchschnittlichem Exposure?**

Getestet wird damit nicht, ob TSY und MOM unterschiedlich auf Regime reagieren (das ist nur die Voraussetzung, Ebene 1), sondern ob die Klassifikation diese Unterschiede mit dem festgelegten Takt und ohne Rückschau in einen Vorteil gegenüber einer statischen Faktorallokation übersetzt. Das ist die zusätzliche Leistung, die H21 nachweisen muss.

| Hypothese | Rolle | Bausteine | Regimesteuerung |
|---|---|---|---|
| **H21a** | **primär (einzige konfirmatorische Primärhypothese)** | TSY, MOM | Gewicht TSY/MOM je Regime (§3.1) |
| **H21b** | sekundär (Erweiterung Small Caps) | TSY, MOM, SC | §3.2, Tabelle H21b |
| **H21c** | sekundär (Erweiterung Schwellenländer) | TSY, MOM, EM | §3.2, Tabelle H21c |

Eine Kombination von H21b und H21c (TSY, MOM, SC, EM) ist **nicht** Teil von H21 und wäre eine eigene Hypothese.

**Was H21 ausdrücklich nicht leistet:**

- **Keine Optimierung.** Gewichte je Regime sind vorab festgelegt (§3) und werden nicht an Daten angepasst.
- **Keine Kalibrierung** von `classify_regime_v2()`; Schwellen unverändert (§2).
- **Keine Aussage über Einzeltitel** und keine Nachbildung von UIQ-Signalen.
- **Keine Umsetzungsaussage auf Produktebene.** Ausgewertet werden Indizes; ETF-Abweichungen (Tracking, TER, Steuern) gehen nur pauschal über Kosten bzw. die Mindestgröße ein.
- **Klarstellung:** Ein Nachweis, dass sich die Renditedifferenz MOM − TSY zwischen Regimen unterscheidet (Ebene 1), ist **kein** Nachweis einer profitablen Rotationsregel. Nur das Kriterium in §5.3 gilt als „positives Ergebnis“.

## 2. Regimezuordnung (vorab festgelegt, unverändert)

Übernommen aus H20 Rev. H20.7, Abschnitt 2 (Branch `h20-optionsstudie-cboe-entwurf`): `classify_regime_v2(vix, vix3m, gex)` wie in `compare_approaches_final_v2.py` (Stand `main` `2e060b0`); Primärdefinition Regime_t = `classify_regime_v2(VIX_t, VIX3M_t, GEX_(t−1))`; exogener NYSE-Kalender; NEUTRAL bei fehlender Eingabe, kein Auffüllen; T-Bill-Tagesrendite aus FRED DTB3 mit einfacher Abgrenzung und Fortschreibungsregel.

**Abgleichpflicht:** H20 ist selbst nicht eingefroren. Wird Abschnitt 2 von H20 vor dem Freeze von H21 geändert, wird die Änderung hier geprüft und ausdrücklich übernommen oder abgelehnt (Revisionseintrag). Beim Freeze wird der übernommene Wortlaut in dieses Dokument kopiert; H21 verweist dann nicht mehr auf H20.

**Bezug Regime ↔ Märkte:** Das Regime beruht auf US-Volatilitätsdaten (VIX, VIX3M, GEX). Für TSY, MOM und SC (US-Universum, §4) ist das konsistent. Für EM (H21c) ist es die Übertragung eines US-Signals auf Märkte mit anderer Handelszeit und Währung; das wird bei der Interpretation ausgewiesen.

## 3. Regelwerk (vorab festgelegt)

Allgemein: keine Hebel, keine Leerverkäufe, kein Cash-Anteil; Gewichte je Zeile summieren sich zu 1.

### 3.1 H21a – Zielgewichte je Regime

| Regime am Stichtag | w_MOM | w_TSY | Vorannahme (vor dem Freeze mit Literatur zu belegen oder zu streichen) |
|---|---|---|---|
| BULL_QUIET | 0,75 | 0,25 | Trendfortsetzung in ruhigen Aufwärtsphasen begünstigt Momentum |
| BULL_FRAGILE | 0,50 | 0,50 | keine gerichtete Vorannahme |
| STRESS_UNSTABLE | 0,25 | 0,75 | ausschüttungsstarke Werte mit geringerem Bewertungs- und Tech-Gewicht defensiver |
| POST_PANIC_REVERSION | 0,25 | 0,75 | Momentum-Einbrüche bei Marktwenden nach Stressphasen („momentum crashes“) |
| NEUTRAL | 0,50 | 0,50 | keine Information |

Die Stufen 0,25 / 0,50 / 0,75 sind eine Konvention (symmetrisch, kein Extremgewicht), nicht aus Daten abgeleitet. **Streichregel:** Lässt sich eine Vorannahme vor dem Freeze nicht belegen, wird die betroffene Zeile auf 0,50 / 0,50 gesetzt. Diese Regel ist die einzige zulässige Änderung der Tabelle und hängt nur von der Literaturlage ab, nicht von Renditedaten.

### 3.2 H21b und H21c – Zielgewichte je Regime (getrennt definiert)

Der Zusatzbaustein Z erhält in BULL_QUIET und POST_PANIC_REVERSION das Gewicht w_Z = 0,20, sonst 0. **Die verbleibenden 1 − w_Z werden proportional zu den H21a-Gewichten desselben Regimes auf MOM und TSY verteilt:** w_MOM = (1 − w_Z) · w_MOM^H21a, w_TSY = (1 − w_Z) · w_TSY^H21a.

**H21b (Z = SC, Small Caps):**

| Regime am Stichtag | w_MOM | w_TSY | w_SC |
|---|---|---|---|
| BULL_QUIET | 0,60 | 0,20 | 0,20 |
| BULL_FRAGILE | 0,50 | 0,50 | 0 |
| STRESS_UNSTABLE | 0,25 | 0,75 | 0 |
| POST_PANIC_REVERSION | 0,20 | 0,60 | 0,20 |
| NEUTRAL | 0,50 | 0,50 | 0 |

**H21c (Z = EM, Schwellenländer):** identische Tabelle mit w_EM an Stelle von w_SC.

Vorannahme (vor dem Freeze zu belegen oder zu streichen; Streichregel: w_Z = 0 im betroffenen Regime): Small Caps und Schwellenländer haben ein höheres Marktbeta und profitieren überproportional in ruhigen Aufwärtsphasen und in Erholungen nach Stress; in Stressphasen werden sie gemieden.

### 3.3 Stichtag, Entscheidung und Umsetzung (kein Look-ahead)

Für jeden Monat m des Fensters:

1. **Stichtag s_m:** letzter NYSE-Handelstag des Vormonats (m − 1).
2. **Regime am Stichtag:** R(s_m) = `classify_regime_v2(VIX_(s_m), VIX3M_(s_m), GEX_(s_m − 1))`. VIX und VIX3M sind Schlusswerte von s_m und stehen erst **nach** dem Aktienhandelsschluss fest; GEX des Vortags gemäß §2.
3. **Umsetzung:** zum Schlusskurs des **ersten NYSE-Handelstags u_m des Monats m**. Die Rendite von u_m selbst gehört noch zum alten (gedrifteten) Portfolio.
4. **Wirksamkeit:** Die neuen Zielgewichte gelten ab dem zweiten Handelstag des Monats m bis einschließlich u_(m+1); innerhalb dieses Zeitraums driften die Gewichte mit den Renditen (keine tägliche Rückführung).
5. **Keine Rückwirkung:** Ein Regimewechsel innerhalb des Monats ändert die Gewichte erst am nächsten Stichtag. Kein Regime wird auf Tage vor seiner Feststellung angewendet.
6. **Fehlendes Regime am Stichtag** (NEUTRAL nach §2): Zielgewichte der Zeile NEUTRAL.

Sensitivitäten (deskriptiv, §6): wöchentlicher Takt nach derselben Logik (Stichtag letzter Handelstag der Vorwoche, Umsetzung am ersten Handelstag der Woche); Umsetzung erst bei Regimewechsel, der an mindestens 5 aufeinanderfolgenden Handelstagen bis zum Stichtag bestand.

### 3.4 Kontrollen

**Kontrolle B (primärer Vergleich, exposure-matched):** statische Mischung mit festen Zielgewichten w̄, umgesetzt nach **demselben Takt und denselben Zeitpunkten** wie §3.3 (Rückführung auf w̄ am ersten Handelstag jedes Monats, Drift dazwischen) und mit **derselben Kostenregel** (§5.3).

Für jeden Baustein k:

w̄_k = Σ_m n_m · w_k(R(s_m)) / Σ_m n_m

mit n_m = Zahl der NYSE-Handelstage, für die die Zielgewichte des Monats m gelten (§3.3 Nr. 4), Summe über alle Monate des Fensters. w̄ hängt **nur von der Regimefolge an den Stichtagen und vom Kalender** ab, nicht von Renditen, und wird vor dem Freeze ohne Renditeeinsicht berechnet und festgeschrieben (analog H20 Abschnitt 6).

*Rechenbeispiel (nur zur Veranschaulichung, keine Annahme über die Regimehäufigkeiten):* Wären alle fünf Regime gleich häufig und alle Monate gleich lang, ergäbe sich für H21a w̄_MOM = (0,75 + 0,50 + 0,50 + 0,25 + 0,25) / 5 = 0,45, Kontrolle B also 45 % MOM / 55 % TSY. Maßgeblich ist ausschließlich der zeitgewichtete Wert aus den eingefrorenen Regimedaten.

Für H21b und H21c wird Kontrolle B jeweils aus den eigenen Tabellen (§3.2) berechnet (drei Bausteine).

**Kontrolle A (deskriptiv):** 50/50 TSY/MOM bzw. 40/40/20, gleicher Takt, gleiche Kosten.
**Referenzen (deskriptiv):** TSY allein, MOM allein, breiter US-Markt (§4).

## 4. Daten, Zeitfenster und Grenzen der Evidenz

### 4.1 Evaluationsfenster (Vorschlag, beim Freeze festzulegen)

Wie H20: Regimetage 03.05.2011–05.11.2026, Renditetage 04.05.2011–06.11.2026 (Beginn durch ersten GEX-Wert, Ende vor Stichprobenbeginn von Runde 2 am 09.11.2026). Erster Stichtag: 31.05.2011, erste Umsetzung am 01.06.2011, erster ausgewerteter Haltetag 02.06.2011. Der Rest des Fensters vor dem 02.06.2011 und nach dem letzten vollständigen Haltezeitraum geht nicht in die Auswertung ein; die genauen Grenzen werden vor dem Freeze aus dem Kalender bestimmt.

### 4.2 Bausteine und Quellen (Freeze-Voraussetzung)

| Baustein | Vorschlag Indexreihe (täglich, USD) | Vor dem Freeze zu klären |
|---|---|---|
| TSY | Morningstar US Dividend and Buyback Index, TR USD (Morningstar-ID F00000ZE65) | Nachweise nach unten; Bezugsweg, Nutzungsrechte |
| MOM | MSCI USA Momentum Index | Bezugsweg, Nutzungsrechte; US-Universum, damit Region und Regimesignal übereinstimmen |
| SC (H21b) | MSCI USA Small Cap Index oder Russell 2000 | Auswahl vor dem Freeze, ohne Renditeeinsicht |
| EM (H21c) | MSCI Emerging Markets Index | Bezugsweg; Zeitzonenversatz (Schlusskurse vor US-Handelsschluss) dokumentieren |
| Marktreferenz | MSCI USA oder S&P 500 | nur deskriptiv |
| T-Bill, VIX, VIX3M, GEX | wie H20 Abschnitt 4 | wie H20 |

**Morningstar-Historie – Nachweispflichten (strenge Freeze-Voraussetzung):** Belegt sind bisher nur Auflagedatum 25.09.2017, Performance-Beginn 16.06.2006 (Indexseite) sowie eine Methodikänderung mit außerplanmäßiger Rekonstitution im Dezember 2022 (Construction Rules, August 2025). Vor dem Freeze müssen aus Morningstar-Dokumenten vorliegen:

1. die dokumentierte Indexmethodik für jeden Abschnitt der Zeitreihe;
2. alle Methodikänderungen mit ihren Gültigkeitszeitpunkten;
3. die Kennzeichnung, welche Abschnitte zurückgerechnet und welche live berechnet sind;
4. ein belastbarer Nachweis, welche Methodik für jeden Datenabschnitt im Fenster gilt (z. B. ob die Reihe vor 12/2022 nach alter Methodik live, nach neuer Methodik zurückgerechnet oder verkettet ist).

Kann Morningstar das nicht ausreichend belegen, wird **H21a nicht mit dieser Zeitreihe getestet** (§9). Ein Ersatz durch eine andere TSY-Reihe ist nur **vor dem Freeze** als Revision zulässig, mit eigener Begründung und ohne Einsicht in deren Renditen nach Regimen oder Regelportfolios; die Sperrregel in §4.4 gilt.

**Renditebasis:** TSY liegt als Total Return (brutto) vor, die MSCI-Reihen werden als Net Return (nach Quellensteuer) angeboten. Vor dem Freeze: einheitliche Basis (Gross für alle oder Net für alle), wo verfügbar. Ist das nicht möglich, wird die Abweichung dokumentiert und **quantifiziert** (Differenz Gross − Net p. a. für die MSCI-Reihen über das Fenster, aus Indexdokumenten oder beiden Reihen), und die Primärauswertung zieht diesen Betrag gleichmäßig je Handelstag von TSY ab; die unbereinigte Variante ist Sensitivität.

**Datenzugang je Quelle:** Herkunft, Nutzungsrechte, Aktualisierungsweg und Archivierung (Abrufdatum, SHA-256, `PROVENIENZ.md` unter `data/raw/<quelle>/<datum>/`).

**Nicht verwenden:** `data/market_data.csv` und alle daraus abgeleiteten Dateien (Befund 01.12.2026, siehe H20 Abschnitt 4).

Keine Einzeltitel-Kürzel in Dokumenten dieses Repos.

### 4.3 Zurückgerechnete Abschnitte

Der Anteil des Fensters, in dem eine Reihe nur zurückgerechnet (nicht live) vorliegt, wird je Baustein ausgewiesen. Pflichtsensitivität (zugleich Robustheitsbedingung §5.3 Nr. 5b): Auswertung ab Live-Beginn der jeweils spätesten Reihe nach heutiger Methodik.

### 4.4 Informationsstand bei Abfassung und Sperrregel

**Am 01.12.2026 vor bzw. bei Abfassung von H21.0 gesichtet** (Chat, keine Tagesrenditen nach Regimen, keine Regelportfolios):

- Morningstar US Dividend and Buyback TR USD: Kalenderjahre 2016–2025 und 2026 bis 31.10. (Factsheet), Wert seit Jahresbeginn bis 30.11.2026 (Indexseite), Risiko- und Trailing-Kennzahlen des Factsheets, Bestandsliste zum 30.09.2026, Konstruktionsregeln;
- dieselben Kalenderjahre für Morningstar US Market TR und Morningstar Developed Markets GR (Benchmarks im Factsheet);
- MSCI World und MSCI Emerging Markets: Kalenderjahre 2018–2025 (Net);
- MSCI ACWI Momentum (Gross) und MSCI World Minimum Volatility Advanced Select (Net): Kalenderjahre 2018–2025;
- MSCI World Momentum, Quality, Value: annualisierte Werte 3/5/10 Jahre und seit Jahresbeginn zum 30.10.2026;
- daraus gerechnete Korrelationen der Jahresrenditen und Jahresmischungen (u. a. 50/50 TSY/Momentum, ⅓-Mischungen).

**Einfluss auf diesen Entwurf:** Die Wahl des Momentum-Bausteins als Gegenstück zu TSY wurde durch diese Sichtung motiviert (niedrigste Korrelation der Jahresrenditen im betrachteten Set). Die Gewichtsstufen in §3 sind nicht aus diesen Daten abgeleitet, aber nach ihrer Sichtung festgelegt worden.

**Sperrregel:** Die gesichteten Daten dürfen **nicht** zur Auswahl oder Veränderung von Gewichtungen, Schwellen, Bausteinen, Primärhypothese, Testfenstern, Takt oder Kostenannahmen verwendet werden. Das gilt auch für Anpassungen, die nachträglich als methodische Verbesserung erscheinen. Zulässige Änderungen vor dem Freeze sind nur solche, die auf Literatur, Indexmethodik, Datenverfügbarkeit oder Reviewer-Einwänden zur Methodik beruhen; jede Änderung wird mit ihrer Begründung im Revisionsverlauf festgehalten.

**Folge für die Einordnung:** Die Auswertung ist eine **Evaluation**, keine unabhängige Bestätigung. Für die Jahre 2018–2025 (und 2026 bis zum Fensterende) ist keine Out-of-Sample-Aussage möglich.

## 5. Hypothesen, Prüfebenen und Erfolgskriterium

### 5.1 Ebene 1 – Regimeabhängigkeit der Renditedifferenz (Voraussetzungstest, berichtet, nicht entscheidend)

Primär: d_t = r_MOM,t − r_TSY,t über alle Handelstage des Fensters; Modell und Wald-Test wie H20 Abschnitt 3.1 (Dummies für alle Regime einschließlich NEUTRAL, Newey-West, Restriktion nur über zulässige Regime; 250-Tage-Regel wie H20 Abschnitt 6), Regime-Label hier das **Tagesregime des Vortags** R_(t−1) nach §2. Ein Test, α = 0,05, nur bei m ≥ 2 zulässigen Regimen.

Sekundär (nur zu H21b/c): d_t = r_Z,t − r_TSY,t; Holm innerhalb dieser zwei Tests.

Ebene 1 prüft nur die Prämisse. Sie sagt nichts darüber, ob die Gewichte in §3 richtig gerichtet sind oder ob der Monatstakt die Unterschiede nutzbar macht.

### 5.2 Ebene 2 – Regelportfolio gegen Kontrolle B

Je Hypothese: ΔS = SR_Regel − SR_KontrolleB, SR = annualisierter Sharpe-Quotient der täglichen Überschussrendite über T-Bill über alle ausgewerteten Haltetage, **beide Portfolios nach Kosten** (§5.3 Nr. 3).

- **Inferenz:** stationärer Block-Bootstrap mit der Konstruktion aus H20 Abschnitt 3.2.1 (zirkulär, B = 10.000, PCG64, Seed 20261201, Verschiebungsmethode, nicht studentisiert, Regeln für fehlende Werte und ungültige Replikationen sinngemäß). Tupel z_t = (r_TSY,t, r_MOM,t, r_Z,t, r_f,t, gehaltene Tagesgewichte Regel_t, gehaltene Tagesgewichte KontrolleB_t, Kostenbelastung Regel_t, Kostenbelastung KontrolleB_t). Die gehaltenen Gewichte (einschließlich Drift) und die Kosten werden aus den Originaldaten berechnet und reisen mit dem Tupel. Getestet wird damit, ob die Gewichtsfolge der Regel besser zu den Renditen passt als die statische Folge.
- **Abhängigkeiten:** Gewichte sind innerhalb eines Haltemonats konstant bzw. driften gemeinsam, Faktorreihen sind autokorreliert und untereinander korreliert. Deshalb abweichend von H20 **mittlere Blocklänge L = 21 Handelstage** (≈ ein Haltemonat; gemeinsame Indexziehung für alle Reihen). Sensitivitäten (deskriptiv): L = 10 und L = 63; zusätzlich Auswertung auf **Monatsrenditen** der beiden Portfolios mit stationärem Bootstrap, mittlere Blocklänge 3 Monate.
- **Test:** einseitig, H0: ΔS ≤ 0.
- **Mehrfachtestregel:**
  - **Primärfamilie:** nur H21a, α = 0,05 (ein Test, keine Korrektur).
  - **Sekundärfamilie:** H21b und H21c, Holm, α = 0,05. Ergebnisse der Sekundärfamilie werden unabhängig vom Ergebnis von H21a berichtet, gelten aber nur als Aussagen über die jeweilige Erweiterung und können ein negatives Ergebnis von H21a nicht ersetzen.

### 5.3 Positives Ergebnis

Eine Hypothese gilt nur dann als **positiv**, wenn **alle** Bedingungen erfüllt sind:

1. **Statistisch:** Der Test aus 5.2 lehnt H0 in der jeweiligen Familie ab.
2. **Wirtschaftliche Mindestgröße:** Punktschätzer ΔS ≥ 0,10 (Vorschlag, beim Freeze vor jeder Renditeeinsicht festzulegen). **Begründung:** ΔS ist eine risikoadjustierte Effektgröße. Ihr monetäres Äquivalent ist ΔS · σ_Regel (σ_Regel = annualisierte Volatilität der Überschussrendite des Regelportfolios): der Abstand der Überschussrendite p. a. zwischen dem Regelportfolio und einer auf dieselbe Volatilität skalierten Kontrolle B. Bei einer Volatilität von 15 bis 18 % p. a. (rechnerisches Beispiel, keine Annahme über die Indizes) entspricht ΔS = 0,10 rund 1,5 bis 1,8 Prozentpunkten p. a. Die Schwelle soll Vorteile ausschließen, die von nicht modellierten Umsetzungsreibungen aufgezehrt würden, vor allem von **Steuern auf realisierte Gewinne bei jeder Umschichtung** in einem steuerpflichtigen Depot (fallen beim Regelportfolio häufiger an als bei Kontrolle B), Tracking-Differenzen von Faktor-ETFs und Spreads bei Monatswechseln. Sie ist niedriger als in H20 (0,20), weil hier zwei vollinvestierte Aktienportfolios mit ähnlicher Volatilität verglichen werden und kein Wechsel der Risikostruktur (Optionsschreiben gegen Aktie oder Cash) vorliegt. Die Schwelle ist eine Konvention, nicht aus Daten abgeleitet; eine Absenkung nach Renditeeinsicht ist ausgeschlossen. ΔS · σ_Regel wird mitberichtet.
3. **Kosten (identisch für Regelportfolio und Kontrolle B, vorab festgelegt):** (a) 0,10 % des umgeschichteten Volumens je Einheit einseitigen Umschlags, belastet am Umsetzungstag u_m (Spreads und Handelskosten, Vorschlag); (b) pauschal 0,30 Prozentpunkte p. a. gleichmäßig je Handelstag auf das Gewicht jedes Faktorbausteins (TER-Größenordnung, Vorschlag). Bedingungen 1 und 2 gelten nach diesen Kosten.
4. **Kein Tausch gegen Extremrisiko:** maximaler Drawdown und 1-%-Quantil der Tagesrendite des Regelportfolios nicht schlechter als bei Kontrolle B (Punktschätzer).
5. **Robustheit (nur Vorzeichen, keine erneute Signifikanzprüfung):** ΔS bleibt positiv (a) in der Variante „Regime ohne GEX-Regel“ und (b) im Teilfenster ab Live-Beginn der spätesten Reihe nach heutiger Methodik (§4.3).

**Ergebnisformulierungen:** „Die regimegesteuerte Gewichtung schlägt die exposure-gleiche statische Mischung nach Kosten (Indexebene, Evaluation)“ bzw. „kein belastbarer Nachweis“ (ausdrücklich nicht „widerlegt“).

## 6. Sekundäre und deskriptive Auswertungen (ändern die Entscheidung nicht)

- Je Regime: Tage, Episoden, mittlere Episodenlänge; Zahl der Stichtage je Regime; annualisierte Rendite, Volatilität, Sharpe, Sortino je Baustein
- Regelportfolio, Kontrolle A, Kontrolle B, Referenzen: Rendite, Volatilität, Sharpe, maximaler Drawdown, Kalenderjahre, Umschlag p. a., Zahl der Umschichtungen, Kostenbelastung p. a.
- Sensitivitäten: wöchentlicher Takt; Umsetzung mit 5-Tage-Bestätigung; GEX_t statt GEX_(t−1); Regime ohne GEX-Regel; Fenster ab Live-Beginn; Kosten 0 / doppelt; Renditebasis unbereinigt (§4.2); Blocklänge L = 10 und 63; Monatsrenditen-Bootstrap; Ledoit/Wolf-Test als studentisierte Variante
- **Gespiegelte Zuordnung** (w_MOM und w_TSY je Regime vertauscht): rein deskriptiv; zeigt, ob ein Ergebnis von der Richtung der Vorannahmen abhängt

## 7. n_trials und DSR

- DSR-Kandidaten: **3** (je ein Regelportfolio H21a, H21b, H21c gegen seine Kontrolle B). Ebene-1-Tests, Kontrolle A, Referenzen, gespiegelte Zuordnung und Sensitivitäten zählen nicht.
- Stand vor H21: maßgeblich ist der zum Freeze-Zeitpunkt eingefrorene Bestand (Stand im H20-Entwurf: 42 laut `H4_makro_achse.md`, Z. 82; zuzüglich H18 und H20, falls vorher eingefroren). Nach H21: Bestand + 3.
- Primär- und Sekundärfamilie (§5.2) und der DSR-Zähler sind getrennte Größen und werden nicht verrechnet.
- Varianten (andere Gewichte, andere Bausteine, Kombination H21b+c, andere Takte, optimierte Zuordnungen, andere Regionen) sind nur als neue, separat nummerierte Hypothesen zulässig.

## 8. Was aus einem Ergebnis folgen darf

- **Positives Ergebnis H21a:** begründet nur, eine regimegesteuerte Faktorallokation als Konzept für UIQ zu entwerfen (eigene Präregistrierung, Prüf-Branch, Reviewer-Freigabe). Keine Anlageempfehlung, keine automatische Umsetzung.
- **Positives Ergebnis nur in H21b oder H21c:** keine Konzeptfreigabe; Anlass höchstens für eine eigene, neu präregistrierte Hypothese.
- **Kein positives Ergebnis:** keine regimegesteuerte Rotation zwischen diesen Bausteinen auf dieser Grundlage; eine statische Beimischung ist nicht Gegenstand von H21.
- Runde 2 bleibt in jedem Fall unberührt.

## 9. Abbruchkriterien

- **Morningstar-Historie** nicht nach den vier Nachweispflichten in §4.2 belegbar → H21a wird mit dieser Reihe nicht getestet; ohne zulässigen Ersatz vor dem Freeze entfällt H21 als Ganzes (H21b/c setzen TSY voraus).
- Eine Reihe aus §4.2 nicht mit dokumentierter Herkunft und geklärten Nutzungsrechten beschaffbar → kein Freeze für die betroffene Hypothese.
- Renditebasis weder vereinheitlicht noch quantifiziert (§4.2) → kein Freeze.
- Lücken in den verwendeten Tagesrenditen über 0,5 % der Handelstage oder über 5 aufeinanderfolgende Handelstage → kein Freeze (wie H20 Abschnitt 9).
- Weniger als zwei Regime mit mindestens 250 Handelstagen → Ebene 1 nur deskriptiv; Ebene 2 bleibt zulässig, da sie nicht nach Regimen aufteilt (Zahl der Stichtage je Regime wird berichtet).
- Runde 2 nicht abgeschlossen und ausgewertet → kein Freeze.

## 10. Abgrenzung

- **Runde 2:** keine gemeinsamen Daten, kein Einfluss.
- **H18** (Vol-Skalierung): steuert das Gesamtexposure; H21 steuert die Aufteilung zwischen Bausteinen bei vollem Exposure. Keine gemeinsamen Tests.
- **H20** (Optionsschreiben): andere Forschungsfrage und andere Instrumente; H21 übernimmt nur Regimedefinition und Bootstrap-Konstruktion.
- **Quellenregeln** (Pilot Dividendenstrategie): H21 prüft keine aus Interviews abgeleitete Regel; eine spätere Verknüpfung bräuchte eine eigene Präregistrierung.

## 11. Freeze- und Freigabe-Checkliste

- [ ] Methodisches Review von H21 abgeschlossen (vor Beginn der Datenbeschaffung)
- [ ] Morningstar-Historie nach §4.2 (vier Nachweise) belegt oder TSY-Reihe vor dem Freeze ersetzt
- [ ] Runde 2 abgeschlossen und ausgewertet; Reihenfolge gegenüber H5/H6, H18, Phase 4, H19, H20 von Axel festgelegt
- [ ] Vorannahmen in §3.1/§3.2 mit Literatur belegt oder nach Streichregel gesetzt
- [ ] Datenquellen nach §4.2 belegt; Snapshots + SHA-256 + `PROVENIENZ.md`; Renditebasis vereinheitlicht oder quantifiziert
- [ ] Regimedefinition aus H20 abgeglichen und Wortlaut übernommen
- [ ] Kalendergrenzen nach §4.1 bestimmt; Regime an allen Stichtagen und w̄ für Kontrolle B (§3.4) ohne Renditeeinsicht berechnet und festgeschrieben
- [ ] Schwellen und Kosten in §5.3 festgelegt
- [ ] n_trials-Stand mit Belegstellen dokumentiert
- [ ] Externes Review (ChatGPT) der Freeze-Fassung
- [ ] Status auf „eingefroren“ gesetzt, Commit **vor** jeder Auswertung

## Quellen

- Morningstar Indexes, Indexseite Morningstar US Dividend and Buyback (Auflage 25.09.2017, Performance-Beginn 16.06.2006, Rekonstitution jährlich, Rebalancing quartalsweise), https://indexes.morningstar.com/indexes/details/morningstar-us-dividend-and-buyback-FS0000DEJ7 (abgerufen 01.12.2026)
- Morningstar, Construction Rules for the Morningstar US Dividend and Buyback Index (August 2025): Universum Morningstar US Market Index, TSY > 0,1 %, Ausschluss oberste 5 %, Ranking 0,75 · z(Dividendenrendite) + 0,25 · z(Rückkaufrendite), Auswahl bis 50 % der Total Shareholder Payout Dollars, Cap 4,9 %, Sektor ±5 %, keine Verschuldungs- oder Qualitätsfilter, außerplanmäßige Rekonstitution 12/2022, https://indexes.morningstar.com/api/docs/68b1e4f05075c3fdf69ffa0b (abgerufen 01.12.2026)
- Morningstar Indexes, Enhancements to the Morningstar US Dividend and Buyback Index (Methodikänderung 2022), https://indexes.morningstar.com/insights/perspective/blt4e294e14c36cf3de/enhancements-to-the-morningstar-us-dividend-and-buyback-index (via Suche, 01.12.2026)
- Morningstar, Factsheet Morningstar US Dividend and Buyback TR USD, Stand 31.10.2026 (Renditebasis Total Return; Benchmarks Morningstar US Market TR USD und Morningstar Developed Markets GR USD), doc.morningstar.com (abgerufen 01.12.2026)
- Repo-Befunde: wie H20 (Branch `h20-optionsstudie-cboe-entwurf`, Abschnitte 2 und 4)

## Literatur (Suchhinweise, vor dem Freeze gegen die Originale prüfen)

- Daniel, K. & Moskowitz, T. J. (2016). Momentum crashes. Journal of Financial Economics. (Vorannahme POST_PANIC_REVERSION)
- Politis, D. N. & Romano, J. P. (1994). The Stationary Bootstrap.
- Newey, W. K. & West, K. D. (1987). HAC covariance matrix.
- Holm, S. (1979). A Simple Sequentially Rejective Multiple Test Procedure.
- Bailey, D. H. & López de Prado, M. (2014). The Deflated Sharpe Ratio.
- Ledoit, O. & Wolf, M. (2008). Robust performance hypothesis testing with the Sharpe ratio.
- Literatur zu Momentum in ruhigen Aufwärtsphasen, zur Defensivität ausschüttungsstarker Werte in Stressphasen und zu Small-Cap- und Schwellenländer-Beta in Erholungsphasen: noch zu recherchieren (Vorannahmen §3.1, §3.2)
