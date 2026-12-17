# Brain Round Trip (`dc`)

Turn messy input into a clear plan, and turn a clear plan into text that people understand on the first read.
Use it when you dictate, think out loud, plan, or write for a busy reader.

## Install

```
/plugin marketplace add denniscalazans/denniscalazans-plugins
/plugin install dc@denniscalazans-plugins
```

## Skills

| Command | What it does | Try it |
|---|---|---|
| `/dc:brief` | Turns a messy dictation or a brain dump into a structured brief | `/dc:brief` and paste the text |
| `/dc:grill` | Questions a plan until its gaps are visible | `/dc:grill` my plan for the new login |
| `/dc:distill` | Extracts every insight from notes or long content | `/dc:distill` these meeting notes |
| `/dc:clear-read` | Explains a topic, or rewrites a text, for a tired reader in a second language | `/dc:clear-read` how does DNS work? |
| `/dc:clear-listen` | Writes a script for the ear: narration, podcast or audio summary | `/dc:clear-listen` a two-minute summary of this guide |
| `/dc:plain-language` | Edits a short text with strict rules: very short sentences, facts, no decoration | `/dc:plain-language` this announcement |
| `/dc:writing` | Formats Markdown with one sentence per line | `/dc:writing` this README |

Claude also chooses these skills on its own when your request fits.

## Agents

| Agent | What it does |
|---|---|
| `strategic-thinking-partner` | Challenges the goal before the work starts. It never writes code |

## What you need

Nothing is required for the writing skills.
The lint scripts of `clear-read` and `clear-listen` need Python 3.

## Good to know

At the start of each session, a hook adds a short text with communication principles to the context.
The hook reads no file and sends nothing.

## License

[MIT](https://github.com/denniscalazans/denniscalazans-plugins/blob/main/LICENSE)
