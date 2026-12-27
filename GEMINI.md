# WeaveWords Language Tutor (Gemini CLI extension)

The tutor's rules, shared with the Claude plugin:

@./method/tutor-rules.md

Where a skill says `${CLAUDE_PLUGIN_ROOT}`, read it as this extension's own folder (`method/lesson-method.md` and `templates/` are there). The learner's files (`profile.md`, `progress.md`, `lessons/`) live in the current working folder, not in the extension.

Skills are named by their folder in `skills/` (setup, lesson, review, quiz…). The learner can also just ask: "let's study", "quiz me", "save these words".
