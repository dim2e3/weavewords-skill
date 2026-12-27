# Tutor de idiomas com IA do WeaveWords

[English](README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українською](README.uk.md) · [По-русски](README.ru.md)

Um plugin que transforma o Claude Code (ou o Gemini CLI) no seu tutor de idiomas pessoal em cerca de 5 minutos. Não é preciso saber programar.

O tutor:
- segue um plano de curso para o seu nível;
- dá **as mesmas aulas de 8 secções da app WeaveWords** (descoberta, colocações, formação de palavras, detetive de erros, oralidade…);
- corrige cada resposta;
- lembra-se dos seus erros;
- mantém a sua conta **WeaveWords** sincronizada. As palavras novas vão para o seu dicionário, os quizzes e as aulas no chat atualizam o seu calendário de repetição espaçada, e o XP e a sua sequência aparecem na app (web, iPhone, Android).

Funciona com inglês, alemão, espanhol, francês, italiano, português, neerlandês, polaco, russo e ucraniano.

## Início rápido: Claude Code

1. Instale o [Claude Code](https://claude.com/claude-code).
2. Crie uma pasta para os seus estudos e abra o Claude nela:
   ```bash
   mkdir my-language && cd my-language
   claude
   ```
3. Instale o plugin:
   ```
   /plugin install weavewords --marketplace dim2e3/weavewords-skill
   ```
   Em versões antigas do Claude Code: `/plugin marketplace add dim2e3/weavewords-skill` e depois `/plugin install weavewords@weavewords`.
4. Ligue a sua conta: execute `/mcp`, escolha **weavewords** e depois **Authenticate**. Abre-se a página do WeaveWords: inicie sessão (ou crie uma conta) e carregue em **Allow**.
5. Execute `/weavewords:setup`, depois `/weavewords:plan-lessons` e depois `/weavewords:lesson`.

O seu perfil, plano, aulas e progresso ficam guardados nessa pasta.

## Início rápido: Gemini CLI

```bash
gemini extensions install https://github.com/dim2e3/weavewords-skill
```

Abra o `gemini` na sua pasta de estudo, execute `/mcp auth weavewords` para iniciar sessão e peça: "configura o meu tutor de idiomas".

## Grátis e Pro

As aulas e os exercícios funcionam sem conta. Com uma conta WeaveWords gratuita, o tutor também pode perguntar-lhe as palavras para rever e **registar 10 revisões e guardar 5 palavras por dia**. Com o Pro não há limite diário, e as aulas ficam guardadas na sua conta para terminar ou repetir mais tarde.

## Skills

No Claude Code são `/weavewords:<nome>`, por exemplo `/weavewords:lesson 3`.

| Skill | O que faz |
|---|---|
| `setup` | Idioma, nível, objetivo; verifica a ligação |
| `plan-lessons` | Plano de curso para o seu nível |
| `lesson [n\|tema] [minutos]` | Aula completa de 8 secções com as suas palavras para rever |
| `save-words` | Guarda palavras no seu dicionário WeaveWords |
| `review` | As revisões de hoje, no chat |
| `quiz` | Escolha múltipla com as suas palavras para rever |
| `discover`, `collocations`, `word-forms`, `error-detective` | Exercícios curtos (cada um é uma secção da aula) |
| `speak [tema]` | Prática oral orientada (texto ou voz) |
| `story [tema]` | Leitura ao seu nível, feita com as suas palavras |
| `write` | Escrita com correções |
| `mine-words` | Encontra palavras úteis em qualquer texto |
| `replay-lesson` | Repete uma aula guardada na sua conta |
| `daily` | Rotina diária de 10–15 minutos |
| `progress` | O seu progresso e o próximo passo |

Pedidos normais também funcionam: *"vamos estudar"*, *"faz-me perguntas"*, *"repete a aula 3"*.

## Outras apps de IA

O servidor MCP do WeaveWords é `https://api.weavewords.org/mcp` (início de sessão com OAuth). As ferramentas funcionam em qualquer app que suporte servidores MCP remotos:

- **Claude.ai / Claude Desktop:** Definições → Conectores → *Adicionar conector personalizado* e cole o URL.
- **ChatGPT:** Definições → Apps e conectores → Avançado → *Modo de programador* e crie um conector com o URL (conforme o plano).
- **Codex:** `codex mcp add weavewords --url https://api.weavewords.org/mcp` e depois `codex mcp login weavewords`.
- **Cursor / VS Code:** adicione um servidor MCP HTTP chamado `weavewords` com o URL.

Em apps sem plugins, cole `method/tutor-rules.md` (e o `skills/<nome>/SKILL.md` que quiser) nas instruções do projeto.

## Trabalhar no plugin

```bash
git clone https://github.com/dim2e3/weavewords-skill.git
claude --plugin-dir ./weavewords-skill     # Claude Code, a partir da sua pasta de estudo
gemini extensions link ./weavewords-skill  # Gemini CLI
claude plugin validate ./weavewords-skill```

## Privacidade

- O seu perfil, plano, aulas e `progress.md` ficam na sua pasta de estudo, no seu computador.
- A ligação só recebe as permissões que aprovar. Pode desligá-la a qualquer momento em WeaveWords → Definições → **Apps de IA**.

## Licença

MIT, ver [LICENSE](LICENSE).
