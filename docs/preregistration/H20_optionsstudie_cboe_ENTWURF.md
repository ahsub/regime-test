# Präregistrierung H20 – Regimeabhängigkeit systematischer Optionsschreibe-Strategien (Cboe PutWrite / BuyWrite)

**Status: ENTWURF · GEPARKT · Rev. H20.0** · 01.12.2026 · **nicht eingefroren · nicht freigegeben**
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

## 1. Fragestellung

**Trägt die UIQ-Regimeklassifikation `classify_regime_v2()` Information darüber, wann eine systematische Optionsschreibe-Strategie (Cash-Secured Put bzw. Covered Call auf den S&P 500) gegenüber Aktienhaltung oder Cash vorzuziehen ist?**

Gemessen an öffentlichen Referenzindizes von Cboe:

- **PUT** – Cboe S&P 500 PutWrite Index (systematisch verkaufte SPX-Puts, mit T-Bills besichert)
- **BXM** – Cboe S&P 500 BuyWrite Index (S&P 500 gehalten, systematisch verkaufte SPX-Calls)

**Was H20 ausdrücklich nicht leistet:**

- **Keine Nachbildung von UIQ-Strategien oder Axels Trades.** PUT und BXM sind regelgebundene Indexstrategien auf den Gesamtindex (monatlicher Roll, eigene Strike-Regeln). UIQ-Strategien wie `csp_wheel`, `atmna` oder `cc` arbeiten mit Einzeltiteln, anderen Strikes und Laufzeiten, Ereignisrisiken und Übernahmen. Ein Ergebnis für PUT/BXM ist **keine** Aussage über diese Strategien.
- **Keine Long Calls.** Sie haben eine andere Risikostruktur und bräuchten Optionshistorien, die PUT/BXM nicht abbilden.
- **Keine Handelsregel und keine Allokationsoptimierung.** Es wird nicht nach Regimen umgeschichtet; geprüft wird nur, ob sich die bedingten Renditeunterschiede zwischen den Regimen unterscheiden.
- **Keine Kalibrierung:** Schwellen und Regeln von `classify_regime_v2()` bleiben unverändert (Abschnitt 2).

## 2. Regimezuordnung (vorab festgelegt, unverändert)

- Funktion `classify_regime_v2(vix, vix3m, gex)` wie in `compare_approaches_final_v2.py` (Stand `main` `2e060b0`): Verhältnis q = VIX3M/VIX; q < 0,98 → STRESS_UNSTABLE; 0,98 ≤ q < 1,05 → POST_PANIC_REVERSION; sonst BULL_FRAGILE bei VIX > 25, andernfalls BULL_QUIET; ist GEX < 0, wird BULL_* zu STRESS_UNSTABLE. Fehlt VIX oder VIX3M → NEUTRAL.
- Eingaben am Schluss von Tag t: VIX- und VIX3M-Schlusskurs (Cboe), GEX von SqueezeMetrics zum Datum t.
- **Timing:** Das Regime von Tag t gilt für die Renditen von Tag t+1.
- NEUTRAL-Tage werden ausgeschlossen und ihre Anzahl berichtet.
- **Herkunft der Schwellen:** 0,98 / 1,05 / 25 stammen nicht aus dem Optimierungsraster `optimize_classify_regime.py` (Bestwert dort 0,94 / 1,02 / 25). Ob sie in UIQ ursprünglich an Daten kalibriert wurden, die sich mit dem Evaluationsfenster überschneiden, ist ungeklärt (Übergabe 30.11.2026). Die Auswertung ist deshalb eine **Evaluation**, keine unabhängige Out-of-Sample-Validierung.
- **Unabhängigkeit von Runde 2:** H20 verwendet keine Track-Record-Daten, keine Signale und keine Inhalte aus `uiq-archive`. Das Evaluationsfenster endet vor dem Stichprobenbeginn von Runde 2 (Abschnitt 4).

## 3. Hypothesen und Primärkriterium

Für ein Instrument X und eine Vergleichsreihe Y sei d_t = r_X,t − r_Y,t (einfache Tagesrenditen) und R_(t−1) das Regime des Vortags. Primärmodell je Hypothese:

d_t = Σ_R β_R · 1{R_(t−1) = R} + e_t

mit Newey-West-Standardfehlern (Lag 10, Vorschlag; endgültig beim Freeze). **Primärtest:** Wald-Test H0: alle β_R gleich (Regimeabhängigkeit), über die nach Abschnitt 6 zulässigen Regime.

| Hypothese | X | Y | Primärtest |
|---|---|---|---|
| **H20a** PutWrite gegenüber Buy & Hold | PUT | SPX Total Return | Wald-Test auf Regimeabhängigkeit von d_t |
| **H20b** BuyWrite gegenüber Buy & Hold | BXM | SPX Total Return | Wald-Test auf Regimeabhängigkeit von d_t |
| **H20c-PUT** PutWrite gegenüber Cash | PUT | T-Bill (Tagesrate) | Wald-Test auf Regimeabhängigkeit von d_t |
| **H20c-BXM** BuyWrite gegenüber Cash | BXM | T-Bill (Tagesrate) | Wald-Test auf Regimeabhängigkeit von d_t |

