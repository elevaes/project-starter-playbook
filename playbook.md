# Project Starter Playbook for Claude Code

A step-by-step guide to setting up a new web app project with Claude Code. Fill in each section for your project before you start building.

> **Who is this for?** Anyone building a web app with Claude Code who wants a clear starting point. This guide walks you through everything, regardless of your terminal experience.

---

## Before you start

You don't need to be a developer, but you should be comfortable with these basics:

- [ ] You can **open a terminal** on your computer (on Mac: search for "Terminal" in Spotlight)
- [ ] You know what **files and folders** are — you can find things on your computer
- [ ] You have a **GitHub account** (free at github.com — this is where your code lives online)
- [ ] You have **Node.js installed** (this runs JavaScript on your computer — download at nodejs.org)
- [ ] You have **Claude Code installed** (follow the setup guide at claude.ai/code)

**New to all of this?** That's OK — but start with the setup steps above first. This playbook is a template for *organizing* your project, not a tutorial on what a terminal is.

### Quick glossary

| Term | What it means |
|---|---|
| **Terminal** | The text-based app where you type commands to control your computer |
| **Git** | A tool that saves snapshots of your code so you can undo mistakes and collaborate |
| **GitHub** | A website that stores your Git snapshots online (like Google Drive for code) |
| **Repository (repo)** | A project folder tracked by Git |
| **Branch** | A separate copy of your code where you make changes without affecting the main version |
| **Pull Request (PR)** | A request to merge your branch changes into the main version — lets you review before merging |
| **npm** | A tool that installs code packages other people wrote (comes with Node.js) |
| **Environment variables** | Secret settings (like API keys) stored in a `.env` file that never gets shared |
| **API key** | A password that lets your app talk to an outside service (like Claude AI) |
| **Deploy** | Putting your app online so other people can use it |

---

## How to use this playbook

1. Start your new project (create the folder, set up the framework)
2. Tell Claude Code:
   > "Read the playbook at ~/projects/project-starter-playbook/playbook.md and help me set up docs for this project. Go through each file one at a time and ask me the fill-in questions."
3. Claude Code will create a `docs/` folder and work through each file with you — asking questions, then writing the doc based on your answers
4. Once all docs are filled in, start building with: "Read tasks.md and do the next task"

> **Why this way?** The templates below have `[brackets]` showing what to fill in — but you don't fill them in alone. Claude Code uses them as a guide for what questions to ask you. The conversation is where the good details come out.

---

## File 1: `docs/master-plan.md`

This is the "what and why" of your project. Fill it in before writing any code.

```markdown
# Master Plan

## One-line description
[What does your app do in one sentence? Example: "Pulls RSS feeds from creators, uses AI to find connections between ideas, and suggests writing topics."]

## Who is it for?
[Describe your target user in plain language. Example: "Writers who follow many sources and want to spot patterns without reading everything."]

## Why does this need to exist?
[What problem does it solve? What's frustrating about the current situation? Example: "RSS readers show articles but don't connect ideas across sources."]

## How should users feel when using it?
[Pick 2-3 feeling words. Example: "Calm, focused, and a little inspired — like having a smart research assistant."]

## Must-haves (build these first)
- [ ] [Core feature 1]
- [ ] [Core feature 2]
- [ ] [Core feature 3]
- [ ] [User accounts / authentication]

## Nice-to-haves (build these later)
- [ ] [Future feature 1]
- [ ] [Future feature 2]

## Out of scope (not building this)
- [Thing you're NOT building — say it now so you don't get tempted]
- [Another thing to skip]

## Success metrics
How will you know this project worked?
- [ ] Personal use: [Will you use it yourself? How often?]
- [ ] Real users: [Do you want others to use it? How many?]
- [ ] Learning: [What skills are you building by making this?]
- [ ] Portfolio: [Is this a project you'll show to others?]

## What's the alternative today?
[What do people do right now instead of using your app? Be specific.]

## Where is this headed?
- **Now**: [What are you building in this phase?]
- **Next**: [What comes after the first version?]
- **Long-term**: [Prototype? Beta? Real launch? You decide later?]
```

---

## File 2: `docs/design-guidelines.md`

This defines how your app looks and feels. Fill this in before building UI.

