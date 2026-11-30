# Präregistrierung H19 – Kursbasierte Regime-Pipeline `financial-dynamics` als Benchmark-Kandidat für Phase 4

**Status: ENTWURF · GEPARKT · Rev. H19.0** · 30.11.2026 · **nicht eingefroren · nicht freigegeben**
Nummer **vorläufig**: H19 ist am 30.11.2026 auf keinem Branch belegt (geprüft: `main`, `h5-saisonalitaet-entwurf`, `ludwig-praereg-entwurf`, `pcr-daily-loader`, `review-evalprotokoll-v1.0`, `docs/literatur-readme-marketstate-review`). Vor dem Commit erneut gegen alle Branches prüfen.

**Forschungsentwurf. Keine Aussage über UIQ, keine Produktionsanforderung, keine UIQ-Integration, kein Public-Output.** Dieser Entwurf erzeugt keine Implementierungsfreigabe. Freigabe erst nach Vorliegen der Phase-4-Präregistrierung („Prognose statt Timing“, VIX allein als Benchmark) und per dokumentiertem Go/No-Go (Abschnitt 12). Bis dahin: **kein Code, kein Auswertungs-Snapshot, keine Installation im Projekt-Environment.**

Herkunft der Idee: externe Übersicht zu GitHub-/PyPI-Projekten für Marketstate-Analysen (30.11.2026). **Aus dieser Übersicht und aus dem README des Pakets wird keine Zahl und kein Erfolgskriterium übernommen** (insbesondere nicht die dort genannte Trefferquote von 80,6 %, siehe Abschnitt 3.7).

Architektur analog H18. Vor dem Einfrieren darf dieses Dokument überarbeitet werden, **solange keine Daten des Evaluationsfensters ausgewertet wurden**. Nach dem Einfrieren: Änderungen nur als neue, separat nummerierte Hypothese (H19b …), die bei n_trials mitzählt.

## 1. Fragestellung

**Liefert die Stress-Wahrscheinlichkeit einer rein kursbasierten, kausal betriebenen Regime-Pipeline (`financial-dynamics` 1.0.0, Standardkonfiguration, nur SPY-Tagesdaten) einen inkrementellen Prognosewert für die künftige Volatilität über den eingefrorenen Phase-4-VIX-Benchmark hinaus?**

Zweitfrage (sekundär, Abschnitt 7): Hat die volatilitätsstrukturbasierte Logik von `classify_regime_v2()` einen Mehrwert gegenüber dieser kursbasierten Regime-Pipeline?

Einordnung: H19 ist ein **Benchmark-Kandidat**, kein Kandidat für eine UIQ-Komponente. Die Pipeline nutzt ausschließlich Schlusskurse. Sie bildet damit die Gegenposition zu einer Regime-Logik, die auf der Volatilitätsstruktur (VIX/VVIX/SKEW/PCR/Laufzeitstruktur) beruht.

Bewusst **nicht** Teil von H19:

- keine Kalibrierung, kein Neuanpassen der Zentroide, keine Hyperparameter-Suche (Module `calibration/centroid_fitter.py` und `calibration/hyperparameter_tuner.py` werden nicht verwendet);
- keine Cross-Asset-Variante (`ref_*_close`-Spalten); sie wäre eine eigene Hypothese;
- keine Nutzung von `forecast()` (Begründung Abschnitt 3.5);
- keine Handelsregel, keine Positionsgrößen, keine Optionsstrategien;
- kein Ersatz oder Umbau von `classify_regime_v2()`.

## 2. Regeln (vor dem Freeze festzuschreiben, nicht optimiert)

- **Paket:** `financial-dynamics==1.0.0` (PyPI, MIT, Maintainer: ein Einzelentwickler, ein einziges Release vom 12.05.2026, ohne Provenienz-Attestierung). Installation nur aus dem Wheel `financial_dynamics-1.0.0-py3-none-any.whl` mit festgeschriebenem SHA-256 (am 30.11.2026 beobachtet: `0cdab69657bf0661489495a429babb7586fcd187e0bbd8d2c8fade08b5b170df`) in einer isolierten Umgebung; Extras `[data]` und `[dashboard]` werden **nicht** installiert (kein yfinance-Abruf aus dem Paket).
- **Konfiguration:** `PipelineConfig()` unverändert (Werte siehe `config.py` des Pakets: EWMA-Span 20, Trendfenster 14, Drawdown-Fenster 60, Korrelations-/Schockfenster 20, z-Score-Normalisierung über 252 Tage, Temperatur 1,0, Dirichlet-Prior 10, Lernrate 0,05, Hysterese 0,15, Mindestpersistenz 5, Mehrheitsfenster 10). Die vollständige Konfiguration wird beim Freeze als YAML-Dump mit Hash abgelegt.
- **Eingabe:** SPY-Tagesbalken (Open, High, Low, Close, Volume). Volume wird von der Pipeline verlangt, geht aber in kein Merkmal ein.
- **Betrieb:** ausschließlich kausal über `step()` bzw. `run()` auf der vollständigen Reihe ab Historienbeginn; keine Abschnitte, keine Neustarts innerhalb des Fensters.
- **Prognosegröße (eine einzige, fest):** P_stress,t = `post_prob_RISK_OFF` + `post_prob_VOLATILE_TREND` am Schluss von Tag t.
- **Einschwingphase:** Merkmale entstehen ab Balken 61 (`warmup_bars` = 61); der Normalisierer erreicht sein volles 252-Tage-Fenster erst 252 Balken später. Die ersten **313 Handelstage** ab Historienbeginn gehen nicht in die Auswertung ein.
- **Timing:** P_stress,t wird nur für Zielgrößen verwendet, die frühestens mit Tag t+1 beginnen.

