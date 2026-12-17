# CLI Skills (`cli`)

Teach Claude a command-line tool once, and keep that knowledge as a skill that warns you when the tool changes.
Use it for a tool that Claude does not know well, or that changes often.

## Install

```
/plugin marketplace add denniscalazans/denniscalazans-plugins
/plugin install cli@denniscalazans-plugins
```

## Skills

| Command | What it does | Try it |
|---|---|---|
| `/cli:learn-a-cli` | Researches a tool and saves its commands, flags, exit codes and examples. It only reads | `/cli:learn-a-cli` ffmpeg |
| `/cli:cli-as-skill` | Turns that research into a skill for the tool | `/cli:cli-as-skill` ./ffmpeg-bundle |

Claude also chooses these skills on its own when your request fits.

## What you need

The tool that you want to teach, installed on your machine.

## Good to know

Each generated skill has a script that compares the installed version with the researched version.
A new major version blocks commands that change something, until you research the tool again.

## License

[MIT](https://github.com/denniscalazans/denniscalazans-plugins/blob/main/LICENSE)
