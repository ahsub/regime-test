# H21 – Nachweisstand Morningstar-Historie (§4.2) und GEX (§2.3)

**Stand:** 02.12.2026, Rev. 5 (Rev. 2: Korrekturen nach Review des Commits `4d736b5`; Rev. 3: Versionsbezug aktualisiert; Rev. 4: Versandnachweis §6; Rev. 5: Reihenfolge in §5 als historischer Ablauf präzisiert) · **Bezug:** H21.6 (Prüf-Branch `h21-faktorrotation-entwurf`, Commit `1ae4e6d`; Präregistrierungstext von H21.6 nach diesem Commit nur im Revisionseintrag präzisiert) · **Status:** Arbeitsdokument, kein Teil der Präregistrierung, keine Freeze-Entscheidung

**Abgrenzung (Stand dieses Dokuments):**
- keine GEX-Werte ausgewertet (nur Prüfsummenvergleich, §2.2);
- keine Kurs- oder Renditedaten der Bausteine aus §4.2 der Präregistrierung beschafft oder angefasst;
- keine Regime berechnet, keine Regime-Portfolios berechnet;
- keine Primärdefinition (mit oder ohne GEX-Regel) endgültig festgelegt;
- keine Freeze- oder Datenauswertungsfreigabe.

Offenlegung nach §4.4: Beim GEX-Abgleich wurden technisch die erste und die letzte Zeile der aktuellen SqueezeMetrics-Datei angezeigt (Datum, S&P-500-Stand, DIX, GEX vom 02.05.2011 und 01.12.2026); eine Auswertung dieser Werte fand nicht statt.

## 1. Morningstar US Dividend and Buyback Index – Nachweispflichten §4.2

### 1.1 Gefundene Dokumente

| Dokument | Stand | Fundstelle |
|---|---|---|
| Construction Rules (alte Methodik) | April 2020 | https://assets.contentstack.io/v3/assets/bltabf2a7413d5a8f05/blt6168235ce004799a/5eab27e05040e21f1e153d76/20200424_Construction_Rules_for_Morningstar_US_Dividend_and_Buyback_Index_final.pdf |
| Construction Rules (aktuelle Methodik) | August 2025 | https://indexes.morningstar.com/api/docs/68b1e4f05075c3fdf69ffa0b |
| Construction Rules | Oktober 2024 | https://indexes.morningstar.com/api/docs/66fc5abf3804eb58d7b205c1 (nur über Suche gesichtet) |
| Ankündigung der Methodikänderung | 17.11.2022 | https://indexes.morningstar.com/insights/perspective/blt4e294e14c36cf3de/enhancements-to-the-morningstar-us-dividend-and-buyback-index |
| Recalculation Guidelines | Oktober 2025 (Version 3) | https://indexes.morningstar.com/api/docs/68e7f76d029e7523c754e91c |
| Forschungspapier „Investing Across the Shareholder Yield Spectrum“ | 2023 | https://assets.contentstack.io/v3/assets/bltabf2a7413d5a8f05/bltcf927628078de22d/645bb4586f143f61766d05f7/Investing-Across-the-Shareholder-Yield-Spectrum.pdf |

Eine Fassung der Konstruktionsregeln aus dem Auflagejahr 2017 wurde nicht gefunden.

### 1.2 Was die Dokumente belegen

- **Alte Methodik (April 2020):** Auswahl bis **90 %** der aggregierten Total Shareholder Payout Dollars des Morningstar US Market Index; Eignung TSY > 0,1 %; Gewichtung nach Total Shareholder Payout Dollars; Cap 4,9 % je Wertpapier; im Rulebook April 2020 werden keine Sektorgrenzen genannt; Rekonstitution jährlich (dritter Freitag im Juni), Rebalancing quartalsweise.
- **Methodikänderung Dezember 2022** (Rulebook August 2025, Anhang 1; Ankündigung vom 17.11.2022): Yield-Trap-Filter (Ausschluss der obersten 5 %; **Kriterium uneinheitlich dokumentiert:** die Ankündigung vom 17.11.2022 nennt die obersten 5 % nach Dividendenrendite, das Rulebook August 2025 die obersten 5 % nach Total Shareholder Yield – aus den Dokumenten nicht entscheidbar, Frage 8 der Anfrage), Auswahl nach Adjusted Shareholder Yield (75 % Dividende, 25 % Rückkauf) statt Total Shareholder Yield, Abdeckung 50 % statt 90 %, Sektorgrenzen ±5 Prozentpunkte. Außerplanmäßige Rekonstitution im Dezember 2022. **Ein genaues Datum nennt keines der Dokumente.**
- **Weitere Änderung innerhalb des H21-Fensters:** „Prior to December 22, 2025, the constituent-level cap was applied at the security level“ – seit 22.12.2025 gilt der Cap je Unternehmen (Rulebook August 2025, Fußnote 2).
- **Rückgerechnete Historie:** Auflage 25.09.2017; Performance-Beginn 19.06.2006 „when the first back-tested index value was calculated“ (beide Rulebooks). Die Indexseite nennt dagegen 16.06.2006 als Performance-Beginn – **Widerspruch von drei Kalendertagen**, ungeklärt.
- **Behandlung der Historie nach Dezember 2022:** Die Ankündigung spricht von einem Backtest der neuen Regeln („back-test period“, „simulated returns“, hypothetische Indexrendite zum 30.09.2022). Ob die **offizielle** Reihe vor Dezember 2022 nach neuer Methodik neu berechnet oder die alte Live-Reihe beibehalten und verkettet wurde, steht in keinem der Dokumente.
- **Restatements:** Die Recalculation Guidelines regeln Korrekturen von Fehlern (Preise, Dividenden, Methodikanwendung) einschließlich Neuveröffentlichung betroffener Dateien, aber **nicht** die Behandlung der Historie bei geplanten Methodikänderungen. Datenkorrekturen im Rulebook: in der Regel prospektiv; Divisorfehler innerhalb von zwei Tagen rückwirkend.
- **Datenstand der Eingaben:** Rückkäufe aus den acht letzten Quartalsberichten, die „am Datenstichtag verfügbar“ sind; ein ausdrücklicher Point-in-Time-Vermerk fehlt.

