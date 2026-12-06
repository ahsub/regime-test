# Präregistrierung H22 – Handeln institutionelle Futures-Teilnehmer antizyklisch? (CFTC-COT: Bitcoin, Gold, Rohöl)

**Status: ENTWURF · GEPARKT · Rev. H22.0** · 06.12.2026 · **nicht eingefroren · nicht freigegeben**
Nummer **vorläufig**: H22 ist am 06.12.2026 in `main` und in allen Remote-Branches nicht belegt (geprüft: `docs/literatur-readme-marketstate-review`, `h5-saisonalitaet-entwurf`, `h19-financial-dynamics-entwurf`, `h20-optionsstudie-cboe-entwurf`, `h21-faktorrotation-entwurf`, `ludwig-praereg-entwurf`, `pcr-daily-loader`, `review-evalprotokoll-nachtrag-1`, `review-evalprotokoll-v1.0`). Vor dem Commit erneut prüfen.

**Forschungsentwurf. Keine Aussage über UIQ, keine Produktionsanforderung, keine UIQ-Integration, kein Public-Output, keine Handelsregel.** Dieser Entwurf erzeugt keine Implementierungsfreigabe. Einordnung in die bestehende Reihenfolge (H5/H6 → H18-Freeze → Phase-4-Präregistrierung): H22 steht **hinter** diesen Punkten. Bis zum dokumentierten Go/No-Go (Abschnitt 12): **kein Code, kein Datenabruf für die Auswertung.**

Herkunft der Idee: Frage von Axel (06.12.2026), ob sich mit UIQ sehen oder nachweisen lässt, dass institutionelle Anleger in einzelnen Anlageklassen (Kryptowährungen, Gold, Rohstoffe) antizyklisch kaufen oder verkaufen.

Architektur analog H18/H21. Vor dem Einfrieren darf dieses Dokument überarbeitet werden, **solange keine Positions- und Renditedaten des Untersuchungsfensters gemeinsam ausgewertet wurden**. Nach dem Einfrieren: Änderungen nur als neue, separat nummerierte Hypothese (H22b …).

## 1. Fragestellung

**Hängt die wöchentliche Veränderung der Netto-Futures-Position einer vorab festgelegten Händlergruppe mit der vorangegangenen Kursentwicklung des Basiswerts zusammen, und wenn ja, mit welchem Vorzeichen?**

- negativer Zusammenhang = **antizyklisch** (Aufbau nach Kursrückgang, Abbau nach Kursanstieg)
- positiver Zusammenhang = **prozyklisch/trendfolgend**
- kein belastbarer Zusammenhang = keine Aussage

Die Frage ist **beschreibend-inferenziell** (Verhalten), nicht prognostisch (Ertrag). Ob die Positionierung künftige Renditen vorhersagt, ist ausdrücklich **nicht** Teil von H22 und wäre eine eigene Hypothese.

Bewusst **nicht** Teil von H22:

- keine Handelsregel, keine Sharpe-/Drawdown-Kennzahlen, keine Strategiegates, kein Beitrag zum Gate-`n_trials` (Abschnitt 8);
- keine Aussagen über einzelne Institute, Motive oder „Smart Money“;
- kein Spot-, OTC- oder ETF-Bestand (nur börsengehandelte US-Futures, siehe Abschnitt 4);
- keine Regime-Konditionierung und keine `classify_regime_v2()`-Einbindung (allenfalls spätere, separat nummerierte Erweiterung);
- keine Parameteroptimierung und keine nachträgliche Wahl von Fenstern oder Gruppen.

## 2. Begriffsklärung: Was „institutionell“ in den Daten bedeutet

Die CFTC-Kategorien beruhen auf der Selbstauskunft der meldepflichtigen Händler (Form 40) und bündeln jeweils viele Akteure. Sie sind **nicht** deckungsgleich mit „institutionellen Anlegern“ im umgangssprachlichen Sinn. Zuordnung für H22:

- **Finanz-Futures (Traders-in-Financial-Futures-Bericht, TFF):** Kategorien Dealer/Intermediary, Asset Manager/Institutional, Leveraged Funds, Other Reportables. Für H22 gilt **Asset Manager/Institutional** als nächstliegende Abbildung „institutioneller Anleger“, **Leveraged Funds** (Hedgefonds, CTAs, CPOs) als zweite Gruppe.
- **Rohstoff-Futures inkl. Gold und Rohöl (Disaggregated-Bericht):** Kategorien Producer/Merchant/Processor/User, Swap Dealers, Managed Money, Other Reportables. Eine Kategorie „Asset Manager“ gibt es dort nicht. Für H22 gilt **Managed Money** als Abbildung professioneller Finanzinvestoren; diese Kategorie umfasst auch CTAs und ist daher **nicht** mit „institutionell“ gleichzusetzen. Das wird im Ergebnis so benannt.