## 3. Befunde aus der Quellcode-Sichtung (30.11.2026, Wheel 1.0.0, nicht ausgeführt)

Diese Befunde sind beim Freeze gegen das festgeschriebene Wheel erneut zu prüfen.

3.1 **Kausalität:** Alle Indikatoren in `phase0_features/indicators.py` sind rückwärtsgerichtete Rolling- bzw. EWMA-Schätzer. In keiner Datei des Pakets fanden sich `shift(-…)` oder `center=True`. Der Betrieb über `step()` verarbeitet Balken einzeln. Das ist eine Sichtprüfung und **kein** Nachweis; maßgeblich ist der Abschneidetest (Abschnitt 10).

3.2 **Zentroide:** fest von Hand gesetzt (`RegimeConfig.centroids`), nicht aus Daten angepasst. Mit der Standardkonfiguration entsteht deshalb keine In-Sample-Anpassung innerhalb von `regime-test`. Auf welchen Daten der Autor die Werte gewählt hat, ist nicht dokumentiert. Die Auswertung ist daher eine **Evaluation**, keine unabhängige Out-of-Sample-Validierung.

3.3 **Trendmerkmal ohne Richtung:** `compute_trend_strength` liefert den **Betrag** der normierten Regressionssteigung. „CALM_TREND“ umfasst damit auch gleichmäßige Abwärtstrends. Die Regimenamen werden in der Auswertung nicht als Bull/Bear-Aussage gelesen.

3.4 **Relative Normalisierung:** z-Score über die letzten 252 Tage, anschließend Sigmoid. Die Regime sind damit relativ zum Vorjahr definiert. Nach langen ruhigen Phasen erscheinen moderate Ausschläge als Stress, nach Stressjahren wird Stress abgeschwächt. Das ist eine Eigenschaft des Benchmarks und wird deskriptiv berichtet, nicht korrigiert.

3.5 **Übergangsmatrix:** Startwert 2,5 Pseudo-Zählungen je Zelle, Zuwachs 0,05 je beobachtetem Übergang, gezählt auf dem unstabilisierten dominanten Regime; die Posterior-Gewichtung verwendet die bereits um den aktuellen Übergang aktualisierte Matrix (kein Look-ahead, da der aktuelle Übergang zum Zeitpunkt t bekannt ist). Die Matrix bewegt sich nur langsam vom Gleichverteilungs-Prior weg. `forecast()` ist deshalb für H19 nicht vorgesehen.

3.6 **Merkmale überwiegend volatilitätsgetrieben:** EWMA-Volatilität, Kurtosis (Ein-Asset-Ersatz für „correlation stress“), Schockintensität, Drawdown. Eine hohe Korrelation von P_stress mit dem VIX ist zu erwarten. Deshalb ist nur der **inkrementelle** Test sinnvoll.

3.7 **Angabe 80,6 %:** `benchmarks/runner.py` misst Trefferquoten gegen vom Nutzer übergebene Labels; die mitgelieferten Baselines erzeugen Labels aus Volatilitätsquantilen. Die README-Angabe nennt weder Datensatz noch Labels und ist **nicht** verwendbar.

3.8 **Fehler im kursierenden Beispielcode:** Das Beispiel gibt als „Konfidenz“ stets `post_prob_CALM_TREND` aus, unabhängig vom erkannten Regime. Für H19 ohne Belang, da P_stress fest definiert ist.

## 4. Daten und Datenherkunft (Freeze-Voraussetzung)

