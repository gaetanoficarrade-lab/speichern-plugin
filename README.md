# speichern – Claude Code Skills

Zwei winzige Skills für Claude Code, die zusammenarbeiten:

- **`/speichern`** — Claude hält den kompletten Stand eurer Arbeit in einer Datei fest.
- **`/weitermachen`** — Claude liest den letzten Stand und knüpft genau dort an.

So kannst du jederzeit aufhören und beim nächsten Mal nahtlos weitermachen.

## Was passiert beim `/speichern`

Claude geht die ganze Unterhaltung durch und legt im aktuellen Projektordner an:

- `Speicherstände/LETZTER-STAND.md` — immer der neueste Stand (zum Weitermachen)
- `Speicherstände/stand-JJJJ-MM-TT-HHMM.md` — eine datierte Kopie als Archiv

In der Datei steht: worum es geht, was schon gemacht wurde, die wichtigen
Entscheidungen, der aktuelle Stand, die nächsten Schritte und die wichtigen
Dateien. Alles in einfachem Deutsch.

## Was passiert beim `/weitermachen`

Claude liest `Speicherstände/LETZTER-STAND.md`, fasst kurz zusammen, wo ihr steht,
zeigt die offenen Punkte und fragt, ob es beim ersten weitermachen soll. Ist kein
Stand vorhanden, sagt Claude das ehrlich, statt zu raten.

## Installieren (der einfache Weg, als Plugin)

In Claude Code:

```text
/plugin marketplace add gaetanoficarrade-lab/speichern-plugin
/plugin install speichern@gaetano-skills
```

Danach Claude Code einmal neu starten. Fertig — `/speichern` ist da.

## Installieren (von Hand, ohne Plugin)

Repo herunterladen und den Skill-Ordner kopieren:

```bash
git clone https://github.com/gaetanoficarrade-lab/speichern-plugin
cp -r speichern-plugin/skills/speichern ~/.claude/skills/
```

Claude Code neu starten, dann ist `/speichern` verfügbar.

## Weitermachen beim nächsten Mal

Tipp einfach **`/weitermachen`**. Alternativ sagst du: *"Lies
`Speicherstände/LETZTER-STAND.md` und mach da weiter."* Ganz oben in der Datei
steht auch eine kurze Anleitung für Claude.

## Sicherheit

Ein Skill ist eine Anleitung, die Claude befolgt. Dieser hier schreibt nur eine
Textdatei in deinen Projektordner, sonst nichts. Du kannst den Inhalt jederzeit in
`skills/speichern/SKILL.md` selbst nachlesen.

## Lizenz

MIT — frei nutzbar und teilbar.
