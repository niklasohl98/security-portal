# Übergabe: nächste Coding-Session

Stand: 1. Dezember 2026. Dieser Plan beschreibt die nächste Arbeitsrunde; geplante Funktionen
sind nicht automatisch umgesetzt oder live abgenommen.

## Ziel

Das nächste Teilpaket von **Phase 6.1** ergänzt die bestehenden dauerhaften Quellenreferenzen
um die **AD-Abrufintegration**. Erfolgreich eingelesene AD-Objekte sollen anhand ihrer belegten
Quellidentität mandantenbezogen als dauerhafte Quellkonten erfasst werden. Wiederholte Abrufe
aktualisieren vorhandene Referenzen, statt Duplikate zu erzeugen. Das bestehende Verhalten bei
Konten, Identitäten, Ausnahmen und Prüfentscheidungen bleibt erhalten.

Das Paket bereitet Lizenzmanagement und die parallel geplante Defender-Sicherheitsübersicht vor.
Kunden-ISBs sollen später direkten Zugang und Benachrichtigungen ausschließlich für ihren eigenen
Mandanten erhalten. Diese Session implementiert weder den Kundenzugang noch Defender.

## Bereits vorhanden

- ADR 0014 und [Phase-6-Datenmodell und Migrationsplan](phase-6-data-foundation.md) beschreiben
  das Fundament. Das additive Schema für Verzeichnisse und Quellkonten aus Migration `0010` ist
  implementiert und getestet. Neue Entra-Abrufe befüllen Referenzen; Warnungen kennzeichnen
  unvollständige Entra-Referenzen. Nicht erneut als neues Fundament implementieren.
- Backfill vorhandener Daten, AD-Abrufintegration, Zuordnungsbelege und Konfliktansicht sind
  laut Roadmap weitere Pakete. Diese Session konzentriert sich auf die AD-Abrufintegration;
  Backfill bleibt ein eigenes Folgepaket, sofern die Bestandsanalyse nichts anderes erfordert.
- HTTPS und Entra-SSO sind laut Bestätigung vom 11. November 2026 erledigt. Ein externes
  Backup-Ziel und dessen Live-Abnahme bleiben zurückgestellt.
- Der Entra-Connect-Quellanker ist nicht zwingend `objectGUID`: AD-Quellidentität nicht mit
  einem Beleg für die Verknüpfung zu Entra verwechseln und keine neue automatische
  Zusammenführung aufgrund einer unbestätigten Annahme einführen.

## Arbeitsablauf

1. **Bestandsaufnahme.** `git status`, aktuellen Hauptzweig und die geltenden Projektregeln
   prüfen. `CLAUDE.md`, `CONTRIBUTING.md`, `ROADMAP.md`, ADR 0014 und
   `docs/phase-6-data-foundation.md` lesen. `app/core/source_references.py`, den Entra-Abruf,
   AD-Connector und `app/core/ad_sync.py`, Datenmodell, Migrationen, Aufbewahrung und relevante
   Tests untersuchen. Bestehende Änderungen anderer Arbeiten erhalten.
2. **AD-Anbindung konkretisieren.** Prüfen, wie die bestehende Konfiguration AD-Verzeichnis und
   Objekt-GUID zuverlässig identifiziert, einschließlich mehrerer Domain Controller, fehlender
   oder widersprüchlicher Angaben und Teilabrufen. Die bestehenden Mandanten-, Quellen- und
   Transaktionsgrenzen aus ADR 0014 einhalten. Wo ein Wert nicht zuverlässig bestimmt werden
   kann, keine Referenz erfinden; Probleme nach bestehendem Warnkonzept sichtbar machen.
3. **Implementieren.** Referenzanlage und Aktualisierung in den AD-Abruf integrieren; vorhandene
   Infrastruktur sinnvoll wiederverwenden. Bei Wiederholungen und Umbenennungen stabile IDs
   erhalten; unterschiedliche Mandanten und Verzeichnisse strikt trennen. Persistenzfehler dürfen
   keine halben oder fremden Verknüpfungen erzeugen. Keine neue automatische Zuordnung zu Entra,
   kein automatischer Backfill und keine Änderung bisheriger Ausnahmen oder Entscheidungen.
   Schemaänderungen nur bei nachgewiesenem Bedarf mit der nächsten tatsächlich freien Migration.
4. **Prüfen.** Mit synthetischen Daten mindestens Neuaufnahme und Wiederholung, Umbenennung,
   identische IDs in verschiedenen Mandanten, fehlende/fehlerhafte GUIDs, Teilabruf und Fehler
   beim Schreiben prüfen. Sicherstellen, dass bestehende AD-Synchronisation, Auswertung und
   Entscheidungen weiter funktionieren und dass Rohdatenbereinigung dauerhafte Referenzen nicht
   unbeabsichtigt löscht. Ergänzend die vorgeschriebenen Format-, Lint-, Typ- und Gesamttests
   mit Coverage ausführen; Hindernisse konkret dokumentieren.
5. **Dokumentieren und übergeben.** Roadmap, Architektur, Datenmodellreferenz und Changelog an
   den tatsächlich gelieferten Umfang anpassen. Abweichungen vom bestehenden ADR begründen und
   bei Bedarf neue Architekturentscheidung dokumentieren. Ergebnis, Tests, Grenzen und nächsten
   Schritt berichten. Projektregeln für Branch, PR und CI beachten.

## Abnahme

- Ein synthetischer AD-Abruf erzeugt belegbare, dauerhaft gespeicherte Referenzen im richtigen
  Mandanten; Wiederholung und Umbenennung erhalten die Referenz ohne Duplikate.
- Ungültige oder fehlende Angaben und Teilfehler erzeugen keine erfundenen Referenzen oder
  fremden Mandantenzugriffe. Bestehende Konten, Ausnahmen und Prüfentscheidungen bleiben erhalten.
- Relevante Tests und die vorgegebenen Qualitätsprüfungen bestehen; nicht ausführbare Prüfungen
  werden mit Grund genannt. Dokumentation und Roadmap unterscheiden fertig von geplant.

Sollte ein sicherer Verzeichnisnamensraum oder eine andere fachliche Voraussetzung nicht
bestimmbar sein, Alternativen und konkrete Auswirkungen dokumentieren, unabhängige Arbeiten
abschließen und den blockierten Teil nicht als geliefert ausgeben.

## Auftrag zum Einfügen in den neuen Arbeitschat

> Setze `docs/naechste-coding-session.md` um. Prüfe zuerst den aktuellen Git-Stand und die
> Projektregeln sowie ADR 0014 und das bereits implementierte Quellenreferenz-Fundament. Ziel
> ist die AD-Abrufintegration für stabile mandantenbezogene Quellkonten, mit aussagekräftigen
> Tests und Dokumentation. Erhalte bestehende Identitäten, Entscheidungen und Zuordnungsregeln.
> Berichte anschließend über Ergebnis, Prüfungen, offene Punkte und den nächsten Schritt.
