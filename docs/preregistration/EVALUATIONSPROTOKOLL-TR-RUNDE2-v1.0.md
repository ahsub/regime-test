# UIQ — Evaluationsprotokoll Track-Record-Runde 2 (v1.0)

**Datum:** 28.11.2026
**Status:** Entwurf zur Prüfung durch den Reviewer (ChatGPT), überarbeitet nach den Reviews vom 28.11.2026 (Vorfassungen SHA-256 `41b07332…`, `d1a089f5…`, `85ab7556…`). Wird vor jeder Ergebnisöffnung committet; danach nur Nachträge mit Datum.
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

| frühestens fällig | Auswertung | Signaltage | Status |
|---|---|---|---|
| ca. 06.01.2027 | h7, 30 Tage | 09.11.–21.12.2026 (30 Handelstage) | **deskriptiv**, kein Urteil |
| ca. 09.02.2027 | h30, 30 Tage | 09.11.–21.12.2026 | **sekundär**; nur berichtet bei ≥ 30 auswertbaren Tagen mit reifem h30-Horizont |
| ca. 19.02.–12.03.2027 | h7, 60 auswertbare Tage | 09.11.2026 bis zum 60. auswertbaren Tag, spätestens 26.02.2027 | **einzige konfirmatorische Auswertung**, Entscheidungsregel §6 |

- Die Entscheidungsregel ist ausschließlich die aus §6 der Präregistrierung.
- Jede Auswertung nach diesen Zeitpunkten oder mit anderen Fragestellungen (z. B. 90-Tage-Betrachtung, ökonomischer Mehrwert, Regimeabhängigkeit, Robustheit) ist **explorativ**, wird so benannt und ändert die konfirmatorische Entscheidung nicht.
- Die Zeitpunkte bezeichnen die **früheste Fälligkeit**, nicht den Tag, an dem Ergebnisse geöffnet werden müssen. Weil die Kursdatei laut §5a Nr. 10 erst nach Ende der Stichprobe geladen wird, werden **alle** Auswertungen — auch die deskriptive 30-Tage-Auswertung und h30 — erst danach gerechnet (Abschnitt 6).
- h30: Der Zeitraum 09.11.–21.12. umfasst genau 30 Handelstage. Werden weniger als 30 auswertbare Tage mit reifem h30-Horizont erreicht, entfällt die h30-Auswertung vollständig. Es wird weder ein Ersatzzeitraum gewählt noch die Mindestzahl nachträglich reduziert.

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
- Hashes aus `provenance`: Backup, Kursdatei, Gate-Quelldatei (`gates_from_sha256`), Gate-Tabelle, Präregistrierung
- Ablagepfade von Backup und Kursdatei
- SHA-256 und Ablageort der Ausgabe

Ausgaben von `exploratory`- und `confirmatory`-Läufen werden unverändert in `uiq-archive/audits/trackrecord-runde2/` abgelegt (privat), zusammen mit dem verwendeten Backup und der Kursdatei samt Metadaten.

## 6. Ablauf einer Ergebnisöffnung

1. **Bei Fälligkeit** (ca. 06.01.2027 für h7-30, ca. 09.02.2027 für h30): Zunächst das zu diesem Zeitpunkt aktuelle tr-Backup unverändert nach `uiq-archive` kopieren, SHA-256 bilden und Ablage im Laufprotokoll dokumentieren. Anschließend den Blindlauf zur Datenqualität (auswertbare Tage, Ausschlüsse, noData, `pending`) auf diesem eingefrorenen Backup durchführen. **Keine Renditen, keine Kursdatei.**
2. **Nach Ende der Stichprobe** (60. auswertbarer Tag, spätestens 26.02.2027, plus Fälligkeit): Das dann aktuelle tr-Backup wird ebenso eingefroren. Die Kursdatei wird gemäß §5a Nr. 10 ausschließlich **einmalig** für alle benötigten Ticker und RSP geladen und mit SHA-256 und Metadaten eingefroren. Auch die deskriptive und die sekundäre Auswertung verwenden ausschließlich diese Kursdatei; die früher archivierten Backups werden nachträglich mit ihr ausgewertet. Es wird keine separate Zwischen-Kursdatei beschafft.
3. Eintrag im Laufprotokoll vor jedem Lauf.
4. Läufe mit `--mode confirmatory`: deskriptive h7-30-Auswertung und h30 auf dem jeweils archivierten Backup mit `--asof 2026-12-21`; Hauptauswertung auf dem Backup nach Stichprobenende ohne Einschränkung. Der technische Skriptmodus `confirmatory` bezeichnet nur die Auswertung der präregistrierten Stichprobe ab 09.11.2026. Er verleiht einer Zwischen- oder Sekundärauswertung keinen konfirmatorischen Aussagewert: Die h7-30-Tage-Auswertung bleibt rein deskriptiv, h30 bleibt sekundär und nicht entscheidungsrelevant, und aus diesen Zwischenständen werden keine vorgezogenen Go-/No-Go-Schlüsse gezogen. Die bei diesen Läufen ausgegebenen Teststatistiken und p-Werte werden bei h7-30 ausschließlich deskriptiv und bei h30 ausschließlich sekundär interpretiert; sie begründen keine zusätzliche Hypothesenprüfung und keine vorgezogene Entscheidungsregel.
5. Ausgabe ablegen, ihren SHA-256 im Laufprotokoll eintragen, Bericht nach Abschnitt 7 schreiben.
6. Bericht durch den Reviewer prüfen lassen, insbesondere darauf, dass keine Aussage über das hinausgeht, was die jeweilige Auswertung laut Abschnitt 2 tragen darf.

