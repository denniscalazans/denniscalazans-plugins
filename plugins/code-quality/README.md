# Code Quality (`code-quality`)

Find, fix and verify SonarQube issues from Claude Code.
Use it when a quality gate fails or when you want fewer issues before a pull request.

## Install

```
/plugin marketplace add denniscalazans/denniscalazans-plugins
/plugin install code-quality@denniscalazans-plugins
```

## Skills

| Command | What it does | Try it |
|---|---|---|
| `/code-quality:sonar-setup` | Checks the connection and shows which skills work | `/code-quality:sonar-setup` |
| `/code-quality:sonar-status` | Shows the quality gate and the main metrics | `/code-quality:sonar-status` |
| `/code-quality:sonar-issues` | Lists and filters issues | `/code-quality:sonar-issues` critical only |
| `/code-quality:sonar-rule` | Explains a rule with good and bad examples | `/code-quality:sonar-rule` S1192 |
| `/code-quality:sonar-fix` | Fixes an issue and checks the fix locally | `/code-quality:sonar-fix` the first issue |
| `/code-quality:sonar-verify` | Compares the issues on the server with a local analysis | `/code-quality:sonar-verify` |
| `/code-quality:sonar-triage` | Marks an issue as accepted, as a false positive, or reopens it | `/code-quality:sonar-triage` this issue |
| `/code-quality:sonar-env` | Shows the local SonarQube ports and containers | `/code-quality:sonar-env` |

Claude also chooses these skills on its own when your request fits.

## Agents

| Agent | What it does |
|---|---|
| `code-quality-agent` | Runs a workflow of several steps, such as an audit or a batch of fixes |

## What you need

- A SonarQube MCP server, configured in Claude Code under any name.
- The variables `SONARQUBE_URL` and `SONARQUBE_TOKEN`.
- For `sonar-verify`, an IDE with SonarQube for IDE running.

Start with `/code-quality:sonar-setup`. It tells you what is missing.

## Good to know

`sonar-triage` changes the state of an issue on your SonarQube server.
The skills never print the token.

## License

[MIT](https://github.com/denniscalazans/denniscalazans-plugins/blob/main/LICENSE)
