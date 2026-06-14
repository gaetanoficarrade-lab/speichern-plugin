# speichern – Claude Code Skill

Ein winziger Skill für Claude Code. Du tippst **`/speichern`** und Claude hält den
kompletten Stand eurer Arbeit in einer Datei fest. Beim nächsten Mal liest du die
Datei und machst genau dort weiter, wo du aufgehört hast.

## Was passiert beim `/speichern`

Claude geht die ganze Unterhaltung durch und legt im aktuellen Projektordner an:

- `Speicherstände/LETZTER-STAND.md` — immer der neueste Stand (zum Weitermachen)
- `Speicherstände/stand-JJJJ-MM-TT-HHMM.md` — eine datierte Kopie als Archiv

In der Datei steht: worum es geht, was schon gemacht wurde, die wichtigen
Entscheidungen, der aktuelle Stand, die nächsten Schritte und die wichtigen
Dateien. Alles in einfachem Deutsch.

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

Sag einfach: *"Lies `Speicherstände/LETZTER-STAND.md` und mach da weiter."*
Ganz oben in der Datei steht auch eine kurze Anleitung für Claude.

## Sicherheit

Ein Skill ist eine Anleitung, die Claude befolgt. Dieser hier schreibt nur eine
Textdatei in deinen Projektordner, sonst nichts. Du kannst den Inhalt jederzeit in
`skills/speichern/SKILL.md` selbst nachlesen.

## Lizenz

MIT — frei nutzbar und teilbar.
