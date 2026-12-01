# Präregistrierung H21 – Regimegesteuerte Gewichtung zwischen Total-Shareholder-Yield und Momentum (mit sekundären Erweiterungen Small Caps und Schwellenländer)

**Status: ENTWURF · GEPARKT · Rev. H21.6** · 02.12.2026 · **auf Prüf-Branch `h21-faktorrotation-entwurf` committet · nicht auf `main` · nicht eingefroren · nicht zur Datenauswertung freigegeben · keine Datenbeschaffung, keine Portfolioauswertung**
Nummer **vorläufig**: H21 war am 01.12.2026 vor Anlage dieses Entwurfs auf keinem anderen Branch belegt (geprüft: `main` `2e060b0`, `h5-saisonalitaet-entwurf`, `h19-financial-dynamics-entwurf`, `h20-optionsstudie-cboe-entwurf`, `ludwig-praereg-entwurf`, `pcr-daily-loader`, `review-evalprotokoll-v1.0`, `review-evalprotokoll-nachtrag-1`, `docs/literatur-readme-marketstate-review`). Seit 02.12.2026 ist H21 durch den Prüf-Branch `h21-faktorrotation-entwurf` belegt (Commits H21.1 `f49bfa0`, H21.2 `56ba90e`, H21.3 `3cb18ef`, H21.4 `c29a0d8`, H21.5 `5debe94`, danach H21.6). Vor einem Merge nach `main` erneut prüfen, ob die Nummer anderweitig vergeben wurde.

**Forschungsentwurf. Keine Aussage über UIQ, keine Produktionsanforderung, keine UIQ-Integration, kein Public-Output, keine Anlageempfehlung.** Dieser Entwurf erzeugt keine Implementierungsfreigabe.

| Arbeit | Status |
|---|---|
| Track Record Runde 2 | laufend, unverändert; von H21 unberührt |
| Diese Präregistrierung | methodisches Review läuft; Dokumentations-Commits nur auf dem Prüf-Branch (zulässig als reiner Prüfstand ohne Kurs- oder Ergebnisdaten); **kein Merge nach `main`, kein Freeze-Termin, keine Datenbeschaffung, keine Berechnung historischer Regime-Portfolios** vor Abschluss der Reviews. Ein Commit auf dem Prüf-Branch ist **keine** methodische Freigabe. |
| Primärauswertung (präregistrierter Evaluationstest) | **nicht freigegeben** |
| Produktionsänderungen | keine |

**Voraussetzung für Freeze und Auswertung:** methodische Reviews abgeschlossen; Nachweise nach §2.3 (GEX) und §4.2 (Morningstar-Historie) erbracht; Runde 2 abgeschlossen und ausgewertet (wie H20). Die Reihenfolge gegenüber H5/H6, H18, Phase 4, H19 und H20 legt Axel fest.

**Herkunft der Idee:** Chat vom 01.12.2026 zu einem WELT-Artikel über Total-Shareholder-Yield-Strategien und zum Morningstar US Dividend and Buyback Index. Axels Entscheidung vom selben Tag: die Kombination Total-Shareholder-Yield + Momentum als eigene Testregel anlegen, **gewichtet über das Regime-Signal statt über feste Quoten**; Small Caps und Schwellenländer als zusätzliche Tests. Der Informationsstand bei Abfassung ist in §4.4 vollständig offengelegt; die Forschungsfrage ist **dateninformiert ausgewählt** (§4.4, §7).

Architektur analog H18/H20. Vor dem Einfrieren darf dieses Dokument überarbeitet werden, **solange keine Tagesrenditen der Reihen aus §4 nach Regimen oder nach Regelportfolios ausgewertet wurden** und unter Beachtung der Sperrregel in §4.4. Nach dem Einfrieren: Änderungen nur als neue, separat nummerierte Hypothese (H21′ …), die bei n_trials mitzählt.

**Revisionen:**
- H21.0 (01.12.2026): Erstfassung (lokal, nicht committet).
- H21.1 (01.12.2026, erstes Review ChatGPT vom 01.12.2026): H21a einziger Primärtest; vollständige Gewichtstabellen; Kontrolle B zeitgewichtet; Nachweispflichten Morningstar; Stichtag/Umsetzung ohne Look-ahead; Blocklänge 21; Begründung ΔS; Sperrregel und Offenlegung des Informationsstands. H21.1 bleibt unverändert lokal als Review-Ausgangsbasis erhalten (SHA-256 `4a80fcf3d7a870aaa3e46af5428cc67a872de8fac4f53af8a38fb4fbfffcc331`).
- H21.2 (01.12.2026, zweites Review ChatGPT vom 01.12.2026, Befunde K1–K9 und Kleinpunkte): (K1) Kontrolle B als **zielgewicht-gematcht** bezeichnet; realisierte Durchschnittsgewichte beider Portfolios und deren Differenz werden berichtet; Sensitivität B′ mit realisiert gematchtem Exposure, ausdrücklich nie Primärkontrolle (§3.4). (K2) Primärinferenz = Bootstrap der realisierten täglichen Nettorenditen beider Portfolios (Variante A) mit vollständiger Spezifikation einschließlich p-Wert; Bootstrap der Faktorreihen mit Neukonstruktion (Variante B) nur als explorative Robustheitsanalyse (§5.2). (K3) Zeitliche Zuordnung der EM-Renditen festgelegt; H21c bis zum Zeitstempel-Nachweis nicht einfrierbar (§4.3). (K4) Bezeichnung „konfirmatorisch“ durch „primärer, präregistrierter Evaluationstest“ ersetzt (§§1, 5). (K5) Aufstellung der explorativ betrachteten Alternativen für die DSR-Einordnung (§7). (K6) fünfte Nachweispflicht: Indexkontinuität und Verkettung (§4.2). (K7) Verfügbarkeits-, Revisions- und Provenienzprüfung für GEX mit vorab festgelegter Ersatzregel (§2.3). (K8) ΔS als Mindestfilter auf Indexebene, kein Nachsteuer-Nachweis (§5.3). (K9) Umschlag mathematisch definiert; Kostenannahmen als Modellannahmen gekennzeichnet (§5.3). Kleinpunkte: Literaturpflicht für die Defensiv-Vorannahme ohne Gleichsetzung Ausschüttung = Defensive (§3.1); Universumsunterschiede (§4.2); einheitliche Tagesabgrenzung der Renditebasis (§4.2); Newey-West und Sharpe vollständig spezifiziert (§§5.1, 5.2); Drawdown/Quantil als Schutzkriterien ohne Inferenz gekennzeichnet (§5.3); Sensitivitäten in vorab festgelegt und explorativ getrennt (§6); alle aus H20 übernommenen Verfahren (Kalender, Regime, T-Bill, Newey-West, Bootstrap) jetzt im Wortlaut in H21 enthalten, kein Verweis auf das bewegliche H20-Dokument mehr (§§2, 5). H21.2 bleibt unverändert lokal als Review-Fassung archiviert (Dateiname `H21_faktorrotation_regime_H21.2.md`, SHA-256 `4ac6d8b773963fd42792aa28a813091de4da1b144b881d4050bfdda6b9b144c2`).
- H21.3 (01.12.2026, drittes Review ChatGPT vom 01.12.2026 zu H21.2, Befunde K1–K7; Gewichtungstabellen, Hypothesenstruktur und primäres Bootstrap-Verfahren unverändert): **Datenintegrität** – (K2) GEX-Nachweispflicht und Ersatzregel gelten für **alle** in H21 verwendeten Regimebeobachtungen, nicht nur für die Stichtage (§2.3); (K3) eigene Kalender- und Missing-Data-Regel mit drei getrennten Fallklassen (Kalenderlücke, Datenfehler, historische/methodische Lücke) und Ausführbarkeitsregel für Umschichtungen, wenn ein Baustein am vorgesehenen Tag keinen Schlusswert hat (§4.5, §3.3 Nr. 3); (K6) Newey-West-Schätzung bei fehlenden Differenzen technisch exakt festgelegt, einschließlich Definition der Score-Reihe und Zeitachse in NYSE-Handelstagen (§5.1). **Statistische Aussagekraft** – (K1) formale DSR-Kandidaten und vorgelagerte explorative Suche getrennt; DSR-Sensitivität mit drei festgelegten effektiven Versuchszahlen; DSR ausdrücklich als unvollständige Selektionskorrektur gekennzeichnet (§7); (K5) Aussage der Primärinferenz auf die historisch realisierte Gewichtungsfolge begrenzt, Stationaritätsannahme als Einschränkung, keine Reproduzierbarkeitsaussage allein aus dem Bootstrap (§5.2, §5.3). **Reproduzierbarkeit** – (K4) B′ mit deterministischem, beschränktem Verfahren: H21a Bisektion mit Monotonienachweis, H21b/c Gittersuche auf dem Simplex mit Verfeinerung und Tie-Break; Nichtexistenz und Toleranzverfehlung getrennt dokumentiert (§3.4); (K7) tägliche NAV-Rekursion mit fester Rechenreihenfolge, Kosten multiplikativ (§5.3 Nr. 3). Klarstellung im Zuge von K7: die laufende Kostenannahme gilt für alle Bausteine einschließlich SC und EM, identisch in Regelportfolio und Kontrollen. Zur EM-Zeitachse bestätigt das Review: kein Look-ahead nach dem Wortlaut von §§3.3/4.3, sofern EM zum EM-Schluss umgeschichtet wird; diese Implementierungsbedingung ist jetzt ausdrücklich als verbindlich formuliert (§4.3). H21.3 auf dem Prüf-Branch: Commit `3cb18ef`, SHA-256 `14b0734df41e5607c77bff97a5ea26f2cda8860bb24daae61c837bd0d7a3a469`.
- H21.4 (02.12.2026, viertes Review ChatGPT vom 02.12.2026 zu H21.3, Commit `3cb18ef`; Urteil „weitgehend bestanden“, K1–K3, K5–K7 gelöst): nur Eindeutigkeit und Status, keine neuen Varianten, Gewichte oder Änderungen am primären Bootstrap. (K4) B′ H21b/c: Ergebnisklasse (ii) auf „beste gefundene Näherung im vorab festgelegten Suchverfahren“ begrenzt, ausdrücklich keine globale Optimalitätsaussage (§3.4); B′ H21a: Ergebnisklassen der Bisektion vollständig, einschließlich Abbruch ohne Erreichen der Toleranz (§3.4). Statusangaben korrigiert: Kopfzeile, Nummernvermerk und Statustabelle geben den Stand auf dem Prüf-Branch wieder (committet, nicht auf `main`, nicht eingefroren, nicht zur Datenauswertung freigegeben, keine Datenbeschaffung, keine Portfolioauswertung). H21.4 auf dem Prüf-Branch: Commit `c29a0d8`, SHA-256 `e93695875662a48ecbdebcce59e0d07c504da8602ce831de307440557213fe03`.
- H21.5 (02.12.2026, fünftes Review ChatGPT vom 02.12.2026 zu H21.4, Commit `c29a0d8`; B′ H21b/c und Status gelöst): reine Korrektur. (K4) B′ H21a: Endpunkte werden vor Existenzprüfung und Bisektion auf die Toleranz geprüft, damit eine Lösung bei x = 0 oder x = 1 nicht fälschlich als „Toleranz nicht erreicht“ ausgegeben wird; Bisektionsschritte ausgeschrieben (§3.4). B′ H21b/c: frühere Klasse (iii) „Mehrdeutigkeit“ ist keine eigene Klasse mehr, sondern Zusatzinformation zu Klasse (i), damit sich die Klassen nicht überlappen (§3.4). Keine weiteren Änderungen. H21.5 auf dem Prüf-Branch: Commit `5debe94`, SHA-256 `4d7dfef532f65ccee2af62819b143ff17b53825a2b32a46b47a07ccc30903d6d`; methodisches Review bestanden (ChatGPT, 02.12.2026).
- H21.6 (02.12.2026, Review ChatGPT zu Commit `4d736b5` vom 02.12.2026): Redaktionelle Klarstellung der bereits in §2.2 festgelegten Eingangsdefinition; Beseitigung einer missverständlichen und scheinbar umgekehrten Quotientenschreibweise in der GEX-Ersatzregel (§2.3: „nur VIX/VIX3M und VIX“ ersetzt durch „nur die Eingaben VIX und VIX3M, d. h. Quotient q = VIX3M/VIX und VIX-Niveau nach §2.2“). Keine Änderung der beabsichtigten Regimeklassifikation. Präzisierung dieses Eintrags nach Review vom 02.12.2026 (Commit `1ae4e6d`).

