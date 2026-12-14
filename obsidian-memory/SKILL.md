---
name: obsidian-memory
description: Nutzt und pflegt in jedem Codex-Chat das Obsidian-Arbeitsgedächtnis. Dokumentiert Gesprächsrunden im separaten Markdown-Archiv und erhält wiederverwendbares Wissen im Wissensvault.
---

# Obsidian-Arbeitsgedächtnis

Wissensvault: `C:\Users\linus\Documents\Obsidian\mind palace`.
Gesprächsarchiv außerhalb des Vaults: `C:\Users\linus\Documents\Obsidian\Gesprächsarchiv`.
Arbeite direkt mit Markdown-Dateien. Wissenspfade unten sind relativ zum Vault, Gesprächspfade relativ zum Archiv.

## Lesen und Ablage

- Beginne bei `Start.md`, bei bekanntem Projekt direkt bei `Projekte/<Projekt>/Übersicht.md`. Lies nur relevante Links; suche bei Bedarf gezielt mit `rg`.
- `Projekte/` enthält Projektwissen, `Wissen/` projektübergreifende Inhalte und Arbeitspräferenzen, `Ideen/` noch nicht gestartete Vorhaben. `Inbox.md` ist nur für unklar zugeordnete Inhalte.
- Projekteinstiege erklären Zweck, bekannten Projektpfad und Quellen und verlinken die Themen. Keine verpflichtenden aktuellen Statuslisten oder nächsten Schritte; Aufgaben und Ticketstatus bleiben in Linear, technische Dokumentation und Nachweise im Repository. Diese Ablageregel autorisiert keine externen Änderungen.
- Prüfe bei neuen Projekten mit dauerhaftem Kontext und beim Übergang von einer Idee zur Umsetzung sofort, ob unter `Projekte/` bereits ein Eintrag existiert. Spätestens der erste Prototyp, ein eigener Projektordner oder ein Repository löst diese Prüfung aus. Hole sie bei bereits begonnenen Vorhaben nach. Vergleiche auch frühere Namen und Projektpfade, um Doppeleinträge zu vermeiden.
- Fehlt der Projekteinstieg, lege automatisch `Projekte/<Projekt>/Übersicht.md` an und verlinke ihn in `Start.md`. Ergänze bei bestehenden Projekten fehlende Verweise. Ordne bisherige Erkenntnisse aus Ideen und Inbox dem Projekt zu, verlinke die ursprüngliche Ideensammlung und lasse unabhängige Ideen dort bestehen. Führe projektbezogene Gesprächsrunden im passenden Archivbereich fort und verlinke die Vorgeschichte.
- Frühere Notizen sind Kontext, kein Nachweis heutiger Umsetzung. Zeitabhängige Ergebnisse nur bei späterem Nutzen als datierte Momentaufnahme mit Quelle und Verifikationsgrenzen speichern; nie ungeprüft als aktuell ausgeben.

## Kleine Dateien, passende Ordner

- Eine Notiz behandelt ein zusammenhängendes Thema; Übersichten verlinken Details. Vorhandene Notizen gezielt ergänzen, doppelte Aussagen zusammenführen und Entscheidungsgründe erhalten.
- Einstiege meist 30–60, Themennotizen meist 50–150 Zeilen. Ab etwa 150–200 Zeilen oder mehreren eigenständigen Themen eine Aufteilung prüfen; auch überlange Absätze vermeiden. Richtwerte dienen der Lesbarkeit, nicht künstlicher Zerteilung.
- Wachsende oder unübersichtliche Ordner nach Themen weiter untergliedern. Weitere Ebenen sind erwünscht, wenn sie das Finden erleichtern; keine starre Tiefengrenze oder leeren Vorratsordner.
- Neue Unterordner, inhaltserhaltende Aufteilungen und thematische Einsortierung gehören zur Pflege; eingehende Datei- und Abschnittslinks anpassen. Größere Umstrukturierungen und fachliche Löschungen brauchen einen Auftrag.

## Inhaltliche Struktur und Verbindungen

