# Golgy for Claude

[Golgy](https://golgy.xyz) turns what you study with Claude into short daily exercises, brought back right before you forget them. It is free. This plugin adds two skills and connects Claude to your Golgy account.

## What's included

**Skills** (plain Markdown in [`skills/`](skills), so you can read everything Claude is told):

- `golgy-tutor`: tutors you one question at a time, starting from what your Golgy map says you already know.
- `golgy-study-unit`: turns a course, playlist, book or paper into a study, and saves recall items for the part you have covered.

**Connector** (`golgy`, at `https://app.golgy.xyz/mcp`), with 9 tools:

| Tool | What it does |
| - | - |
| `list_studies` | Lists your studies and how many items are due |
| `get_study_map` | Shows a study's units, concepts and your mastery of each |
| `get_due_items` | Lists the recall items due now |
| `create_study` | Creates a study, with planned units if you want them |
| `create_unit` | Adds a unit to a study |
| `add_concept` | Saves a concept with 1 to 4 recall items |
| `update_concept` | Changes a concept, or replaces its recall items |
| `delete_concept` | Deletes a concept and its recall items |
| `log_evidence` | Records what you understood or missed in a chat |

## What it connects to and what it sends

The plugin runs no code on your computer. It has no hooks, scripts or packages. It talks to one server, `app.golgy.xyz`, which is run by Golgy.

- **Sign-in:** the first time Claude uses a tool, you sign in to your own Golgy account in the browser (OAuth 2.1). There is no API key to paste.
- **What is sent:** only what Claude passes to a tool, such as study titles, concept summaries, recall questions and answers, and short notes on what you understood. Your chats and files are not uploaded.
- **What comes back:** your own study data, or an error saying what to fix in a call. The guidance Claude follows is in the skills in this repository. The connector also offers the same two skills through [Skills over MCP](https://modelcontextprotocol.io/extensions/skills/overview), for people who connect Golgy without this plugin.
- **Privacy policy:** [golgy.xyz/privacy](https://golgy.xyz/privacy)

To stop, disconnect Golgy in Claude's connector settings.

## Try it

- "Tutor me on the next concept in my Golgy biochemistry study."
- "I finished lecture 3 of this playlist. Save what matters in Golgy."
- "Quiz me on what's due in Golgy."

## Use the connector without the plugin

In Claude Code:

```bash
claude mcp add --transport http golgy https://app.golgy.xyz/mcp
```

For Claude, ChatGPT, Gemini and Grok, follow the steps at [golgy.xyz/docs/mcp](https://golgy.xyz/docs/mcp).

## Help

Open an issue at [github.com/gabrycina/golgy-plugin/issues](https://github.com/gabrycina/golgy-plugin/issues).