```markdown
# Design Guidelines

## Design style
[Describe the vibe in one sentence. Example: "Clean, minimal, calm productivity tool — not flashy or corporate."]

## Design inspiration
[What apps or websites inspired your look? Link to 1-2 examples and say what you like about them.]

## Color palette

| Role | Name | Hex | When to use |
|---|---|---|---|
| Primary | [Name] | [#hex — find colors at coolors.co] | Buttons, active states, key UI elements |
| Secondary | [Name] | [#hex] | Secondary buttons, hover states |
| Accent | [Name] | [#hex] | Tags, badges, highlights |
| Background | — | [#hex] | Page background |
| Text | — | [#hex] | Primary text |
| Muted text | — | [text color at 60% opacity] | Descriptions, metadata |
| Error | — | [#hex] | Error messages, delete actions |
| Success | — | [#hex] | Success messages, confirmations |

> **Tip**: Test your colors for accessibility at https://webaim.org/resources/contrastchecker/ — you want at least 4.5:1 contrast ratio for text on backgrounds (WCAG AA standard).

## Typography

- **Headings**: [Font name] — [why you picked it — or just "it looked good" is fine]
- **Body**: [Font name] — [why you picked it — or just "it looked good" is fine]
- **Where to get them**: [Google Fonts / system fonts / other]

| Element | Size | Weight |
|---|---|---|
| Page title (H1) | [e.g., 24px] | [e.g., Bold] |
| Section title (H2) | [e.g., 18px] | [e.g., Semibold] |
| Body text | [e.g., 14px] | [e.g., Regular] |
| Small/metadata | [e.g., 12px] | [e.g., Regular] |

## Spacing
Using a [4px / 8px] spacing grid via [Tailwind / CSS / other]. This means all margins and padding use multiples of this number — it keeps everything aligned.

## Components
[What component library are you using? Example: "shadcn/ui for cards, buttons, inputs, switches."]

## What to avoid
- [Thing your app should NOT look like — Example: "Not a dense news reader"]
- [Another thing — Example: "No bright saturated colors"]
- [Another thing — Example: "No animations except subtle hover transitions"]

## Accessibility (WCAG 2.1 AA)
- All text meets 4.5:1 contrast ratio against its background
- All interactive elements reachable by keyboard (Tab / Enter / Space)
- All form inputs have labels
- All images have alt text
- Test with VoiceOver: Cmd+F5 on Mac

## Dark mode
[Not planned / Planned for later / Building now — describe your approach]
```

---

## File 3: `docs/user-journeys.md`

This describes how someone uses your app step by step.

```markdown
# User Journeys

## Journey 1: First-time user

**Goal**: [What does success look like for a new user? Example: "Go from 'what is this?' to 'wow, that's useful' in under 5 minutes."]

1. **[Page name]** (`/[route]`) — [What user sees and does. How should this feel?]
2. **[Page name]** (`/[route]`) — [Next step...]
3. [Continue for each step...]

> **The magic moment**: Which step is the one where the user "gets it"? Mark it. Build that first.

## Journey 2: Returning user

**Goal**: [What does a repeat visit look like?]

1. [Steps...]

## Journey 3: [Other journey — e.g., account management, settings]

1. [Steps...]

## Future journeys (not built yet)

### [Journey name] (priority: high/medium/low)
[Brief description of the flow — 3-5 steps]

## Empty states
- **[Page with no data]**: "[Helpful message guiding user to next action]"
- [Repeat for each page...]

## Error states
- [Error condition]: "[User-friendly error message]"
- [Repeat...]

## Loading states

| Action | MVP (simple) | Future upgrade |
|---|---|---|
| [Action 1] | Spinner + "[message]" | [Richer version later] |
| [Action 2] | Spinner + "[message]" | [Richer version later] |

> **Tip**: Start with simple spinners + text. Add animations later. Don't over-engineer loading states before you have users.
```

---

## File 4: `docs/implementation-plan.md`

This is the technical blueprint. Fill it in as you build.

```markdown
# Implementation Plan

## How data flows through the app
Describe how information moves from what the user sees, to your server, to your database and any outside services.

    User → [Framework] → [Server logic] → [Database]
                                         → [External API 1]
                                         → [External API 2]

## Data model
List your main tables (where data is stored) and how they connect. Example:

    User
     ├── [Related table 1]
     └── [Related table 2] → [Related table 3]

## Key files

| File | What it does |
|------|-------------|
| [path/to/file] | [Responsibility] |
| [path/to/file] | [Responsibility] |

## Key decisions and trade-offs
1. **[Decision]** — [Why you chose this. Trade-off: what you gave up.]
2. [Repeat...]

## Known shortcuts and rough spots (technical debt)

"Technical debt" means code that works but could be better — shortcuts you took to ship faster. Like real debt, it costs you time later if you don't clean it up.

**Our approach**: Ship first, fix messy code only when it slows you down. Track it here so nothing gets forgotten.

### Fix soon
| Issue | File | What's wrong |
|---|---|---|
| [Issue] | [File:line] | [Description] |

### Fix later
| Issue | File | What's wrong |
|---|---|---|
| [Issue] | [File:line] | [Description] |

> **Rule of thumb**: If it's not blocking you and nothing is broken, leave it alone. Only clean up code you're already working on — leave it a little better than you found it.

## Scaling considerations

> These are NOT problems today. Document them so you're not surprised later.

- **[Concern 1]**: [What happens at scale. Revisit when: trigger condition.]
- **[Concern 2]**: [What happens at scale. Revisit when: trigger condition.]

## Third-party integrations

### Planned: [Service name]
- **What**: [What it does]
- **Why this one**: [Why you picked it over alternatives]
- **When**: [When you'll add it]
```

