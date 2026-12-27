# WeaveWords AI-taaltutor

[English](README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Українською](README.uk.md) · [По-русски](README.ru.md)

Een plug-in die Claude Code (of Gemini CLI) in ongeveer 5 minuten verandert in je persoonlijke taaltutor. Je hoeft niet te kunnen programmeren.

De tutor:
- volgt een cursusplan voor jouw niveau;
- geeft **dezelfde lessen in 8 onderdelen als de WeaveWords-app** (ontdekken, collocaties, woordvorming, foutendetective, spreken…);
- controleert elk antwoord;
- onthoudt je fouten;
- houdt je **WeaveWords**-account gesynchroniseerd. Nieuwe woorden komen in je woordenboek, quizzen en lessen in de chat werken je herhalingsschema bij, en XP en je reeks verschijnen in de app (web, iPhone, Android).

Werkt voor Engels, Duits, Spaans, Frans, Italiaans, Portugees, Nederlands, Pools, Russisch en Oekraïens.

## Snel aan de slag: Claude Code

1. Installeer [Claude Code](https://claude.com/claude-code).
2. Maak een map om te studeren en start Claude daarin:
   ```bash
   mkdir my-language && cd my-language
   claude
   ```
3. Installeer de plug-in:
   ```
   /plugin install weavewords --marketplace dim2e3/weavewords-skill
   ```
   In oudere versies van Claude Code: `/plugin marketplace add dim2e3/weavewords-skill`, daarna `/plugin install weavewords@weavewords`.
4. Koppel je account: voer `/mcp` uit, kies **weavewords** en dan **Authenticate**. De WeaveWords-pagina gaat open: log in (of maak een account) en klik op **Allow**.
5. Voer `/weavewords:setup` uit, daarna `/weavewords:plan-lessons`, daarna `/weavewords:lesson`.

Je profiel, plan, lessen en voortgang worden in die map bewaard.

## Snel aan de slag: Gemini CLI

```bash
gemini extensions install https://github.com/dim2e3/weavewords-skill
```

Start `gemini` in je studiemap, log in met `/mcp auth weavewords` en vraag: "stel mijn taaltutor in".

## Gratis en Pro

Lessen en oefeningen werken zonder account. Met een gratis WeaveWords-account kan de tutor je ook overhoren op de woorden die aan de beurt zijn en **10 herhalingen en 5 nieuwe woorden per dag opslaan**. Met Pro is er geen daglimiet, en worden lessen in je account bewaard om later af te maken of te herhalen.

## Skills

In Claude Code heten ze `/weavewords:<naam>`, bijvoorbeeld `/weavewords:lesson 3`.

| Skill | Wat het doet |
|---|---|
| `setup` | Taal, niveau, doel; controleert de koppeling |
| `plan-lessons` | Cursusplan voor jouw niveau |
| `lesson [n\|onderwerp] [minuten]` | Volledige les in 8 onderdelen rond de woorden die aan de beurt zijn |
| `save-words` | Woorden opslaan in je WeaveWords-woordenboek |
| `review` | De herhalingen van vandaag, in de chat |
| `quiz` | Meerkeuze over de woorden die aan de beurt zijn |
| `discover`, `collocations`, `word-forms`, `error-detective` | Korte oefeningen (elk één onderdeel van een les) |
| `speak [onderwerp]` | Spreekoefening met feedback (tekst of stem) |
| `story [onderwerp]` | Leestekst op jouw niveau met jouw woorden |
| `write` | Schrijven met correcties |
| `mine-words` | Vindt nuttige woorden in elke tekst |
| `replay-lesson` | Herhaalt een les die in je account is opgeslagen |
| `daily` | Dagelijkse routine van 10–15 minuten |
| `progress` | Je voortgang en de volgende stap |

Gewone verzoeken werken ook: *"laten we studeren"*, *"overhoor me"*, *"herhaal les 3"*.

## Andere AI-apps

De WeaveWords MCP-server is `https://api.weavewords.org/mcp` (inloggen via OAuth). De tools werken in elke app die externe MCP-servers ondersteunt:

- **Claude.ai / Claude Desktop:** Instellingen → Connectors → *Aangepaste connector toevoegen*, plak dan de URL.
- **ChatGPT:** Instellingen → Apps en connectors → Geavanceerd → *Ontwikkelaarsmodus*, maak dan een connector met de URL (afhankelijk van je abonnement).
- **Codex:** `codex mcp add weavewords --url https://api.weavewords.org/mcp`, daarna `codex mcp login weavewords`.
- **Cursor / VS Code:** voeg een HTTP MCP-server met de naam `weavewords` en de URL toe.

In apps zonder plug-ins plak je `method/tutor-rules.md` (en de `skills/<naam>/SKILL.md` die je wilt) in de projectinstructies.

## Aan de plug-in werken

```bash
git clone https://github.com/dim2e3/weavewords-skill.git
claude --plugin-dir ./weavewords-skill     # Claude Code, vanuit je studiemap
gemini extensions link ./weavewords-skill  # Gemini CLI
claude plugin validate ./weavewords-skill```

## Privacy

- Je profiel, plan, lessen en `progress.md` blijven in je studiemap op je computer.
- De koppeling krijgt alleen de rechten die je goedkeurt. Ontkoppel hem wanneer je wilt via WeaveWords → Instellingen → **AI-apps**.

## Licentie

MIT, zie [LICENSE](LICENSE).
