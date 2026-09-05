# Labels und Prioritäten

Jedes offene Issue besitzt genau eine Priorität, mindestens ein `area:*`-Label
und einen passenden Typ.

## Typen

- `bug` – reproduzierbarer Fehler
- `enhancement` – Feature, Verbesserung oder technisches Vorhaben
- `documentation` – Dokumentations- oder Organisationsarbeit

## Prioritäten

- **P0:** ausschließlich dringende oder blockierende Bugs
- **P1:** aktuell relevant oder als Nächstes sinnvoll; nicht automatisch Ready
- **P2:** geplant, aber ausdrücklich Later
- **P3:** geparkt, Idee oder Sideproject

Features und Architekturthemen erhalten kein P0. Gameserver-Themen sind bis zu
einer bewussten Prioritätsänderung grundsätzlich P2/Later.

## Bereiche

- `area: global`
- `area: repo`
- `area: legacy`
- `area: core`
- `area: studio`
- `area: web`
- `area: gameserver`
- `area: streamer`
- `area: twitch`
- `area: cardstudio`
- `area: cardgame`
- `area: tools`
- `area: obs`
- `area: auth`

Mehrere Bereiche sind erlaubt, wenn sie fachlich tatsächlich betroffen sind.
Bereiche werden nicht zusätzlich als Präfix wie `[WEB]` in Issue-Titel
geschrieben. Status wird nicht dauerhaft über Labels abgebildet.

## Arbeitsstränge

`track:*`-Labels bündeln Issues nach fachlichen Vorhaben. Sie ergänzen die
technischen `area:*`-Labels: `area:*` beantwortet, **wo** gearbeitet wird,
`track:*` beantwortet, **wozu** die Arbeit gehört.

Jedes Issue besitzt mindestens einen primären Arbeitsstrang. Ein zweiter ist
erlaubt, wenn das Vorhaben tatsächlich zwei Themen verbindet. Mehr als zwei
Tracks pro Issue sollen vermieden werden.

- `track: performance` – Laufzeit, Skalierung, Queue- und Persistenzperformance
- `track: server-platform` – plattformneutraler Core, Windows/Linux, Gameserver und Betrieb
- `track: twitch-integration` – Twitch-Chat, Bot/Adapter, Extension, EBS und Stream-Integrationen
- `track: regions-presence` – Regionen, Reisen, Presence, Szenen und 2.5D-Welt
- `track: gameplay-combat` – Abenteuerablauf, Kampf, Creatures, Incidents und Gameplayregeln
- `track: identity-roles` – Spieleridentität, Rollen, Klassen, Rassen, Expertise und Onboarding
- `track: items-crafting` – Items, Inventar, Ausrüstung, Loot, Crafting und Konsum
- `track: effects-status` – Effekte, Ressourcen, Attribute und sichtbarer Spielerstatus
- `track: content-authoring` – Studio, Definitionen, Settings, Im-/Export und Contentpflege
- `track: companion-web` – Web-Companion, Player-UI, responsive Ansichten und Webinteraktion
- `track: delivery-operations` – Build, Release, Installation, Migration, Tests und Betriebswerkzeuge
- `track: diagnostics` – Logging, Audit, Tracing und technische Ursachenanalyse
- `track: branding` – sichtbares und technisches Rebranding zu LurkAdventure
- `track: cardgame` – CardStudio und das eigenständige Karten-/Side-Projekt

Tracks bilden keine Status- oder Prioritätsstufe ab. Ein Arbeitsstrang kann
gleichzeitig Backlog-, Ready-, Review- und Done-Issues enthalten.

## Bearbeitermodelle

`model:*` bezeichnet das empfohlene Bearbeitermodell, nicht den Status oder
eine bereits erfolgte Zuweisung. Bestehende Empfehlungen werden nach Prüfung
des Issue-Umfangs oder auf ausdrücklichen Nutzerwunsch geändert.

Verfügbare Empfehlungen: `model: gpt-5.6-sol`, `model: gpt-5.6-terra`,
`model: gpt-5.6-luna`, `model: chatgpt-sol-classic-high` und
`model: gpt-6-astra`.

Astra wird auf Nutzerwunsch auch für vergleichende Praxistests verschiedener
Aufgaben eingesetzt. Die Modellwahl ersetzt weder CR/QA noch Nutzerabnahme;
es werden dadurch keine zusätzlichen parallelen Worker gestartet.
