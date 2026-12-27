# Korepetytor językowy AI WeaveWords

[English](README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Português](README.pt.md) · [Українською](README.uk.md) · [По-русски](README.ru.md)

Wtyczka, która w około 5 minut zamienia Claude Code (lub Gemini CLI) w Twojego osobistego korepetytora językowego. Nie musisz umieć programować.

Korepetytor:
- prowadzi Cię według planu kursu dopasowanego do poziomu;
- prowadzi **te same 8-częściowe lekcje co aplikacja WeaveWords** (odkrywanie, kolokacje, słowotwórstwo, detektyw błędów, mówienie…);
- sprawdza każdą odpowiedź;
- pamięta Twoje błędy;
- synchronizuje Twoje konto **WeaveWords**. Nowe słowa trafiają do słownika, quizy i lekcje na czacie aktualizują harmonogram powtórek, a XP i seria pojawiają się w aplikacji (web, iPhone, Android).

Działa dla angielskiego, niemieckiego, hiszpańskiego, francuskiego, włoskiego, portugalskiego, niderlandzkiego, polskiego, rosyjskiego i ukraińskiego.

## Szybki start: Claude Code

1. Zainstaluj [Claude Code](https://claude.com/claude-code).
2. Utwórz folder do nauki i uruchom w nim Claude:
   ```bash
   mkdir my-language && cd my-language
   claude
   ```
3. Zainstaluj wtyczkę:
   ```
   /plugin install weavewords --marketplace dim2e3/weavewords-skill
   ```
   W starszych wersjach Claude Code: `/plugin marketplace add dim2e3/weavewords-skill`, a potem `/plugin install weavewords@weavewords`.
4. Połącz konto: uruchom `/mcp`, wybierz **weavewords**, a potem **Authenticate**. Otworzy się strona WeaveWords: zaloguj się (lub załóż konto) i kliknij **Allow**.
5. Uruchom `/weavewords:setup`, potem `/weavewords:plan-lessons`, potem `/weavewords:lesson`.

Profil, plan, lekcje i postępy zapisują się w tym folderze.

## Szybki start: Gemini CLI

```bash
gemini extensions install https://github.com/dim2e3/weavewords-skill
```

Uruchom `gemini` w folderze do nauki, zaloguj się przez `/mcp auth weavewords` i poproś: „skonfiguruj mojego korepetytora językowego”.

## Za darmo i Pro

Lekcje i ćwiczenia działają bez konta. Z darmowym kontem WeaveWords korepetytor może też odpytywać Cię ze słów do powtórki oraz **zapisać 10 powtórek i 5 słów dziennie**. Z Pro nie ma dziennego limitu, a lekcje zapisują się na koncie, żeby dokończyć je lub powtórzyć później.

## Skille

W Claude Code to `/weavewords:<nazwa>`, na przykład `/weavewords:lesson 3`.

| Skill | Co robi |
|---|---|
| `setup` | Język, poziom, cel; sprawdza połączenie |
| `plan-lessons` | Plan kursu dla Twojego poziomu |
| `lesson [n\|temat] [minuty]` | Pełna 8-częściowa lekcja wokół słów do powtórki |
| `save-words` | Zapisuje słowa w słowniku WeaveWords |
| `review` | Dzisiejsze powtórki, na czacie |
| `quiz` | Test wyboru ze słów do powtórki |
| `discover`, `collocations`, `word-forms`, `error-detective` | Krótkie ćwiczenia (każde to jedna część lekcji) |
| `speak [temat]` | Ćwiczenie mówienia z feedbackiem (tekst lub głos) |
| `story [temat]` | Tekst do czytania na Twoim poziomie z Twoimi słowami |
| `write` | Pisanie z poprawkami |
| `mine-words` | Znajduje słowa warte nauki w dowolnym tekście |
| `replay-lesson` | Powtarza lekcję zapisaną na koncie |
| `daily` | Codzienna rutyna na 10–15 minut |
| `progress` | Twoje postępy i następny krok |

Zwykłe prośby też działają: *„pouczmy się”*, *„przepytaj mnie”*, *„powtórz lekcję 3”*.

## Inne aplikacje AI

Serwer MCP WeaveWords to `https://api.weavewords.org/mcp` (logowanie przez OAuth). Narzędzia działają w każdej aplikacji obsługującej zdalne serwery MCP:

- **Claude.ai / Claude Desktop:** Ustawienia → Łączniki → *Dodaj niestandardowy łącznik*, potem wklej URL.
- **ChatGPT:** Ustawienia → Aplikacje i łączniki → Zaawansowane → *Tryb dewelopera*, potem utwórz łącznik z URL (zależnie od planu).
- **Codex:** `codex mcp add weavewords --url https://api.weavewords.org/mcp`, potem `codex mcp login weavewords`.
- **Cursor / VS Code:** dodaj serwer HTTP MCP o nazwie `weavewords` z tym URL.

W aplikacjach bez wtyczek wklej `method/tutor-rules.md` (i wybrany `skills/<nazwa>/SKILL.md`) do instrukcji projektu.

## Praca nad wtyczką

```bash
git clone https://github.com/dim2e3/weavewords-skill.git
claude --plugin-dir ./weavewords-skill     # Claude Code, z folderu do nauki
gemini extensions link ./weavewords-skill  # Gemini CLI
claude plugin validate ./weavewords-skill```

## Prywatność

- Profil, plan, lekcje i `progress.md` zostają w folderze do nauki na Twoim komputerze.
- Połączenie dostaje tylko te uprawnienia, które zatwierdzisz. Możesz je odłączyć w każdej chwili w WeaveWords → Ustawienia → **Aplikacje AI**.

## Licencja

MIT, zobacz [LICENSE](LICENSE).