## 1. Fragestellung

**Macht die Regimeklassifikation `classify_regime_v2()` Unterschiede im Verhalten von Total-Shareholder-Yield (TSY) und Momentum (MOM) rechtzeitig und reproduzierbar nutzbar – d. h. liefert eine vorab festgelegte, nur mit zum Entscheidungszeitpunkt bekannten Regimen gesteuerte Gewichtung nach Kosten ein höheres risikoadjustiertes Ergebnis als eine statische Mischung mit gleichen zeitgewichteten Zielgewichten?**

Dass sich Momentum und TSY unterschiedlich verhalten, ist als Faktorhypothese wenig überraschend und nur Voraussetzung (Ebene 1). Nachzuweisen ist, dass die Klassifikation diese Unterschiede mit dem festgelegten Monatstakt und ohne Rückschau in einen Vorteil gegenüber einer statischen Faktorallokation übersetzt.

| Hypothese | Rolle | Bausteine | Regimesteuerung |
|---|---|---|---|
| **H21a** | **primärer, präregistrierter Evaluationstest (einziger Primärtest)** | TSY, MOM | §3.1 |
| **H21b** | sekundär (Erweiterung Small Caps) | TSY, MOM, SC | §3.2, Tabelle H21b |
| **H21c** | sekundär (Erweiterung Schwellenländer) | TSY, MOM, EM | §3.2, Tabelle H21c |

**Evidenzstatus:** H21a ist vor der Auswertung festgelegt, aber nach Sichtung historischer Jahreswerte ausgewählt worden (§4.4). Ein Ergebnis ist deshalb die **historische Evaluation einer dateninformiert ausgewählten Forschungsfrage**, keine unabhängige konfirmatorische Bestätigung. α = 0,05 bleibt als vorab festgelegtes Niveau bestehen.

Eine Kombination von H21b und H21c (TSY, MOM, SC, EM) ist **nicht** Teil von H21 und wäre eine eigene Hypothese.

**Was H21 ausdrücklich nicht leistet:**

- **Keine Optimierung.** Gewichte je Regime sind vorab festgelegt (§3) und werden nicht an Daten angepasst.
- **Keine Kalibrierung** von `classify_regime_v2()`; Schwellen unverändert (§2).
- **Keine Aussage über Einzeltitel** und keine Nachbildung von UIQ-Signalen.
- **Keine Umsetzungsaussage auf Produkt- oder Depotebene**, insbesondere keine Aussage über Nachsteuerrenditen (§5.3 Nr. 2).
- **Klarstellung:** Ein Nachweis, dass sich die Renditedifferenz MOM − TSY zwischen Regimen unterscheidet (Ebene 1), ist **kein** Nachweis einer profitablen Rotationsregel. Nur das Kriterium in §5.3 gilt als „positives Ergebnis“.

## 2. Kalender, Regimezuordnung und risikofreier Zins (versionsfest übernommen aus H20 Rev. H20.7, Abschnitt 2)

Die folgenden Regeln sind aus H20 Rev. H20.7 (Branch `h20-optionsstudie-cboe-entwurf`, Stand 01.12.2026) im Wortlaut sinngemäß übernommen und gelten für H21 **eigenständig**. Spätere Änderungen an H20 wirken nicht auf H21; eine Übernahme erfordert einen H21-Revisionseintrag.

### 2.1 Handelskalender

- Handelstage sind die **NYSE-Handelstage laut einem von den Datenreihen unabhängigen Kalender**: `pandas_market_calendars`, Kalender „XNYS“, Bibliotheksversion im Freeze-Commit festgehalten; vor dem Freeze stichprobenartig gegen die NYSE-Feiertagsübersicht geprüft.
- „Vortag“, „Folgetag“, t−1, t+1 beziehen sich ausschließlich auf diesen Kalender. Zeilen von Quelldateien an Nicht-Handelstagen werden verworfen.

### 2.2 Regime

- Funktion `classify_regime_v2(vix, vix3m, gex)` wie in `compare_approaches_final_v2.py` (Stand `main` `2e060b0`, Z. 29–41): q = VIX3M/VIX; q < 0,98 → STRESS_UNSTABLE; 0,98 ≤ q < 1,05 → POST_PANIC_REVERSION; sonst BULL_FRAGILE bei VIX > 25, andernfalls BULL_QUIET; ist GEX < 0, wird BULL_* zu STRESS_UNSTABLE.
- **Primärdefinition:** Regime von Tag t = `classify_regime_v2(VIX_t, VIX3M_t, GEX_(t−1))`, VIX und VIX3M als Cboe-Schlusswerte von Tag t, GEX des vorhergehenden NYSE-Handelstags (vorbehaltlich §2.3).
- **Fehlende Eingaben:** Fehlt VIX_t, VIX3M_t oder GEX_(t−1), ist das Regime von Tag t **NEUTRAL**. Keine stille Klassifikation ohne GEX-Regel, kein Auffüllen, kein Verschieben.
- **Herkunft der Schwellen:** 0,98 / 1,05 / 25 stammen nicht aus dem Optimierungsraster `optimize_classify_regime.py`; ob sie in UIQ an Daten kalibriert wurden, die sich mit dem Fenster überschneiden, ist ungeklärt. Auch deshalb ist H21 eine Evaluation.

### 2.3 GEX – Verfügbarkeit, Revisionen und Provenienz (Freeze-Voraussetzung)

Die Bezeichnung GEX_(t−1) belegt noch nicht, dass der Wert zum Entscheidungszeitpunkt verfügbar war.

**Geltungsbereich:** Die Prüfung umfasst **sämtliche Regimebeobachtungen, die in H21 tatsächlich verwendet werden**: die Stichtags-Regime R(s_m) der Portfolios (§3.3), die täglichen Labels R_(t−1) bzw. R_(t−2) der Ebene 1 (§5.1), die Regimehäufigkeiten für die Zulässigkeit (§5.1) und für w̄ (§3.4) sowie alle deskriptiven Auswertungen je Regime (§6). Maßgeblicher Zeitpunkt ist jeweils der Zeitpunkt, zu dem das Regime in der Auswertung als bekannt behandelt wird (für Tag t: nach dem US-Schluss von t). Vor dem Freeze wird dokumentiert:

1. wann SqueezeMetrics den GEX-Wert eines Tages veröffentlicht (Uhrzeit, Zeitzone, Beleg);
2. ob historische GEX-Werte nachträglich verändert werden (Methodik- oder Datenrevisionen) – Vergleich mindestens zweier zeitlich getrennter Abzüge, soweit vorhanden;
3. ob die verwendete Historie Originalstände oder rückwirkend rekonstruierte Werte enthält.

**Ersatzregel (vorab festgelegt):** Lässt sich die rechtzeitige Verfügbarkeit von GEX_(t−1) für die verwendeten Regimebeobachtungen nicht belegen oder sind wesentliche rückwirkende Revisionen nicht auszuschließen, gilt als Primärdefinition **„Regime ohne GEX-Regel“** (nur die Eingaben VIX und VIX3M, d. h. Quotient q = VIX3M/VIX und VIX-Niveau nach §2.2; fehlender VIX oder VIX3M → NEUTRAL). Die Ersatzregel gilt dann **einheitlich für alle Ebenen** (Portfolios, Ebene 1, Zulässigkeit, w̄, deskriptive Auswertungen); eine Mischung (z. B. GEX nur in Ebene 1) ist ausgeschlossen. Die GEX-Variante wird dann Sensitivität. Die Entscheidung fällt vor dem Freeze allein aufgrund dieser Prüfung, ohne Renditeeinsicht, und wird im Revisionsverlauf begründet. Das Fenster (§4.1) bleibt unverändert.

