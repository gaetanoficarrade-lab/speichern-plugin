---
name: speichern
description: Hält den kompletten Stand der aktuellen Arbeit in einer Datei fest, so dass man später genau dort weitermachen kann, wo man aufgehört hat. Wird mit /speichern ausgelöst.
origin: local
---

# Speichern – Stand festhalten

## Was dieser Skill tut

Wenn der Nutzer `/speichern` eingibt, schreibst du alles Wichtige aus der bisherigen
Unterhaltung in eine Datei. Ziel: Beim nächsten Mal kann man die Datei lesen und
genau dort weitermachen, wo man aufgehört hat. Ohne dass irgendwas verloren geht.

## Wohin gespeichert wird

Im aktuellen Projektordner (cwd) in den Unterordner `Speicherstände/`.

- Lege den Ordner `Speicherstände/` an, falls er noch nicht existiert.
- Schreibe **zwei** Dateien:
  1. `Speicherstände/LETZTER-STAND.md` — wird jedes Mal überschrieben, ist immer der neueste Stand. Diese Datei liest man zum Weitermachen.
  2. `Speicherstände/stand-JJJJ-MM-TT-HHMM.md` — eine datierte Kopie als Archiv, damit nichts verloren geht. Nutze das aktuelle Datum und die Uhrzeit aus dem Environment.

So findet man immer schnell den letzten Stand und hat trotzdem die Historie.

## Ausführung

1. Gehe die komplette bisherige Unterhaltung durch. Sammle: Ziel, was schon
   gemacht wurde, getroffene Entscheidungen, der aktuelle Stand, offene Punkte
   und welche Dateien wichtig sind.
2. Lege bei Bedarf `Speicherstände/` im aktuellen Ordner an.
3. Schreibe den Inhalt (siehe Vorlage unten) in `Speicherstände/LETZTER-STAND.md`
   und in die datierte Archiv-Datei. Beide bekommen denselben Inhalt.
4. Melde kurz zurück: "Gespeichert in Speicherstände/LETZTER-STAND.md" plus ein
   bis zwei Sätze, was drin steht. Kein langes Drumherum.

## So schreibst du den Inhalt

- Einfaches Deutsch, kurze Sätze. Schreib so, dass man es in vier Wochen noch versteht.
- Konkret statt vage. Nicht "ein paar Sachen geändert", sondern was genau.
- Pfade zu Dateien immer mitschreiben, sonst sucht man später ewig.
- Bei "nächste Schritte" so genau, dass man sofort loslegen kann.

## Vorlage für die Datei

```markdown
# Stand vom <Datum>, <Uhrzeit>

## Weitermachen
Lies diese Datei einmal komplett durch, dann mach bei "Nächste Schritte" weiter.

## Worum geht es
<Ein, zwei Sätze: Was ist das Projekt / das Ziel.>

## Was wir bisher gemacht haben
- <Punkt für Punkt, was erledigt ist>

## Wichtige Entscheidungen
- <Was haben wir festgelegt und warum>

## Aktueller Stand
<Wo stehen wir genau in diesem Moment.>

## Nächste Schritte
- [ ] <Konkret, sofort umsetzbar>
- [ ] <...>

## Wichtige Dateien
- `pfad/zur/datei` — wofür sie da ist

## Offene Fragen / Notizen
- <Alles, was noch unklar ist oder man im Kopf behalten muss>
```

## Wichtig

- Niemals einfach nur "gespeichert" schreiben ohne echte Inhalte. Die Datei muss
  wirklich brauchbar sein.
- Wenn die Unterhaltung sehr kurz war und es kaum was festzuhalten gibt, sag das
  ehrlich und speichere trotzdem das Wenige, was da ist.
- Nicht nachfragen, einfach speichern. Es ist ein Schnell-Befehl.
