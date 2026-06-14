---
name: weitermachen
description: Liest den zuletzt mit /speichern festgehaltenen Stand und macht genau dort weiter, wo man aufgehört hat. Wird mit /weitermachen ausgelöst.
origin: local
---

# Weitermachen – beim letzten Stand anknüpfen

## Was dieser Skill tut

Wenn der Nutzer `/weitermachen` eingibt, liest du den zuletzt gespeicherten Stand
und knüpfst genau dort an, wo zuletzt aufgehört wurde. Gegenstück zu `/speichern`.

## Ausführung

1. Suche im aktuellen Projektordner (cwd) die Datei `Speicherstände/LETZTER-STAND.md`.
2. **Wenn sie existiert:** Lies sie komplett.
   - Fasse in zwei, drei Sätzen zusammen: worum es ging, wo wir stehen.
   - Zeige die offenen Punkte aus dem Abschnitt "Nächste Schritte" als kurze Liste.
   - Frag dann: "Sollen wir beim ersten Punkt weitermachen?" und warte kurz auf
     ein Ja, bevor du wirklich loslegst. So springt niemand ins kalte Wasser.
3. **Wenn sie nicht existiert:** Schau, ob es im Ordner `Speicherstände/` eine
   datierte Datei (`stand-*.md`) gibt, und nimm die neueste.
4. **Wenn gar kein Speicherstand da ist:** Sag das freundlich und biete an, mit
   `/speichern` einen anzulegen. Nicht raten, was zuletzt war.

## So gibst du den Stand wieder

- Einfaches Deutsch, kurze Sätze. Erst beruhigen, dann erklären.
- Nicht die ganze Datei vorlesen. Nur das Wichtige: Ziel, aktueller Stand,
  nächste Schritte.
- Pfade zu wichtigen Dateien mitnennen, damit man sofort weiß, wo was liegt.
- Erst nachfragen, dann handeln. Lieber einmal kurz abstimmen als am falschen
  Punkt loslaufen.

## Wichtig

- Dieser Skill liest und macht weiter. Er überschreibt nichts. Gespeichert wird
  weiterhin nur über `/speichern`.
- Wenn der gelesene Stand alt wirkt oder nicht zum aktuellen Projekt passt, sag
  das offen, statt einfach loszulegen.
