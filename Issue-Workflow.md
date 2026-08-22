# Issue-Workflow

Ein Issue entsteht für einen reproduzierbaren Bug, ein eigenständig
umsetzbares Feature, ein klar abgegrenztes technisches Vorhaben oder eine
Architekturentscheidung mit konkretem Ergebnis.

Kein eigenes dauerhaftes Issue benötigen reine Smoke-/QA-Checklisten, kleine
Unterpunkte eines vorhandenen Issues oder lose Detailnotizen. Findet QA einen
reproduzierbaren Fehler, wird daraus ein Bug-Issue.

## Inhalt

Ein Issue beschreibt möglichst:

- Ziel
- wesentlichen Umfang
- bei Bedarf Nicht-Ziele
- bei größeren Themen Akzeptanz oder erwartetes Ergebnis

Priorität, Typ und Bereich werden über Labels gepflegt. Der Arbeitsstatus steht
nur im Project.

## Lebenszyklus

1. Issue erstellen und triagieren → Backlog
2. konkret für die nächste Arbeit auswählen → Ready
3. Umsetzung beginnt → In Progress
4. Umsetzung abgeschlossen → Review
5. Prüfung erfolgreich, Issue schließen → Done

Nur ein konkretes Hindernis rechtfertigt **Blocked**. Abhängigkeiten werden nur
modelliert, wenn ohne ein anderes Ergebnis nicht sinnvoll weitergearbeitet
werden kann. Thematische Nähe allein ist keine Abhängigkeit.

Es werden keine neuen WP-/TODO-Dateien und keine künstlichen Issue-Netze als
paralleles Planungssystem angelegt.

## KI-Coworker und ausgelagerte Umsetzung

Ein Coworker erhält genau ein konkretes Issue als führenden Auftrag. Das Issue
verlinkt nur die tatsächlich benötigten Verträge oder dauerhaften
Dokumentationsseiten; der gesamte Projektbacklog wird nicht in den Prompt
kopiert.

Empfohlener Ablauf:

1. Issue auf **Ready** setzen und Akzeptanzkriterien prüfen.
2. Coworker mit Issue-URL, Repository und betroffenen Komponenten starten.
3. Umsetzung auf einem nachvollziehbaren Branch, beispielsweise
   `codex/issue-<nummer>-<kurzname>`.
4. Ergebnis über Commit oder Pull Request liefern und Tests dort dokumentieren.
5. Issue auf **Review** setzen; nach gemeinsamer Prüfung schließen.

So bleiben Aufgabenstatus und Kontext auf GitHub, während ChatGPT/Codex nur den
für die konkrete Arbeit notwendigen Ausschnitt laden muss.
