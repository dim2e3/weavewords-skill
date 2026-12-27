# AI-репетитор по языкам WeaveWords

[English](README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Українською](README.uk.md)

Плагин, который примерно за 5 минут превращает Claude Code (или Gemini CLI) в вашего личного репетитора по языкам. Программировать не нужно.

Репетитор:
- ведёт вас по плану курса для вашего уровня;
- проводит **такие же уроки из 8 разделов, как в приложении WeaveWords** (открытие, коллокации, словообразование, «детектив ошибок», говорение…);
- проверяет каждый ответ;
- запоминает ваши ошибки;
- синхронизирует ваш аккаунт **WeaveWords**. Новые слова попадают в словарь, квизы и уроки в чате обновляют расписание интервальных повторений, а XP и серия видны в приложении (веб, iPhone, Android).

Языки: английский, немецкий, испанский, французский, итальянский, португальский, нидерландский, польский, русский и украинский.

## Быстрый старт: Claude Code

1. Установите [Claude Code](https://claude.com/claude-code).
2. Создайте папку для занятий и запустите в ней Claude:
   ```bash
   mkdir my-language && cd my-language
   claude
   ```
3. Установите плагин:
   ```
   /plugin install weavewords --marketplace dim2e3/weavewords-skill
   ```
   В старых версиях Claude Code: `/plugin marketplace add dim2e3/weavewords-skill`, затем `/plugin install weavewords@weavewords`.
4. Подключите аккаунт: выполните `/mcp`, выберите **weavewords**, затем **Authenticate**. Откроется страница WeaveWords: войдите (или создайте аккаунт) и нажмите **Allow**.
5. Выполните `/weavewords:setup`, затем `/weavewords:plan-lessons`, затем `/weavewords:lesson`.

Профиль, план, уроки и прогресс сохраняются в этой папке.

## Быстрый старт: Gemini CLI

```bash
gemini extensions install https://github.com/dim2e3/weavewords-skill
```

Запустите `gemini` в папке для занятий, войдите командой `/mcp auth weavewords` и попросите: «настрой моего репетитора».

## Бесплатно и Pro

Уроки и упражнения работают без аккаунта. С бесплатным аккаунтом WeaveWords репетитор ещё и спрашивает слова, которые пора повторить, и может **записать 10 повторений и сохранить 5 слов в день**. С Pro дневного лимита нет, а уроки сохраняются в аккаунте, чтобы закончить или повторить их позже.

## Скиллы

В Claude Code они называются `/weavewords:<имя>`, например `/weavewords:lesson 3`.

| Скилл | Что делает |
|---|---|
| `setup` | Язык, уровень, цель; проверяет подключение |
| `plan-lessons` | План курса для вашего уровня |
| `lesson [n\|тема] [минуты]` | Полный урок из 8 разделов на словах к повторению |
| `save-words` | Сохраняет слова в словарь WeaveWords |
| `review` | Сегодняшние повторения, прямо в чате |
| `quiz` | Тест с выбором ответа по словам к повторению |
| `discover`, `collocations`, `word-forms`, `error-detective` | Короткие упражнения (каждое — один раздел урока) |
| `speak [тема]` | Разговорная практика с разбором (текстом или голосом) |
| `story [тема]` | Текст для чтения по вашему уровню из ваших слов |
| `write` | Письмо с исправлениями |
| `mine-words` | Находит полезные слова в любом тексте |
| `replay-lesson` | Повторяет урок, сохранённый в аккаунте |
| `daily` | Ежедневная практика на 10–15 минут |
| `progress` | Ваш прогресс и следующий шаг |

Обычные просьбы тоже работают: *«давай заниматься»*, *«проверь меня»*, *«повтори урок 3»*.

## Другие AI-приложения

MCP-сервер WeaveWords: `https://api.weavewords.org/mcp` (вход через OAuth). Инструменты работают в любом приложении, которое поддерживает удалённые MCP-серверы:

- **Claude.ai / Claude Desktop:** Настройки → Коннекторы → *Добавить свой коннектор*, затем вставьте URL.
- **ChatGPT:** Настройки → Приложения и коннекторы → Дополнительно → *Режим разработчика*, затем создайте коннектор с этим URL (зависит от тарифа).
- **Codex:** `codex mcp add weavewords --url https://api.weavewords.org/mcp`, затем `codex mcp login weavewords`.
- **Cursor / VS Code:** добавьте HTTP MCP-сервер `weavewords` с этим URL.

В приложениях без плагинов вставьте `method/tutor-rules.md` (и нужный `skills/<имя>/SKILL.md`) в инструкции проекта.

## Разработка плагина

```bash
git clone https://github.com/dim2e3/weavewords-skill.git
claude --plugin-dir ./weavewords-skill     # Claude Code, из папки для занятий
gemini extensions link ./weavewords-skill  # Gemini CLI
claude plugin validate ./weavewords-skill```

## Приватность

- Профиль, план, уроки и `progress.md` остаются в папке для занятий на вашем компьютере.
- Подключение получает только те разрешения, которые вы одобрите. Отключить его можно в любой момент: WeaveWords → Настройки → **AI-приложения**.

## Лицензия

MIT, см. [LICENSE](LICENSE).