- SPY-Tagesbalken OHLCV, VIX-Schlusskurse (Cboe Daily Prices, vorhandener Snapshot-Mechanismus), dieselbe Quelle wie die Phase-4-Präregistrierung.
- Je Quelle: Abrufdatum, SHA-256, `PROVENIENZ.md` unter `data/raw/<quelle>/<datum>/`; Indexidentität, Historienbeginn, Behandlung von Feiertagen und Lücken.
- **Adjustierung:** Die Pipeline arbeitet mit einfachen Renditen aus `close`. Vor dem Freeze festlegen, ob dividenden-/splitbereinigte oder unbereinigte Schlusskurse verwendet werden, und begründen. Rückwärtsadjustierung darf keine Zukunftsinformation in Merkmale tragen; OHLC müssen konsistent adjustiert sein.
- **Nicht** verwendet werden Tageswerte aus dem UIQ-Nachtarchiv (`uiq-archive`).

## 5. Zielgröße, Zeitfenster und Grenzen der Evidenz

- **Zielgröße, Verlustfunktion, Evaluationsfenster und Marktperioden werden aus der Phase-4-Präregistrierung übernommen** (liegt in `docs/preregistration/` noch nicht vor; offene Punkte K3/K7/K17 in `docs/literatur/README.md`). Bis dahin Platzhalter.
- Vorschlag zur Diskussion im Review (nicht festgelegt): realisierte annualisierte SPY-Volatilität der Tage t+1 … t+21 (log. Schluss-zu-Schluss), RV_fwd,t.
- Überlappende 21-Tage-Zielgrößen erzeugen autokorrelierte Fehler; jede Inferenz verwendet HAC-Standardfehler bzw. Blockverfahren (Abschnitt 6).
- **Stressphasen** (z. B. 2008, 2020, 2022): deskriptiv, kein Entscheidungskriterium.

## 6. Primärkriterium (vor dem Freeze festgelegt, nicht nach Ergebnis wählbar)

Vorschlag, endgültig erst nach Abgleich mit dem Testdesign der Phase-4-Präregistrierung:

- **Encompassing-Regression:** RV_fwd,t = a + b · VIX_t + c · P_stress,t + e_t, mit VIX_t in derselben Einheit wie in der Phase-4-Benchmarkdefinition.
- H0: c ≤ 0 · H1: c > 0, einseitig, α = 0,05; Newey-West-Standardfehler mit Lag 20 (Überlappung 21 Tage).
- Ergänzend für die Prognosebewertung außerhalb der Regression: Vergleich der Prognoseverluste „VIX-Benchmark“ vs. „VIX-Benchmark + P_stress“ mit dem in Phase 4 festgelegten Test (dort vorgesehen: Diebold-Mariano bzw. Giacomini-White).
- **Ergebnisformulierung:** „Inkrementeller Prognosewert über den VIX-Benchmark statistisch nachgewiesen“ genau dann, wenn H0 abgelehnt wird; sonst „kein belastbarer statistischer Nachweis“ (ausdrücklich nicht „widerlegt“).

## 7. Sekundäre und deskriptive Auswertungen (ändern die Entscheidung nicht)

- **Gegenprobe zur Vol-Struktur:** dieselbe Regression mit `classify_regime_v2()`-Stresszuständen statt P_stress und mit beiden gemeinsam. Frage: Trägt `classify_regime_v2()` Information über P_stress hinaus? Kodierung der `classify_regime_v2()`-Zustände vor dem Freeze festlegen.
- Korrelation P_stress ↔ VIX (Niveau und Änderungen); Varianzinflationsfaktor in der Regression.
- Regimeverteilung, Wechselhäufigkeit, mittlere Verweildauer je Regime; Kreuztabelle `risk_adjusted_regime` × `classify_regime_v2()`.
- Verhalten in den Stressphasen aus Abschnitt 5 (Vorlauf/Nachlauf von P_stress gegenüber VIX-Spitzen), rein beschreibend.

## 8. Mehrfachtest- und DSR-Regel

- H19 zählt mit **1 Kandidaten** zur kumulierten Hypothesenfamilie von `regime-test`; laut `docs/literatur/README.md` steht der gemeinsame Zähler derzeit bei n_trials = 42.
- Verwandter Kandidat: die am 18.10.2026 vorgemerkte naive Preis-Regime-Baseline (drei Zustände aus 20-Tage-Rendite ±5 %, Übergangsmatrix mit Stride-Sampling, Signal P(bull) − P(bear)), bisher ohne Nummer und ohne Eintrag im Repo. Werden beide als Preis-Benchmarks in Phase 4 geführt, gilt eine gemeinsame Korrekturregel für die Primär-p-Werte, festgelegt **vor** dem Freeze (Vorschlag: Holm).
- Andere Konfigurationen, die Cross-Asset-Variante oder kalibrierte Zentroide sind **keine** freien Alternativen, sondern nur als neue, separat nummerierte Hypothesen zulässig.

## 9. Prior Research und Selektionskontext (Freeze-Voraussetzung)

