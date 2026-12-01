# Übergabe: nächste Coding-Session

Stand: 1. Dezember 2026. Dieser Plan beschreibt die nächste Arbeitsrunde; er ist keine
Behauptung, dass die beschriebenen Funktionen bereits umgesetzt oder live abgenommen sind.

## Ziel und Abgrenzung

Erstes abgeschlossenes Teilpaket von **Phase 6.1**: ein dokumentiertes, migrationsfähiges
Fundament für dauerhafte Konto- und Quellenreferenzen, das bestehende Identitäten und ihre
Entscheidungen erhält. Es bereitet Lizenzmanagement und die parallel geplante Defender-Übersicht
vor, ohne deren vollständige Funktionen in dieser Session vorwegzunehmen.

Als überprüfbares Ergebnis soll eine bestehende Datenbank auf das neue Schema migrieren und
danach weiterhin dieselben Konten, Ausnahmen und Prüfentscheidungen enthalten. Neue
Quellenreferenzen sollen mandantenbezogen eindeutig sein und eine Herkunft nachvollziehbar
festhalten. Bestehende Abrufe und die bisherige Zuordnung dürfen durch die Migration nicht
unbemerkt verändert werden.

## Ausgangslage und wichtige Entscheidungen

- Phasen 1–4 sind laut Roadmap abgenommen. Phase 5 ist technisch vorbereitet; die Live-Abnahme
  von HTTPS, SSO und externem Backup steht laut Dokumentation noch aus.
- Phase 7 (Lizenzmanagement) und Paket S (Defender-Sicherheitsübersicht) sollen parallel
  entwickelt werden. Kunden-ISBs erhalten später direkten Zugang und Benachrichtigungen
  ausschließlich für ihren eigenen Mandanten. Diese Session implementiert diesen Zugang nicht.
- Das bisherige Modell enthält `SyncRun`, laufbezogene `EntraAccount`/`AdAccount`, `Identity`
  und `AccountException` in `app/db/models.py`. `app/core/merge.py` ordnet unter anderem anhand
  von Immutable ID/GUID, sAMAccountName und UPN zu. Ein Entra-Connect-Quellanker ist nicht
  zwingend `objectGUID`: keine neue automatische Zuordnung aufgrund einer unbestätigten Annahme.
- Migrationen reichen aktuell bis `0009_entra_anmeldung.py`. Die nächste Nummer vor Erstellung
  erneut anhand des tatsächlichen Stands prüfen.
- Der aktuelle Git-Arbeitsbaum enthält uncommittete Planungsänderungen in `ROADMAP.md`,
  `BACKLOG.md`, `README.md`, `CHANGELOG.md` und `docs/adr/0009-iam-und-lizenzmanagement.md`.
  Sie enthalten die Defender-Anforderungen und dürfen nicht verworfen oder überschrieben werden.
  Vor Weiterarbeit `git status` und `git diff` prüfen; im neuen Arbeitschat sicherstellen, dass
  diese Änderungen dort verfügbar sind. Der Stand kann in einem anderen Worktree fehlen.

## Arbeitsablauf

1. **Bestand sichern und verstehen.** `CLAUDE.md`, `CONTRIBUTING.md`, `ROADMAP.md` (Phase 6.1
   und Paket S), `docs/architecture.md` und die relevanten ADRs lesen. Datenmodell, Migrationen,
   `app/core/merge.py`, `app/core/identities.py`, Aufbewahrung und bestehende Tests prüfen.
   Herausarbeiten, welche IDs über Läufe und Rohdatenbereinigung hinaus stabil bleiben und
   woran Ausnahmen und Entscheidungen hängen. Keine Produktionsdaten benötigen.
2. **ADR für das Fundament schreiben.** Eine neue, noch freie ADR-Nummer wählen und im ADR-Index
   eintragen. Schlüssel, Mandantengrenze, Herkunft, Zuordnungsgrund und Behandlung fehlender,
   mehrdeutiger und wieder auftauchender Quellen festlegen. Beschreiben, wie bestehende Daten
   additiv migriert werden und welche Angaben aus Altbeständen nicht zuverlässig rekonstruierbar
   sind. Unsichere Zuordnungen nicht erfinden. Rollback, Backup und Auswirkung der bestehenden
   Rohdatenbereinigung behandeln; den Umfang auf ein umsetzbares Teilpaket begrenzen.
