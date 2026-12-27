# WeaveWords AI Language Tutor

[Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Українською](README.uk.md) · [По-русски](README.ru.md)

A plugin that turns Claude Code (or Gemini CLI) into a personal language tutor in about 5 minutes. You don't need to code.

The tutor:
- follows a course plan for your level;
- runs **the same 8-section lessons as the WeaveWords app** (discovery, collocations, word formation, error detective, speaking…);
- checks every answer;
- remembers your mistakes;
- keeps your **WeaveWords** account in sync. New words go into your dictionary, chat quizzes and lessons update your spaced-repetition schedule, and XP and your streak show up in the app (web, iPhone, Android).

Works for English, German, Spanish, French, Italian, Portuguese, Dutch, Polish, Russian and Ukrainian.

## Quick start: Claude Code

1. Install [Claude Code](https://claude.com/claude-code).
2. Make a folder for your studies and start Claude in it:
   ```bash
   mkdir my-language && cd my-language
   claude
   ```
3. Install the plugin:
   ```
   /plugin install weavewords --marketplace dim2e3/weavewords-skill
   ```
   On older Claude Code versions: `/plugin marketplace add dim2e3/weavewords-skill`, then `/plugin install weavewords@weavewords`.
4. Connect your account: run `/mcp`, choose **weavewords**, then **Authenticate**. The WeaveWords page opens: sign in (or create an account) and press **Allow**.
5. Run `/weavewords:setup`, then `/weavewords:plan-lessons`, then `/weavewords:lesson`.

Your profile, plan, lessons and progress are saved in that folder.

## Quick start: Gemini CLI

```bash
gemini extensions install https://github.com/dim2e3/weavewords-skill
```

Start `gemini` in your study folder, run `/mcp auth weavewords` to sign in, then ask "set up my language tutor".

## Free and Pro

Lessons and drills work without an account. With a free WeaveWords account the tutor can also quiz you on your due words and record **10 reviews and save 5 words a day**. With Pro there's no daily allowance, and lessons are saved to your account to finish or replay later.

## Skills

In Claude Code they're `/weavewords:<name>`, for example `/weavewords:lesson 3`.

| Skill | What it does |
|---|---|
| `setup` | Language, level, goal; checks the connection |
| `plan-lessons` | Course plan for your level |
| `lesson [n\|topic] [minutes]` | Full 8-section lesson around your due words |
| `save-words` | Save words to your WeaveWords dictionary |
| `review` | Today's spaced-repetition reviews, in chat |
| `quiz` | Multiple choice on your due words |
| `discover`, `collocations`, `word-forms`, `error-detective` | Short drills (one lesson section each) |
| `speak [topic]` | Coached speaking (text or voice) |
| `story [topic]` | Graded reading built from your words |
| `write` | Writing with corrections |
| `mine-words` | Find words worth learning in any text |
| `replay-lesson` | Replay a lesson saved to your account |
| `daily` | 10–15 minute daily routine |
| `progress` | Your progress and what to do next |

Plain requests work too: *"let's study"*, *"quiz me"*, *"repeat lesson 3"*.

## Other AI apps

The WeaveWords MCP server is `https://api.weavewords.org/mcp` (OAuth sign-in). The tools work in any app that supports remote MCP servers:

- **Claude.ai / Claude Desktop:** Settings → Connectors → *Add custom connector*, then paste the URL.
- **ChatGPT:** Settings → Apps & Connectors → Advanced → *Developer mode*, then create a connector with the URL (plan availability varies).
- **Codex:** `codex mcp add weavewords --url https://api.weavewords.org/mcp`, then `codex mcp login weavewords`.
- **Cursor / VS Code:** add an HTTP MCP server named `weavewords` with the URL.

In apps without plugins, paste `method/tutor-rules.md` (and the `skills/<name>/SKILL.md` you want) into the project instructions.

## Working on the plugin

```bash
git clone https://github.com/dim2e3/weavewords-skill.git
claude --plugin-dir ./weavewords-skill     # Claude Code, from your study folder
gemini extensions link ./weavewords-skill  # Gemini CLI
claude plugin validate ./weavewords-skill```

## Privacy

- Your profile, plan, lessons and `progress.md` stay in your study folder on your computer.
- The connection only gets the permissions you approve. Disconnect it anytime in WeaveWords → Settings → **AI apps**.

## License

MIT, see [LICENSE](LICENSE).
