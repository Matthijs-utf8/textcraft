---
name: voice
description: Use when someone wants Claude to write like them - build or change a voice profile from their own texts ("learn my writing style", "maak een stemprofiel", "this does not sound like me") - or wants a correction kept for next time ("remember that I never write it like this", "onthoud deze correctie voor mijn stijl"). Not for writing or improving one text (write, edit), nor for the tone of an AI agent.
---

# Voice

Help the user write down how they sound, so that `write` and `edit` can follow it. The user chooses every line of the profile.

## Build a profile

1. **Collect.** Ask for three to six texts they wrote themselves and are happy with, from different channels. Texts written with AI teach AI's voice: ask, and give those less weight. Fewer texts will do; then say which channels are guesses.
2. **Find the traits.** Look at how they open and close, where the question or opinion stands, sentence length, how sure they sound, what they joke about and what they leave out. Give at most seven traits, each with a short quote as proof. A trait without a quote is a guess: leave it out.
3. **Let them choose.** Show the traits and ask which are right, wrong or only true for one channel. When they find it hard to say, write one short text in two clearly different versions and ask which is closer, and why.
4. **Write the profile** with `references/profile-template.md`. Say what to do, not only what to avoid: a list of forbidden words puts those words in mind. Keep examples whole, because they steer better than descriptions.
5. **Remove what is private.** Replace names, clients, figures and contact details in the examples with [placeholders], and tell the user what you replaced.
6. **Test it.** Write one text with the profile and ask what is off. That correction is the first pair in the profile.

## Learn from a correction

Use this when the user changed your draft or asks to keep a correction.

1. Compare your draft with their version. Ignore changed facts; look for a choice they would make again. Picking one of several versions is not such a choice: it says what fitted this time, so propose no rule for it.
2. Propose **at most one** rule, the one that would have saved the most work. Say what you saw and what you derive from it:

   > You moved the question to the first line. Rule: "Open a mail with the question." Always, only for mails, or not?

3. The user chooses: always, only for this channel, or not. No answer means not. Do not ask again about a rule they turned down.
4. After a yes, prefer a correction pair over a bare rule: the situation, the draft, their version and the reason, a few lines each. Without the situation (which reader, what the text had to do), a choice that fitted once turns into a habit that does not. When the profile already says something about it, replace that line instead of adding one.

Nothing noticeable changed: propose nothing.

## Save it

Never change a profile silently. Show the exact lines and where they go.

- **You can write to the source of the profile:** show the change, and save it after the user's yes.
- **You cannot** (an installed skill is a copy, and a change to it is lost): give the lines ready to paste, and name the file and heading they belong under.
- **A new profile:** deliver a folder with the profile as `SKILL.md`, and say how to add it as a skill. Keep it private: it holds the user's own texts.