---

## File 5: `docs/tasks.md`

This is your daily driver. Claude Code reads this when you say "do the next task."

```markdown
# Tasks

## How we track work
- **This file** = lightweight roadmap (what's happening at a glance)
- **GitHub Issues** = bugs and tasks that need discussion
- Tell Claude Code: "Read tasks.md and do the next task"

## Bugs
> Bugs get fixed before features.

[No open bugs / List critical bugs here with links to GitHub Issues]

---

## Now
> 1-3 tasks max. If this has more, you haven't prioritized.

- [ ] **[Task title]** — [one line of context: what and why]
  Done when: [one sentence describing what "finished" looks like]

## Next
> The queue. Top item is next after Now is done.

- [ ] **[Task title]** — [context]
  Done when: [criteria]

- [ ] **[Task title]** — [context]
  Done when: [criteria]

## Later
> Ideas. No pressure. Grab one when it feels right.

- [ ] [Idea 1]
- [ ] [Idea 2]

## Done
[Move completed tasks here — it's motivating to see progress]
```

---

## File 6: `docs/tech-stack.md`

This is the setup guide. A new person (or a new Claude Code conversation) reads this to understand how to run the project.

```markdown
# Tech Stack

## What we're using

| Layer | Tool | Why |
|-------|------|-----|
| Framework | [e.g., Next.js] | [One-line reason] |
| Database | [e.g., PostgreSQL on Neon] | [One-line reason] |
| Login / accounts | [e.g., Clerk / NextAuth / custom login] | [One-line reason] |
| AI | [e.g., Claude API] | [One-line reason] |
| Styling | [e.g., Tailwind CSS] | [One-line reason] |
| Components | [e.g., shadcn/ui] | [One-line reason] |
| Hosting | [e.g., Vercel] | [One-line reason] |
| Testing | [e.g., Vitest] | [One-line reason] |

## Environment variables

| Variable | What it's for | Where to get it |
|----------|--------------|-----------------|
| [VAR_NAME] | [Description] | [Link or instructions] |

> Create a `.env` file in the project root. Never commit this file — it contains secrets.
> Also create a `.env.example` file with the same variable names but empty/fake values, and commit that. This way anyone setting up the project knows what variables are needed without seeing your real keys.

## How to run locally

```bash
# 1. Install everything
npm install

# 2. Set up your .env file (see table above)

# 3. Set up the database
# Examples:
#   Prisma: npx prisma db push
#   Drizzle: npx drizzle-kit push
#   Skip this if your hosted database is already set up

# 4. Start the app
npm run dev
```

Open http://localhost:3000

## Available scripts

| Script | What it does |
|--------|-------------|
| `npm run dev` | Starts local dev server |
| `npm run build` | Builds for production |
| `npm run test` | Runs tests |
| [Other scripts...] | [Descriptions...] |

## Database commands

These are terminal commands for managing your database — you'll run them when setting up or changing your data structure.

| Command | What it does | When to use it |
|---------|-------------|----------------|
| [Command] | [Description] | [When] |

## How deploys work
- **Push to `main`** → production deploy
- **Open a PR** → preview deploy (temporary URL for testing)
- **Environment variables** are set in [hosting dashboard]

## Troubleshooting

### [Common error message]
**Fix**: [What to do]

### [Another common error]
**Fix**: [What to do]
```

---

## File 7: `docs/research/` folder

This is where you save what you learned along the way. When you research a topic — benchmarks, best practices, tool comparisons, user feedback — write it down before you forget. Future you (or a future Claude Code session) will thank you.

Create one file per topic inside `docs/research/`.

```markdown
# [Topic] Research

**Date:** YYYY-MM-DD
**Status:** Applied to V1 / Deferred to V2 / Exploratory

## What we looked into
- [Finding 1 — with source if available]
- [Finding 2]
- [Finding 3]

## What we decided
[What decision was made and why. Include thresholds, trade-offs, and reasoning.]

## What's deferred
[What we chose NOT to do yet, and what needs to be true before we revisit it.]

## Open questions
- [What still needs answering]

## Sources
- [Link, article, API docs, or "training data — verify before publishing"]
```

> **When to write a research note:** At the moment you decide something or defer something. The reasoning is freshest right then. A 10-minute note today saves hours of re-research later.

> **What NOT to put here:** Code implementation details (that's in the code), task tracking (that's in tasks.md), or architecture decisions that affect the whole project (that goes in implementation-plan.md).

---

## Workflow rules

Add these to your project's `CLAUDE.md` file so Claude Code follows them automatically:

