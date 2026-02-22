# Noted — Personal Knowledge Base

A local-first web app for capturing and searching personal notes, built with
Astro 5, React, TailwindCSS, shadcn/ui, and SQLite.

This project is also a working demonstration of a **team of custom AI agents**
for GitHub Copilot in VS Code — each with a specialised role, defined
boundaries, and structured handoffs to the next agent in the cycle.

---

## Quick Start

```bash
git clone https://github.com/pedrogrande/magicapps.git
cd magicapps
pnpm install
code .
pnpm dev
```

App runs at [**http://localhost:4321**](http://localhost:4321)

---

## The App

Noted lets you:
- Create and edit notes with a title, content, and optional tags
- Search notes by keyword (full-text) or by tag
- Delete notes with a confirmation step
- View all notes sorted by most recently updated

No accounts. No cloud. Everything stored in `data/notes.db` on your machine.

---

## The Agent Team

This repo ships with four custom agents in `.github/agents/`. Each agent has
a single job, a defined set of tools, and hands off to the next agent when its
work is done.

```
Product Owner  ──►  QA Engineer  ──►  Fullstack Developer
     ▲                                        │
     │                                        ▼
Retro Facilitator  ◄──────────────  QA Engineer (verify)
```

### 🗂 Product Owner
**File:** `.github/agents/product-owner.agent.md`

Reads `docs/requirements.md` and translates features into user stories with
acceptance criteria. Creates tasks in the task-manager MCP. Writes a session
report to `docs/product-owner/`. Hands off to the QA Engineer.

> *Read-only on source code. Writes only to `docs/product-owner/`.*

---

### 🧪 QA Engineer
**File:** `.github/agents/qa-engineer.agent.md`

Operates in two modes:

- **Mode A (from PO):** Reads stories, writes *failing* tests for every
  acceptance criterion, confirms they fail with `npm test`, writes a test
  plan, hands off to the developer.
- **Mode B (from Developer):** Runs the full test suite, maps results back to
  stories, writes a results report with literal terminal output, hands off to
  the retro-facilitator.

> *Never edits source code. Never deletes a failing test.*

---

### 💻 Fullstack Developer
**File:** `.github/agents/fullstack-developer.agent.md`

Reads the QA test plan and all test files, then writes the minimum
application code needed to make the tests pass. Uses the Astro and shadcn
MCP tools. Confirms `npm test` and `npx tsc --noEmit` are both clean before
writing an implementation report and handing back to QA.

> *Never edits files in `tests/`. All SQL stays in `src/lib/db.ts`.*

---

### 🔄 Retro Facilitator
**File:** `.github/agents/retro-facilitator.agent.md`

Reads all four agent reports, builds a factual evidence table of the cycle,
then facilitates a structured retrospective across four questions: what went
well, what was harder than it should have been, what surprised us, and what
we change next cycle. Extracts named, reusable patterns. Hands off to the
Product Owner to begin the next cycle.

> *Observations without evidence are opinions — every finding traces to a
> report or test result.*

---

## How Handoffs Work

Each agent spec includes a `handoffs` block in its YAML frontmatter.
When an agent completes its work, a **handoff button** appears in the
Copilot chat panel. Clicking it:

1. Switches you to the target agent
2. Pre-fills a prompt with the context the next agent needs
3. Leaves the decision to send (or review first) with you

```yaml
handoffs:
  - label: "QA → Write tests for these stories"
    agent: qa-engineer
    prompt: |
      The Product Owner has completed user stories.
      Read docs/product-owner/ and write failing tests
      for every acceptance criterion.
    send: false
```

`send: false` means the prompt is pre-filled but not auto-submitted —
you stay in control of every transition.

---

## Why We Built It This Way

### One job per agent
A single "do everything" agent is given too much context, too many tools,
and too many competing goals. It gets confused, hallucinates confidence,
and produces code that *looks* right but hasn't been verified.

Splitting into specialists means each agent holds only what it needs:
the Product Owner never sees the test suite; the developer never writes
acceptance criteria.

### Tests before code
The QA Engineer writes tests *before* the developer writes code — and
confirms those tests are genuinely failing before handing off.

This means the developer can't claim "it works" without the tests
agreeing. The test run output is pasted literally into the report;
summaries like "all tests pass" are not accepted as evidence.

### Lean specs, bounded tools
Each agent spec defines exactly which tools are available. The Product
Owner has `codebase` and `editFiles` but no terminal access. The
developer has `editFiles` and `terminalLastCommand` but cannot invoke
other agents. Fewer tools means fewer ways to cause unintended side
effects.

### The retrospective closes the loop
The retro-facilitator reads what every agent actually produced — not
what they intended to produce — and extracts named patterns that feed
back to the Product Owner. Over cycles, this builds a lightweight
knowledge base of what works in *this* codebase, not generic advice.

### Reports as the paper trail
Every agent writes a report to its own folder in `docs/` before handing
off. This means:
- The next agent has context even if the chat history is long
- You can read exactly what each agent decided and why
- The retrospective has real evidence to work from

---

## Project Structure

```
.github/
  agents/
    product-owner.agent.md
    qa-engineer.agent.md
    fullstack-developer.agent.md
    retro-facilitator.agent.md
src/
  components/       # React islands (NoteEditor, NoteSearch, TagInput)
  layouts/          # Base.astro page shell
  lib/
    db.ts           # All database logic — SQLite via better-sqlite3
    types.ts        # Shared TypeScript types
  pages/            # Astro routes + API endpoints
data/               # Runtime only — gitignored
  notes.db
tests/
  unit/             # Data layer tests
  components/       # React component tests
docs/
  requirements.md   # Project requirements — agents read this first
  product-owner/    # PO session reports
  qa-engineer/      # Test plans and results
  fullstack-developer/  # Implementation reports
  retro-facilitator/    # Retrospective reports
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | [Astro 5](https://astro.build) (SSR mode) |
| UI runtime | [React 19](https://react.dev) islands |
| Styling | [TailwindCSS 4](https://tailwindcss.com) |
| Components | [shadcn/ui](https://ui.shadcn.com) |
| Database | [SQLite](https://www.sqlite.org) via [better-sqlite3](https://github.com/WiseLibs/better-sqlite3) |
| Testing | [Vitest](https://vitest.dev) + [@testing-library/react](https://testing-library.com) |
| Language | TypeScript (strict) |

---

## Useful Commands

```bash
pnpm dev          # Start dev server at localhost:4321
pnpm build        # Production build
pnpm preview      # Preview production build
pnpm test         # Run all tests
pnpm test:watch   # Run tests in watch mode
npx tsc --noEmit  # Type check only
```

---

## Using the Agents

1. Open the Copilot Chat panel in VS Code (`Ctrl+Shift+I` / `Cmd+Shift+I`)
2. Click the agent selector and choose **Product Owner**
3. Type `create stories` to begin
4. Follow the handoff buttons through the cycle

Each agent will tell you what it needs and what it will produce.
If something looks wrong before a handoff, you can edit the pre-filled
prompt or switch agents manually at any time.

---

## Going Further

| Resource | What it covers |
|---|---|
| [VS Code Custom Agents](https://code.visualstudio.com/docs/copilot/customization/custom-agents) | Official docs — frontmatter fields, handoffs, tools |
| [How to write a great agents.md](https://github.blog/ai-and-ml/github-copilot/how-to-write-a-great-agents-md-lessons-from-over-2500-repositories/) | GitHub Blog — lessons from 2,500+ agent specs |
| [awesome-copilot](https://github.com/github/awesome-copilot) | Community agent specs, prompt files and instructions |
| [Agent Skills for Context Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | Skills-based just-in-time context loading patterns |
| [shadcn/ui Astro setup](https://ui.shadcn.com/docs/installation/astro) | Installing shadcn with Astro and React |
| [better-sqlite3 docs](https://github.com/WiseLibs/better-sqlite3/blob/master/docs/api.md) | Synchronous SQLite API reference |

---

## Contributing

This repo is a training project. The best way to extend it is to:
1. Add a new feature to `docs/requirements.md`
2. Switch to the Product Owner agent and say `"story for [feature name]"`
3. Let the cycle run

Pull requests welcome.

---

*Built for the [Kiama Vibe Coding Meetup](https://github.com/pedrogrande/magicapps) · February 2026*

## Reference links

https://code.visualstudio.com/docs/copilot/customization/custom-agents
https://code.visualstudio.com/docs/copilot/customization/agent-skills
https://code.visualstudio.com/docs/copilot/customization/mcp-servers

Shadcn mcp server: pnpm dlx shadcn@latest mcp init --client vscode

Astro docs MCP https://docs.astro.build/en/guides/build-with-ai/#visual-studio-code

https://github.com/blizzy78/mcp-task-manager

https://github.com/github/awesome-copilot


https://github.com/github/awesome-copilot/blob/main/agents/simple-app-idea-generator.agent.md

https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering 