---
name: codex-chat-namer
description: Hält den aktuellen Codex-Chat-Titel passend zum Gesprächsverlauf. Bei inhaltlichen Nutzernachrichten und vor finalen Antworten prüfen; bei geändertem Schwerpunkt oder Umfang aktualisieren, prägende frühere Themen erhalten und passende Themen-Emojis verwenden. Auch bei ausdrücklichen Benennungswünschen verwenden.
---

# Aussagekräftige Codex-Chat-Titel

Gib dem aktuellen Chat einen kurzen Titel, unter dem der Nutzer seine prägenden Inhalte später wiederfindet. Die Benennung begleitet die eigentliche Aufgabe und unterbricht sie nicht.

## Gespräch und Titel abgleichen

- Prüfe bei jeder inhaltlichen Nutzernachricht und unmittelbar vor der finalen Antwort, ob der bekannte Titel zum verfügbaren Gesamtverlauf und zur inzwischen geleisteten Arbeit passt.
- Setze einen Titel, sobald ein belastbares Thema erkennbar ist. Aktualisiere ihn im selben Turn, wenn ein neuer Schwerpunkt oder ein erweiterter Auftrag ihn zu eng oder irreführend macht.
- Erhalte frühere prägende Themen auch nach ihrem Abschluss als konkrete Suchbegriffe oder über einen aussagekräftigen gemeinsamen Oberbegriff. Gewichte ihren Beitrag zum Gespräch; nicht jede substanzielle Nebenfrage muss dauerhaft im Titel stehen.
- Nutze nach Kontextkürzungen Zusammenfassungen und den bekannten Titel als Hinweise. Erfinde keine fehlenden Inhalte und entferne frühere Themen nicht allein, weil sie im jüngsten Ausschnitt fehlen.
- Behalte einen passenden Titel bei Teilschritten, Fortschrittsfragen, kurzen Abstechern und Abschluss bei. Vermeide Umbenennungen zwischen Synonymen und lange Listen einzelner Tätigkeiten.
- Übernimm einen ausdrücklich vorgegebenen Titel exakt und behalte ihn, bis der Nutzer eine Änderung wünscht. Wenn nur Vorschläge gewünscht sind, liefere Vorschläge und ändere den Titel nicht.

## Titel formulieren

- Schreibe standardmäßig Deutsch; beachte ausdrücklich gewünschte Sprache und Titel.
- Benenne konkrete Themen und die beabsichtigte Handlung oder Frage. Verwende unterscheidbare Suchbegriffe früh im Titel; übernimm etablierte Fachbegriffe, Eigennamen und relevante Ticket-IDs unverändert.
- Meist passen 3–7 Wörter und ungefähr 60 Zeichen. Bei mehreren prägenden Themen darf der Titel länger sein; vermeide vage Sammelnamen.
- Leite das Thema aus dem Gespräch ab, nicht aus einem generierten Arbeitsverzeichnis. Erfinde keine Kennungen oder Details und behaupte keinen unbestätigten Erfolg.
- Lass Gesprächsfloskeln, unnötige Statuswörter, Geheimnisse und unnötige personenbezogene Angaben weg.

## Themen-Emoji wählen

- Stelle standardmäßig ein zum konkreten Thema passendes Emoji und ein Leerzeichen voran. Der Text enthält weiterhin die konkreten Suchbegriffe. Lass das Emoji weg, wenn kein verständliches Symbol passt.
- Wähle bei mehreren Themen ein Emoji für den Schwerpunkt oder gemeinsamen Gegenstand. Verwende ein zweites nur bei gleich wichtigen eigenständigen Themen, wenn es beim Wiederfinden hilft.
- Halte das Emoji bei Fortschritt, Rückfragen und Abschluss stabil; wechsle es bei einem inhaltlichen Schwerpunktwechsel. Verwende reine Status-Emojis nur auf ausdrücklichen Wunsch.

## Benennung ausführen

1. Ermittle das verfügbare Werkzeug `set_thread_title` anhand seiner aktuellen Metadaten. Für den aktuellen Chat `title` übergeben und `threadId` weglassen, sofern das Schema dies als aktuellen Chat definiert. Rufe keine Chat-Liste ab, um den aktuellen Chat zu erraten.
2. Ist der Titel unbekannt, setze einmal einen passenden Titel anhand des verfügbaren Gesamtverlaufs. Merke den zuletzt erfolgreich gesetzten Titel; überspringe identische Aufrufe und Änderungen, wenn er weiterhin passt.
3. Prüfe das Werkzeugergebnis. Ein intern formulierter oder vorgeschlagener Titel ersetzt den Aufruf nicht. Wiederhole einen fehlgeschlagenen Aufruf höchstens einmal, nachdem eine konkrete Ursache behoben wurde.
4. Fehlt das Werkzeug oder bleibt es gesperrt, führe die Hauptaufgabe weiter, ohne Erfolg zu behaupten. Bei ausdrücklichem Benennungsauftrag schlage den Titel vor und nenne die Einschränkung. Nenne nach erfolgreicher ausdrücklicher Umbenennung den exakten Titel.

Ändere automatisch ausschließlich den aktuellen Chat. Andere oder mehrere Chats nur auf ausdrücklichen Auftrag anhand eindeutig bestimmter IDs umbenennen. Ein verlinkter Chat ist zunächst Quelle und kein Benennungsauftrag. Bearbeite keine lokalen Chat-Datenbanken und richte keine Hintergrundüberwachung ein. Diese Prüfungen sind Arbeitsanweisungen; die automatische Skill-Auswahl ist kein garantierter Ereignis-Hook.