VIX und VIX3M: Herkunft und Revisionsstand der Cboe-Reihen werden ebenfalls dokumentiert (Snapshot, SHA-256).

### 2.4 Risikofreie Tagesrendite r_f

- FRED DTB3 (3-Monats-T-Bill, Diskontbasis, % p. a.): d_t = DTB3_t / 100; Anlagerendite i_t = 365 · d_t / (360 − 91 · d_t).
- **Einfache Abgrenzung:** r_f,t = i_(t−1) · Δ_t / 365, Δ_t = Kalendertage zwischen dem vorhergehenden NYSE-Handelstag und t.
- Fehlt DTB3 an einem NYSE-Handelstag, gilt der zuletzt veröffentlichte Wert, höchstens 5 aufeinanderfolgende NYSE-Handelstage; danach ist r_f fehlend. Anzahl und Lage fortgeschriebener Tage werden berichtet.
- Sensitivität: Potenzform (1 + i_(t−1))^(Δ_t/365) − 1.

### 2.5 Bezug Regime ↔ Märkte

Das Regime beruht auf US-Volatilitätsdaten. Für TSY, MOM und SC (US-Universen, §4.2) ist das konsistent. Für EM (H21c) ist es die Übertragung eines US-Signals auf Märkte mit anderer Handelszeit und Währung; zur zeitlichen Zuordnung siehe §4.3.

## 3. Regelwerk (vorab festgelegt)

Allgemein: keine Hebel, keine Leerverkäufe, kein Cash-Anteil; Zielgewichte je Zeile summieren sich zu 1.

### 3.1 H21a – Zielgewichte je Regime

| Regime am Stichtag | w_MOM | w_TSY | Vorannahme (vor dem Freeze mit Literatur zu belegen oder nach Streichregel zu setzen) |
|---|---|---|---|
| BULL_QUIET | 0,75 | 0,25 | Trendfortsetzung in ruhigen Aufwärtsphasen begünstigt Momentum |
| BULL_FRAGILE | 0,50 | 0,50 | keine gerichtete Vorannahme |
| STRESS_UNSTABLE | 0,25 | 0,75 | TSY-Werte verhalten sich in Stressphasen defensiver als Momentum-Werte. **Hohe Ausschüttung wird nicht automatisch mit Defensivität gleichgesetzt**; der Beleg muss sich auf Ausschüttungs- bzw. Shareholder-Yield-Strategien in Stressphasen beziehen |
| POST_PANIC_REVERSION | 0,25 | 0,75 | Momentum-Einbrüche bei Marktwenden nach Stressphasen („momentum crashes“) |
| NEUTRAL | 0,50 | 0,50 | keine Information |

Die Stufen 0,25 / 0,50 / 0,75 sind eine Konvention (symmetrisch, kein Extremgewicht), nicht aus Daten abgeleitet und nicht an historischen Renditen zu verbessern. **Streichregel:** Lässt sich eine Vorannahme vor dem Freeze nicht belegen, wird die betroffene Zeile auf 0,50 / 0,50 gesetzt. Das ist die einzige zulässige Änderung der Tabelle; sie hängt nur von der Literaturlage ab.

### 3.2 H21b und H21c – Zielgewichte je Regime (getrennt definiert)

Der Zusatzbaustein Z erhält in BULL_QUIET und POST_PANIC_REVERSION w_Z = 0,20, sonst 0. Die verbleibenden 1 − w_Z werden proportional zu den H21a-Gewichten desselben Regimes verteilt: w_MOM = (1 − w_Z) · w_MOM^H21a, w_TSY = (1 − w_Z) · w_TSY^H21a.

**H21b (Z = SC, Small Caps):**

| Regime am Stichtag | w_MOM | w_TSY | w_SC |
|---|---|---|---|
| BULL_QUIET | 0,60 | 0,20 | 0,20 |
| BULL_FRAGILE | 0,50 | 0,50 | 0 |
| STRESS_UNSTABLE | 0,25 | 0,75 | 0 |
| POST_PANIC_REVERSION | 0,20 | 0,60 | 0,20 |
| NEUTRAL | 0,50 | 0,50 | 0 |

**H21c (Z = EM, Schwellenländer):** identische Tabelle mit w_EM an Stelle von w_SC.

Vorannahme (vor dem Freeze mit Literatur zu belegen; Streichregel: w_Z = 0 im betroffenen Regime): Small Caps bzw. Schwellenländer haben ein höheres Marktbeta und profitieren überproportional in ruhigen Aufwärtsphasen und in Erholungen nach Stress.

### 3.3 Stichtag, Entscheidung und Umsetzung (kein Look-ahead)

Für jeden Monat m des Fensters:

1. **Stichtag s_m:** letzter NYSE-Handelstag des Vormonats.
2. **Regime am Stichtag:** R(s_m) nach §2.2/§2.3. VIX und VIX3M stehen erst nach dem Aktienhandelsschluss von s_m fest.
3. **Umsetzung:** am **ersten NYSE-Handelstag u_m des Monats m** zum Schlusskurs **der jeweiligen Indexreihe** (zeitliche Besonderheit EM: §4.3). Die Rendite von u_m selbst gehört noch zum alten (gedrifteten) Portfolio. **Ausführbarkeit:** Liegt am u_m für mindestens einen Baustein des Portfolios wegen einer Kalenderlücke (§4.5, Fallklasse A) kein Schlusswert vor, wird die **gesamte** Umschichtung (alle Bausteine) auf den ersten folgenden NYSE-Handelstag verschoben, an dem für alle Bausteine ein Schlusswert vorliegt; dieser Tag ist dann u_m. Dieselbe Verschiebung gilt für Kontrolle B, A und B′ im selben Portfolio-Vergleich. Verschobene Umschichtungen werden gezählt und berichtet. Für US-Bausteine ist dieser Fall nach dem NYSE-Kalender nicht zu erwarten.
4. **Haltezeitraum H_m:** vom Handelstag nach u_m bis einschließlich u_(m+1); n_m = Zahl der Handelstage in H_m. Innerhalb von H_m driften die Gewichte mit den Renditen (keine tägliche Rückführung).
5. **Keine Rückwirkung:** Ein Regimewechsel innerhalb des Monats ändert die Gewichte erst am nächsten Stichtag.
6. **NEUTRAL am Stichtag:** Zielgewichte der Zeile NEUTRAL.

### 3.4 Kontrollen

**Kontrolle B – zielgewicht-gematcht (primärer Vergleich):** statische Mischung mit festen Zielgewichten w̄, umgesetzt nach **demselben Takt und denselben Zeitpunkten** wie §3.3 (Rückführung auf w̄ an jedem u_m, Drift dazwischen) und mit **derselben Kostenregel** (§5.3 Nr. 3). Für jeden Baustein k:

w̄_k = Σ_m n_m · w_k(R(s_m)) / Σ_m n_m

w̄ hängt nur von der Regimefolge an den Stichtagen und vom Kalender ab, nicht von Renditen, und wird vor dem Freeze ohne Renditeeinsicht berechnet und festgeschrieben. *Rechenbeispiel nur zur Veranschaulichung:* Wären alle fünf Regime gleich häufig und alle n_m gleich, ergäbe sich für H21a w̄_MOM = 0,45.

**Was Kontrolle B angleicht und was nicht:** Kontrolle B gleicht die **zeitgewichteten durchschnittlichen Zielgewichte** an. Wegen der Drift zwischen den Umschichtungen müssen die **tatsächlich gehaltenen** Durchschnittsgewichte beider Portfolios nicht übereinstimmen (z. B. wenn MOM über mehrere Monate deutlich besser läuft als TSY und die Ausgangsgewichte verschieden sind). Kontrolle B ist deshalb **nicht** als vollständig exposure-gleich zu bezeichnen.

**Pflichtbericht:** Für Regelportfolio und Kontrolle B werden je Baustein die realisierten zeitgewichteten Durchschnittsgewichte ŵ_k = (1/N) Σ_t h_k,t (h_k,t = gehaltenes Gewicht zu Beginn von Tag t, N = Zahl der ausgewerteten Haltetage) und die Differenz ŵ_k^Regel − ŵ_k^B berichtet.

**Kontrolle B′ – realisiert gematcht (vorab festgelegte Sensitivität, nie Primärkontrolle):** statische Zielgewichte w′ im zulässigen Raum Ω = {w′ : w′_k ∈ [0, 1], Σ_k w′_k = 1}, gleicher Takt, gleiche Ausführbarkeitsregel und gleiche Kosten wie Kontrolle B. Zielgröße: Abstand D(w′) = max_k |ŵ_k^B′(w′) − ŵ_k^Regel|; Toleranz ε = 0,001. B′ verwendet Renditeinformation zur Bestimmung von w′ und ist deshalb nur Sensitivität. **B′ darf unter keinen Umständen nachträglich zur Primärkontrolle werden**, auch nicht, wenn sie ein günstigeres oder ungünstigeres Ergebnis liefert.

