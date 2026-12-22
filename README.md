# Janvia skills

Skills that teach coding agents to use [Janvia](https://janvia.io): one API for image and video models such as GPT Image, Nano Banana, Midjourney, Seedance, Kling and MiniMax H3.

## Install

```bash
npx skills add janvia-io/skills
```

Works with Claude Code, Codex, Cursor and other agents that support skills. Or send your agent this, with nothing to install:

```text
Read https://janvia.io/skill.md and use it to add image generation to this project.
```

## What is inside

| Skill                              | What it does                                                                                                         |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| [`janvia`](skills/janvia/SKILL.md) | Adds image and video generation to a project: picking a model, submitting tasks, receiving results, files and errors |

## Before you start

1. Create a key at [janvia.io/settings/apikeys](https://janvia.io/settings/apikeys) and give it a spending limit.
2. Put it in your project's environment as `JANVIA_API_KEY`. Don't paste it into the chat.

Full guide: [janvia.io/docs/agents](https://janvia.io/docs/agents)

## License

[MIT](LICENSE)
