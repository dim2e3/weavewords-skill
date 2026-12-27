# AI-репетитор з мов WeaveWords

[English](README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [По-русски](README.ru.md)

Плагін, який приблизно за 5 хвилин перетворює Claude Code (або Gemini CLI) на вашого особистого репетитора з мов. Програмувати не потрібно.

Репетитор:
- веде вас за планом курсу для вашого рівня;
- проводить **такі самі уроки з 8 розділів, як у застосунку WeaveWords** (відкриття, колокації, словотвір, «детектив помилок», говоріння…);
- перевіряє кожну відповідь;
- запам'ятовує ваші помилки;
- синхронізує ваш акаунт **WeaveWords**. Нові слова потрапляють до словника, квізи й уроки в чаті оновлюють розклад інтервальних повторень, а XP і серія видно в застосунку (веб, iPhone, Android).

Мови: англійська, німецька, іспанська, французька, італійська, португальська, нідерландська, польська, російська та українська.

## Швидкий старт: Claude Code

1. Встановіть [Claude Code](https://claude.com/claude-code).
2. Створіть теку для занять і запустіть у ній Claude:
   ```bash
   mkdir my-language && cd my-language
   claude
   ```
3. Встановіть плагін:
   ```
   /plugin install weavewords --marketplace dim2e3/weavewords-skill
   ```
   У старих версіях Claude Code: `/plugin marketplace add dim2e3/weavewords-skill`, потім `/plugin install weavewords@weavewords`.
4. Підключіть акаунт: виконайте `/mcp`, виберіть **weavewords**, потім **Authenticate**. Відкриється сторінка WeaveWords: увійдіть (або створіть акаунт) і натисніть **Allow**.
5. Виконайте `/weavewords:setup`, потім `/weavewords:plan-lessons`, потім `/weavewords:lesson`.

Профіль, план, уроки й прогрес зберігаються в цій теці.

## Швидкий старт: Gemini CLI

```bash
gemini extensions install https://github.com/dim2e3/weavewords-skill
```

Запустіть `gemini` у теці для занять, увійдіть командою `/mcp auth weavewords` і попросіть: «налаштуй мого репетитора».

## Безкоштовно і Pro

Уроки та вправи працюють без акаунта. З безкоштовним акаунтом WeaveWords репетитор ще й питає слова, які час повторити, і може **записати 10 повторень і зберегти 5 слів на день**. З Pro денного ліміту немає, а уроки зберігаються в акаунті, щоб закінчити чи повторити їх пізніше.

## Скіли

У Claude Code вони називаються `/weavewords:<ім'я>`, наприклад `/weavewords:lesson 3`.

| Скіл | Що робить |
|---|---|
| `setup` | Мова, рівень, мета; перевіряє підключення |
| `plan-lessons` | План курсу для вашого рівня |
| `lesson [n\|тема] [хвилини]` | Повний урок з 8 розділів на словах до повторення |
| `save-words` | Зберігає слова до словника WeaveWords |
| `review` | Сьогоднішні повторення, просто в чаті |
| `quiz` | Тест з вибором відповіді за словами до повторення |
| `discover`, `collocations`, `word-forms`, `error-detective` | Короткі вправи (кожна — один розділ уроку) |
| `speak [тема]` | Розмовна практика з розбором (текстом або голосом) |
| `story [тема]` | Текст для читання вашого рівня з ваших слів |
| `write` | Письмо з виправленнями |
| `mine-words` | Знаходить корисні слова в будь-якому тексті |
| `replay-lesson` | Повторює урок, збережений в акаунті |
| `daily` | Щоденна практика на 10–15 хвилин |
| `progress` | Ваш прогрес і наступний крок |

Звичайні прохання теж працюють: *«давай займатися»*, *«перевір мене»*, *«повтори урок 3»*.

## Інші AI-застосунки

MCP-сервер WeaveWords: `https://api.weavewords.org/mcp` (вхід через OAuth). Інструменти працюють у будь-якому застосунку, що підтримує віддалені MCP-сервери:

- **Claude.ai / Claude Desktop:** Налаштування → Конектори → *Додати власний конектор*, потім вставте URL.
- **ChatGPT:** Налаштування → Застосунки й конектори → Додатково → *Режим розробника*, потім створіть конектор із цим URL (залежить від тарифу).
- **Codex:** `codex mcp add weavewords --url https://api.weavewords.org/mcp`, потім `codex mcp login weavewords`.
- **Cursor / VS Code:** додайте HTTP MCP-сервер `weavewords` із цим URL.

У застосунках без плагінів вставте `method/tutor-rules.md` (і потрібний `skills/<ім'я>/SKILL.md`) в інструкції проєкту.

## Розробка плагіна

```bash
git clone https://github.com/dim2e3/weavewords-skill.git
claude --plugin-dir ./weavewords-skill     # Claude Code, з теки для занять
gemini extensions link ./weavewords-skill  # Gemini CLI
claude plugin validate ./weavewords-skill```

## Приватність

- Профіль, план, уроки й `progress.md` залишаються в теці для занять на вашому комп'ютері.
- Підключення отримує лише ті дозволи, які ви схвалите. Відключити його можна будь-коли: WeaveWords → Налаштування → **AI-застосунки**.

## Ліцензія

MIT, див. [LICENSE](LICENSE).