*H21a (ein freier Parameter x = w′_MOM, w′_TSY = 1 − x):*
- **Monotonie:** Für jeden Haltetag t gilt h_MOM,t(x) = x · G_t / (x · G_t + (1 − x) · K_t) mit G_t, K_t > 0 (kumulierte Bruttowertentwicklung von MOM bzw. TSY seit der letzten Umschichtung, einschließlich laufender Kosten nach §5.3 Nr. 3). Die Ableitung nach x ist G_t · K_t / (x · G_t + (1 − x) · K_t)² > 0; h_MOM,t ist also streng monoton steigend in x, und damit auch ŵ_MOM^B′(x) als Mittel über t. (Die Handelskosten am u_m verringern den Portfoliowert, nicht die Gewichtsaufteilung nach der Umschichtung, und ändern die Monotonie nicht.) g(x) = ŵ_MOM^B′(x) − ŵ_MOM^Regel ist damit streng monoton steigend und stetig auf [0, 1].
- **Verfahren (Endpunkte zuerst, dann Existenz, dann Bisektion):**
  1. g(0) und g(1) berechnen.
  2. **Endpunktprüfung:** Erfüllt ein Endpunkt |g(x)| ≤ ε, wird er unmittelbar als Lösung x* ausgegeben (Klasse (i)); erfüllen beide die Toleranz, wird der Endpunkt mit dem kleineren |g| gewählt, bei Gleichstand x = 0. Keine Bisektion.
  3. **Existenzprüfung:** Andernfalls gilt: Ist g(0) > 0 oder g(1) < 0, existiert keine Lösung in Ω; Ergebnis „keine Lösung im zulässigen Raum“ (Klasse (iii)), mit g(0) und g(1) berichtet; B′ entfällt.
  4. **Bisektion:** Andernfalls (g(0) < −ε und g(1) > ε) Bisektion mit Startintervall [a, b] = [0, 1]: x_mid = (a + b)/2; ist |g(x_mid)| ≤ ε, Abbruch mit x* = x_mid; sonst a ← x_mid bei g(x_mid) < 0, b ← x_mid bei g(x_mid) > 0. Abbruch ferner, sobald b − a ≤ 10⁻⁶ oder 60 Halbierungen erreicht sind; dann x* = Mittelpunkt des letzten Intervalls.
  Wegen strenger Monotonie ist eine Lösung im zulässigen Raum, falls vorhanden, eindeutig.
- **Ergebnisklassen H21a (getrennt dokumentiert):** (i) „Lösung innerhalb Toleranz“: |g(x*)| ≤ ε; (ii) „Toleranz nicht erreicht“: Abbruch über Intervallbreite oder Iterationsgrenze mit |g(x*)| > ε (theoretisch wegen Stetigkeit nicht zu erwarten, aber numerisch möglich, z. B. durch Rundung) – berichtet mit x*, g(x*) und Intervallgrenzen; B′ wird dann nur mit Kennzeichnung ausgewertet; (iii) „keine Lösung im zulässigen Raum“ (Existenzprüfung oben); B′ entfällt.

*H21b/c (drei Bausteine, zwei freie Parameter):*
- **Grobgitter:** alle w′ ∈ Ω mit Komponenten in Schritten von 0,01 (5.151 Punkte); D(w′) für jeden Punkt.
- **Verfeinerung:** um den Gitterpunkt mit kleinstem D alle w′ ∈ Ω mit Schrittweite 0,001 innerhalb von ±0,01 je Komponente.
- **Tie-Break** (mehrere Punkte mit gleichem minimalem D oder mehrere Punkte mit D ≤ ε): Wahl des Punktes mit dem kleinsten euklidischen Abstand zu w̄ (Kontrolle B); verbleibt Gleichstand, lexikografisch kleinstes (w′_MOM, w′_TSY).
- **Ergebnisklassen H21b/c (getrennt dokumentiert, genau eine Klasse je Hypothese):** (i) „Lösung innerhalb Toleranz“ (gefundener Punkt mit D ≤ ε); (ii) „beste gefundene Näherung im vorab festgelegten Suchverfahren“ (kleinstes im Grobgitter und in der Verfeinerung gefundenes D > ε, berichtet mit D; B′ wird dann nur mit Kennzeichnung ausgewertet); Zusatzinformation zu Klasse (i) (keine eigene Klasse): Anzahl der gefundenen Punkte mit D ≤ ε und der nach Tie-Break gewählte Punkt werden berichtet; bei mehreren Treffern gilt weiterhin Klasse (i). Ein Iterationsverfahren mit möglicher Nichtkonvergenz wird nicht verwendet.
- **Keine globale Optimalitätsaussage:** Das Verfahren weist nicht nach, dass das globale Minimum von D über Ω gefunden wurde; die lokale Verfeinerung durchsucht nur die Umgebung des besten Grobgitterpunkts. Klasse (ii) bedeutet deshalb nur, dass **das festgelegte Suchverfahren** keinen Punkt innerhalb der Toleranz gefunden hat, nicht, dass keiner existiert. Klasse (i) ist davon unberührt, weil ein gefundener Punkt mit D ≤ ε die Bedingung erfüllt, unabhängig davon, ob er das globale Minimum ist.

**Kontrolle A (deskriptiv):** 50/50 TSY/MOM bzw. 40/40/20, gleicher Takt, gleiche Kosten.
**Referenzen (deskriptiv):** TSY allein, MOM allein, breiter US-Markt (§4.2).

## 4. Daten, Zeitfenster und Grenzen der Evidenz

### 4.1 Evaluationsfenster (Vorschlag, beim Freeze festzulegen)

Wie H20: Regimetage 03.05.2011–05.11.2026, Renditetage 04.05.2011–06.11.2026 (Beginn durch ersten GEX-Wert in `data/DIX.csv` am 02.05.2011, Ende vor Stichprobenbeginn von Runde 2 am 09.11.2026). Erster Stichtag 31.05.2011, erste Umsetzung 01.06.2011, erster ausgewerteter Haltetag 02.06.2011; ausgewertet werden nur vollständige Haltezeiträume H_m. Die genauen Grenzen werden vor dem Freeze aus dem Kalender bestimmt.

### 4.2 Bausteine und Quellen (Freeze-Voraussetzung)

| Baustein | Vorschlag Indexreihe (täglich, USD) | Universum | Vor dem Freeze zu klären |
|---|---|---|---|
| TSY | Morningstar US Dividend and Buyback Index, TR USD (Morningstar-ID F00000ZE65) | abgeleitet aus dem Morningstar US Market Index (laut Konstruktionsregeln obere 97 % des investierbaren Marktes) | Nachweise 1–5 unten; Bezugsweg, Nutzungsrechte |
| MOM | MSCI USA Momentum Index | abgeleitet aus MSCI USA (Large und Mid Cap) | Abdeckung aus MSCI-Methodik belegen; Bezugsweg, Nutzungsrechte |
| SC (H21b) | MSCI USA Small Cap Index oder Russell 2000 | Small Caps USA | Auswahl vor dem Freeze ohne Renditeeinsicht |
| EM (H21c) | MSCI Emerging Markets Index | Schwellenländer | Zeitstempel und Währungsumrechnung (§4.3) |
| Marktreferenz | MSCI USA oder S&P 500 | – | nur deskriptiv |
| T-Bill, VIX, VIX3M, GEX | §2.3, §2.4 | – | wie dort |

**Universumsunterschied (Einschränkung):** TSY und MOM stammen von verschiedenen Indexanbietern mit verschiedenen Ausgangsuniversen (Morningstar US Market gegenüber MSCI USA) und verschiedenen Konstruktions-, Gewichtungs- und Rebalancing-Regeln. Ein Ergebnis kann deshalb auch Anbieter- und Universumsunterschiede enthalten, nicht nur Faktorunterschiede. Das wird bei der Interpretation ausgewiesen.

**Morningstar-Historie – Nachweispflichten (strenge Freeze-Voraussetzung).** Belegt sind bisher nur Auflagedatum 25.09.2017, Performance-Beginn 16.06.2006 (Indexseite) und eine Methodikänderung mit außerplanmäßiger Rekonstitution im Dezember 2022 (Construction Rules, August 2025). Vor dem Freeze müssen aus Morningstar-Dokumenten vorliegen:

1. die dokumentierte Indexmethodik für jeden Abschnitt der Zeitreihe;
2. alle Methodikänderungen mit ihren Gültigkeitszeitpunkten;
3. die Kennzeichnung, welche Abschnitte zurückgerechnet und welche live berechnet sind;
4. ein belastbarer Nachweis, welche Methodik für jeden Datenabschnitt im Fenster gilt;
5. **Indexkontinuität und Verkettung:** ob die historische Reihe rückwirkend vollständig nach heutiger Methodik berechnet wurde oder ältere Abschnitte aus einer anderen Methodik stammen; ob und wie die Verkettung dokumentiert ist; ob Indexwerte oder historische Zusammensetzungen rückwirkend verändert wurden.

Kann Morningstar das nicht ausreichend belegen, wird **H21a nicht mit dieser Zeitreihe getestet** (§9). Ein Ersatz durch eine andere TSY-Reihe ist nur **vor dem Freeze** als Revision zulässig, mit eigener Begründung, mit denselben fünf Nachweisen und ohne Einsicht in deren Renditen nach Regimen oder Regelportfolios; die Sperrregel in §4.4 gilt.

**Renditebasis:** TSY liegt als Total Return (brutto) vor, die MSCI-Reihen werden als Net Return (nach Quellensteuer) angeboten. Vor dem Freeze: einheitliche Basis (Gross für alle oder Net für alle), wo verfügbar. Sonst wird die Abweichung je Reihe **quantifiziert** als δ = annualisierte Differenz Gross − Net über das Fenster (aus Indexdokumenten oder beiden Reihen) und in der Primärauswertung **einheitlich je Handelstag** abgezogen: r_TSY,t^adj = r_TSY,t − δ · Δ_t / 365 (Δ_t wie §2.4). Die unbereinigte Variante ist vorab festgelegte Sensitivität.

**Datenzugang je Quelle:** Herkunft, Nutzungsrechte, Aktualisierungsweg und Archivierung (Abrufdatum, SHA-256, `PROVENIENZ.md` unter `data/raw/<quelle>/<datum>/`).

