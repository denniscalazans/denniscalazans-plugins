# Browser (`browser`)

Inspect a web app, turn what you did into a Playwright flow that you can run again, and record it as a video.
Use it when you need to check an interface or show proof in a pull request.

## Install

```
/plugin marketplace add denniscalazans/denniscalazans-plugins
/plugin install browser@denniscalazans-plugins
```

## Skills

| Command | What it does | Try it |
|---|---|---|
| `/browser:login` | Signs in to a web app with a secret from 1Password, and keeps the session | `/browser:login` as admin |
| `/browser:explore` | Inspects a page, writes a flow, or records a video | `/browser:explore` record the sign-up |
| `/browser:run-flows` | Runs several flows in parallel and reports the results | `/browser:run-flows` all flows |

Claude also chooses these skills on its own when your request fits.

## Agents

| Agent | What it does |
|---|---|
| `recorder` | Makes the recording and returns only the file path |
| `playwright-healer` | Finds out why a flow fails, and fixes it |

## What you need

- `agent-browser`: `npm i -g agent-browser && agent-browser install`
- Playwright, for flows and videos.
- `ffmpeg`, for videos.
- `jq`, for the interaction log.
- The 1Password CLI (`op`), for sign-in.

## Good to know

After each Bash command, a hook checks if the command used `agent-browser`.
If it did, the hook writes the step to `.agents.tmp/.browser-log/session.jsonl` in your project.
The value of a `fill` command is not written, and commands inside `op run` are skipped.
The log does keep page addresses and up to 30 characters of the text of an element, so add `.agents.tmp/` to your `.gitignore`.

## License

[MIT](https://github.com/denniscalazans/denniscalazans-plugins/blob/main/LICENSE)
