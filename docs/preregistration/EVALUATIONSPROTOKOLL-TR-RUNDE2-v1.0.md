# UIQ — Evaluationsprotokoll Track-Record-Runde 2 (v1.0)

**Datum:** 28.11.2026
**Status:** Entwurf zur Prüfung durch den Reviewer (ChatGPT). Wird vor jeder Ergebnisöffnung committet; danach nur Nachträge mit Datum.
**Zweck:** Regelt die **organisatorische Durchführung** der präregistrierten Auswertung: Referenzstände, Blindheit, Rollen, Laufprotokoll, Umgang mit Ausfällen, Ablauf der Ergebnisöffnungen, Berichtsgliederung, Änderungsregeln. Dieses Protokoll schafft **keine** neue Auswertung, keinen neuen Endpunkt und keine Entscheidungsregel.

## 1. Rangfolge und Referenzstände

| Rang | Dokument | Funktion | Repository / Commit | SHA-256 |
|---|---|---|---|---|
| 1 | `PRAEREG-TR-RUNDE2-GATES-2026-11-24.md` (Fassung 8) | maßgebliche methodische Festlegung | `regime-test` `d9c382d` | `9ce6279a890938ab8ceb7627560c61c4a22a6800fe809810d05ce4d185392b37` |
| 2 | `trackrecord-runde2/` (Version 1.1.4) | technische Umsetzung | `uiq-devtools` `2cd642d` | `runde2_eval.py` `cbb5116f5ac8f0dd…`, `fetch_prices.py` `c9757dd5d105cd32…`, `test_runde2.py` `f8bd94caaaf41eb1…`, `README.md` `1bcf74ba844d360b…` |
| 3 | dieses Protokoll | organisatorische Durchführung und Dokumentation | `regime-test` (Commit folgt) | — |

- Bei einem Widerspruch gilt die Präregistrierung, danach das Skript. Dieses Protokoll darf beide methodisch nicht verändern.
- Gate-Quelle: `ko-aggregator/market_aggregator.py` @ `b1728e8`; das Skript prüft die Basistabelle per Hash (`b607f4a06675bcaa…`) und bricht bei Abweichung ab.
- Bewertungssemantik: `ko-aggregator/tr_layer.py` @ `b1728e8` (`r = d · raw · 100`, Fälligkeit über vorhandenen Schlüssel, `noData` = `None`). Ändert sich diese Semantik während der Stichprobe, wird das im Laufprotokoll vermerkt und vor der nächsten Auswertung geprüft (Abschnitt 8).

## 2. Auswertungszeitpunkte (aus der Präregistrierung, §2 und §6)

| frühestens | Auswertung | Signaltage | Status |
|---|---|---|---|
| ca. 06.01.2027 | h7, 30 Tage | 09.11.–21.12.2026 (30 Handelstage) | **deskriptiv**, kein Urteil |
| ca. 09.02.2027 | h30, 30 Tage | 09.11.–21.12.2026 | **sekundär**; nur berichtet bei ≥ 30 auswertbaren Tagen mit reifem h30-Horizont |
| ca. 19.02.–12.03.2027 | h7, 60 auswertbare Tage | 09.11.2026 bis zum 60. auswertbaren Tag, spätestens 26.02.2027 | **einzige konfirmatorische Auswertung**, Entscheidungsregel §6 |

- Die Entscheidungsregel ist ausschließlich die aus §6 der Präregistrierung.
- Jede Auswertung nach diesen Zeitpunkten oder mit anderen Fragestellungen (z. B. 90-Tage-Betrachtung, ökonomischer Mehrwert, Regimeabhängigkeit, Robustheit) ist **explorativ**, wird so benannt und ändert die konfirmatorische Entscheidung nicht.
- Hinweis zu h30: Der Zeitraum 09.11.–21.12. umfasst genau 30 Handelstage. Sind davon weniger als 30 auswertbar (z. B. wegen nicht randomisierbarer Stress-Tage), wird h30 laut §5 Nr. 2 nicht berichtet. Es wird kein Ersatzzeitraum gewählt.