### 1.3 Bewertung der fünf Nachweispflichten

| Nr. | Nachweis (§4.2) | Stand |
|---|---|---|
| 1 | dokumentierte Methodik je Abschnitt | **teilweise:** alte Methodik (April 2020) und aktuelle (August 2025) belegt; Fassung 2017 fehlt; Rückrechnungsmethodik 2006–2017 nicht dokumentiert |
| 2 | Methodikänderungen mit Gültigkeitszeitpunkten | **teilweise:** Dezember 2022 (ohne Tagesdatum), 22.12.2025 (Cap-Ebene); Vollständigkeit der Liste nicht belegt |
| 3 | Kennzeichnung rückgerechnet / live | **teilweise:** vor 25.09.2017 rückgerechnet; offen, ob nach Dezember 2022 auch der Abschnitt 2017–2022 neu (simuliert) berechnet wurde; Performance-Beginn widersprüchlich (16. bzw. 19.06.2006) |
| 4 | Methodik je Datenabschnitt im Fenster | **offen** |
| 5 | Kontinuität und Verkettung, rückwirkende Änderungen | **offen** |

**Folge:** Aus öffentlichen Dokumenten ist §4.2 nicht erfüllbar. Nach §9 wird H21a mit dieser Reihe nicht getestet, solange Nr. 4 und 5 offen sind. Nächster Schritt: schriftliche Anfrage an Morningstar Indexes (Entwurf in Abschnitt 3). Bleibt sie unbeantwortet oder ergebnislos, ist vor dem Freeze über eine Ersatzreihe zu entscheiden (§4.2, ohne Renditeeinsicht).

**Hinweis für die Interpretation, falls die Reihe zulässig wird:** Im Fenster 2011–2026 läge eine Reihe aus bis zu vier Abschnitten vor (Rückrechnung bis 09/2017, alte Methodik live bis 12/2022 – sofern nicht neu berechnet –, neue Methodik ab 12/2022, Cap-Änderung ab 22.12.2025). Die Live-Phase nach heutiger Methodik umfasst knapp vier Jahre; das betrifft die Pflichtsensitivität „ab Live-Beginn“ (§4.3, §5.3 Nr. 5b).

## 2. GEX (SqueezeMetrics) – Nachweispflichten §2.3

### 2.1 Veröffentlichungszeitpunkt (Nr. 1)

- **Öffentliche Dokumentation:** keine Angabe zum täglichen Veröffentlichungszeitpunkt gefunden. Ein Drittanbieter-Vergleich (FlashAlpha, aktualisiert 11.11.2026) stellt ebenfalls fest, dass die öffentlichen Unterlagen keine tägliche Veröffentlichungszeit nennen.
- **Eigene Beobachtung (eine Stichprobe):** Abruf von `https://squeezemetrics.com/monitor/static/DIX.csv` am 02.12.2026 (Claude in Chrome): HTTP-Header `Last-Modified: Tue, 01 Dec 2026 23:00:34 GMT` (= 18:00:34 Uhr New York), letzte Zeile mit Datum 01.12.2026. Der Wert des Tages t lag damit an diesem Tag rund zwei Stunden nach US-Handelsschluss vor – vor dem Zeitpunkt, zu dem H21 GEX_t verwendet (Regime von t+1, bekannt nach dem US-Schluss von t+1).
- **Bewertung:** Eine Stichprobe belegt das aktuelle Verhalten, **nicht** die Verfügbarkeit für 2011–2026. Ein historischer Nachweis ist aus öffentlichen Quellen nicht zu erbringen.

