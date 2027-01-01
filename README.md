# KADRIX Retention Shorts

**An installable Codex skill for visual storytelling and evidence-led short-form content.**

One impossible-looking effect, one satisfying explanation. Designed for YouTube Shorts, visual illusions, cinematic tricks, and concise animated explainers.

## What it helps with

- Topic selection and fact-checking
- Hooks in the first two seconds; 20–30-second script experiments
- Shot planning, expressive characters, 2D/3D scenery and motivated dynamic edits
- Narration, captions and original or authorized sound design
- Final video QA and matched-age retention tests

This is a self-contained instruction skill, not a video-generation engine. It works alongside the creator's existing video tools. No API key, third-party assets or private analytics are bundled. Results depend on the creator's content and tools; views are not guaranteed.

## Install in Codex

Clone this repository into an available skills directory. If a skill with the same name already exists, preserve it and review differences before replacing it.

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force "$HOME\.codex\skills" | Out-Null
git clone https://github.com/ilgizsyrtbaev7-source/kadrix-retention-shorts.git "$HOME\.codex\skills\kadrix-retention-shorts"
```

**macOS / Linux:**
```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/ilgizsyrtbaev7-source/kadrix-retention-shorts.git "${CODEX_HOME:-$HOME/.codex}/skills/kadrix-retention-shorts"
```

If you use a custom Codex home, install into its `skills` directory instead. Start a new conversation and invoke `$kadrix-retention-shorts`.

Example:
> Use $kadrix-retention-shorts to plan a 25-second vertical explainer about a cinema illusion. Create a shot list, expressive animation plan, caption timing and sound cues. Do not generate paid audio without approval.

## Русский

Навык для создания динамичных Shorts: необычный эффект в первые две секунды, короткая интрига, наглядное раскрытие секрета и сильный финал. Сохраняет авторский стиль, помогает продумать 2D/3D-сцены, мимику, камеру, саунд-дизайн, субтитры и технический контроль. Включает метод сравнения аналитики через одинаковые интервалы после публикации.

Установите навыки командами выше, откройте новый чат Codex и напишите:

> Используй $kadrix-retention-shorts. Подготовь сценарий и раскадровку 25-секундного ролика о кинотрюке, сохрани моих персонажей. Платные генерации только после согласования.

## Files

- [SKILL.md](SKILL.md) — core workflow
- [Production playbook](references/production.md) — timed scenes and rendering checks
- [Analytics guide](references/analytics.md) — experiment template and performance interpretation

Public edition: personal channel metrics, private project files and character assets are deliberately excluded.
