# Tuteur de langues IA WeaveWords

[English](README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Українською](README.uk.md) · [По-русски](README.ru.md)

Un plugin qui transforme Claude Code (ou Gemini CLI) en tuteur de langues personnel en 5 minutes environ. Pas besoin de savoir coder.

Le tuteur :
- suit un plan de cours adapté à ton niveau ;
- donne **les mêmes leçons en 8 parties que l'app WeaveWords** (découverte, collocations, formation des mots, détective d'erreurs, expression orale…) ;
- corrige chaque réponse ;
- retient tes erreurs ;
- garde ton compte **WeaveWords** synchronisé. Les nouveaux mots vont dans ton dictionnaire, les quiz et les leçons du chat mettent à jour ton planning de répétition espacée, et les XP et ta série apparaissent dans l'app (web, iPhone, Android).

Pour l'anglais, l'allemand, l'espagnol, le français, l'italien, le portugais, le néerlandais, le polonais, le russe et l'ukrainien.

## Démarrage rapide : Claude Code

1. Installe [Claude Code](https://claude.com/claude-code).
2. Crée un dossier pour tes études et lance Claude dedans :
   ```bash
   mkdir my-language && cd my-language
   claude
   ```
3. Installe le plugin :
   ```
   /plugin install weavewords --marketplace dim2e3/weavewords-skill
   ```
   Sur les anciennes versions de Claude Code : `/plugin marketplace add dim2e3/weavewords-skill`, puis `/plugin install weavewords@weavewords`.
4. Connecte ton compte : lance `/mcp`, choisis **weavewords**, puis **Authenticate**. La page WeaveWords s'ouvre : connecte-toi (ou crée un compte) et clique sur **Allow**.
5. Lance `/weavewords:setup`, puis `/weavewords:plan-lessons`, puis `/weavewords:lesson`.

Ton profil, ton plan, tes leçons et ta progression sont enregistrés dans ce dossier.

## Démarrage rapide : Gemini CLI

```bash
gemini extensions install https://github.com/dim2e3/weavewords-skill
```

Lance `gemini` dans ton dossier d'études, connecte-toi avec `/mcp auth weavewords`, puis demande : « configure mon tuteur de langues ».

## Gratuit et Pro

Les leçons et les exercices fonctionnent sans compte. Avec un compte WeaveWords gratuit, le tuteur peut aussi t'interroger sur tes mots à réviser et **enregistrer 10 révisions et 5 mots par jour**. Avec Pro, il n'y a pas de limite quotidienne, et les leçons sont enregistrées dans ton compte pour les finir ou les refaire plus tard.

## Skills

Dans Claude Code, ce sont des `/weavewords:<nom>`, par exemple `/weavewords:lesson 3`.

| Skill | Ce qu'il fait |
|---|---|
| `setup` | Langue, niveau, objectif ; vérifie la connexion |
| `plan-lessons` | Plan de cours pour ton niveau |
| `lesson [n\|sujet] [minutes]` | Leçon complète en 8 parties autour de tes mots à réviser |
| `save-words` | Enregistre des mots dans ton dictionnaire WeaveWords |
| `review` | Les révisions du jour, dans le chat |
| `quiz` | QCM sur tes mots à réviser |
| `discover`, `collocations`, `word-forms`, `error-detective` | Exercices courts (une partie de leçon chacun) |
| `speak [sujet]` | Expression orale guidée (texte ou voix) |
| `story [sujet]` | Lecture à ton niveau, construite avec tes mots |
| `write` | Écriture avec corrections |
| `mine-words` | Trouve les mots utiles dans n'importe quel texte |
| `replay-lesson` | Refait une leçon enregistrée dans ton compte |
| `daily` | Routine quotidienne de 10 à 15 minutes |
| `progress` | Ta progression et la prochaine étape |

Les demandes simples marchent aussi : *« on étudie »*, *« interroge-moi »*, *« refais la leçon 3 »*.

## Autres apps d'IA

Le serveur MCP WeaveWords est `https://api.weavewords.org/mcp` (connexion OAuth). Les outils marchent dans toute app qui prend en charge les serveurs MCP distants :

- **Claude.ai / Claude Desktop :** Paramètres → Connecteurs → *Ajouter un connecteur personnalisé*, puis colle l'URL.
- **ChatGPT :** Paramètres → Apps et connecteurs → Avancé → *Mode développeur*, puis crée un connecteur avec l'URL (selon l'abonnement).
- **Codex :** `codex mcp add weavewords --url https://api.weavewords.org/mcp`, puis `codex mcp login weavewords`.
- **Cursor / VS Code :** ajoute un serveur MCP HTTP nommé `weavewords` avec l'URL.

Dans les apps sans plugins, colle `method/tutor-rules.md` (et le `skills/<nom>/SKILL.md` voulu) dans les instructions du projet.

## Travailler sur le plugin

```bash
git clone https://github.com/dim2e3/weavewords-skill.git
claude --plugin-dir ./weavewords-skill     # Claude Code, depuis ton dossier d'études
gemini extensions link ./weavewords-skill  # Gemini CLI
claude plugin validate ./weavewords-skill```

## Confidentialité

- Ton profil, ton plan, tes leçons et `progress.md` restent dans ton dossier d'études, sur ton ordinateur.
- La connexion n'obtient que les autorisations que tu acceptes. Tu peux la déconnecter à tout moment dans WeaveWords → Paramètres → **Apps d'IA**.

## Licence

MIT, voir [LICENSE](LICENSE).