### 2.2 Revisionen (Nr. 2)

- **Vergleich zweier zeitlich getrennter Abzüge:** Snapshot im Repo `data/raw/squeezemetrics/2026-08-30/DIX.csv` (SHA-256 der Datei `e2d4898d…`, 3.855 Datenzeilen bis 28.08.2026) gegen den Abruf vom 02.12.2026 (3.920 Datenzeilen bis 01.12.2026, ETag `"6b0f5192-36ea5"`).
- **Verfahren:** SHA-256 über alle Zeilen mit Datum ≤ 28.08.2026, CR entfernt, Zeilen mit `\n` verbunden; einmal über alle Spalten, einmal nur über (Datum, GEX). Berechnung im Browser für den aktuellen Abruf, lokal für den Snapshot.
- **Ergebnis:** beide Prüfsummen identisch (alle Spalten `29a04828…`, nur GEX `04fc13ee…`). **Zwischen 30.08. und 02.12.2026 wurde keine der 3.855 historischen Datenzeilen geändert.**
- **Bewertung:** Belegt Revisionsfreiheit für ein Beobachtungsfenster von gut drei Monaten, nicht für frühere Zeiträume (z. B. eine Neuberechnung der Historie vor 2026).

### 2.3 Originalstände oder Rekonstruktion (Nr. 3)

- Keine öffentliche Aussage gefunden, ob die frei verfügbare Historie ab 02.05.2011 aus täglich fortgeschriebenen Originalständen besteht oder rückwirkend berechnet wurde.
- **Bewertung: offen**; aus öffentlichen Quellen voraussichtlich nicht klärbar (Anfrage an SqueezeMetrics möglich, Ergebnis ungewiss).

### 2.4 Folge nach §2.3

Nr. 1 (historisch) und Nr. 3 sind mit öffentlichen Quellen nicht belegbar. Nach der vorab festgelegten Ersatzregel wäre die Primärdefinition dann **„Regime ohne GEX-Regel“**, einheitlich für alle Ebenen; die GEX-Variante wird Sensitivität. Die Entscheidung fällt vor dem Freeze (Axel, Review) – mit oder ohne vorherige Anfrage an SqueezeMetrics.

## 3. Entwurf: Anfrage an Morningstar Indexes

An: indexes@morningstar.com (Kontaktadresse laut Factsheet)
Betreff: Morningstar US Dividend and Buyback Index (F00000ZE65) – methodology applicable to historical index levels

> Dear Morningstar Indexes team,
>
> for a documented research evaluation I need to establish which methodology applies to each part of the published history of the Morningstar US Dividend and Buyback Index TR USD (SecId F00000ZE65). From the construction rules (April 2020 and August 2025) and your note of 17 November 2022 I understand that the index was launched on 25 September 2017, that values before launch are back-tested, and that the methodology changed in December 2022. I could not find answers to the following points in the public documents:
>
> 1. On which exact date did the December 2022 methodology take effect, and on which date was the off-cycle reconstitution implemented?
> 2. For the period from 25 September 2017 to December 2022: do the currently published index levels reflect the live index calculated under the previous methodology, or were they recalculated under the current methodology?
> 3. If the live history was retained: how are the two segments linked, and is this documented?
> 4. Which methodology was used for the back-tested values before 25 September 2017, and were these values recalculated after December 2022?
> 5. Have published historical index levels or historical constituent lists been restated since launch, other than for error corrections?
> 6. The index page shows a performance start date of 16 June 2006, the construction rules state 19 June 2006. Which date is correct?
> 7. Are there construction rules dated 2017 or other versions between 2017 and April 2020 with methodology changes?
> 8. Your announcement of 17 November 2022 describes the exclusion of stocks in the top 5% by dividend yield, whereas the Construction Rules of August 2025 specify the top 5% by Total Shareholder Yield. Which criterion was implemented in December 2022, and has it changed since?
>
> Thank you for your help.
>
> Kind regards
> Dr. Axel Hildebrand

## 4. Anfrage an SqueezeMetrics (GEX-Provenienz)

An: Kontaktweg von SqueezeMetrics (Adresse vor dem Versand auf squeezemetrics.com prüfen; nicht aus Drittquellen übernommen)
Betreff: DIX.csv – provenance of historical GEX values since 2011

> Dear SqueezeMetrics team,
>
> I use the public file https://squeezemetrics.com/monitor/static/DIX.csv for a documented research study and need to describe the provenance of the GEX series. I would be grateful for answers to three questions:
>
> 1. Are the historical GEX values since May 2011 the values as originally published on each day, or were they computed retrospectively (for example after a change of the calculation method or of the underlying data)?
> 2. Do archived publication states or publication timestamps exist for earlier periods? In particular: at what time (US Eastern) is the value for a trading day usually added to the file, and has this changed over time?
> 3. Have historical GEX values been revised since publication, or has the calculation method changed? If so, is there documentation with dates?
>
> Thank you for your help.
>
> Kind regards
> Dr. Axel Hildebrand

