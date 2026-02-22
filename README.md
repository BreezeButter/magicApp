# Agentic teams with Github Copilot


https://code.visualstudio.com/docs/copilot/customization/custom-agents
https://code.visualstudio.com/docs/copilot/customization/agent-skills
https://code.visualstudio.com/docs/copilot/customization/mcp-servers

Shadcn mcp server: pnpm dlx shadcn@latest mcp init --client vscode

Astro docs MCP https://docs.astro.build/en/guides/build-with-ai/#visual-studio-code

https://github.com/blizzy78/mcp-task-manager

https://github.com/github/awesome-copilot


https://github.com/github/awesome-copilot/blob/main/agents/simple-app-idea-generator.agent.md

https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering 

A few design decisions worth noting for your session, all grounded in your own sprint learnings:
​
No model specified — the frontmatter omits model entirely, so each attendee's currently selected model is used
​
Read requirements first is mandatory, not advisory — "do not rely on memory, read the file" guards against the confident-but-wrong pattern you saw with your developer agent in Sprint 6

Report before handoff — the workflow makes writing to docs/product-owner/ a hard prerequisite for showing the handoff button, so the artefact trail is always there when QA or the retro-facilitator needs it

The handoff prompt is self-contained — it tells the QA agent where to find the stories and what to do, so the transition works even if the chat history is long or has scrolled out of context