Ein Ergebnis für Managed Money ist deshalb kein Ergebnis über „institutionelle Anleger“ im engeren Sinn, sondern über diese CFTC-Kategorie.

## 3. Hypothesen (Primärfamilie, vor dem Freeze festzuschreiben)

Vier Primärtests, gemeinsam korrigiert (Abschnitt 8). Die Auswahl ist ein **Vorschlag** und wird im externen Review bestätigt oder ersetzt, **bevor** der Freeze erfolgt.

- **H22-BTC-AM:** CME-Bitcoin-Futures, TFF, Asset Manager/Institutional
- **H22-BTC-LF:** CME-Bitcoin-Futures, TFF, Leveraged Funds
- **H22-GC-MM:** COMEX-Gold-Futures, Disaggregated, Managed Money
- **H22-CL-MM:** NYMEX-WTI-Rohöl-Futures, Disaggregated, Managed Money

Je Test: H0: β = 0 · H1: β ≠ 0, **zweiseitig** (die Fragestellung lässt beide Vorzeichen offen), Familien-α = 0,05.

## 4. Variablen und Modell

**Positionsmaß (je Woche t, Positionsstichtag Dienstag):**
NetShare_t = (Long_t − Short_t) / OpenInterest_t der jeweiligen Gruppe, futures-only. Spread-Positionen gehen nicht in Long/Short ein.
ΔNet_t = NetShare_t − NetShare_(t−1). Normierung auf das Open Interest, weil sich das Marktvolumen über die Jahre stark verändert.

**Renditen (log, auf denselben Dienstagsstichtag bezogen):**
- r_kontemp = Rendite von Dienstag t−1 bis Dienstag t (Woche der Positionsänderung)
- r_vor = Rendite von Dienstag t−5 bis Dienstag t−1 (vier Wochen **vor** der Positionsänderung)

**Primärmodell (je Test eine Regression):**
ΔNet_t = α + β · r_vor + γ · r_kontemp + ε_t

**Primärkoeffizient ist β.** Begründung: Die zeitgleiche Rendite r_kontemp ist durch Rückkopplung verzerrt; Käufe der Gruppe selbst können den Kurs in derselben Woche bewegen. γ wird daher nur als Kontrolle mitgeführt und nicht als Verhaltensbefund interpretiert. β misst die Reaktion auf eine **bereits abgeschlossene** Kursentwicklung.

**Standardfehler:** Newey-West (HAC), feste Lag-Länge 4 Wochen (vor Freeze bestätigen). Zusätzlich Block-Bootstrap (Blocklänge 8 Wochen, 10 000 Ziehungen, fester Seed) als Robustheitsprüfung des p-Werts.

**Timing:** Positionen und Preise beziehen sich auf denselben Dienstag. Da H22 Verhalten beschreibt und kein Signal handelt, spielt der Veröffentlichungszeitpunkt (Freitag) für die Regression keine Rolle. Für jede spätere prognostische Verwendung gilt dagegen die UIQ-Konvention `uiq_effective_date` = Berichtsdatum + 3 Kalendertage (`ko-aggregator/cot_layer.py`).

## 5. Daten und Datenherkunft (Freeze-Voraussetzung)

**Positionsdaten:** CFTC Public Reporting (Socrata-API), TFF futures-only (Datensatz `gpe5-46if`, bereits in `ko-aggregator/cot_layer.py` verwendet) und Disaggregated futures-only (Datensatz `72hh-3qpy`, Kennung vor Verwendung bestätigen). Alternativ die historischen Jahresdateien der CFTC („Historical Compressed“).

**Bezug zum UIQ-CoT-Collector:** `cot_layer.py` (v1.1) deckt nur sechs TFF-Instrumente ab (SP500, NASDAQ100, RUSSELL2000, VIX, UST10Y, UST2Y), **weder Bitcoin noch Gold noch Rohöl**. H22 erweitert den UIQ-Collector **nicht**. Ein eigener Loader entsteht in `regime-test` (analog PCR-Loader), erst nach Go/No-Go.

**Exakte CFTC-Marktbezeichnungen** (`market_and_exchange_names`) für Bitcoin, Gold und WTI sind **noch nicht verifiziert**. Vor dem Freeze wie in `cot_layer.py` (18.09.2026) gegen Live-Daten prüfen, inklusive aller historischen Umbenennungen; bei den Finanz-Futures wurden diese im Februar 2022 umbenannt. Nur den Standardkontrakt verwenden (nicht Micro-/Nano-Kontrakte). Ob dieser Kontrakt durchgehend existiert, ist vor dem Freeze zu prüfen.

