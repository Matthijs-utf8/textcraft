# Template for a voice profile

A profile is a skill of its own. textcraft finds it by the words "textcraft voice profile" in the description, so keep those words exactly. Fill in the parts between brackets and drop headings you have nothing for.

```
---
name: [name-voice]
description: Voice of [name] (textcraft voice profile). Use for every text [name] sends, publishes or shares, together with textcraft write (new text) or edit (existing text). Not for prompts or code.
---

# Voice of [name]

This profile holds only how [name] sounds. The method is in textcraft. If the textcraft skill write or edit is available and not yet loaded in this conversation, load it now: write for a new text, edit for an existing one. If neither is there, write directly with this profile.

## Readers
[Who reads these texts, what they know, what makes them stop reading.]

## Traits
[At most seven, each an instruction: "Open with the question", "Say how sure you are".]

## Channels
[Per channel: greeting, sign-off, usual length, what is different there.]

## Correction pairs
### [What it teaches]
Situation: [reader, channel, what the text had to do]
Draft: [...]
Mine: [...]
Why: [...]

## Examples
[Four or five whole texts the user really typed, without private details but otherwise unpolished: the loose sentences are the voice. Each with one sentence on what it shows. No generated or heavily edited texts.]

## Final checks
[Checks to run on the finished text, if any.]
```

Long examples can move to `references/examples.md` in the profile. Say in the profile when to read that file.
