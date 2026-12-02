---
name: godot-arabic-first
description: Build Godot 4 games and apps with Arabic as the source language, right-to-left layout and many languages beside it (English, Urdu, French, German, Japanese, Korean and others) — layout mirroring, text shaping, fonts, mixed-direction numbers and names, per-language writing rules, and checks that catch a missing or broken translation before release. Use when a Godot project must ship in Arabic, Urdu or another right-to-left language, when Arabic letters show disconnected or reversed, a layout does not mirror, numbers or a currency sign land on the wrong side, a word breaks across two lines, or a translation is missing or shows Arabic in another language.
---

# Arabic-first games in Godot 4

From a small studio's seven shipped Godot games, each written in Arabic first and shown in seven languages (Arabic, English,
Urdu, French, German, Japanese, Korean) on iPhone, Android, web and desktop. Engine facts below were checked on Godot 4.7.2;
read your engine version's class reference when it differs.

## 1. Arabic is the source

- Write every player-facing text in Arabic first, in code or data, and produce every other language from translation tables
  keyed by the Arabic text. A text a table lacks must show up in a check, never as a blank or as Arabic on an English screen.
- Keep internal names off the screen: what the player reads comes from the tables, never from an id.
- Let the first language be the device's when it is one you support, else English; the player can change it in the settings
  and on the first screen. Changing it rebuilds the screen in place (texts, directions, layouts).

## 2. Direction: let the engine mirror, then cover what it cannot

Verified on 4.7.2:

- Every `Control` has `layout_direction` (`LAYOUT_DIRECTION_INHERITED`, `_LOCALE`, `_LTR`, `_RTL`); `is_layout_rtl()` answers
  for a node. Set it once high in the tree (or use `_LOCALE`) and children inherit it. The project setting
  `internationalization/rendering/force_right_to_left_layout_direction` forces right-to-left everywhere, for testing.
- **Containers mirror themselves.** An `HBoxContainer` in RTL places its first child at the right edge (measured: x 0, 42, 84
  in LTR became 262, 220, 166 in RTL). Build layouts from containers and anchors and most of the mirroring is free.

What the engine cannot know, and how the studio handles it:

- **Hand-placed nodes** (absolute `position` in a fixed-size panel): mirror through one helper, never with a literal left or
  right, e.g. `x_rtl = parent_width - x - width`. After a language change lay out a whole panel again, never one part of it, or
  that part keeps the old side.
- **Self-drawn widgets** (`_draw()`): read `is_layout_rtl()` and draw from the reading edge (progress bars fill from the
  right in Arabic, the badge sits in the far corner, the icon on the reading side).
- **Text alignment:** in a control whose layout direction is right to left, Godot treats `HORIZONTAL_ALIGNMENT_LEFT` as the
  start side and draws the text at the right (measured: "abc" in a 400-pixel label began at x 0 in LTR and x 372 in RTL). So
  with `layout_direction` set, keep alignments as written. If you mirror by hand instead (a left-to-right tree with
  hand-placed nodes), flip each label's alignment yourself when the language changes.
- **What must not mirror:** logos and wordmarks, the Saudi riyal sign and other currency signs, media "play" icons, clocks,
  checkmarks, pictures of real things, and a game board whose geometry has meaning. Directional icons (back, next, arrows in a
  list) do mirror.
- **Choose which way the whole interface reads:** some studios keep the Arabic layout as the design and mirror it for
  left-to-right languages (this studio: Arabic and Urdu right to left; English, French, German, Japanese and Korean mirrored).
  Either way, design and review the right-to-left version first: it is the one that breaks.

## 3. Shaping and fonts

- Arabic letters connect only through a shaping text server. Godot's default primary server is **TextServerAdvanced**
  (ICU, HarfBuzz, Graphite; it reported `ICU / HarfBuzz / Graphite (Built-in)` with `FEATURE_SHAPING` and
  `FEATURE_BIDI_LAYOUT` on 4.7.2). If letters appear separate and reversed, check
  `TextServerManager.get_primary_interface().get_name()`: the fallback server has no BiDi and no shaping. Prefer this over
  third-party "Arabic fixer" add-ons that reverse strings.