**Preisdaten:** je Basiswert eine einzige, vorab festgelegte Dienstagsschlussreihe mit dokumentierter Herkunft. Kandidaten (alle **ungeprüft**): Futures-Settlements des Front-Kontrakts (Rollartefakte dokumentieren) oder eine Referenzreihe des Basiswerts. Die Wahl wird vor dem Freeze festgeschrieben und nicht nach Ergebnis gewechselt.

Je Quelle vor dem Freeze: Abrufdatum, SHA-256, `PROVENIENZ.md` unter `data/raw/<quelle>/<datum>/`, Historienbeginn, Lücken und Feiertagsbehandlung (Wochen ohne Dienstagsbericht).

## 6. Untersuchungsfenster und bekannte Störgrößen

- **Gold, Rohöl:** ab Beginn der Disaggregated-Historie (laut CFTC 13.06.2006) bis zum Freeze-Datum.
- **Bitcoin:** ab dem ersten TFF-Bericht für den Standardkontrakt (Datum vor Freeze aus den Daten bestimmen) bis zum Freeze-Datum. Deutlich kürzere Historie, daher geringere Teststärke; das wird im Ergebnis benannt.
- **Strukturbruch Bitcoin:** Die Einführung von Spot-Bitcoin-ETFs in den USA kann die Futures-Positionierung verändert haben (Datum vor Freeze belegen). Pflicht-Sekundäranalyse: Primärmodell getrennt vor und nach diesem Datum, rein deskriptiv.
- **Absicherungen vs. Richtungspositionen:** Short-Positionen können Absicherungen sein, etwa gegen gehaltene Spot- oder ETF-Bestände, und müssen keine Richtungswetten sein. COT-Daten unterscheiden das nicht. Ein Befund wird deshalb als „Positionsveränderung“ formuliert, nicht als „Kauf-/Verkaufsentscheidung aus Überzeugung“.
- **Verfall/Rollen:** Open Interest und Positionen schwanken um Verfallstermine. Pflicht-Sekundäranalyse: Ausschluss der Verfallswochen.
- **Umklassifizierungen** einzelner Händler durch die CFTC sind von außen nicht sichtbar und können Sprünge erzeugen. Ausreißerwochen werden berichtet, nicht still entfernt.

## 7. Sekundäranalysen (vorab festgelegt, ändern die Primärentscheidung nicht)

- Alternative Fenster für r_vor: 1 Woche und 13 Wochen. Das sind keine Alternativen zum Primärfenster, sondern Sensitivität.
- **Methodenkontrolle:** dasselbe Modell für Producer/Merchant bei Gold und Rohöl. Die Literatur berichtet für Produzenten überwiegend antizyklisches Verhalten (Belege vor Freeze am Original prüfen, Abschnitt 9). Findet das Modell dort kein Muster, ist das ein Warnhinweis auf die Methode und wird so berichtet.
- Swap Dealers (Gold, Rohöl) und Ether (TFF, Asset Manager und Leveraged Funds), falls die Historie ausreicht.
- Vor-/Nach-ETF-Teilung (Bitcoin), Ausschluss der Verfallswochen (alle), futures-and-options-combined statt futures-only.
- Deskriptiv: Zeitreihen von NetShare und rollierendes β (156 Wochen) als Grafik, ohne Test.

## 8. Mehrfachtest-Regel

- Primärfamilie = vier Tests aus Abschnitt 3, Korrektur nach **Holm** auf α = 0,05.
- Sekundäranalysen werden unkorrigiert mit dem Hinweis „explorativ“ berichtet und nicht zu Primärbefunden hochgestuft.
- H22 ist **keine** Strategie- oder Gate-Hypothese und zählt deshalb **nicht** zum `n_trials`-Zähler der Gate-Familie (H1 ff.). Sollte aus H22 später eine prognostische oder handelbare Hypothese abgeleitet werden, zählt diese dort mit, und H22 ist als Vorstudie im Selektionskontext offenzulegen.

**Ergebnisformulierung:** je Test „antizyklisches Muster statistisch nachgewiesen“ (β < 0, H0 nach Holm abgelehnt), „prozyklisches Muster statistisch nachgewiesen“ (β > 0, H0 abgelehnt) oder „kein belastbarer statistischer Nachweis“, ausdrücklich nicht „widerlegt“. Ein Nachweis bezieht sich immer auf die CFTC-Kategorie, nicht auf „die Institutionellen“.

## 9. Prior Research (Freeze-Voraussetzung)

Vor dem Freeze in `docs/preregistration/H22_prior_research.md` dokumentieren, alle Angaben **am Original prüfen**. Die folgenden Einträge sind nur Suchhinweise aus einer Websuche vom 06.12.2026, nicht geprüft:

