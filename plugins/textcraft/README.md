# textcraft

Three skills for texts that people want to read. The plugin holds instructions only: no hooks, no scripts, no servers, and it asks for no keys.

| Skill | Use it for |
|---|---|
| `write` | a new text, from focus to finished sentences |
| `edit` | improving an existing text, changing only what is needed |
| `voice` | a voice profile from your own texts, and learning from your corrections |

Skills load by themselves when a task fits, or call one by name, for example `/textcraft:write`. Install: `/plugin install textcraft --marketplace Matthijs-utf8/textcraft`. No setup needed. See the [repository README](https://github.com/Matthijs-utf8/textcraft) for how a voice profile works.

MIT, see `LICENSE`.

## The voice profile

Optional. A profile is a separate skill that you make and keep, with texts you wrote yourself. `write` and `edit` look in your list of skills for one whose description contains "textcraft voice profile", and load it so the text sounds like you. They load no other skills, change nothing in the profile without asking, and work without one.

## Privacy

textcraft collects nothing and runs no code. See `PRIVACY.md`.