**Vollständigkeit und fehlende Werte:** Regel in §4.5.

**Nicht verwenden:** `data/market_data.csv` und alle daraus abgeleiteten Dateien (`prepare_data.py` füllt mit `ffill().bfill()`; Befund 01.12.2026).

Keine Einzeltitel-Kürzel in Dokumenten dieses Repos.

### 4.3 Zeitliche Zuordnung der EM-Renditen (H21c)

**Befund:** Der MSCI Emerging Markets Index wird aus lokalen Schlusskursen berechnet, die überwiegend vor dem US-Handelsschluss liegen; Zeitpunkt und Kurs der Währungsumrechnung in USD sind vor dem Freeze aus der MSCI-Methodik zu belegen. Die EM-Tagesrendite des NYSE-Tags t umfasst damit den Zeitraum von EM-Schluss (t−1) bis EM-Schluss (t), der vor dem US-Schluss von t−1 beginnt.

**Prüfmaßstab:** Keine EM-Rendite darf einem Portfolio zugerechnet werden, dessen Gewicht erst nach Beginn dieses Renditeintervalls festgelegt bzw. umgesetzt wurde.

**Festlegung für die Portfolios (§3.3):** Die Entscheidung des Monats m steht nach dem US-Schluss von s_m fest. Der EM-Baustein wird **zum EM-Schluss von u_m** umgeschichtet, die US-Bausteine zum US-Schluss von u_m. Weil u_m ein späterer NYSE-Handelstag als s_m ist (§3.3), liegt der EM-Schluss von u_m nach dem US-Schluss von s_m. Die neuen EM-Gewichte gelten ab der EM-Rendite des Handelstags nach u_m, deren Intervall am EM-Schluss von u_m beginnt – also erst, nachdem die neuen Gewichte umgesetzt sind. Damit ist der Prüfmaßstab erfüllt.

**Verbindliche Implementierungsbedingung:** Die Auswertung muss diese bausteinspezifische Konvention umsetzen (EM zum EM-Schluss, US-Bausteine zum US-Schluss). Eine gemeinsame Umschichtung aller Bausteine erst zum US-Schluss von u_m ist **nicht** dieselbe Regel und unzulässig. Für die NAV-Rekursion (§5.3 Nr. 3) wird die Umschichtung tagesgenau am u_m verbucht; die Zeitdifferenz zwischen EM- und US-Schluss innerhalb desselben Tages wird nicht gesondert modelliert (Indexebene).

Die Rendite eines Bausteins an einem NYSE-Tag bleibt mit seinem eigenen Schlusskurs gerechnet; die Portfoliorendite eines Tages mischt damit Zeiträume, die bei EM einige Stunden früher enden.

**Festlegung für Ebene 1 (§5.1):** Für d_t = r_EM,t − r_TSY,t wird das Regime-Label **R_(t−2)** statt R_(t−1) verwendet (konservative Verschiebung um einen NYSE-Handelstag), weil die EM-Rendite von Tag t vor dem Feststehen von R_(t−1) beginnt.

**Sensitivität (vorab festgelegt):** Monatsrenditen der H21c-Portfolios (die Asynchronität einzelner Tage fällt dort weitgehend weg) und eine Variante mit um einen NYSE-Handelstag verschobener EM-Reihe in den Portfolios.

**Freeze-Sperre:** H21c wird nicht eingefroren, bevor die Zeitstempel der MSCI-EM-Schlusswerte und der Währungsumrechnung belegt sind. H21a und H21b sind davon nicht betroffen.

### 4.4 Informationsstand bei Abfassung und Sperrregel

**Am 01.12.2026 vor bzw. bei Abfassung von H21.0 gesichtet** (Chat, keine Tagesrenditen nach Regimen, keine Regelportfolios):

- Morningstar US Dividend and Buyback TR USD: Kalenderjahre 2016–2025 und 2026 bis 31.10. (Factsheet), Wert seit Jahresbeginn bis 30.11.2026 (Indexseite), Risiko- und Trailing-Kennzahlen des Factsheets, Bestandsliste zum 30.09.2026, Konstruktionsregeln;
- dieselben Kalenderjahre für Morningstar US Market TR und Morningstar Developed Markets GR (Benchmarks im Factsheet);
- MSCI World und MSCI Emerging Markets: Kalenderjahre 2018–2025 (Net);
- MSCI ACWI Momentum (Gross) und MSCI World Minimum Volatility Advanced Select (Net): Kalenderjahre 2018–2025;
- MSCI World Momentum, Quality, Value: annualisierte Werte 3/5/10 Jahre und seit Jahresbeginn zum 30.10.2026;
- daraus gerechnete Korrelationen der Jahresrenditen und Jahresmischungen (Aufstellung in §7).

**Einfluss auf diesen Entwurf:** Die Wahl des Momentum-Bausteins als Gegenstück zu TSY wurde durch diese Sichtung motiviert (niedrigste Korrelation der Jahresrenditen im betrachteten Set). Die Gewichtsstufen in §3 sind nicht aus diesen Daten abgeleitet, aber nach ihrer Sichtung festgelegt worden.

**Sperrregel:** Die gesichteten Daten dürfen **nicht** zur Auswahl oder Veränderung von Gewichtungen, Schwellen, Bausteinen, Primärhypothese, Testfenstern, Takt, Kontrollen oder Kostenannahmen verwendet werden. Das gilt auch für Anpassungen, die nachträglich als methodische Verbesserung erscheinen. Zulässige Änderungen vor dem Freeze sind nur solche, die auf Literatur, Indexmethodik, Datenverfügbarkeit oder Reviewer-Einwänden zur Methodik beruhen; jede Änderung wird mit Begründung im Revisionsverlauf festgehalten.

**Folge für die Einordnung:** Für die Jahre 2018–2025 (und 2026 bis zum Fensterende) ist keine Out-of-Sample-Aussage möglich.

### 4.5 Kalender und fehlende Werte (alle Bausteine; besonders H21c)

Zeitachse bleibt der NYSE-Kalender (§2.1). Für jeden Baustein k und jeden NYSE-Handelstag t im Fenster wird vor dem Freeze **nur anhand des Vorhandenseins von Indexständen und der Kalenderdokumentation des Indexanbieters**, ohne Renditeeinsicht, festgestellt, ob ein Schlusswert P_k,t vorliegt. Fehlt er, wird der Fall genau einer Klasse zugeordnet:

| Klasse | Definition | Nachweis | Behandlung |
|---|---|---|---|
| **A – Kalenderlücke** | Der Indexanbieter berechnet an diesem Tag regulär keinen Indexstand (z. B. weil die maßgeblichen Börsen geschlossen sind) | Kalender- bzw. Feiertagsdokumentation des Anbieters | Für die **Portfolio-NAV**: keine neue Bewertung des Bausteins; sein Wert bleibt bis zum nächsten vorliegenden Schlusswert unverändert, und die nächste Rendite wird vom letzten vorliegenden Schlusswert aus berechnet (r_k über das gesamte Intervall, einmal verbucht). Das ist keine Nullrendite-Annahme über einen gehandelten Markt, sondern die Abbildung eines nicht bewerteten Zeitraums. **Für Ebene 1**: d_t ist an diesem Tag und am Tag des nächsten Schlusswerts **fehlend** (keine mehrtägige Rendite in Tagesdifferenzen); Behandlung nach §5.1. **Für Umschichtungen**: Ausführbarkeitsregel §3.3 Nr. 3. |
| **B – Datenfehler** | Der Anbieter berechnet an diesem Tag regulär einen Stand, er fehlt aber in der Quelle | Abgleich mit Anbieterkalender | Schließen aus einer zweiten dokumentierten Quelle (z. B. Anbieter-Factsheet, Datenanbieter) mit Provenienz; **kein** Auffüllen, keine Interpolation. Nicht schließbar → Abbruch für die betroffene Hypothese (§9). |
| **C – historische/methodische Lücke** | Ein Stand ist für einen Zeitraum aus der verfügbaren Historie nicht rekonstruierbar (z. B. vor Beginn der Berechnung, Methodikbruch ohne Verkettung) | Anbieterdokumentation | Kein Auffüllen; betrifft die Lücke das Fenster, Abbruch für die betroffene Hypothese (§9); **keine** Verkürzung des Fensters nach Sichtung. |

- Für Kalenderlücken der Klasse A ist vor dem Freeze zu belegen, wie der Anbieter an Tagen verfährt, an denen nur ein Teil der Märkte geschlossen ist (z. B. Berechnung mit unveränderten Kursen geschlossener Märkte und aktuellen Wechselkursen). Ein an solchen Tagen veröffentlichter Stand ist eine reguläre Beobachtung, keine Lücke.
- Anzahl und Lage aller Fälle je Klasse und Baustein werden im Laufprotokoll dokumentiert und im Ergebnis berichtet.
- US-Bausteine (TSY, MOM, SC): Kalenderlücken an NYSE-Handelstagen sind nicht zu erwarten; tritt eine auf, wird sie nach derselben Tabelle behandelt und gesondert begründet.
- **r_f:** Regel aus §2.4 (Fortschreibung höchstens 5 Tage). Tage ohne r_f gehen für **beide** Portfolios nicht in die Sharpe-Berechnung ein (§5.2); die NAV-Rekursion ist davon nicht betroffen, weil r_f nicht in die Portfoliorendite eingeht.

## 5. Hypothesen, Prüfebenen und Erfolgskriterium

### 5.1 Ebene 1 – Regimeabhängigkeit der Renditedifferenz (Voraussetzung; berichtet, nicht entscheidend)

