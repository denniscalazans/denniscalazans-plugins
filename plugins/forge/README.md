# Forge (`forge`)

Work on a codebase in a fixed order: start clean, investigate, implement with an adversarial review, and clean up.
Use it when a change needs more care than a quick edit.

## Install

```
/plugin marketplace add denniscalazans/denniscalazans-plugins
/plugin install forge@denniscalazans-plugins
```

## Skills

| Command | What it does | Try it |
|---|---|---|
| `/forge:start` | Returns to the default branch with a clean working directory | `/forge:start` |
| `/forge:investigate` | Reports how the code works today and what is expected, and then stops | `/forge:investigate` the export feature |
| `/forge:implement` | Runs the pipeline: investigate, challenge, plan, write, evaluate | `/forge:implement` the CSV export |
| `/forge:finish` | Finds local branches that are already merged, and deletes the ones you choose | `/forge:finish` |

Claude also chooses these skills on its own when your request fits.

## Agents

| Agent | What it does |
|---|---|
| `forge-investigator` | Maps the code and writes the criteria for the evaluator |
| `forge-challenger` | Looks for gaps and edge cases in the plan |
| `forge-planner` | Designs the approach, file by file |
| `forge-generator` | Writes the code |
| `forge-evaluator` | Reviews the code and answers PASS or FAIL |

## What you need

A Git repository.

## Good to know

`/forge:start` and `/forge:finish` ask you before they discard work or delete a branch.

## License

[MIT](https://github.com/denniscalazans/denniscalazans-plugins/blob/main/LICENSE)