## 5. Entscheidungen und weiteres Vorgehen (02.12.2026)

Festgelegt von Axel nach Empfehlung des Reviewers (ChatGPT, 02.12.2026):

1. **Morningstar:** Anfrage nach Abschnitt 3 stellen, die acht Fragen (Frage 8 nach Review vom 02.12.2026 ergänzt) unverändert konkret und neutral. Eine ausweichende oder unvollständige Antwort gilt **nicht** als Nachweis.
2. **GEX:** zuerst Provenienzanfrage an SqueezeMetrics (Abschnitt 4). Formaler Auslöser der vorab festgelegten Ersatzregel (§2.3 der Präregistrierung) ist allein, dass die rechtzeitige Verfügbarkeit von GEX_(t−1) für die verwendeten Regimebeobachtungen nicht belegt werden kann oder wesentliche rückwirkende Revisionen nicht auszuschließen sind. Die Frage Originalstand gegenüber Rekonstruktion dient der Klärung dieser beiden Punkte und ist kein eigener Auslöser. Tritt ein Auslöser ein, gilt die Ersatzregel: Primärdefinition „Regime ohne GEX-Regel“ für alle Ebenen, GEX-Variante als gekennzeichnete Sensitivität. Keine Auswahl anhand von Ergebnissen.
3. **Dieses Dokument:** reiner Dokumentations-Commit auf dem Prüf-Branch `h21-faktorrotation-entwurf`; kein Merge nach `main`, kein Freeze.

**Ursprünglich geplante Reihenfolge:** (1) Dokumentations-Commit der damaligen Fassung (erfolgt mit `4d736b5`) → (2) Versand beider Anfragen → (3) Antworten dokumentieren und an den Anforderungen aus §2.3 und §4.2 der Präregistrierung bewerten → (4) erst danach die offenen Datenquellenpunkte der Freeze-Checkliste (§11) entscheiden. Der tatsächliche Versand ist in Abschnitt 6 dokumentiert; spätere Revisionen dieses Dokuments (Rev. 2–4) entstanden teils nach dem Versand.

**Optional:** weitere GEX-Abzüge in größeren Abständen (z. B. monatlich bis zum Freeze) mit demselben Prüfsummenverfahren, um das Beobachtungsfenster für Revisionen zu verlängern.

## 6. Versandnachweis (02.12.2026)

Versand aus dem Gmail-Konto von Axel nach seiner ausdrücklichen Freigabe vom 02.12.2026, rund 00:52 Uhr MEZ (01.12.2026, rund 23:52 UTC). Inhaltliche Bewertung von Antworten folgt in einem eigenen Nachtrag.

| Empfänger | Herkunft der Adresse | Inhalt der versandten Fassung | Gmail-Nachrichten-ID |
|---|---|---|---|
| Morningstar Indexes, `indexes@morningstar.com` | Kontaktangabe im Factsheet des Index (Stand 31.10.2026) | Wortlaut von Abschnitt 3, **acht Fragen** (Frage 8 nach Review vom 02.12.2026), Betreff „Morningstar US Dividend and Buyback Index (F00000ZE65) – methodology applicable to historical index levels“ | `1a2340675074c1df` |
| SqueezeMetrics, `support@sqzme.co` | Kontaktseite `squeezemetrics.com/monitor/contact` und Support-Link in `squeezemetrics.com/monitor/docs` (beide am 02.12.2026 abgerufen; dort zusätzlich genannt: press@ und sales@sqzme.co) | Wortlaut von Abschnitt 4, **drei Fragen** wortgleich; Abweichung: Die Datei wird als Pfadangabe genannt („the public file DIX.csv from squeezemetrics.com (path /monitor/static/DIX.csv)“) statt als vollständige URL | `1a2340677abdd13d` |

**Versandabweichung SqueezeMetrics:** Nach dem Eintragen des Empfängers enthielt der gespeicherte Entwurf an Stelle der URL eine Google-Weiterleitungsadresse (`https://www.google.com/url?q=…`). Dieser Entwurf wurde **nicht versandt und gelöscht**. Versandt wurde eine neu erstellte Fassung mit der Pfadangabe; die drei Fragen sind wortgleich mit Abschnitt 4.

**Bewertungsregel für Antworten (unverändert, §5):** Eine ausweichende oder unvollständige Antwort gilt nicht als Nachweis. Antworten werden als eigener Nachtrag dokumentiert und an §2.3 bzw. §4.2 der Präregistrierung (H21.6) bewertet, bevor über die Freeze-Checkliste entschieden wird.