**Verbindliche Reihenfolge bei jedem Lauf:**

1. Backup unverändert kopieren.
2. SHA-256 bilden und Ablage im Laufprotokoll dokumentieren (bei Läufen mit Renditen ebenso die Kursdatei).
3. Erst danach den Auswertungslauf durchführen.
4. Vor dem Lesen der Ausgabe den Laufprotokolleintrag vervollständigen, soweit es sich nicht um einen Blindlauf handelt.

Ein Backup wird nie erst nach einer Ergebnisöffnung archiviert.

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

### Nachtrag 1 (01.12.2026) — Ablage des tr-Backups im privaten Archiv

**Status:** Entwurf zur Prüfung durch den Reviewer (ChatGPT), 3. Fassung nach den Reviews vom 01.12.2026. Gilt erst ab dem Merge der zugehörigen Änderung in `ko-aggregator` (Prüf-Branch `fix/tr-backup-uiq-archive`); bis dahin gilt der bisherige Text unverändert. Dieses Protokoll vor dem Nachtrag: SHA-256 `7716675675995ee92632218d2614908255e6b3aef3d1bb83fc0945833a2a44e2`.

**Anlass (belegt):** Der Nachtlauf `market-aggregator` #403 und der Workflow `TR-Backup (Samstag)` #11 vom 28.11.2026 scheiterten beim Push mit `GH001: Large files detected`. `backups/tr_backup_latest.json` hatte die GitHub-Dateigrenze von 100 MiB überschritten (21.11.2026: 104,7 MB; Zuwachs ca. 6,6 MB je Woche). Das wöchentliche Backup vom 28.11.2026 wurde dadurch nirgends abgelegt.

**Was sich ändert:** Ablageort und Form des wöchentlichen Backups sowie die Fehlerbehandlung bei seiner Erzeugung (Nr. 1a). Präregistrierung, Skript `runde2_eval.py`, Messgrößen, Zeitpunkte, Entscheidungsregel und alle übrigen Abschnitte bleiben unverändert.