- **Mehrfachtest:** vier Primärtests, Holm-Korrektur, α = 0,05 (familienweise innerhalb von H20).
- **Ergebnisformulierung:** „Regimeabhängigkeit statistisch nachgewiesen“ genau dann, wenn der Holm-korrigierte Wald-Test ablehnt; sonst „kein belastbarer statistischer Nachweis“ (ausdrücklich nicht „widerlegt“).
- **Warum Mittelwertdifferenzen statt Sharpe als Primärgröße:** Sharpe-Quotienten über nicht zusammenhängende Regimetage und Drawdowns über Regimewechsel hinweg haben keine saubere Standard-Inferenz. Risikoadjustierte Kennzahlen gehen deshalb als vorab festgelegte Sekundärgrößen mit Bootstrap-Intervallen ein (Abschnitt 5). **Entscheidungspunkt für das Review:** ob ein risikoadjustierter Primärtest (z. B. Sharpe-Differenz je Regime mit Block-Bootstrap) stattdessen primär sein soll; dann ändert sich die Zahl der Primärtests.

## 4. Daten, Zeitfenster und Grenzen der Evidenz

**Evaluationsfenster (Vorschlag, beim Freeze festzulegen):** 02.05.2011 (erster GEX-Wert in `data/DIX.csv`) bis **06.11.2026** (letzter Handelstag vor dem Stichprobenbeginn von Runde 2 am 09.11.2026). Das Fenster wird vor jeder Sichtung von Renditen nach Regimen festgelegt und nicht verschoben.

**Datenquellen (Freeze-Voraussetzung):**

| Reihe | Quelle | Stand im Repo | Vor dem Freeze zu klären |
|---|---|---|---|
| PUT | Cboe, Tagesschluss | `data/PUT_History.csv` (täglich erst ab 2007, davor vereinzelte Punkte; keine Herkunftsdatei) | Abrufweg (Cboe-Schema `daily_prices/PUT_History.csv`, aus der Session nicht erreichbar), Nutzungsbedingungen, Revisionen, neuer Snapshot |
| BXM | Cboe, Tagesschluss | `data/BXM_History.csv` (täglich ab 22.03.2002; keine Herkunftsdatei) | wie PUT |
| SPX Total Return | z. B. S&P 500 Total Return Index | nicht vorhanden | Quelle und Indexidentität; muss zur Berechnungsbasis von PUT/BXM passen |
| T-Bill | FRED DTB3 (Konstruktion wie H6 Abschnitt 3) | — | Übernahme der H6-Regeln |
| VIX, VIX3M | Cboe | `data/VIX_History.csv`, `data/VIX3M_History.csv` (VIX3M ab 18.09.2009) | neuer Snapshot mit Herkunft |
| GEX | SqueezeMetrics `DIX.csv` | `data/DIX.csv` (ab 02.05.2011) | Nutzungsbedingungen; Veröffentlichungszeitpunkt (Point-in-Time) |

- Je Quelle vor dem Freeze: Abrufdatum, SHA-256, `PROVENIENZ.md` unter `data/raw/<quelle>/<datum>/`.
- **Indexmethodik vor dem Freeze aus den Cboe-Methodikdokumenten belegen:** ob BXM Dividenden enthält und wie die T-Bill-Verzinsung im PUT berechnet wird. Davon hängt die faire Vergleichsreihe (Total Return statt Preisindex) ab.
- **Nicht verwenden:** `data/market_data.csv` und alle daraus abgeleiteten Dateien. `prepare_data.py` füllt mit `ffill().bfill()`; VIX3M (ab 18.09.2009) und DIX/GEX (ab 02.05.2011) stehen dort mit rückwärts aufgefüllten Werten bis 1990 (Befund 01.12.2026, zu K10).
- **Point-in-Time GEX:** Wann SqueezeMetrics den GEX-Wert für Tag t veröffentlicht, ist nicht belegt. Sensitivität (sekundär, Abschnitt 5): GEX um einen Handelstag verzögert sowie Regime ohne GEX-Regel (nur VIX3M/VIX und VIX).
- **Kosten:** PUT und BXM enthalten keine Transaktionskosten. Aussagen über Umsetzbarkeit sind ausgeschlossen; Kosten werden nur deskriptiv diskutiert.
- **Stressphasen** (z. B. 2020, 2022): rein deskriptiv, kein Entscheidungskriterium.
- **Kapitalbasis:** PUT ist voll besichert (Kapital = Nominal), BXM und SPX-TR sind voll investiert, Cash ist die T-Bill-Reihe. Alle Reihen stehen damit auf derselben Kapitalbasis ohne Hebel; Abweichungen aus der Indexmethodik werden vor dem Freeze dokumentiert.

## 5. Sekundäre und deskriptive Auswertungen (ändern die Entscheidung nicht)