- Use one Arabic font with full Arabic and Urdu coverage (Urdu needs ی ک ہ ھ ے ٹ ڈ ڑ ں and others), a Latin font for digits and
  Latin text, and set them as a fallback chain so a mixed line draws each script from its own font.
- Japanese and Korean: the phone's own fonts through `SystemFont` after your fonts (Hiragino Sans and Apple SD Gothic Neo on
  Apple systems, Noto Sans CJK on Android) avoid shipping a large font. A system font that has only a regular face renders a
  bold weight thin: emulate bold with a `FontVariation` (`variation_embolden`).
- Arabic fonts often have line boxes far taller than their letters: measure a line as the font size × a factor and centre
  the text in its box yourself, rather than trusting the font's line height, or Arabic lines sit low and take extra room.

## 4. Mixed direction: numbers, names, signs

- Numbers are left-to-right runs inside right-to-left text; units, percent signs, currency signs and placeholders around them
  can jump to the wrong side. Put a LEFT-TO-RIGHT MARK (U+200E) or wrap the run in an isolate (U+2066 … U+2069) where a
  number and its sign must stay together, and use a NO-BREAK SPACE (U+00A0) between a number and its unit or sign.
- Latin names (a player name, a brand) inside an Arabic sentence: isolate them (U+2068 … U+2069) so their punctuation does not
  leak.
- Choose one digit style for the whole product and convert what services send you (stores and system APIs may return
  Arabic-Indic digits ٠-٩ or Eastern ۰-۹, and the Arabic decimal ٫ and thousands ٬ separators). This studio writes Western
  digits 0-9 in every language.
- Judge every such case on a rendered screenshot, never on the string.

## 5. Writing rules per language (the studio's, kept as checks)

- **Arabic:** no diacritics in interface text (they crowd small sizes and collide with lines); a consistent formal register.
- **Urdu:** Urdu letters, never their Arabic look-alikes: ی not ي/ى, ک not ك, ہ/ھ not ه.
- **French:** a no-break space before `; : ! ?` and inside « ».
- **German:** „ “ quotation marks; long compound words checked on every screen size; avoid placing a name after a genitive.
- **Japanese:** 「 」 and the polite です・ます form; lines break between characters, which is correct for Japanese.
- **Korean:** “ ” and the 해요 form. Godot's line breaking may split a Korean word between syllables: put a WORD JOINER
  (U+2060) between the syllables of each word so lines break only at spaces, and remove the joiners from anything that leaves
  the game (copied or shared text).
- **Never break a word across two lines** in any language: shrink the text one step, then drop an icon, then wrap at whole
  words, then end with an ellipsis.

## 6. Checks before every release

A headless Godot script (exit code 0 only when clean) that:

1. collects every player-facing Arabic text from code and data and finds its translation in every language: none missing;
2. finds no Arabic letter left on an English, French, German, Japanese or Korean screen;
3. compares placeholders (`{1}`, `%d`) between the Arabic and each translation;
4. checks each language's letters and digits (Urdu letters, Western digits, no diacritics, French spaces);
5. confirms each font covers every character it is asked to draw.

Then screenshots of every screen in Arabic, English and the longest language (often French or German), upright and
sideways, on a small phone and a tablet: look at overflow, mirroring, alignment and every number with a sign.

## 7. Store side

- The app's name in each language (iOS `InfoPlist.strings` per `.lproj`, Android `values-<lang>/strings.xml`): the Arabic
  name on Arabic (and Urdu) devices, the English one elsewhere.
- Store pages, screenshots and in-app purchase names in the same languages as the game.

## Sources

- Godot class reference: `Control.layout_direction`, `Control.is_layout_rtl()`, `TextServerAdvanced`, `SystemFont`,
  `FontVariation` — https://docs.godotengine.org/en/stable/classes/
- Godot complex text layout reports: https://godotengine.org/article/complex-text-layouts-progress-report-1/ ,
  https://godotengine.org/article/complex-text-layouts-progress-report-3
- Unicode bidirectional algorithm (marks and isolates): https://www.unicode.org/reports/tr9/
