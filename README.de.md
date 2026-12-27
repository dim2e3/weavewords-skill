# WeaveWords KI-Sprachtutor

[English](README.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Українською](README.uk.md) · [По-русски](README.ru.md)

Ein Plugin, das Claude Code (oder Gemini CLI) in etwa 5 Minuten zu deinem persönlichen Sprachtutor macht. Programmierkenntnisse brauchst du nicht.

Der Tutor:
- folgt einem Kursplan für dein Niveau;
- führt **dieselben Lektionen mit 8 Abschnitten wie die WeaveWords-App** durch (Entdecken, Kollokationen, Wortbildung, Fehlerdetektiv, Sprechen…);
- prüft jede Antwort;
- merkt sich deine Fehler;
- hält dein **WeaveWords**-Konto synchron. Neue Wörter landen in deinem Wörterbuch, Quizze und Lektionen im Chat aktualisieren deinen Wiederholungsplan, und XP und Streak erscheinen in der App (Web, iPhone, Android).

Für Englisch, Deutsch, Spanisch, Französisch, Italienisch, Portugiesisch, Niederländisch, Polnisch, Russisch und Ukrainisch.

## Schnellstart: Claude Code

1. Installiere [Claude Code](https://claude.com/claude-code).
2. Lege einen Ordner fürs Lernen an und starte Claude darin:
   ```bash
   mkdir my-language && cd my-language
   claude
   ```
3. Installiere das Plugin:
   ```
   /plugin install weavewords --marketplace dim2e3/weavewords-skill
   ```
   In älteren Claude-Code-Versionen: `/plugin marketplace add dim2e3/weavewords-skill`, dann `/plugin install weavewords@weavewords`.
4. Verbinde dein Konto: Führe `/mcp` aus, wähle **weavewords** und dann **Authenticate**. Die WeaveWords-Seite öffnet sich: Melde dich an (oder erstelle ein Konto) und klicke auf **Allow**.
5. Führe `/weavewords:setup` aus, dann `/weavewords:plan-lessons`, dann `/weavewords:lesson`.

Profil, Plan, Lektionen und Fortschritt werden in diesem Ordner gespeichert.

## Schnellstart: Gemini CLI

```bash
gemini extensions install https://github.com/dim2e3/weavewords-skill
```

Starte `gemini` in deinem Lernordner, melde dich mit `/mcp auth weavewords` an und bitte dann: „Richte meinen Sprachtutor ein“.

## Kostenlos und Pro

Lektionen und Übungen funktionieren ohne Konto. Mit einem kostenlosen WeaveWords-Konto kann der Tutor dich außerdem zu deinen fälligen Wörtern abfragen und **10 Wiederholungen und 5 neue Wörter pro Tag speichern**. Mit Pro gibt es kein Tageskontingent, und Lektionen werden in deinem Konto gespeichert, damit du sie später beenden oder wiederholen kannst.

## Skills

In Claude Code heißen sie `/weavewords:<name>`, zum Beispiel `/weavewords:lesson 3`.

| Skill | Was er macht |
|---|---|
| `setup` | Sprache, Niveau, Ziel; prüft die Verbindung |
| `plan-lessons` | Kursplan für dein Niveau |
| `lesson [n\|Thema] [Minuten]` | Volle Lektion mit 8 Abschnitten rund um deine fälligen Wörter |
| `save-words` | Wörter in deinem WeaveWords-Wörterbuch speichern |
| `review` | Die heutigen Wiederholungen, im Chat |
| `quiz` | Multiple Choice zu deinen fälligen Wörtern |
| `discover`, `collocations`, `word-forms`, `error-detective` | Kurze Übungen (je ein Lektionsabschnitt) |
| `speak [Thema]` | Sprechtraining mit Feedback (Text oder Stimme) |
| `story [Thema]` | Lesetext auf deinem Niveau aus deinen Wörtern |
| `write` | Schreiben mit Korrekturen |
| `mine-words` | Lernenswerte Wörter in einem beliebigen Text finden |
| `replay-lesson` | Eine in deinem Konto gespeicherte Lektion wiederholen |
| `daily` | Tägliche Routine von 10–15 Minuten |
| `progress` | Dein Fortschritt und der nächste Schritt |

Normale Bitten gehen auch: *„lass uns lernen“*, *„frag mich ab“*, *„wiederhole Lektion 3“*.

## Andere KI-Apps

Der WeaveWords-MCP-Server ist `https://api.weavewords.org/mcp` (Anmeldung per OAuth). Die Tools funktionieren in jeder App, die entfernte MCP-Server unterstützt:

- **Claude.ai / Claude Desktop:** Einstellungen → Konnektoren → *Benutzerdefinierten Konnektor hinzufügen*, dann die URL einfügen.
- **ChatGPT:** Einstellungen → Apps & Konnektoren → Erweitert → *Entwicklermodus*, dann einen Konnektor mit der URL anlegen (je nach Abo verfügbar).
- **Codex:** `codex mcp add weavewords --url https://api.weavewords.org/mcp`, dann `codex mcp login weavewords`.
- **Cursor / VS Code:** einen HTTP-MCP-Server namens `weavewords` mit der URL hinzufügen.

In Apps ohne Plugins füge `method/tutor-rules.md` (und die gewünschte `skills/<name>/SKILL.md`) in die Projektanweisungen ein.

## Am Plugin arbeiten

```bash
git clone https://github.com/dim2e3/weavewords-skill.git
claude --plugin-dir ./weavewords-skill     # Claude Code, aus deinem Lernordner
gemini extensions link ./weavewords-skill  # Gemini CLI
claude plugin validate ./weavewords-skill```

## Datenschutz

- Profil, Plan, Lektionen und `progress.md` bleiben in deinem Lernordner auf deinem Computer.
- Die Verbindung bekommt nur die Berechtigungen, die du erlaubst. Trennen kannst du sie jederzeit unter WeaveWords → Einstellungen → **KI-Apps**.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