Vorab festgelegt, je Regime und für PUT, BXM, SPX-TR und T-Bill:

- Anzahl Tage und Regime-Episoden; mittlere Episodenlänge
- annualisierte Rendite und Volatilität; Sharpe- und Sortino-Quotient je Regime mit Konfidenzintervallen aus einem stationären Block-Bootstrap (Blocklänge beim Freeze festlegen)
- Verteilung der Tagesrenditen (Quantile 1 %, 5 %, 50 %, 95 %, 99 %), Anteil positiver Tage
- maximaler Drawdown der aneinandergehängten Regimetage (ausdrücklich als Hilfsgröße gekennzeichnet, da Episoden zerschnitten werden)
- Sensitivitäten: GEX verzögert; Regime ohne GEX-Regel; Fenster ab 2007 nur mit VIX3M/VIX-Regel (GEX fehlt dort)

## 6. Zulässigkeit einzelner Regime (vor dem Freeze anwendbar ohne Renditeeinsicht)

- Ein Regime geht nur in den Wald-Test ein, wenn es im Evaluationsfenster mindestens **250 Handelstage** umfasst. Kleinere Regime werden nur deskriptiv berichtet.
- Die Regimehäufigkeiten dürfen vor dem Freeze berechnet werden, weil sie nur aus VIX, VIX3M und GEX entstehen und keine Renditen von PUT, BXM, SPX-TR oder T-Bill enthalten. Ihre Berechnung wird mit Datum im Laufprotokoll vermerkt.

## 7. Mehrfachtest- und DSR-Regel

- H20 zählt mit **4 Primärtests** zur kumulierten Hypothesenfamilie von `regime-test`. Der kumulierte Zähler steht bei n_trials = 42 (Beleg: `docs/preregistration/H4_makro_achse.md`, Z. 82: 5 + 16 + 16 + 5 = 42, konservative Obergrenze). Die geparkten Entwürfe H18 und H19 sind darin noch nicht enthalten; der Stand wird beim Freeze aktualisiert.
- Varianten (andere Indizes wie PUTY/BXMD, andere Fenster, andere Regimeschwellen, Monats- statt Tagesrenditen) sind **keine** freien Alternativen, sondern nur als neue, separat nummerierte Hypothesen zulässig.

## 8. Was aus einem Ergebnis folgen darf

- **Nachweis der Regimeabhängigkeit:** begründet nur, ein Konzept für eine „Options Decision Engine“ zu entwerfen – ausschließlich im separaten Options-Modul, ausschließlich EIC, ohne Orderempfehlung und ohne automatische Ausführung. Es begründet keine Aussage über einzelne UIQ-Strategien und keine Public-Ausgabe.
- **Kein Nachweis:** keine regimebasierte Strategieauswahl zwischen Optionsschreiben, Aktienhaltung und Cash auf dieser Grundlage.
- In beiden Fällen bleibt Runde 2 unberührt.

## 9. Abbruchkriterien

- PUT, BXM, SPX-TR, T-Bill, VIX, VIX3M oder GEX nicht mit dokumentierter Herkunft und geklärten Nutzungsbedingungen beschaffbar → kein Freeze.
- Indexmethodik von PUT/BXM nicht belegbar (Dividenden, Verzinsung) → kein Freeze.
- Weniger als zwei Regime erfüllen die 250-Tage-Regel → H20 nur deskriptiv, kein Primärtest.
- Runde 2 nicht abgeschlossen und ausgewertet → kein Freeze.

## 10. Abgrenzung

- **Runde 2:** keine gemeinsamen Daten, kein Einfluss auf Stichprobe, Hypothesen oder Auswertung.
- **Phase 4:** H20 ist keine Prognosefrage zur Volatilität und setzt den Phase-4-VIX-Benchmark nicht voraus.
- **H18** (Vol-Skalierung) und **H19** (Kursregime-Benchmark): andere Fragestellungen; keine gemeinsamen Primärtests.
- **SUITE.md-Backlog** „UIQ Options Decision Engine – Evidenzprüfung“: H20 ist dessen einzige vorgesehene Evidenzgrundlage.

## 11. Freeze- und Freigabe-Checkliste

- [ ] Runde 2 abgeschlossen und ausgewertet
- [ ] Datenquellen nach Abschnitt 4 belegt; Snapshots + SHA-256 + `PROVENIENZ.md`
- [ ] Indexmethodik PUT/BXM belegt; SPX-TR-Vergleichsreihe festgelegt
- [ ] Evaluationsfenster festgelegt
- [ ] Regimehäufigkeiten berechnet (Abschnitt 6), zulässige Regime festgelegt
- [ ] Newey-West-Lag und Bootstrap-Blocklänge festgelegt
- [ ] Entscheidungspunkt Primärgröße (Abschnitt 3) im Review entschieden
- [ ] n_trials-Stand aktualisiert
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
- Methodikdokumente von Cboe zu PUT und BXM (Indexberechnung, Roll, Dividenden, Verzinsung).
