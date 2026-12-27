---
name: setup
description: Create or update the learner profile (profile.md) and check the WeaveWords connection. Use on first run, when the learner wants to change language/level/goal, or when profile.md is missing.
argument-hint: "[language] [level]"
---

# setup

Follow `${CLAUDE_PLUGIN_ROOT}/method/tutor-rules.md` (read it first if you haven't this session).

1. **Read the current `profile.md`** in the working folder if it exists.
2. **Check WeaveWords.** Call `get_profile`.
   - It works: note `pro` and `freeAllowance`, and prefill the profile from the learner's WeaveWords onboarding:
     - `learningLanguage` → **Target language**; `nativeLanguage` → **Native language** and **Explanation language**;
     - `targetLevel` (a1–c2, upper-case it) → **Level**;
     - `learningGoal` → **Goal** and **Interests**: `travel` → goal "travel", interests "travel, culture"; `career` → "work and career", interests "work, career"; `family` → "family and heritage", interests "family, heritage"; `hobby` → "hobbies", interests "hobbies"; `exam` → "exam preparation", interests "exams, study"; `other` or empty → nothing, ask.
   - The tool is missing or says "authentication required": explain how to connect (see "Working with WeaveWords" in the rules). Continue without it if they want; lessons still work locally.
3. **Show what was prefilled** in one message ("From your WeaveWords onboarding: English, native Russian, C1, goal travel") and ask only whether to change it. Then **ask, one question per message**, about whatever is still missing or the learner wants to change (skip anything already known or given as arguments). Interests are always worth one question: the onboarding goal is only a starting guess, so offer the prefilled interests and ask for 1–2 more:
   - target language. It must be one of the `supportedLanguages` from `get_profile` (en, de, es, fr, it, pt, nl, pl, ru, uk);
   - native language, and the language for explanations (default: native);
   - level (A1–C2). If they're unsure, offer a quick 10-question placement check: mix vocabulary, grammar and a short reading, start at A2, and move up or down after every two answers;
   - goal (travel, work, exams, conversation…) and 2–3 interests;
   - preferred lesson length: 10, 15, 30, 45 or 60 minutes (default 15).
4. **Write `profile.md`** in the format of `${CLAUDE_PLUGIN_ROOT}/templates/profile.md`, including `Save words to WeaveWords: yes/no` (default yes when connected). For a free account, mention once that it can save a few words and record a few reviews a day (`freeAllowance`). If files can't be written, show the profile in chat and keep it for the session.
5. Create `progress.md` with a `# Progress` heading if it doesn't exist.
6. **Summarise in 3 lines** and suggest the next step: a course plan if `lessons/<lang>/plan.md` doesn't exist (plan-lessons), otherwise the next lesson.