```markdown
## Workflow Rules
- Always use pull requests — never push directly to `main`
- Create the feature branch before writing any code
- Push the branch to remote immediately after creating it (`git push -u origin branch-name`)
- Push after every few commits — don't wait until the end
- Commit at natural checkpoints (after a feature, a fix, or a logical unit)
- PR descriptions explain what was done and why
- Use feature branches named like: `feature/add-login`, `fix/feed-validation`, `docs/update-readme`
- When deferring a feature or finishing research, write a note in `docs/research/` before moving on
```

---

## Quick-start checklist

When starting a new project:

- [ ] Create the project folder and run `git init`
- [ ] Set up the framework (`npx create-next-app` or similar)
- [ ] Create a `CLAUDE.md` with workflow rules
- [ ] Create `docs/` folder with the 7 files below
- [ ] Fill in `master-plan.md` first (everything else flows from this)
- [ ] Fill in `design-guidelines.md` (colors, fonts, vibe)
- [ ] Fill in `tech-stack.md` (what tools, how to run)
- [ ] Write your first 2-3 tasks in `tasks.md` under "Now"
- [ ] Create the `docs/research/` folder (empty for now — you'll fill it as you go)
- [ ] Add the `.gitignore` (copy from the section below)
- [ ] Create a GitHub repo and push
- [ ] Start building: "Read tasks.md and do the next task"

---

## Using the Superpowers Plugin (optional)

> Skip this section if you're not using the [superpowers plugin](https://github.com/claude-plugins-official/superpowers) for Claude Code.

The superpowers plugin adds structured workflows for brainstorming, planning, and implementing features. When you use it, two extra folders appear in your `docs/` directory:

```
docs/
  superpowers/
    specs/    ← Design specs created during brainstorming
    plans/    ← Step-by-step implementation plans
```

### How it fits with the playbook

Your docs structure becomes:

```
docs/
  master-plan.md              ← What and why (playbook)
  design-guidelines.md        ← How it looks (playbook)
  user-journeys.md            ← How people use it (playbook)
  implementation-plan.md      ← Architecture and decisions (playbook)
  tasks.md                    ← Daily driver (playbook)
  tech-stack.md               ← Setup guide (playbook)
  research/                   ← What you learned (playbook)
  superpowers/                ← Created by the plugin
    specs/                    ← Design specs (brainstorming output)
    plans/                    ← Implementation plans (planning output)
```

**Playbook docs** are stable project context — they change slowly.
**Superpowers specs/plans** are per-feature work artifacts — you create one each time you build something.
**Research notes** bridge both — they capture the thinking behind decisions.

### Agent-driven research workflow

When exploring a new feature or signal category, deploy multiple research agents in parallel to cover different angles:

1. **Standards/benchmarks agent** — "What does good look like? What do indexes and scorecards measure?"
2. **User/job-seeker perspective agent** — "What do real people care about? What are the red flags?"
3. **Data sources agent** — "Where can we get this data? Is it scrapable? What are the limitations?"

After agents return, synthesize the findings, make a decision, and save the research:
- **If you build it now** → implement it, the spec/plan go in `superpowers/`
- **If you defer it** → write a research note in `docs/research/` with what you learned, what you decided, and what needs to be true to revisit it

### The habit that prevents lost context

At the moment you defer a feature, write the research note. Not later — right then. The reasoning, trade-offs, and data sources are freshest at the point of decision. A 10-minute note saves hours of re-research when you come back to it.

### Updated workflow rules for superpowers users

Add these to your `CLAUDE.md` alongside the base workflow rules:

```markdown
## Superpowers Workflow
- Use /brainstorm before building any new feature
- Design specs go in docs/superpowers/specs/
- Implementation plans go in docs/superpowers/plans/
- When deferring a feature, write a research note in docs/research/ immediately
- Deploy 2-3 research agents per topic for thorough coverage
- Save research findings even when the feature is deferred — context is expensive to recreate
```

---

## `.gitignore` template for web app projects

Copy this into your project root as `.gitignore`. It keeps secrets and junk out of your GitHub repo.

```gitignore
# Secrets — API keys, database passwords, tokens
# This is the #1 security rule: NEVER commit these
.env
.env.local
.env.production
.env.*.local

# Dependencies — rebuilt from package.json with `npm install`
node_modules/

# Build output — generated, not source code
.next/
out/
dist/
build/

# System files — your computer creates these, not you
.DS_Store
Thumbs.db

# Editor settings — personal, not project
.vscode/
.idea/

# Logs
npm-debug.log*

# Prisma generated client — rebuilt from schema
prisma/generated/

# Hosting
.vercel

# Test coverage
coverage/
```

> **Why this matters**: If you accidentally commit a `.env` file with your API key, that key is in the Git history forever — even if you delete the file later. The `.gitignore` stops this from happening in the first place.