3. **Fundament implementieren.** Das vereinbarte Modell und eine additive Alembic-Migration
   ergänzen. Backfill nur dort ausführen, wo Herkunft und Zuordnung belastbar sind; unbekannte
   oder mehrdeutige Altbestände ausdrücklich als solche behandeln. Mandantenfilter und
   geeignete Eindeutigkeitsbedingungen einhalten. Bestehende Sync-, Merge- und Review-Abläufe
   nur so weit anbinden, wie es zum stabilen Fortbestand des neuen Fundaments erforderlich ist.
   Keine Umstellung der bisherigen Zuordnungsregeln ohne gesonderte fachliche Entscheidung.
4. **Prüfen.** Mit synthetischen Daten eine Datenbank auf altem Schema befüllen und migrieren:
   Identitäten, Ausnahmen und Prüfentscheidungen vergleichen; fehlende/mehrdeutige Quellen und
   Mandanten mit gleichen Quell-IDs abdecken. Wiederholte Läufe, erneutes Auftauchen und
   Rohdatenbereinigung prüfen, soweit das implementierte Teilpaket betroffen ist. Bestehende
   Sync-, Merge- und Review-Tests ausführen; zusätzlich die im Projekt vorgegebenen Format-,
   Lint-, Typ- und Testprüfungen samt Coverage. Fehlschläge und nicht ausführbare Prüfungen
   konkret dokumentieren.
5. **Dokumentieren und übergeben.** Architektur, Datenmodellreferenz, Changelog und Roadmap
   passend zum tatsächlich gelieferten Umfang aktualisieren; keine gesamte Phase als
   abgeschlossen markieren, wenn nur das Fundament geliefert ist. Bericht mit Ergebnis,
   Prüfungen, Migrations-/Rückfallhinweisen, offenen Risiken und konkretem nächstem Teilpaket.
   Die bestehenden Git-/PR-Regeln aus `CLAUDE.md` und `CONTRIBUTING.md` beachten.

## Abnahmekriterien

- Eine repräsentative synthetische Alt-Datenbank migriert ohne Verlust bestehender Identitäten,
  Ausnahmen oder Prüfentscheidungen; laufender Bestand und bisherige Regeln funktionieren weiter.
- Stabile, mandantenbezogene Referenzen und ihre Herkunft sind für die implementierten Fälle
  nachvollziehbar; Unbekanntes und Mehrdeutiges werden nicht als sichere Zuordnung dargestellt.
- Tests belegen Mandantentrennung und die für das Teilpaket relevanten Migrations- und
  Wiederholungsfälle. Format, Lint, Typen und Tests einschließlich geforderter Coverage bestehen,
  oder ein konkretes Hindernis wird mitgeteilt.
- ADR und Dokumentation erklären Datenmodell, Migration, Grenzen und Wiederherstellung.

Falls die Bestandsanalyse zeigt, dass eine sichere Migration ohne noch ungeklärte fachliche
Entscheidung nicht möglich ist, die Entscheidung und ihre Alternativen konkret dokumentieren,
unabhängige Arbeiten abschließen und den blockierten Teil nicht als geliefert ausgeben.

## Auftrag zum Einfügen in den neuen Arbeitschat

> Setze die nächste Coding-Session nach `docs/naechste-coding-session.md` um. Lies zuerst die
> Projektregeln und prüfe den Git-Stand sowie die vorhandenen Planungsänderungen. Ziel ist das
> erste migrationsfähige Fundament aus Phase 6.1 mit ADR, Tests und Dokumentation. Erhalte die
> bestehenden Daten und Zuordnungsregeln, und beachte die parallel geplante Defender-Übersicht
> samt strikt mandantengetrenntem Kundenzugang. Berichte anschließend über Ergebnis, Prüfungen,
> offene Punkte und den nächsten Schritt.