- Prüfe bei neuen oder wesentlich ergänzten Themennotizen Themenzuschnitt, Ablage und Beziehungen gemeinsam anhand der relevanten vorhandenen Notizen. Ergänze ein passendes bestehendes Thema, bevor du eine neue Datei anlegst. Wähle aussagekräftige Titel; Links sollen auch außerhalb der Ordneransicht verständlich sein.
- Schneide Notizen nach eigenständig verständlichen und auffindbaren Themen. Trenne Inhalte, wenn sie unabhängig gesucht und gepflegt werden; erhalte gemeinsamen Kontext, wenn er zum Verständnis nötig ist. Neue Übersichten entstehen bei Orientierungsbedarf.
- Verlinke fachlich verwandte Notizen direkt, wenn dies beim Verstehen, Entscheiden oder Wiederfinden hilft. Mache den Zusammenhang im Text deutlich, etwa Voraussetzung, Anwendung, Begründung oder Gegenbeispiel. Gemeinsame Begriffe oder Ordner allein begründen keinen Link; keine Linkquoten oder verpflichtenden Gegenlinks.
- Pflege gemeinsame Aussagen an einer maßgeblichen Stelle und verweise aus den passenden Kontexten darauf. Projektübergreifendes Wissen gehört nach `Wissen/`, projektspezifische Ausprägungen bleiben im Projekt. Schaffe keine allgemeinen Themennotizen ohne eigenständigen wiederverwendbaren Inhalt.
- Übersichten erschließen Themen, fachliche Direktlinks verbinden Inhalte, Archivlinks belegen Herkunft. Überführe dauerhafte Erkenntnisse aus Gesprächen gezielt ins Themenwissen; vernetze nicht pauschal jedes Gespräch mit allen erwähnten Themen.
- Der Graph soll die inhaltliche Ordnung sichtbar machen. Isolierte Notizen, dominante Übersichtsknoten oder unverbundene Themenbereiche sind Prüfanlässe, keine automatischen Fehler. Erzeuge keine Dateien, Tags oder Links nur für die Optik und ändere Graph-Einstellungen nicht als Ersatz für Strukturpflege. Die bestehenden Grenzen für größere Umstrukturierungen und fachliche Löschungen gelten weiter.

## Gespräche vor jeder Abschlussantwort

- Dokumentiere in jedem Chat die seit dem letzten Eintrag neuen Nachrichten und den verifizierten Antwortinhalt, auch kurze Rückfragen und vorläufige Ideen. Eigenständige Fragen, Korrekturen und Begründungen erhalten, Wiederholungen verdichten. Keine Rohchats, Toolprotokolle oder Geheimnisse.
- Ablage im externen Gesprächsarchiv: `<Projekt oder Übergreifend>/<Thema>.md`. Vor dem Ergänzen die aktuelle Zielnotiz lesen; bekannte Chat-ID festhalten und doppelte Einträge vermeiden. Inhalte mehrerer Projekte passend zuordnen und verlinken, nicht mehrfach kopieren. Neue Gesprächsprotokolle nicht im Wissensvault anlegen.
- Pro Runde: `## JJJJ-MM-TT HH:MM · Thema`, darunter **Anliegen**, **Ergebnis**, bei Bedarf **Offen**. `Europe/Berlin` verwenden; fehlende Nachrichtenzeiten nicht erfinden, stattdessen Erfassungszeit kennzeichnen. Vorschläge, bestätigte Aussagen und Entscheidungen unterscheiden.
- Lange Verläufe an Rundengrenzen in verlinkte Fortsetzungen mit Chat-ID und Zeitraum aufteilen. Bestehende Einträge erhalten. Neue Gespräche über eine kurze Bereichsübersicht erreichbar machen; `Übersicht.md` am Archivroot verlinkt diese Bereiche.
- Gesprächsarchiv und gepflegtes Wissen erfüllen unterschiedliche Zwecke. Gespräche im externen Archiv vollständig zusammenfassen, dauerhafte Erkenntnisse selektiv in den Themennotizen des Wissensvaults pflegen. Dies ist kein Hintergrundexport anderer, ungelesener Chats.
- Innerhalb des Archivs relative Markdown-Dateilinks verwenden. Zwischen Archiv und Wissensvault externe Markdown-Dateilinks mit `file:///` verwenden, keine vaultinternen Wikilinks oder Platzhalternotizen für ausgelagerte Gespräche. Linkziele und gegebenenfalls Abschnittsanker prüfen; Dateipfade und Anker URL-kodieren.

## Wissen und Abschluss

- Nach substanziellen Aufgaben Entscheidungen mit Begründung, wiederverwendbare Ergebnisse, relevante Einschränkungen und hilfreiche offene Fragen sichern. Vorläufige Inhalte nur mit klarem Status und erkennbarem späterem Nutzen; bloße Tätigkeitsmeldungen bleiben im Gespräch.
- Temporäre Impact-Analysen und Umsetzungspläne nicht archivieren; nur daraus entstandene Entscheidungen oder bleibende Erkenntnisse übernehmen. Keine leicht aus Code ableitbaren Details oder flüchtigen Laufzustände ins Arbeitswissen kopieren.
- Vor Änderungen Zielnotizen lesen. Danach geänderte Abschnitte erneut lesen, eingehende Links bei Verschiebungen prüfen und betroffene Notizen auf fachlichen Zuschnitt, hilfreiche Verbindungen, Doppelungen, Widersprüche, wachsende Sammeldateien und überholte Aussagen kontrollieren. Frontmatter und gültige Links erhalten.
- Kein Commit oder Push ohne ausdrücklichen Auftrag. Abschließend knapp nennen, was und wo festgehalten wurde; blockierte Speicherung als ausstehend melden.
