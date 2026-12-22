---
name: edit
description: Use when a text for people already exists and someone wants it better, shorter, longer, clearer, warmer, sharper, translated or rewritten, or asks what is wrong with it ("make this shorter", "herschrijf dit", "maak dit korter", "why does this not work?"). Finds the level where it goes wrong and changes only what is needed. Not for a new text (write), nor for prompts, agent instructions, code or code comments.
---

# Edit

Make an existing text do its job with the smallest change that works. It stays the user's text.

## 1. Find the voice

A voice profile is a skill whose description contains "textcraft voice profile". If one is in the list of available skills and not yet loaded in this conversation, load it now, before you edit.

No profile: the text itself shows the voice. Keep it.

The profile decides tone, wording, length, channel habits and final checks. This skill decides where to intervene. What the user asks in this conversation wins over both.

## 2. Start from the right version

The user's latest version is the base, not your earlier draft, also when they changed it elsewhere. Keep its layout, greeting and sign-off, and its choices of form: an open question, a plain heading or a slow start can be on purpose. Leave its rough edges too: a loose or long sentence that reads well is how they write, and smoothing it makes the text sound generated.

## 3. Find the level

**A precise request** ("shorter", "remove the dashes", "translate"): do that and nothing else. If something else stands out, name it in one line and leave it.

**An open request** ("make this better", "this does not work"): find the highest level that fails, and start there.

| Level | It fails when |
|---|---|
| Focus | you cannot say what the text must do now (align, get a decision, inform, persuade) or what the reader must remember |
| Structure | the order does not fit that job, steps are missing, or paragraphs could swap places without harm |
| Paragraph | it makes two points, or none |
| Sentence | nobody acts, or you have to read it twice |
| Word | it is vague, worn out or not the reader's word |

Do not polish below a level that still fails: those sentences may have to go. When focus or structure fails, read `../../references/focus.md` or `../../references/structure.md`. When the lower levels fail, read `../../references/human-language.md`.

**Emptiness test:** could a sentence stand unchanged in the text of any other organisation? When most of the text fails this, say so plainly and do not rewrite it into smoother emptiness. Name the facts, examples or choice that are missing, ask for them, and show with placeholders what the text could become.

**In a longer text, check it against itself:** the same figure, period, name or term must agree everywhere, and a heading must say what its figures say. Report each clash with both places; do not choose which is right.

## 4. Change what is needed

| The user says | Do this |
|---|---|
| shorter | drop a point or an explanation the reader can miss; do not squeeze the sentences |
| longer | add a reason, example or limit from the user's material; no filler |
| stronger | replace a formula with the user's own claim or proof; fewer reservations |
| sharper | put the position earlier, and name the limit, demand or choice |
| warmer | give the reader and the relation more room; same content |
| more formal | change the register; same content |
| translate | same form and content, in the natural register of the target language |

When a text "sounds like AI", look for what is too tidy: conclusions the reader can draw alone, a neat line closing each paragraph, thoughts cut into short finished sentences. Ask for the user's own words rather than faking a casual tone.

Add no facts, opinions or promises that are not in the user's material. A causal link between two facts ("because", "so") is a fact too: the user makes it, not you.

## 5. Deliver

- Run the final checks the profile names, last, on the finished text. A fault the user wrote and did not ask about stays; name it in one line.
- **Precise request:** only the text, plus one line if something else stood out.
- **Open request:** first one to three sentences on what went wrong and at which level, then the text, then what you left out or could not know.

When the user comes back with their own version, that version is the new base. If it shows a preference that will return, offer one rule, as the `voice` skill describes.