- Boos & Grob (2022), „Tracking speculative trading“ (ZHAW): Positionsänderungen von Spekulanten weitgehend durch Trendfolge erklärt; Produzenten handeln antizyklisch. https://digitalcollection.zhaw.ch/bitstream/11475/26934/3/2022_Boos-Grob_Tracking-speculative-trading.pdf
- MPRA-Arbeitspapier 36426: Spekulanten nach Kontrolle von Risikofaktoren antizyklisch, Hedger trendfolgend, also gegenläufig zur vorigen Quelle. https://mpra.ub.uni-muenchen.de/36426/1/MPRA_paper_36426.pdf
- Rodrigues (2023), Maastricht University: Nachfrage von Indexinvestoren negativ mit vergangenen Rohstoffrenditen verknüpft. https://cris.maastrichtuniversity.nl/ws/files/185698215/Rodrigues-2023-Destabilizing-or-passive-The-impact.pdf
- NBER-Konferenzpapier f69870: Hedger handeln antizyklisch, Spekulanten ungeduldiger. https://conference.nber.org/conf_papers/f69870/f69870.pdf
- Studie zu großen Hedgefonds/CTAs auf CFTC-Daten (AgEcon Search 18935): positive Rückkopplung nur in geringem Umfang. https://ageconsearch.umn.edu/record/18935

Die widersprüchlichen Befunde sprechen für eine vorab festgelegte Methodik. Für die Dokumentation je Arbeit festhalten: Märkte, Zeitraum, Positionsmaß (Niveau/Veränderung, Normierung), Renditefenster, Kontrollvariablen, Ergebnisvorzeichen.

## 10. Grenzen der Aussage (gehören in jede Ergebnisdarstellung)

- Nur US-Futures-Märkte, nur meldepflichtige Großpositionen; Spot, OTC, ETFs und ausländische Börsen fehlen.
- Gruppenaggregate auf Basis von Selbstklassifizierung; keine Aussage über einzelne Akteure.
- Keine Unterscheidung zwischen Absicherung und Richtungsposition.
- Statistischer Zusammenhang, keine Kausalaussage über Motive.
- Wöchentliche Auflösung: Verhalten innerhalb der Woche ist nicht sichtbar.

## 11. Abbruchkriterien

- Positionshistorie für einen Primärtest nicht mit dokumentierter Herkunft beschaffbar oder Marktbezeichnungen nicht lückenlos verkettbar → dieser Test entfällt vor dem Freeze; die Familie wird entsprechend verkleinert und neu festgeschrieben.
- Keine Preisreihe mit Dienstagsstand und dokumentierter Herkunft → Abbruch des betreffenden Tests.
- Prior-Research-Dokument (Abschnitt 9) nicht erstellbar → kein Freeze.
- Hinweis auf Datenfehler, die nur nach Sichtung der Ergebnisse auffallen → Dokumentation als Abweichung; keine stille Korrektur.

## 12. Freeze- und Freigabe-Checkliste

- [ ] Reihenfolge eingehalten (H5/H6 → H18-Freeze → Phase-4-Präregistrierung), Go/No-Go für H22 dokumentiert
- [ ] Nummer H22 gegen alle Branches bestätigt
- [ ] Primärfamilie (Abschnitt 3) und Gruppenzuordnung (Abschnitt 2) im externen Review bestätigt
- [ ] Modell, Fenster (4 Wochen), HAC-Lag, Bootstrap-Einstellungen und Seed festgeschrieben
- [ ] CFTC-Marktbezeichnungen inkl. Umbenennungen gegen Live-Daten verifiziert, Standardkontrakt je Markt festgelegt
- [ ] Preisquelle je Basiswert festgelegt; Snapshot + SHA-256 + `PROVENIENZ.md`
- [ ] Datum der Spot-Bitcoin-ETF-Einführung belegt
- [ ] `H22_prior_research.md` erstellt
- [ ] QC-Bericht (Lücken, Ausreißer, Verfallswochen)
- [ ] Externes Review des Entwurfs
- [ ] Status auf „eingefroren“ gesetzt, Commit **vor** jeder gemeinsamen Auswertung von Positions- und Renditedaten

## Quellen zu den Datenbegriffen (geprüft 06.12.2026)

- CFTC, Traders in Financial Futures – Explanatory Notes (Kategorien Dealer/Intermediary, Asset Manager/Institutional, Leveraged Funds, Other Reportables). https://www.cftc.gov/idc/groups/public/@commitmentsoftraders/documents/file/tfmexplanatorynotes.pdf
- CFTC, Disaggregated Explanatory Notes (historische Daten ab 13.06.2006). https://www.cftc.gov/MarketReports/CommitmentsofTraders/DisaggregatedExplanatoryNotes/index.htm
- OFR Hedge Fund Monitor, TFF-Datensatz (Berichtsstichtag Dienstag, Schwelle 20 meldepflichtige Händler). https://financialresearch.gov/hedge-fund-monitor/datasets/tff