- **Reihe:** primär d_t = r_MOM,t − r_TSY,t über alle NYSE-Handelstage des Renditefensters in chronologischer Reihenfolge; sekundär d_t = r_SC,t − r_TSY,t (H21b) und d_t = r_EM,t − r_TSY,t (H21c, Label nach §4.3).
- **Label:** R_(t−1) (Tagesregime des Vortags nach §2.2/§2.3); für EM R_(t−2).
- **Modell:** d_t = x_t′β + e_t, x_t = Vektor der Dummies 1{Label_t = R} für jedes vorkommende Regime einschließlich NEUTRAL und nicht zulässiger Regime, ohne Konstante.
- **Zeitachse und fehlende Werte (exakt):** t = 1 … T indiziert **alle** NYSE-Handelstage des Renditefensters (§2.1), auch Tage ohne d_t. a_t = 1, wenn d_t vorliegt, sonst 0. Fehlende d_t entstehen in H21 nur aus Kalenderlücken der Klasse A (§4.5) oder fehlenden Labels; Klassen B und C führen zum Abbruch und kommen in einer Auswertung nicht vor.
- **Schätzung:** β̂ = (Σ_t a_t x_t x_t′)⁻¹ Σ_t a_t x_t d_t (OLS über die vorhandenen Tage).
- **Score-Reihe:** u_t = a_t · x_t · ê_t mit ê_t = d_t − x_t′β̂ für a_t = 1 und u_t = 0 für a_t = 0; die Reihe hat stets die Länge T und behält die Kalenderpositionen.
- **Kovarianz:** Newey-West mit Bartlett-Kern, Lag L_NW = 10 NYSE-Handelstage (endgültig beim Freeze): Ŝ = Γ̂_0 + Σ_(j=1…L_NW) (1 − j/(L_NW + 1)) (Γ̂_j + Γ̂_j′), Γ̂_j = (1/T) Σ_(t=j+1…T) u_t u_(t−j)′; Q̂ = (1/T) Σ_t a_t x_t x_t′; V̂(β̂) = (1/T) · Q̂⁻¹ Ŝ Q̂⁻¹. Der Lag j bezeichnet damit immer j NYSE-Handelstage Abstand, unabhängig von fehlenden Werten. Die Implementierung muss diese Formel auf der unverkürzten Reihe umsetzen; ein Standard-HAC-Aufruf auf einer vorher um fehlende Tage verkürzten Reihe ist unzulässig.
- **Test:** Wald-Test H0: alle β_R der zulässigen Regime gleich (m − 1 Freiheitsgrade); NEUTRAL und nicht zulässige Regime sind Störparameter. **Zulässig** ist ein Regime mit mindestens 250 Handelstagen im Fenster; die Regimehäufigkeiten werden vor dem Freeze ohne Renditeeinsicht berechnet.
- **Niveau:** primärer Ebene-1-Test α = 0,05; sekundäre Ebene-1-Tests Holm über zwei Tests; nur bei m ≥ 2.

Ebene 1 prüft nur die Prämisse und sagt nichts darüber, ob die Gewichte in §3 richtig gerichtet sind oder ob der Monatstakt die Unterschiede nutzbar macht.

### 5.2 Ebene 2 – Regelportfolio gegen Kontrolle B

**Portfoliorenditen:** Regelportfolio und Kontrolle B werden aus den Originaldaten nach §3.3/§3.4 vollständig konstruiert; ihre täglichen **Nettorenditen nach Kosten** (§5.3 Nr. 3) heißen p_t^Regel und p_t^B, t = 1 … T über alle Tage der ausgewerteten Haltezeiträume.

**Sharpe-Quotient (vollständige Definition):** Überschussrendite e_t = p_t − r_f,t. SR = √252 · mean(e) / sd(e), Stichprobenstandardabweichung mit Nenner n − 1, berechnet über alle Tage, an denen p_t und r_f,t vorliegen (Tage mit fehlendem r_f gehen für **beide** Portfolios nicht ein; gleiche Tagesmenge für beide). Annualisierungsfaktor 252 unabhängig von der tatsächlichen Zahl der Handelstage je Jahr. Statistik: T̂ = ΔŜ = SR_Regel − SR_B.

**Primärinferenz – Variante A (Bootstrap der realisierten Portfoliorenditen):**

1. **Datenbasis:** die chronologische Reihe der Tripel z_t = (p_t^Regel, p_t^B, r_f,t), t = 1 … T. Gewichte und Kosten sind in p_t bereits enthalten und werden nicht gesondert resampelt.
2. **Was geschätzt wird:** die Stichprobenverteilung der Sharpe-Differenz der **beiden historisch realisierten Strategierenditen** unter der Annahme, dass deren gemeinsamer Renditeprozess stationär und schwach abhängig ist – bedingt auf die tatsächlich eingetretene Gewichtungsfolge. Weil nur fertige Portfoliorenditen resampelt werden, entstehen an Blockgrenzen keine Gewichtskonstellationen, die nicht aus der Historie hervorgegangen sind.
   **Grenzen der Aussage (verbindlich im Ergebnisbericht zu nennen):** (a) Variante A sagt nichts darüber, wie sich die Regel bei anderen möglichen Regimefolgen und den daraus folgenden Gewichtungsverläufen verhalten hätte; die Aussage ist auf die historisch realisierte Gewichtungsfolge begrenzt. (b) Die Stationaritätsannahme ist bei einer Strategie, deren Exposure systematisch mit dem Marktregime wechselt, nicht selbstverständlich; sie wird als Einschränkung genannt. (c) Aus diesem Bootstrap allein wird keine Aussage über eine allgemeine Reproduzierbarkeit des Vorteils abgeleitet.
