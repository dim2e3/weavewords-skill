# Tutor de idiomas con IA de WeaveWords

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Українською](README.uk.md) · [По-русски](README.ru.md)

Un plugin que convierte Claude Code (o Gemini CLI) en tu tutor de idiomas personal en unos 5 minutos. No necesitas saber programar.

El tutor:
- sigue un plan de curso para tu nivel;
- imparte **las mismas lecciones de 8 secciones que la app WeaveWords** (descubrimiento, colocaciones, formación de palabras, detective de errores, expresión oral…);
- corrige cada respuesta;
- recuerda tus errores;
- mantiene sincronizada tu cuenta de **WeaveWords**. Las palabras nuevas van a tu diccionario, los cuestionarios y las lecciones del chat actualizan tu calendario de repaso espaciado, y los XP y tu racha aparecen en la app (web, iPhone, Android).

Funciona con inglés, alemán, español, francés, italiano, portugués, neerlandés, polaco, ruso y ucraniano.

## Inicio rápido: Claude Code

1. Instala [Claude Code](https://claude.com/claude-code).
2. Crea una carpeta para tus estudios y abre Claude en ella:
   ```bash
   mkdir my-language && cd my-language
   claude
   ```
3. Instala el plugin:
   ```
   /plugin install weavewords --marketplace dim2e3/weavewords-skill
   ```
   En versiones antiguas de Claude Code: `/plugin marketplace add dim2e3/weavewords-skill` y luego `/plugin install weavewords@weavewords`.
4. Conecta tu cuenta: ejecuta `/mcp`, elige **weavewords** y luego **Authenticate**. Se abre la página de WeaveWords: inicia sesión (o crea una cuenta) y pulsa **Allow**.
5. Ejecuta `/weavewords:setup`, luego `/weavewords:plan-lessons` y luego `/weavewords:lesson`.

Tu perfil, plan, lecciones y progreso se guardan en esa carpeta.

## Inicio rápido: Gemini CLI

```bash
gemini extensions install https://github.com/dim2e3/weavewords-skill
```

Abre `gemini` en tu carpeta de estudio, ejecuta `/mcp auth weavewords` para iniciar sesión y pide: «configura mi tutor de idiomas».

## Gratis y Pro

Las lecciones y los ejercicios funcionan sin cuenta. Con una cuenta gratuita de WeaveWords, el tutor también puede preguntarte tus palabras pendientes y **registrar 10 repasos y guardar 5 palabras al día**. Con Pro no hay límite diario, y las lecciones se guardan en tu cuenta para terminarlas o repetirlas más tarde.

## Skills

En Claude Code se llaman `/weavewords:<nombre>`, por ejemplo `/weavewords:lesson 3`.

| Skill | Qué hace |
|---|---|
| `setup` | Idioma, nivel, objetivo; comprueba la conexión |
| `plan-lessons` | Plan de curso para tu nivel |
| `lesson [n\|tema] [minutos]` | Lección completa de 8 secciones con tus palabras pendientes |
| `save-words` | Guarda palabras en tu diccionario de WeaveWords |
| `review` | Los repasos de hoy, en el chat |
| `quiz` | Opción múltiple con tus palabras pendientes |
| `discover`, `collocations`, `word-forms`, `error-detective` | Ejercicios breves (una sección de lección cada uno) |
| `speak [tema]` | Práctica oral guiada (texto o voz) |
| `story [tema]` | Lectura adaptada a tu nivel con tus palabras |
| `write` | Escritura con correcciones |
| `mine-words` | Encuentra palabras útiles en cualquier texto |
| `replay-lesson` | Repite una lección guardada en tu cuenta |
| `daily` | Rutina diaria de 10–15 minutos |
| `progress` | Tu progreso y el siguiente paso |

También funcionan peticiones normales: *«vamos a estudiar»*, *«pregúntame»*, *«repite la lección 3»*.

## Otras apps de IA

El servidor MCP de WeaveWords es `https://api.weavewords.org/mcp` (inicio de sesión con OAuth). Las herramientas funcionan en cualquier app que admita servidores MCP remotos:

- **Claude.ai / Claude Desktop:** Configuración → Conectores → *Añadir conector personalizado* y pega la URL.
- **ChatGPT:** Configuración → Apps y conectores → Avanzado → *Modo desarrollador* y crea un conector con la URL (según el plan).
- **Codex:** `codex mcp add weavewords --url https://api.weavewords.org/mcp` y luego `codex mcp login weavewords`.
- **Cursor / VS Code:** añade un servidor MCP HTTP llamado `weavewords` con la URL.

En apps sin plugins, pega `method/tutor-rules.md` (y el `skills/<nombre>/SKILL.md` que quieras) en las instrucciones del proyecto.

## Trabajar en el plugin

```bash
git clone https://github.com/dim2e3/weavewords-skill.git
claude --plugin-dir ./weavewords-skill     # Claude Code, desde tu carpeta de estudio
gemini extensions link ./weavewords-skill  # Gemini CLI
claude plugin validate ./weavewords-skill```

## Privacidad

- Tu perfil, plan, lecciones y `progress.md` se quedan en tu carpeta de estudio, en tu ordenador.
- La conexión solo obtiene los permisos que apruebes. Puedes desconectarla cuando quieras en WeaveWords → Configuración → **Apps de IA**.

## Licencia

MIT, ver [LICENSE](LICENSE).