## 3. Blindheit als dokumentierte Selbstbindung

Die Ergebnisse liegen im **öffentlichen** Repository `ko-aggregator` (`backups/tr_backup_latest.json`, wöchentlich überschrieben) und in der Cloudflare-KV. Eine technische Zugriffssperre gibt es nicht. Dieses Protokoll ist eine **Selbstbindung**, keine Zugriffskontrolle.

Regeln bis zur jeweiligen Ergebnisöffnung (Abschnitt 6):

1. Keine direkte Einsicht in `tr_backup_latest.json`, `tr:eval:*` oder `tr:stats` für Signaltage ab 09.11.2026 — weder durch Axel noch durch Claude noch durch ChatGPT. Das gilt auch für die UIQ-Oberflächen, soweit sie Track-Record-Zahlen ab 09.11. anzeigen.
2. Ergebnisse werden ausschließlich über `runde2_eval.py` erzeugt.
3. Erlaubt ist jederzeit der Modus `blind`. Seine Ausgabe enthält nur Tageszählungen, Ausschlussgründe, Einheiten- und Strategiezahlen, keine Renditen.
4. Jeder Lauf in einem anderen Modus als `blind` wird im Laufprotokoll (Abschnitt 5) **vor** dem Lesen der Ausgabe eingetragen.
5. Wird versehentlich ein Ergebnis gesehen, wird das sofort mit Datum, Person, Umfang und Anlass im Laufprotokoll vermerkt. Der Vorfall wird im nächsten Bericht offengelegt; die Auswertung läuft unverändert weiter.

## 4. Rollen

| Rolle | Person | Aufgaben |
|---|---|---|
| Entscheider | Axel | öffnet Ergebnisse, entscheidet über Freigaben und Merges, führt das Laufprotokoll |
| Autor | Claude | schreibt und ändert Code und Dokumente, führt Blindläufe und — auf Axels Anweisung — Auswertungsläufe aus |
| Reviewer | ChatGPT | prüft Code, Dokumente und Berichte unabhängig; seine Freigabe ist Voraussetzung für Merges nach `main` |

## 5. Laufprotokoll

Datei `LAUFPROTOKOLL-TR-RUNDE2.md` in `regime-test/docs/preregistration/`, nur anhängen, nie nachträglich ändern. Je Eintrag:

- Datum und Uhrzeit, ausführende Person, Anlass
- Modus (`blind`, `exploratory`, `confirmatory`) und `--asof`
- Code-Referenz (Commit, `script_sha256` aus der Ausgabe)
- Hashes aus `provenance`: Backup, Kursdatei, Gate-Tabelle, Präregistrierung
- Ablageort der Ausgabe

Ausgaben von `exploratory`- und `confirmatory`-Läufen werden unverändert in `uiq-archive/audits/trackrecord-runde2/` abgelegt (privat), zusammen mit dem verwendeten Backup und der Kursdatei samt Metadaten.

## 6. Ablauf einer Ergebnisöffnung

1. Fälligkeit nach Abschnitt 2 erreicht; Blindlauf zeigt die erwartete Zahl auswertbarer Tage ohne `pending`.
2. Eingangsdaten einfrieren: aktuelles tr-Backup und Kursdatei (`fetch_prices.py`, §5a Nr. 10) mit SHA-256 nach `uiq-archive` kopieren. Für die deskriptive 30-Tage-Auswertung wird eine eigene, als „Zwischenstand“ gekennzeichnete Kursdatei eingefroren; die konfirmatorische Auswertung verwendet die einmal nach Ende der Stichprobe geladene Kursdatei.
3. Eintrag im Laufprotokoll.
4. Lauf `--mode confirmatory` mit `--asof` gleich dem letzten Signaltag des jeweiligen Zeitraums (30-Tage-Auswertung: `--asof 2026-12-21`). Bei unvollständiger Stichprobe gibt das Skript Zahlen, aber kein Urteil aus.
5. Ausgabe ablegen, Hashes notieren, Bericht nach Abschnitt 7 schreiben.
6. Bericht durch den Reviewer prüfen lassen, insbesondere darauf, dass keine Aussage über das hinausgeht, was die jeweilige Auswertung laut Abschnitt 2 tragen darf.

