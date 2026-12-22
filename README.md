# textcraft

A Claude plugin that helps you write and improve texts that sound human and have a clear focus and structure. You stay in charge: textcraft proposes, you choose.

## Skills

| Skill | Use it for | Example |
|---|---|---|
| `write` | a new text: focus first, then structure, then sentences | "Write a mail to Robin: can we move the workshop to 4 March?" |
| `edit` | an existing text: finds the level where it goes wrong and changes only what is needed | "This does not work yet, can you make it better?" |
| `voice` | a voice profile from your own texts, and one rule at a time from your corrections | "Learn my writing style from these four mails." |

Skills load by themselves when a task fits. Call one directly with `/textcraft:write`, `/textcraft:edit` or `/textcraft:voice`.

They work in any language, with extra rules for English and Dutch. They are not for prompts, agent instructions or code.

## Install

In Claude Code:

    /plugin install textcraft --marketplace Matthijs-utf8/textcraft

Then restart the session.

## How it works

1. **Focus before sentences.** Every text starts with a focus card: reader, what the text must do now (align, get a decision, inform or persuade), what they think now, what they should think or do after, the one message, what stays out. Claude fills it in and asks only when a wrong guess is expensive.
2. **Large to small.** Focus, structure, paragraphs, sentences, words.
3. **The emptiness test.** A sentence that could stand in any organisation's text becomes concrete or goes.
4. **Not tidier than you.** Generated text stands out because it is neater than its author. textcraft follows your own texts, loose ends included.
5. **Nothing invented.** No facts, figures, opinions or promises you did not give.
6. **You choose the angle.** When a text can start from more than one side, you get two versions that lie far apart.
7. **One rule at a time.** After your correction, Claude proposes at most one rule. You decide: always, only for this channel, or not.

## Your own voice

textcraft works without a profile. With one, it writes the way you do.

A profile is a separate skill with "textcraft voice profile" in its description. That is how `write` and `edit` find it. Ask `voice` to build one, and keep it private: it holds your own texts. The profile decides tone, wording, length and channel habits; textcraft decides focus and structure; what you ask in the conversation wins over both.

Make the profile point back to textcraft, as the template does. Without that pointer, Claude sometimes loads only one of the two.

## Privacy

textcraft collects nothing and runs no code. See `plugins/textcraft/PRIVACY.md`.

## Limits

- The plugin holds text only. It runs nothing and blocks nothing: these are instructions, which Claude can miss.
- For a very short message Claude sometimes writes without loading a skill. Call `/textcraft:write` when that matters.

## Licence

MIT, see `LICENSE`.
