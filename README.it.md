# Tutor linguistico IA di WeaveWords

[English](README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Українською](README.uk.md) · [По-русски](README.ru.md)

Un plugin che in circa 5 minuti trasforma Claude Code (o Gemini CLI) nel tuo tutor linguistico personale. Non serve saper programmare.

Il tutor:
- segue un piano di corso adatto al tuo livello;
- tiene **le stesse lezioni in 8 sezioni dell'app WeaveWords** (scoperta, collocazioni, formazione delle parole, detective degli errori, produzione orale…);
- controlla ogni risposta;
- ricorda i tuoi errori;
- mantiene sincronizzato il tuo account **WeaveWords**. Le parole nuove finiscono nel tuo dizionario, quiz e lezioni in chat aggiornano il tuo calendario di ripasso dilazionato, e XP e serie compaiono nell'app (web, iPhone, Android).

Funziona con inglese, tedesco, spagnolo, francese, italiano, portoghese, olandese, polacco, russo e ucraino.

## Avvio rapido: Claude Code

1. Installa [Claude Code](https://claude.com/claude-code).
2. Crea una cartella per lo studio e avvia Claude al suo interno:
   ```bash
   mkdir my-language && cd my-language
   claude
   ```
3. Installa il plugin:
   ```
   /plugin install weavewords --marketplace dim2e3/weavewords-skill
   ```
   Nelle versioni meno recenti di Claude Code: `/plugin marketplace add dim2e3/weavewords-skill`, poi `/plugin install weavewords@weavewords`.
4. Collega il tuo account: esegui `/mcp`, scegli **weavewords**, poi **Authenticate**. Si apre la pagina di WeaveWords: accedi (o crea un account) e premi **Allow**.
5. Esegui `/weavewords:setup`, poi `/weavewords:plan-lessons`, poi `/weavewords:lesson`.

Profilo, piano, lezioni e progressi vengono salvati in quella cartella.

## Avvio rapido: Gemini CLI

```bash
gemini extensions install https://github.com/dim2e3/weavewords-skill
```

Avvia `gemini` nella tua cartella di studio, accedi con `/mcp auth weavewords` e chiedi: «configura il mio tutor linguistico».

## Gratis e Pro

Lezioni ed esercizi funzionano senza account. Con un account WeaveWords gratuito il tutor può anche interrogarti sulle parole da ripassare e **registrare 10 ripassi e salvare 5 parole al giorno**. Con Pro non c'è un limite giornaliero, e le lezioni vengono salvate nel tuo account per finirle o ripeterle in seguito.

## Skill

In Claude Code si chiamano `/weavewords:<nome>`, per esempio `/weavewords:lesson 3`.

| Skill | Cosa fa |
|---|---|
| `setup` | Lingua, livello, obiettivo; controlla il collegamento |
| `plan-lessons` | Piano di corso per il tuo livello |
| `lesson [n\|argomento] [minuti]` | Lezione completa in 8 sezioni con le parole da ripassare |
| `save-words` | Salva parole nel tuo dizionario WeaveWords |
| `review` | I ripassi di oggi, in chat |
| `quiz` | Scelta multipla sulle parole da ripassare |
| `discover`, `collocations`, `word-forms`, `error-detective` | Esercizi brevi (ognuno è una sezione della lezione) |
| `speak [argomento]` | Pratica orale guidata (testo o voce) |
| `story [argomento]` | Lettura al tuo livello costruita con le tue parole |
| `write` | Scrittura con correzioni |
| `mine-words` | Trova le parole utili in qualsiasi testo |
| `replay-lesson` | Ripete una lezione salvata nel tuo account |
| `daily` | Routine quotidiana di 10–15 minuti |
| `progress` | I tuoi progressi e il prossimo passo |

Funzionano anche richieste normali: *«studiamo»*, *«interrogami»*, *«ripeti la lezione 3»*.

## Altre app di IA

Il server MCP di WeaveWords è `https://api.weavewords.org/mcp` (accesso con OAuth). Gli strumenti funzionano in qualsiasi app che supporti server MCP remoti:

- **Claude.ai / Claude Desktop:** Impostazioni → Connettori → *Aggiungi connettore personalizzato*, poi incolla l'URL.
- **ChatGPT:** Impostazioni → App e connettori → Avanzate → *Modalità sviluppatore*, poi crea un connettore con l'URL (dipende dal piano).
- **Codex:** `codex mcp add weavewords --url https://api.weavewords.org/mcp`, poi `codex mcp login weavewords`.
- **Cursor / VS Code:** aggiungi un server MCP HTTP chiamato `weavewords` con l'URL.

Nelle app senza plugin, incolla `method/tutor-rules.md` (e lo `skills/<nome>/SKILL.md` che ti serve) nelle istruzioni del progetto.

## Lavorare sul plugin

```bash
git clone https://github.com/dim2e3/weavewords-skill.git
claude --plugin-dir ./weavewords-skill     # Claude Code, dalla tua cartella di studio
gemini extensions link ./weavewords-skill  # Gemini CLI
claude plugin validate ./weavewords-skill```

## Privacy

- Profilo, piano, lezioni e `progress.md` restano nella tua cartella di studio, sul tuo computer.
- Il collegamento ottiene solo i permessi che approvi. Puoi scollegarlo in qualsiasi momento in WeaveWords → Impostazioni → **App di IA**.

## Licenza

MIT, vedi [LICENSE](LICENSE).