## 7. Gliederung der Berichte

1. Referenzstände und Hashes (Präregistrierung, Skript, Eingangsdaten, Laufprotokoll-Eintrag)
2. Datenqualität: Handelstage, Snapshots, auswertbare Tage, Ausschlüsse nach Grund und Strategie, noData nach Richtung und Strategie, veraltete Tage (D26)
3. Operative Zuverlässigkeit: Regimeverteilung, Sperrquoten, Strategiemix je Arm, Long-/Short-Anteil, Beta-Abdeckung
4. Ergebnisse nach den präregistrierten Messgrößen (§5): bei 30 Tagen nur beschreibend; bei der Hauptauswertung mit Teststatistik, p-Wert, Beta-Bedingung und Urteil nach §6
5. Abweichungen, Vorfälle, Ausfälle
6. Explorative Zusatzauswertungen, ausdrücklich als solche gekennzeichnet

Beobachtete Ergebnisse und statistisch belastbare Aussagen werden in jedem Bericht getrennt.

## 8. Ausfälle, Datenlücken, Strukturbefund

- **Fehlende Snapshots** zählen nach §5a Nr. 6 (a) als nicht auswertbar. Es wird nichts nachgetragen oder rekonstruiert.
- **Ausfälle des Aggregators oder des Evaluators** werden im Laufprotokoll mit Zeitraum vermerkt. Daten werden nicht nachträglich erzeugt.
- **Wöchentlich überschriebenes Backup:** Vor jeder Ergebnisöffnung wird das verwendete Backup eingefroren (Abschnitt 6). Fehlen Bewertungen, die früher vorhanden waren, wird das als Vorfall dokumentiert.
- **Änderungen in `ko-aggregator`** an `tr_layer.py` oder `_MCM_REGIME_GATES` während der Stichprobe werden im Laufprotokoll vermerkt. Die Gate-Prüfung des Skripts bricht bei geänderter Basistabelle ab; eine Änderung der Bewertungssemantik wird vor der nächsten Auswertung vom Reviewer geprüft.
- **Strukturbefund `STRESS_UNSTABLE`:** In der Basistabelle hat dieses Regime keine freigegebene Long-Strategie; Stress-Tage sind im Primärtest nach §5a Nr. 6 (b) nicht randomisierbar. Daraus folgt verbindlich:
  - keine Änderung der Randomisierungsregeln,
  - keine nachträgliche Umklassifizierung von Stress-Tagen,
  - keine Verlängerung über den 26.02.2027 hinaus innerhalb dieser Präregistrierung,
  - werden bis dahin keine 60 auswertbaren Tage erreicht, lautet das Ergebnis „nicht entscheidbar“ (§2) — ein regulärer Ausgang, kein Fehler,
  - eine Fortsetzung mit geänderter Methodik erfordert eine neue, vorab datierte und committete Präregistrierung.

## 9. Änderungen an Skript, Protokoll oder Ablauf

- **Skript:** jede Änderung als neue Version über Prüf-Branch, Review durch ChatGPT und Squash-Merge; Begründung und Prüfung der Auswirkung auf die Präregistrierung im Commit. Nach der ersten Ergebnisöffnung erfolgt eine Änderung nur bei nachgewiesenem Fehler; sie wird im Bericht als nach Kenntnis der Ergebnisse erfolgt gekennzeichnet, und das Ergebnis wird mit beiden Versionen berichtet.
- **Dieses Protokoll:** nur Nachträge mit Datum am Dokumentende, jeweils mit Review.
- **Präregistrierung:** wird nicht geändert. Neue Fragestellungen erhalten eine neue Präregistrierung.
- **Produktion (`ko-aggregator`, Gates, Schwellen):** Aus Zwischenständen folgt keine Änderung (§8 der Präregistrierung).

## 10. Nachträge

(keine)