Vor dem Freeze in `docs/preregistration/H19_prior_research.md` zu dokumentieren: Herkunft der Zentroid- und Fensterwerte des Pakets (Autor anfragen oder als „unbekannt“ festhalten), vorhandene Auswertungen im Repository `jmiaie/financial-dynamics-model`, Datenzeitraum solcher Auswertungen. Literatur zu Encompassing- und Prognosevergleichstests ist **vor Verwendung gegen die Originale zu prüfen**; die Angaben unten sind nur Suchhinweise.

## 10. Abbruchkriterien

- **Abschneidetest nicht bestanden:** Die Ausgabe für Tag t muss bitgleich bleiben, wenn alle Daten nach t entfernt werden (Stichprobe mindestens 50 zufällige Tage, fester Seed). Abweichung → Abbruch vor jeder Auswertung.
- Wheel-Hash weicht vom festgeschriebenen Wert ab oder das Paket ist nicht mehr beziehbar → Abbruch (keine Ersatzversion ohne neue Hypothesennummer).
- Das Paket lädt zur Laufzeit Netzwerkressourcen oder schreibt außerhalb des Arbeitsverzeichnisses → Abbruch, Befund dokumentieren.
- Phase-4-Präregistrierung definiert keine kontinuierliche Volatilitätszielgröße, an die P_stress anschließbar ist → kein Freeze; H19 neu formulieren.
- SPY- oder VIX-Historie nicht mit dokumentierter Herkunft beschaffbar → Abbruch.

## 11. Abgrenzung

- Zu **Phase 4:** H19 setzt den Phase-4-VIX-Benchmark voraus und prüft nur, ob eine kursbasierte Regimegröße darüber hinaus Information trägt.
- Zu **H18:** H18 ist eine Allokationsfrage mit beobachtbarer Volatilität; H19 ist eine Prognosefrage ohne Handelsregel.
- Zu **H10 (Change-Point)** und **H11 (Hurst):** andere Methodenklassen, keine Überschneidung.
- Zu **UIQ:** keine Übernahme von Code, Regimenamen oder Schwellen in UIQ, unabhängig vom Ergebnis. Ein positives Ergebnis begründet höchstens eine eigene, neu zu präregistrierende Folgehypothese.

## 12. Freeze- und Freigabe-Checkliste

- [ ] Phase-4-Präregistrierung eingefroren; Zielgröße, Verlustfunktion, Fenster, Marktperioden und Testverfahren übernommen
- [ ] Go/No-Go für H19 dokumentiert
- [ ] Nummer H19 gegen alle Branches bestätigt
- [ ] Wheel `financial_dynamics-1.0.0-py3-none-any.whl` mit SHA-256 abgelegt; Konfigurations-Dump mit Hash
- [ ] Befunde Abschnitt 3 gegen das festgeschriebene Wheel erneut geprüft
- [ ] Abschneidetest (Abschnitt 10) implementiert und bestanden, **bevor** Zielgrößen berechnet werden
- [ ] Adjustierungsregel der Kursdaten festgelegt (Abschnitt 4)
- [ ] Kodierung der `classify_regime_v2()`-Zustände für Abschnitt 7 festgelegt
- [ ] Gemeinsame Korrekturregel mit der naiven Preis-Regime-Baseline festgelegt (Abschnitt 8)
- [ ] `H19_prior_research.md`
- [ ] Datenquellen belegt, Snapshot + SHA-256 + `PROVENIENZ.md`
- [ ] Externes Review des Entwurfs
- [ ] Status auf „eingefroren“ gesetzt, Commit **vor** jeder Auswertung des Evaluationsfensters

## Quellen

- PyPI: `financial-dynamics` 1.0.0, https://pypi.org/project/financial-dynamics/ (abgerufen 30.11.2026)
- Repository: https://github.com/jmiaie/financial-dynamics-model (laut PyPI; Inhalt nicht geprüft)
- Quellcode-Sichtung: Wheel 1.0.0 von PyPI, Dateien `pipeline.py`, `config.py`, `phase0_features/{feature_engine,indicators,normalizer}.py`, `phase1_regimes/centroid_engine.py`, `phase2_transitions/{transition_engine,bayesian_update}.py`, `phase3_stabilization/stabilizer.py`, `calibration/centroid_fitter.py`, `benchmarks/{runner,baselines}.py`

## Literatur (Suchhinweise, vor dem Freeze gegen die Originale prüfen)

- Diebold, F. X. & Mariano, R. S. (1995). Comparing Predictive Accuracy.
- Harvey, D. I., Leybourne, S. J. & Newbold, P. (1998). Tests for Forecast Encompassing.
- Giacomini, R. & White, H. (2006). Tests of Conditional Predictive Ability.
- Newey, W. K. & West, K. D. (1987). A Simple, Positive Semi-Definite, Heteroskedasticity and Autocorrelation Consistent Covariance Matrix.
