# Project Starter Playbook for Claude Code

A step-by-step template for starting a new web app project with Claude Code — without staring at a blank folder wondering what to do first.

## What this is

A single playbook (`playbook.md`) that walks you through setting up the docs, file structure, and workflow rules every Claude Code project needs. You fill in the blanks with Claude Code as your guide — it asks the questions, you give the answers, and your project context gets written down before you write any code.

## Who it's for

Anyone building a web app with Claude Code who wants a clear starting point. You don't need to be a developer — but you should be comfortable opening a terminal, finding files on your computer, and have a GitHub account.

## What's inside

The playbook gives you templates for 7 core docs that live in your project's `docs/` folder:

1. **`master-plan.md`** — What you're building and why
2. **`design-guidelines.md`** — How it looks and feels
3. **`user-journeys.md`** — How people use it, step by step
4. **`implementation-plan.md`** — The technical blueprint
5. **`tasks.md`** — Your daily driver ("do the next task")
6. **`tech-stack.md`** — Setup guide for running the project
7. **`research/`** — What you learned along the way

Plus: workflow rules for your `CLAUDE.md`, a `.gitignore` template, a quick-start checklist, and an optional section for the [superpowers plugin](https://github.com/obra/superpowers).

## How to use it

1. Start a new project folder and set up your framework (e.g., `npx create-next-app`)
2. Open Claude Code in that folder and tell it:
   > "Read the playbook at ~/projects/project-starter-playbook/playbook.md and help me set up docs for this project. Go through each file one at a time and ask me the fill-in questions."
3. Claude Code creates a `docs/` folder and works through each file with you — asking questions, then writing the doc based on your answers
4. Once the docs are filled in, start building: "Read tasks.md and do the next task"

## Why this way

The templates have `[brackets]` showing what to fill in — but you don't fill them in alone. Claude Code uses them as a guide for what questions to ask. The conversation is where the good details come out.

## Get started

Clone this repo, then point Claude Code at `playbook.md`:

```bash
git clone https://github.com/elevaes/project-starter-playbook.git
```

Open the playbook and read the **Before you start** section first — it covers the basics (terminal, GitHub, Node.js, Claude Code) you'll want set up before you begin.

## License

MIT — see [LICENSE](LICENSE) for details.
