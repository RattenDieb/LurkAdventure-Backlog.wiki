# Board

GitHub Project #1 ist die einzige Quelle für den Arbeitsstatus. Issues bleiben
die inhaltliche Quelle; Labels beschreiben Typ, Priorität und Bereich.

## Status

1. **Backlog** – erfasst, aktuell nicht zur direkten Bearbeitung vorgesehen
2. **Ready** – ausreichend klar und als Nächstes bearbeitbar
3. **In Progress** – wird tatsächlich umgesetzt
4. **Review** – technische CR/QA grün, in preview integriert, Nutzerabnahme ausstehend
5. **Blocked** – ein konkreter Blocker verhindert die Fortsetzung
6. **Done** – Nutzerabnahme erfolgt und akzeptierter Commit in main

Neue offene Issues beginnen in **Backlog**. **Ready** bleibt bewusst klein.
P2/P3 bleiben normalerweise im Backlog. **Blocked** ist kein Ersatz für Later.
Geschlossene Issues stehen auf **Done**; wieder geöffnete Issues gehen zurück
nach **Backlog**, sofern sie nicht bewusst direkt aufgenommen werden.

## Views

- **Board:** nach Status gruppiert
- **NOW:** Ready, In Progress, Review und Blocked
- **P1:** alle aktuell relevanten Themen
- **Web:** `area: web`
- **Core & Studio:** `area: core` und `area: studio`
- **Gameserver:** `area: gameserver`; aktuell grundsätzlich P2/Later
- **Parked:** P3

## Automatisierung

- neue Issues aus `RattenDieb/LurkAdventure-Backlog` automatisch hinzufügen
- hinzugefügte offene Issues standardmäßig auf **Backlog** setzen
- geschlossene Issues automatisch auf **Done** setzen
- wieder geöffnete Issues standardmäßig auf **Backlog** setzen

Statuslabels wie `status: ready` werden nicht parallel gepflegt, sobald diese
Automatisierung zuverlässig aktiv ist.