3. **Resampling:** stationärer Bootstrap (Politis/Romano) mit zirkulärer Fortsetzung (Index T+1 ≙ 1). Startindex gleichverteilt auf {1 … T}; nach jedem gezogenen Tag mit Wahrscheinlichkeit 1/L ein neuer gleichverteilter Startindex, sonst der Folgetag; **L = 21 Handelstage** (≈ ein Haltemonat). Gemeinsame Indexziehung für alle drei Komponenten des Tripels. Jede Replikation hat Länge T.
4. **Replikationen und Zufallszahlen:** B = 10.000; `numpy.random.Generator(PCG64)` mit Seed 20261201; Reihenfolge der Ziehungen: Replikation 1 … B, innerhalb einer Replikation erst Startindex, dann je Schritt ein gleichverteilter Wert in [0, 1) für die Neustart-Entscheidung und bei Neustart ein Startindex. Bibliotheksversion im Freeze-Commit.
5. **Bootstrap-Statistik:** T*_b = SR_Regel* − SR_B* in Replikation b nach der Sharpe-Definition oben.
6. **Zentrierung unter H0 (Verschiebungsmethode):** Nullverteilung = {T*_b − T̂}, d. h. die Bootstrap-Verteilung wird um den Stichprobenwert auf den Rand der Nullhypothese ΔS = 0 verschoben.
7. **Einseitiger p-Wert** für H0: ΔS ≤ 0 gegen H1: ΔS > 0:
   p = (1 + #{b : T*_b − T̂ ≥ T̂}) / (1 + B_gültig).
8. **Gültigkeit:** Eine Replikation ist ungültig, wenn eine der beiden Standardabweichungen null ist oder weniger als 250 Tage mit vorhandenem r_f enthalten sind; ungültige Replikationen werden ausgeschlossen (B_gültig). Liegt ihr Anteil über 1 %, wird der Test nur deskriptiv berichtet und gilt als nicht ablehnend.
9. **Nicht studentisiert** (keine inneren Varianzschätzungen), damit das Verfahren ohne weitere Wahlparameter festliegt.
10. **Reproduzierbarkeit:** Das Auswertungsskript schreibt T̂, B_gültig, p und die ersten zehn T*_b je Hypothese in die Ergebnisdatei; der Freeze-Commit enthält den SHA-256 des Skripts.

**Mehrfachtestregel:**
- **Primärfamilie:** nur H21a, α = 0,05.
- **Sekundärfamilie:** H21b und H21c, Holm, α = 0,05. Sekundärergebnisse werden unabhängig vom Ergebnis von H21a berichtet, gelten nur als Aussagen über die jeweilige Erweiterung und können ein negatives Ergebnis von H21a nicht ersetzen.

**Variante B (Bootstrap der Faktorreihen mit Neukonstruktion der Portfolios):** nur explorative Robustheitsanalyse (§6.2), nicht entscheidungsrelevant. Sie ist eine stärker modellbasierte Untersuchung (gemeinsames Resampling von Bausteinrenditen, r_f und Regime-Labels; in jeder Replikation neue Stichtage, Drift, Umschichtungen und Kosten). Eine vollständige Spezifikation wird vor dem Freeze ergänzt oder die Analyse entfällt.

### 5.3 Positives Ergebnis

Eine Hypothese gilt nur dann als **positiv**, wenn **alle** Bedingungen erfüllt sind:

1. **Statistisch:** Der Test aus §5.2 lehnt H0 in der jeweiligen Familie ab.
2. **Wirtschaftliche Mindestgröße:** Punktschätzer ΔS ≥ 0,10 (Vorschlag, beim Freeze vor jeder Renditeeinsicht festzulegen; Absenkung nach Renditeeinsicht ausgeschlossen). Monetäres Äquivalent ΔS · σ_Regel (σ_Regel = annualisierte Volatilität der Überschussrendite des Regelportfolios) = Abstand der Überschussrendite p. a. zu einer auf dieselbe Volatilität skalierten Kontrolle B; bei 15 bis 18 % Volatilität (rechnerisches Beispiel) rund 1,5 bis 1,8 Prozentpunkte p. a.; wird mitberichtet. Die Schwelle liegt unter H20 (0,20), weil zwei vollinvestierte Aktienportfolios mit ähnlicher Volatilität verglichen werden und kein Wechsel der Risikostruktur vorliegt. **Die Schwelle ist ein ökonomischer Mindestfilter auf Indexebene und kein Nachweis einer positiven Nachsteuerrendite.** Steuerliche Effekte (realisierte Gewinne, Anschaffungskosten, Haltedauer, Steuerstatus, Ausschüttungen, Verlustverrechnung) und Tracking-Differenzen lassen sich durch einen pauschalen ΔS-Wert nicht abbilden; eine spätere Produkt- oder Depotumsetzung braucht eine gesonderte Steuer- und Tracking-Analyse.
3. **Kosten (Modellannahmen, identisch für Regelportfolio und Kontrolle B, vorab festgelegt):**
   - **Umschlag** am Umsetzungstag u_m: TO_m = ½ · Σ_k |w_k,neu − h_k,alt|, mit w_k,neu = Zielgewicht nach Umschichtung und h_k,alt = gedriftetes Gewicht unmittelbar vor der Umschichtung (nach der Rendite von u_m). Ein vollständiger Wechsel von einem Baustein in einen anderen ergibt TO = 1 (100 % einseitiger Umschlag).
   - **Handelskosten:** 0,10 % · TO_m des Portfoliowerts, belastet am u_m (Spreads und Handelskosten, Vorschlag).
   - **Laufende Kosten:** 0,30 Prozentpunkte p. a. je Baustein (TSY, MOM, SC, EM), identisch in Regelportfolio und allen Kontrollen (TER-Größenordnung, Vorschlag).
   - **Tägliche NAV-Rekursion (verbindliche Rechenreihenfolge, multiplikativ):** Bausteinwerte V_k,t, Portfoliowert P_t = Σ_k V_k,t, Start P_0 = 1 mit V_k,0 = Zielgewicht · P_0. Für jeden NYSE-Handelstag t:
     1. Rendite: V_k,t ← V_k,(t−1) · (1 + r_k,t) (bei Kalenderlücke Klasse A: r_k,t = 0 an diesem Tag, die Intervallrendite wird am Tag des nächsten Schlusswerts verbucht, §4.5);
     2. laufende Kosten: V_k,t ← V_k,t · (1 − 0,003 · Δ_t / 365), Δ_t wie §2.4;
     3. P_t^vor = Σ_k V_k,t;
     4. nur an Umschichtungstagen u_m: h_k,alt = V_k,t / P_t^vor; TO_m nach obiger Formel; P_t = P_t^vor · (1 − 0,001 · TO_m); V_k,t ← w_k,neu · P_t;
        an allen anderen Tagen: P_t = P_t^vor;
     5. tägliche Nettorendite p_t = P_t / P_(t−1) − 1.
     Bei Bausteinen, die kein Gewicht tragen (w = 0), entfallen Schritte 1 und 2 rechnerisch. Die Startbelegung am ersten Umsetzungstag erzeugt keine Handelskosten (gleich für alle Portfolios).
   - Diese Werte sind **pauschale Vergleichsannahmen** und ersetzen keine Kostenanalyse konkreter Produkte (TER, Spreads, Tracking-Differenzen unterscheiden sich je Produkt). Sie werden nach dem Freeze nicht geändert; tatsächliche Produktkosten werden gegebenenfalls später gesondert dokumentiert.
4. **Schutzkriterium Extremrisiko (Punktschätzer, ohne Inferenz):** maximaler Drawdown und 1-%-Quantil der Tagesnettorendite des Regelportfolios nicht schlechter als bei Kontrolle B.
5. **Schutzkriterium Robustheit (nur Vorzeichen, ohne Inferenz):** ΔS bleibt positiv (a) in der Variante „Regime ohne GEX-Regel“ (bzw. mit GEX-Regel, falls nach §2.3 die Variante ohne GEX primär ist) und (b) im Teilfenster ab Live-Beginn der spätesten Reihe nach heutiger Methodik (§4.2).

**Ergebnisformulierungen:** „Die regimegesteuerte Gewichtung schlägt die zielgewicht-gematchte statische Mischung nach Kosten (Indexebene, historische Evaluation einer dateninformiert ausgewählten Forschungsfrage, bedingt auf die historisch realisierte Gewichtungsfolge)“ bzw. „kein belastbarer Nachweis“ (ausdrücklich nicht „widerlegt“). Die realisierten Durchschnittsgewichte und das Ergebnis gegen B′ (§3.4) werden in jedem Fall daneben berichtet.

## 6. Weitere Auswertungen (ändern die Entscheidung nicht)

### 6.1 Vorab festgelegte Sensitivitäten und deskriptive Kennzahlen

- Je Regime: Tage, Episoden, mittlere Episodenlänge, Zahl der Stichtage; annualisierte Rendite, Volatilität, Sharpe, Sortino je Baustein
- Regelportfolio, Kontrolle A, B, B′, Referenzen: Rendite, Volatilität, Sharpe, maximaler Drawdown, Kalenderjahre, Umschlag p. a., Zahl der Umschichtungen, Kostenbelastung p. a., realisierte Durchschnittsgewichte
- ΔS gegen Kontrolle B′ (§3.4)
- GEX-Variante gegenüber Variante ohne GEX-Regel (jeweils die nicht primäre nach §2.3); GEX_t statt GEX_(t−1)
- Fenster ab Live-Beginn (§4.2)
- Kosten 0 und doppelt
- Renditebasis unbereinigt (§4.2); r_f in Potenzform (§2.4)
- Blocklänge L = 10 und L = 63; Bootstrap auf Monatsrenditen der beiden Portfolios (mittlere Blocklänge 3 Monate, sonst wie §5.2)
- Ledoit/Wolf-Test (studentisiert) für die Sharpe-Differenz
- H21c: Monatsrenditen und um einen NYSE-Tag verschobene EM-Reihe (§4.3)

### 6.2 Explorativ (nicht vorab für eine Entscheidung vorgesehen, ausdrücklich als explorativ zu kennzeichnen)

- Wöchentlicher Takt (Stichtag letzter Handelstag der Vorwoche, Umsetzung am ersten Handelstag der Woche); Umsetzung erst bei mindestens 5 Tage bestehendem Regimewechsel
- Gespiegelte Zuordnung (w_MOM und w_TSY je Regime vertauscht)
- Variante B des Bootstraps (§5.2), sofern vor dem Freeze spezifiziert

Kein Ergebnis aus §6 darf eine Festlegung aus §§3–5 ersetzen; insbesondere wird der Monatstakt nicht durch einen anderen Takt ersetzt, weil dieser besser aussieht.

## 7. n_trials, DSR und vorgelagerte explorative Auswahl

**Formale DSR-Kandidaten:** **3** (je ein Regelportfolio H21a, H21b, H21c gegen seine Kontrolle B). Ebene-1-Tests, Kontrollen A und B′, Referenzen und Sensitivitäten zählen nicht. Stand vor H21: der zum Freeze-Zeitpunkt eingefrorene Bestand (Stand im H20-Entwurf: 42 laut `H4_makro_achse.md`, Z. 82; zuzüglich H18 und H20, falls vorher eingefroren). Nach H21: Bestand + 3. Primär- und Sekundärfamilie und der DSR-Zähler sind getrennte Größen.

**Vorgelagerte explorative Suche (getrennt von den formalen Kandidaten ausgewiesen):** Bevor H21 formuliert wurde, wurden am 01.12.2026 im Chat folgende Alternativen betrachtet (nur Jahres- bzw. annualisierte Werte):

| Betrachtung | Alternativen |
|---|---|
| Gegenstücke bzw. Beimischungen zu TSY | MSCI World (Markt), MSCI Emerging Markets, MSCI ACWI Momentum, MSCI World Minimum Volatility Advanced Select; zusätzlich nur annualisiert: MSCI World Momentum, Quality, Value |
| Zwei-Komponenten-Mischungen World/TSY | 0 %, 30 %, 50 %, 70 %, 100 % TSY |
| Drei-Komponenten-Raster World/TSY/EM | alle Mischungen in 10-%-Schritten (66 Kombinationen), Maximierung von Rendite, Sharpe-Näherung und Minimierung der Schwankung; Teilperioden 2018–2021 und 2022–2025 |
| Vier-Komponenten-Mischungen World/TSY/MinVol/Momentum | 7 ausgewählte Kombinationen |
| Ergebnis der Auswahl | Momentum als Gegenstück (niedrigste Korrelation der Jahresrenditen zu TSY: 0,68) |

Gezählte explorative Konfigurationen: 7 betrachtete Alternativindizes + 5 Zwei-Komponenten-Mischungen + 66 Drei-Komponenten-Mischungen + 7 Vier-Komponenten-Mischungen = **85**. Diese Konfigurationen sind stark korreliert (gemeinsame Indizes, überlappende Gewichte, nur acht Jahreswerte); ihre effektive Zahl unabhängiger Versuche ist nicht bekannt und liegt vermutlich deutlich darunter.

**Berücksichtigung bei der DSR-Einordnung (vorab festgelegt):** Der DSR für H21a (und deskriptiv für H21b/c) wird für **drei effektive Versuchszahlen** berichtet:

| Szenario | n_trials | Begründung |
|---|---|---|
| N_formal | Bestand + 3 | nur die präregistrierten H21-Kandidaten |
| N_mittel | Bestand + 3 + 7 | zusätzlich je ein Versuch für jeden der 7 betrachteten Alternativindizes (Wahl des Gegenstücks als eigentliche Selektionsentscheidung; Mischungen desselben Index nicht gesondert) |
| N_hoch | Bestand + 3 + 85 | konservative Obergrenze: jede explorative Konfiguration als eigener Versuch |

- Die Varianz der Sharpe-Quotienten über Versuche, die der DSR benötigt, wird nach der in `regime-test` für den DSR verwendeten Konvention bestimmt; diese wird beim Freeze mit Belegstelle festgehalten. Für die explorativen Konfigurationen liegen keine Tages-Sharpe-Quotienten vor; sie gehen nur über n_trials ein.
- **Kennzeichnung:** Der DSR ist für H21 eine **unvollständige Selektionskorrektur**. Keines der drei Szenarien ist als zutreffende effektive Versuchszahl belegt; berichtet werden alle drei, ohne nachträgliche Auswahl des günstigsten.
- Die Primärtestregel (§5.2) bleibt davon unberührt; der DSR ist keine Bedingung des positiven Ergebnisses in §5.3.

**Interpretation:** Ein berichteter DSR-Wert für H21 darf nicht so gelesen werden, als sei TSY + MOM vor Sichtung historischer Daten ausgewählt worden. Die Aufstellung wird im Ergebnisbericht neben den drei DSR-Werten wiedergegeben. Varianten (andere Gewichte, andere Bausteine, Kombination H21b+c, andere Takte, optimierte Zuordnungen, andere Regionen) sind nur als neue, separat nummerierte Hypothesen zulässig.

## 8. Was aus einem Ergebnis folgen darf

- **Positives Ergebnis H21a:** begründet nur eine weitere Forschungsphase: eine regimegesteuerte Faktorallokation als Konzept für UIQ zu entwerfen (eigene Präregistrierung, Prüf-Branch, Reviewer-Freigabe). Keine Anlageempfehlung, keine automatische Umsetzung, keine Produktionsfolge.
- **Positives Ergebnis nur in H21b oder H21c:** keine Konzeptfreigabe; Anlass höchstens für eine eigene, neu präregistrierte Hypothese.
- **Kein positives Ergebnis:** keine regimegesteuerte Rotation zwischen diesen Bausteinen auf dieser Grundlage; eine statische Beimischung ist nicht Gegenstand von H21.
- Runde 2 bleibt in jedem Fall unberührt.

## 9. Abbruchkriterien

- **Morningstar-Historie** nicht nach den fünf Nachweispflichten in §4.2 belegbar → H21a wird mit dieser Reihe nicht getestet; ohne zulässigen Ersatz vor dem Freeze entfällt H21 als Ganzes (H21b/c setzen TSY voraus).
- **GEX-Nachweise** (§2.3) nicht erbracht → kein Abbruch, sondern vorab festgelegte Ersatzregel (Primärdefinition ohne GEX-Regel).
- **EM-Zeitstempel** (§4.3) nicht belegt → H21c wird nicht eingefroren.
- Eine Reihe aus §4.2 nicht mit dokumentierter Herkunft und geklärten Nutzungsrechten beschaffbar → kein Freeze für die betroffene Hypothese.
- Renditebasis weder vereinheitlicht noch quantifiziert (§4.2) → kein Freeze.
- Fehlende Indexstände der Klasse B (Datenfehler), die nicht aus einer zweiten dokumentierten Quelle geschlossen werden können, oder Lücken der Klasse C im Fenster (§4.5) → kein Freeze für die betroffene Hypothese. Fälle, die keiner Klasse eindeutig zugeordnet werden können, gelten als Klasse B.
- Behandlung teilweise geschlossener Märkte durch den Indexanbieter nicht belegt (§4.5) → kein Freeze für H21c. Fehlende r_f-Werte über 0,5 % der Handelstage oder über 5 aufeinanderfolgende Handelstage (nach Fortschreibung) → kein Freeze.
- Weniger als zwei Regime mit mindestens 250 Handelstagen → Ebene 1 nur deskriptiv; Ebene 2 bleibt zulässig, da sie nicht nach Regimen aufteilt.
- Runde 2 nicht abgeschlossen und ausgewertet → kein Freeze.

## 10. Abgrenzung

- **Runde 2:** keine gemeinsamen Daten, kein Einfluss.
- **H18** (Vol-Skalierung): steuert das Gesamtexposure; H21 steuert die Aufteilung zwischen Bausteinen bei vollem Exposure. Keine gemeinsamen Tests.
- **H20** (Optionsschreiben): andere Forschungsfrage und andere Instrumente; H21 hat Kalender-, Regime-, T-Bill- und Bootstrap-Regeln aus H20.7 übernommen und ist davon ab H21.2 unabhängig.
- **Quellenregeln** (Pilot Dividendenstrategie): H21 prüft keine aus Interviews abgeleitete Regel; eine spätere Verknüpfung bräuchte eine eigene Präregistrierung.

## 11. Freeze- und Freigabe-Checkliste

- [ ] Methodische Reviews abgeschlossen (vor Beginn der Datenbeschaffung)
- [ ] Morningstar-Historie nach §4.2 (fünf Nachweise) belegt oder TSY-Reihe vor dem Freeze ersetzt
- [ ] GEX-Verfügbarkeit, Revisionen und Provenienz nach §2.3 für **alle** verwendeten Regimebeobachtungen geprüft; Primärdefinition (mit oder ohne GEX-Regel) einheitlich für alle Ebenen festgelegt
- [ ] H21c: EM-Zeitstempel und Währungsumrechnung belegt (§4.3); Implementierung mit bausteinspezifischem Umschichtungszeitpunkt; sonst H21c nicht einfrieren
- [ ] Fehlende Indexstände je Baustein nach §4.5 klassifiziert (A/B/C), dokumentiert und – soweit Klasse B – aus zweiter Quelle geschlossen; Anbieterverhalten bei teilweise geschlossenen Märkten belegt
- [ ] B′-Verfahren (§3.4) implementiert wie spezifiziert; NAV-Rekursion (§5.3 Nr. 3) und HAC auf unverkürzter Kalenderachse (§5.1) im Skript umgesetzt
- [ ] DSR-Konvention (Varianz der Versuchs-Sharpe-Quotienten) mit Belegstelle; drei n_trials-Szenarien (§7) festgehalten
- [ ] Runde 2 abgeschlossen und ausgewertet; Reihenfolge gegenüber H5/H6, H18, Phase 4, H19, H20 von Axel festgelegt
- [ ] Vorannahmen in §3.1/§3.2 mit Literatur belegt oder nach Streichregel gesetzt
- [ ] Datenquellen nach §4.2 belegt; Snapshots + SHA-256 + `PROVENIENZ.md`; Renditebasis vereinheitlicht oder δ quantifiziert; MSCI-USA-Abdeckung belegt
- [ ] Kalendergrenzen nach §4.1 bestimmt; Regime an allen Stichtagen, Regimehäufigkeiten und w̄ für Kontrolle B ohne Renditeeinsicht berechnet und festgeschrieben
- [ ] Newey-West-Lag, Bootstrap-Parameter (L, B, Seed, Bibliotheksversion) bestätigt; Skript-SHA-256 im Freeze-Commit
- [ ] Variante B des Bootstraps vollständig spezifiziert oder gestrichen
- [ ] Schwellen und Kosten in §5.3 festgelegt
- [ ] n_trials-Stand mit Belegstellen und Aufstellung der explorativen Vorauswahl (§7) dokumentiert
- [ ] Externes Review (ChatGPT) der Freeze-Fassung
- [ ] Status auf „eingefroren“ gesetzt, Commit **vor** jeder Auswertung

## Quellen

- Morningstar Indexes, Indexseite Morningstar US Dividend and Buyback (Auflage 25.09.2017, Performance-Beginn 16.06.2006, Rekonstitution jährlich, Rebalancing quartalsweise), https://indexes.morningstar.com/indexes/details/morningstar-us-dividend-and-buyback-FS0000DEJ7 (abgerufen 01.12.2026)
- Morningstar, Construction Rules for the Morningstar US Dividend and Buyback Index (August 2025): Universum Morningstar US Market Index (obere 97 % des investierbaren Marktes), TSY > 0,1 %, Ausschluss oberste 5 %, Ranking 0,75 · z(Dividendenrendite) + 0,25 · z(Rückkaufrendite), Auswahl bis 50 % der Total Shareholder Payout Dollars, Cap 4,9 %, Sektor ±5 %, keine Verschuldungs- oder Qualitätsfilter, außerplanmäßige Rekonstitution 12/2022, https://indexes.morningstar.com/api/docs/68b1e4f05075c3fdf69ffa0b (abgerufen 01.12.2026)
- Morningstar Indexes, Enhancements to the Morningstar US Dividend and Buyback Index (Methodikänderung 2022), https://indexes.morningstar.com/insights/perspective/blt4e294e14c36cf3de/enhancements-to-the-morningstar-us-dividend-and-buyback-index (via Suche, 01.12.2026)
- Morningstar, Factsheet Morningstar US Dividend and Buyback TR USD, Stand 31.10.2026 (Renditebasis Total Return; Benchmarks Morningstar US Market TR USD und Morningstar Developed Markets GR USD), doc.morningstar.com (abgerufen 01.12.2026)
- Repo-Befunde: `compare_approaches_final_v2.py` (Z. 29–41), `prepare_data.py`, `data/DIX.csv` (Stand `2e060b0`); H20 Rev. H20.7 (Branch `h20-optionsstudie-cboe-entwurf`), Abschnitte 2, 3.1, 3.2.1, 4

## Literatur (Suchhinweise, vor dem Freeze gegen die Originale prüfen)

- Daniel, K. & Moskowitz, T. J. (2016). Momentum crashes. Journal of Financial Economics. (Vorannahme POST_PANIC_REVERSION)
- Politis, D. N. & Romano, J. P. (1994). The Stationary Bootstrap.
- Newey, W. K. & West, K. D. (1987). HAC covariance matrix.
- Holm, S. (1979). A Simple Sequentially Rejective Multiple Test Procedure.
- Bailey, D. H. & López de Prado, M. (2014). The Deflated Sharpe Ratio.
- Ledoit, O. & Wolf, M. (2008). Robust performance hypothesis testing with the Sharpe ratio.
- MSCI-Methodikdokumente zu MSCI USA, MSCI USA Momentum und MSCI Emerging Markets (Abdeckung, Schlusskurse, Währungsumrechnung)
- Literatur zu Momentum in ruhigen Aufwärtsphasen, zum Verhalten von Ausschüttungs- bzw. Shareholder-Yield-Strategien in Stressphasen und zu Small-Cap- und Schwellenländer-Beta in Erholungsphasen: noch zu recherchieren (Vorannahmen §3.1, §3.2)
