# pstack

go fast, go deep first. pstack helps you write less, but higher quality code. rigorous agent workflows you can parallelize with confidence.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Sync from upstream](https://github.com/luciusrockwing/pstack/actions/workflows/sync-upstream.yml/badge.svg)](https://github.com/luciusrockwing/pstack/actions/workflows/sync-upstream.yml)

> i'm [poteto](https://x.com/poteto). i'm not a president or ceo, but i've worked with millions of lines of code at Meta, Netflix, and Cursor. i'm also on the react core team where i help build and maintain react compiler.
>
> there's a growing sense that ai writes too much slop code. i agree. i don't want to ship like a team of twenty slop artists. throughput without quality is not a goal i aspire to. if you want to go fast, go deep first.
>
> **pstack is my answer.** these are the same skills i use every day to ship high quality code at Cursor. this turns cursor into a real engineering team. the goal is not to maximize loc, in fact it's the opposite. pstack helps you write less, but higher quality code.
>
> **pstack gives you fearless parallelism.** when you can go deep on one agent and trust it to write good, verifiable code, you can truly parallelize with confidence. start multiple agents up with `poteto-mode` and trust that they'll apply rigorous engineering principles to their work.
>
> **cursor gives you the best of all worlds.** every frontier model has its strengths and weaknesses. use any model with pstack. in fact, many of my skills use multi-model workflows to take advantage of each model's unique strengths.
>
> fork it. improve it. make it yours. PRs are welcome!

## Features

- **22 playbooks.** `/poteto-mode` reads your task and picks the right one: bug fix, perf, feature, refactor, shipping, overnight runs, and more.
- **30+ skills.** Small tools you can call directly, like `/interrogate`, `/arena`, `/swarm`, `/tdd`.
- **24 principles.** Short rules the agent applies for you, like "fix root causes" and "prove it works".
- **Your models.** Choose which model does which job with `/setup-pstack`.

## Install

In Cursor:

```bash
/add-plugin pstack
```

In Claude Code:

```bash
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
```

This repo is a mirror. Install from `cursor/plugins` as shown above. Claude Code leaves auto-update off for third-party marketplaces. To update once, run `claude plugin update pstack@cursor-plugins`.

In Claude Code, commands get a prefix: `/poteto-mode` is `/pstack:poteto-mode`. See the [Claude Code adapter](./docs/harness/claude-code.md).

## Quick start

1. Run [`/setup-pstack`](./skills/setup-pstack/SKILL.md). Pick a reasoning budget and your models.
2. Start any task that needs rigor with [`/poteto-mode`](./skills/poteto-mode/SKILL.md).

```
/poteto-mode this pr has a subtle bug where the scroll drifts every 750ms even
when idle. repro first, then fix and verify.
```

New here? Read the [pstack guide](./docs/guide/README.md). Not sure which skill to use? Ask [`/poteto-help`](./skills/poteto-help/SKILL.md).

## Usage

`/poteto-mode` runs the other skills for you. These are the ones you may want to call yourself:

| skill | use it when |
|---|---|
| [`/poteto-mode`](./skills/poteto-mode/SKILL.md) | default entry point for any non-trivial task. |
| [`/poteto-help`](./skills/poteto-help/SKILL.md) | you are new, or unsure which skill fits. |
| [`/how`](./skills/how/SKILL.md) | you want a walkthrough of how a subsystem works. |
| [`/why`](./skills/why/SKILL.md) | you want to know why something was built this way. |
| [`/interrogate`](./skills/interrogate/SKILL.md) | you have a diff and want different models to try to break it. |
| [`/arena`](./skills/arena/SKILL.md) | you want N parallel attempts at the same thing, then the best parts of each. |
| [`/swarm`](./skills/swarm/SKILL.md) | you want N parallel workers across different slices, then one report. |
| [`/tdd`](./skills/tdd/SKILL.md) | you are fixing a bug: write the failing test first, then the fix. |
| [`/unslop`](./skills/unslop/SKILL.md) | you are cleaning up writing. removes AI tells. |

Full lists:

- Playbooks: [`skills/poteto-mode/playbooks/`](./skills/poteto-mode/playbooks/)
- All skills: [`skills/`](./skills/)
- Principles: the `skills/principle-*` folders
- Tables and examples for all of the above: [`README.upstream.md`](./README.upstream.md)

## Make it yours

- [`/automate-me`](./skills/automate-me/SKILL.md) drafts your own `<your-name>-mode` skill from how you actually work.
- [`/setup-pstack`](./skills/setup-pstack/SKILL.md) maps each role (code, judgment, review panels) to a model you choose.

## Contributing

This repo is a mirror of the `pstack/` folder in [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack). Send changes upstream as PRs to `cursor/plugins`. A weekly GitHub Action copies upstream changes here and overwrites local edits, except `README.md`. To sync now, open the Actions tab and run "Sync pstack from upstream".

## License

MIT. See [`LICENSE`](LICENSE). Original work by Lauren Tan (poteto).
