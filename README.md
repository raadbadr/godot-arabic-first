# godot-arabic-first

An agent skill (Claude Code, Codex and other skill hosts) for Godot 4 games and apps written in **Arabic first**, shown right
to left, with other languages beside it (English, Urdu, French, German, Japanese, Korean…): layout mirroring with
`layout_direction`, what the engine cannot mirror and how to cover it, Arabic shaping and fonts, numbers and signs inside
right-to-left text, per-language writing rules, and checks that catch a missing or broken translation before release.

Engine behaviour in it was checked on Godot 4.7.2 (containers mirroring in RTL, alignment flipped in RTL, the advanced text
server shaping Arabic). Built from the practice of a small studio whose seven Godot games ship in seven languages.

## Install

```bash
npx skills add raadbadr/godot-arabic-first
```

Or copy `skills/godot-arabic-first/` into your agent's skills folder (for Claude Code: `~/.claude/skills/`).

## العربية أولا في جودت

مهارة لوكلاء الذكاء الاصطناعي لبناء ألعاب وتطبيقات جودت 4 والعربية لغتها الأصلية: عكس الواجهة بخاصية الاتجاه في جودت
وتكملة ما لا يعكسه المحرك، وتشكيل الحروف والخطوط، والأرقام والرموز داخل النص العربي، وقواعد الكتابة لكل لغة، وفحص الترجمة قبل
النشر. مبنية من تجربة سبع ألعاب منشورة بسبع لغات.

Also by the same author: [saudi-riyal-sign](https://github.com/raadbadr/saudi-riyal-sign). By Raad Badr. License: MIT.
