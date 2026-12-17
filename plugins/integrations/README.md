# Integrations (`integrations`)

Use Figma and 1Password from Claude Code, and keep the secrets out of the conversation.
Use it when Claude needs design data or must run a command with a secret.

## Install

```
/plugin marketplace add denniscalazans/denniscalazans-plugins
/plugin install integrations@denniscalazans-plugins
```

## Skills

| Command | What it does | Try it |
|---|---|---|
| `/integrations:figma-api` | Reads files, components, variables and comments from the Figma REST API, and exports images | `/integrations:figma-api` and paste a Figma link |
| `/integrations:op` | Runs commands with secrets from 1Password, without showing the secrets | `/integrations:op` run my server with the API key |

Claude also chooses these skills on its own when your request fits.

## What you need

- The [1Password CLI](https://developer.1password.com/docs/cli/) (`op`), signed in.
- For Figma, an API token stored in 1Password. The skill reads `op://Development/Figma/credential` by default. Set `FIGMA_OP_REF` to use another item.

## Good to know

`figma-api` sends requests to `api.figma.com` with your token.
1Password asks for your confirmation on your device before it gives a secret.

## License

[MIT](https://github.com/denniscalazans/denniscalazans-plugins/blob/main/LICENSE)
