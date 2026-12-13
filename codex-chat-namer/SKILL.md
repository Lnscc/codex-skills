---
name: codex-chat-namer
description: Pflegt Codex-Chat-Titel mit Themen-Emojis. Bei inhaltlichen Nutzernachrichten, vor finalen Antworten und bei ausdrücklichen Benennungswünschen verwenden.
---

# Chat-Titel

Pflege den Titel begleitend, ohne die Hauptaufgabe zu unterbrechen.

## Abgleichen

- Prüfe bei jeder inhaltlichen Nutzernachricht und unmittelbar vor der finalen Antwort den Titel gegen Gesamtverlauf und geleistete Arbeit. Benenne bei belastbarem Thema; aktualisiere im selben Turn, wenn Schwerpunkt oder Umfang den Titel irreführend machen.
- Erhalte frühere prägende Themen nach ihrem Gesprächsgewicht als Suchbegriffe oder konkreten gemeinsamen Oberbegriff, auch nach Abschluss. Keine Nebenfragen- oder Tätigkeitslisten. Nach Kontextkürzungen Zusammenfassungen und bekannten Titel berücksichtigen; fehlenden Kontext nicht erfinden oder als Löschgrund nehmen.
- Passende Titel bei Teilschritten, Fortschrittsfragen, kurzen Abstechern und Abschluss behalten; keine Synonymwechsel. Ausdrücklich vorgegebene Titel exakt übernehmen und nur auf Änderungswunsch anpassen. Bei bloßen Titelvorschlägen nicht umbenennen.

## Formulieren

- Standardmäßig Deutsch; gewünschte Sprache beachten. Konkrete Themen und Handlung oder Frage nennen, unterscheidbare Suchbegriffe früh platzieren. Fachbegriffe, Eigennamen und relevante Ticket-IDs unverändert übernehmen.
- Auf das optionale Themen-Emoji folgen Aufgabe, Frage oder relevante Ticket-ID. Verwende den Projekt-, Repository- oder Workspace-Namen nie als automatisches Präfix, auch bei offenen Fragen. Nenne ihn nur, wenn er für das konkrete Thema inhaltlich nötig ist.
- Meist 3–7 Wörter, etwa 60 Zeichen; mehrere prägende Themen dürfen mehr Platz brauchen. Keine vagen Sammelnamen, Floskeln oder unnötigen Statuswörter.
- Themen nur aus dem Gespräch ableiten, nicht aus generierten Arbeitsverzeichnissen. Keine Details erfinden oder unbestätigte Erfolge behaupten; Geheimnisse und unnötige personenbezogene Angaben weglassen.
- Ein verständliches Themen-Emoji plus Leerzeichen voranstellen; ohne passendes Symbol weglassen. Bei mehreren Themen Schwerpunkt oder gemeinsamen Gegenstand abbilden; zweites Emoji nur bei gleich wichtigen Themen und erkennbarem Suchnutzen. Bei Fortschritt, Rückfragen und Abschluss stabil halten, bei Schwerpunktwechsel anpassen. Reine Status-Emojis nur auf Wunsch.

## Ausführen

- `set_thread_title` gezielt anhand aktueller Werkzeugmetadaten ermitteln. Aktuellen Chat mit `title` ohne `threadId` benennen, sofern das Schema dies vorsieht; keine Chat-Liste zum Erraten abrufen.
- Unbekannten Titel einmal setzen, erfolgreichen Titel merken. Passende oder identische Titel nicht erneut setzen. Vorschlag oder interne Formulierung ersetzen keinen Aufruf: Ergebnis prüfen. Fehler höchstens einmal nach behobener Ursache wiederholen.
- Bei fehlendem oder gesperrtem Werkzeug Hauptaufgabe fortführen, keinen Erfolg behaupten. Bei ausdrücklichem Benennungsauftrag Einschränkung und Titelvorschlag nennen; nach erfolgreicher ausdrücklicher Umbenennung exakten Titel bestätigen.
- Automatisch nur aktuellen Chat ändern; andere Chats ausschließlich auf ausdrücklichen Auftrag mit eindeutigen IDs. Verlinkte Chats sind zunächst Quellen. Keine lokalen Chat-Datenbanken bearbeiten oder Hintergrundüberwachung einrichten. Die Prüfregeln sind kein garantierter Ereignis-Hook.
