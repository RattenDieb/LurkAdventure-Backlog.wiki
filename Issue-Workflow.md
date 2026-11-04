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
4. Exakter Branch-Commit besteht technische CR/QA und alle verpflichtenden ausgelagerten Smokes und ist in preview integriert → Review
5. Nutzerabnahme auf preview; anschließend Promotion des akzeptierten Commits nach main
6. Erst nach Nutzerabnahme und main-Integration Issue schließen → Done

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
5. Nach grüner technischer CR/QA und allen verpflichtenden ausgelagerten Smokes nach preview integrieren und auf **Review** setzen; erst nach Nutzerabnahme und main-Integration schließen.

So bleiben Aufgabenstatus und Kontext auf GitHub, während ChatGPT/Codex nur den
für die konkrete Arbeit notwendigen Ausschnitt laden muss.

## Ausgelagerte Smoke-Tests

Nur die zeitintensiven Smoke-Testläufe werden an ein separates Modell
übergeben. Implementierung, Builds, Unit-Tests und schnelle gezielte Tests,
technische QA, CR, Korrekturen, Commit und Push bleiben beim
Implementierungsmodell; dieses darf auch Smoke-Testcode und Fixtures anpassen.
Die konkrete Übergabe und die tatsächlichen Ergebnisse gehören in dasselbe
Issue. Fehlgeschlagene Smokes gehen mit Befund zur Korrektur zurück und werden
am neuen Commit erneut vom separaten Modell ausgeführt.

Maßgeblich für Übergabeinhalt und Merge-Gate ist
[AGENTS.md, Abschnitt 5](https://github.com/RattenDieb/LurkAdventure/blob/preview/AGENTS.md#5-cr-qa-tests-and-acceptance).
Vollständige lokale Nutzer-Smokes und fachliche Abnahme dürfen weiterhin nach
dem Preview-Merge erfolgen. Nicht ausgeführte Tests gelten niemals als
bestanden; eine automatische Freigabe nach main oder Live entsteht nicht.

## Frische und wiederaufgenommene Verifikation

Die Build-Runner speichern abgeschlossene Prüferfolge lokal. Nur der
ausdrückliche Parameter `-Resume` übernimmt passende Erfolge, die seit ihrer
tatsächlichen Ausführung weniger als sieben Tage alt sind. Ohne Parameter
beginnt der gewählte Prüfplan vollständig frisch. Wiederverwendung verlängert
die Gültigkeit nicht; Fehler, Abbrüche und neue Prüfgruppen werden ausgeführt.

Ein Pull oder neuer Commit invalidiert diese Erfolge nach der bestätigten
Nutzerregel nicht automatisch. Der Bericht nennt ursprünglichen Commit,
Dirty-Zustand und Zeitpunkt und trennt neu ausgeführte von übernommenen
Prüfungen. Ein Resume-Bericht belegt deshalb keine vollständige frische QA des
aktuellen Commits. Für diesen Nachweis ohne `-Resume` prüfen.

Smoke-DLL-Buildbefehle laufen auch mit Resume. Versions-, Sicherheits- und
Paketvoraussetzungen werden weiterhin aktuell geprüft. Resume ist unabhängig
von `-SkipVerification` und ersetzt weder technische CR noch Nutzerabnahme.
Details und sichere Gruppengrenzen stehen in der
[versionierten Resume-Anleitung](https://github.com/RattenDieb/LurkAdventure/blob/preview/docs/guides/development/build-validation-resume.md).