1. **Erzeugung (`tr_backup.py` v1.2.1):** Das Backup wird wie bisher als unkomprimiertes JSON erzeugt (Original). Unmittelbar danach entstehen eine verlustfreie gzip-Kopie `tr_backup_<STAMP>.json.gz` und eine Metadatendatei `tr_backup_<STAMP>.meta.json` (`STAMP` = Exportzeitpunkt UTC). Die Metadaten enthalten SHA-256 und Größe des Originals (`json_sha256`, `json_bytes`) und der gzip-Datei (`gz_sha256`, `gz_bytes`). Vor dem Schreiben der Metadaten wird die gzip-Datei dekomprimiert und gegen den SHA-256 des Originals geprüft.
1a. **Fehlerbehandlung:** Ein fälliges, aber fehlgeschlagenes Backup beendet den Backup-Schritt mit Exit 1 (bisher Exit 0 mit Warnung). Teilweise fehlgeschlagene Einzelabrufe (`failedKeys`) bleiben wie bisher Warnungen; sie stehen im Backup (`failedKeys`) und in den Metadaten (`failedKeyCount`). Dateien gleichen Namens werden nicht überschrieben; ein Namenskonflikt bricht die Erzeugung ab.
2. **Ablage (`archive_tr_backup.sh`):** gzip-Datei und Metadaten werden in `uiq-archive` unter `backups/tr/` abgelegt (privat). Vorhandene Dateien werden nie überschrieben. Das Original wird nicht mehr in `ko-aggregator` committet. `backups/tr_backup_latest.json` wird aus dem aktuellen Repo-Stand von `ko-aggregator` **nur** entfernt, wenn der Archivierungsschritt die private Ablage bestätigt (`archived=true`). Schlägt die private Ablage fehl, bleibt die öffentliche Datei unverändert stehen. War ein Backup fällig, liegt aber keine gzip-Datei vor, meldet der Archivierungsschritt einen Fehler statt „nichts zu archivieren“. Die öffentliche Git-Historie (Stände bis 21.11.2026) bleibt unverändert.
3. **Zu Abschnitt 3 (Blindheit):** Nach der ersten erfolgreich bestätigten privaten Archivierung wird das jeweils neu erzeugte Backup nicht mehr in den aktuellen Stand des öffentlichen Repositorys übernommen. Die bisherige Datei `backups/tr_backup_latest.json` wird erst im Zuge dieser erfolgreichen Archivierung aus dem aktuellen Repo-Stand entfernt. Die bereits vorhandene öffentliche Git-Historie bleibt unverändert. Die Selbstbindung gilt unverändert; Regel 1 umfasst auch die Archivdateien `tr_backup_*.json.gz` und jede daraus dekomprimierte Datei.
4. **Zu Abschnitt 6 (Freeze bei Fälligkeit und nach Stichprobenende):**
   - „Aktuelles tr-Backup“ ist das zum Freeze-Zeitpunkt jüngste Paar aus gzip-Datei und Metadaten in `uiq-archive/backups/tr/` (nach `STAMP`). Soll ein tagesaktueller Stand verwendet werden, wird vorher ein Lauf mit `force_backup=true` ausgelöst und dessen Paar verwendet; das wird im Laufprotokoll vermerkt.
   - Schritt „Backup unverändert kopieren“: gzip-Datei und Metadaten werden unverändert nach `uiq-archive/audits/trackrecord-runde2/` kopiert.
   - Danach, vor jedem Lauf: (a) SHA-256 der gzip-Datei gegen `gz_sha256` prüfen; (b) dekomprimieren; (c) SHA-256 der dekomprimierten Datei gegen `json_sha256` prüfen. Weicht ein Wert ab, wird nicht ausgewertet; der Befund wird als Vorfall im Laufprotokoll vermerkt.
   - Als Backup-Hash im Laufprotokoll gilt `json_sha256` (unkomprimiertes Original). Zusätzlich werden `gz_sha256`, Archivpfad und Commit in `uiq-archive` eingetragen.
   - `runde2_eval.py` erhält die dekomprimierte Datei. Der Wert `provenance.backup_sha256` der Ausgabe muss `json_sha256` entsprechen; andernfalls wird die Ausgabe verworfen und der Vorfall vermerkt.
5. **Vorfall nach Abschnitt 8:** Das Backup vom 28.11.2026 fehlt. Es wird nicht nachträglich erzeugt oder rekonstruiert. Die Track-Record-Daten selbst liegen weiterhin in der Cloudflare-KV; ein späteres Backup enthält deren dann aktuellen Stand und ersetzt das fehlende historische Backup nicht. Eintrag im Laufprotokoll durch Axel.
6. **Akzeptiertes Restrisiko:** Endet ein Lauf nach der Erzeugung, aber vor der bestätigten privaten Ablage (Runner-Ausfall, Archiv nicht erreichbar, Push abgewiesen), ist genau dieser Stand verloren. Ein späterer Lauf mit `force_backup` erzeugt einen neuen Stand, nicht den verlorenen. Ein Rückfallweg über GitHub-Artefakte wird bewusst nicht verwendet, weil Artefakte eines öffentlichen Repositorys für jeden angemeldeten GitHub-Nutzer abrufbar sind. Ein solcher Ausfall wird als Vorfall nach Abschnitt 8 vermerkt.

## Änderungen gegenüber den Vorfassungen `41b07332…`, `d1a089f5…` und `85ab7556…` (Reviews 28.11.2026)

| Punkt | Stelle | Änderung |
|---|---|---|
| 1 Kursdatei | §2, §6 Schritte 1–4 | keine Zwischen-Kursdatei; alle Auswertungen nach Stichprobenende mit der einen Kursdatei (§5a Nr. 10); bei Fälligkeit nur Blindlauf und Backup-Freeze |
| 2 h30 | §2 | Wegfall bei < 30 auswertbaren Tagen ausdrücklich, kein Ersatzzeitraum, keine Reduktion der Mindestzahl |
| 3 Modus und Aussagekraft | §6 Schritt 4 | technischer Modus `confirmatory` ≠ konfirmatorischer Aussagewert |
| 4 Ausgabe-Hash | §5, §6 Schritt 5, Laufprotokoll | SHA-256 der Ergebnisdatei |
| 5 Ablagepfade, Gate-Quelldatei (2. Review) | §5, Laufprotokoll | Spalten Backup-Ablage, Kursdatei-Ablage, Gate-Quelldatei-SHA-256 |
| 6 p-Werte (2. Review) | §6 Schritt 4 | Teststatistiken und p-Werte bei h7-30 nur deskriptiv, bei h30 nur sekundär |
| 7 Reihenfolge (2. Review) | §6 | Kopieren → Hash und Ablage → Lauf → Protokolleintrag vor dem Lesen |
| 8 Reihenfolge bei Fälligkeit (3. Review) | §6 Schritt 1 | Backup zuerst einfrieren, Blindlauf danach auf dem eingefrorenen Backup |
