# web-factory-ximteoss-template

Template for client websites built with Claude Code. Each client gets its own repository created from this template; client code never comes back here.

## What is inside

- **Stack:** React 19, Vite, TypeScript (strict), Tailwind CSS v4.
- **Motion:** GSAP + `@gsap/react` (ScrollTrigger, SplitText), Lenis, Motion (`motion/react`), CSS scroll-driven animations and View Transitions, organised in three tiers (Base, Premium, Signature).
- **Icons:** Phosphor (`@phosphor-icons/react`).
- **Design authority:** [Impeccable](https://github.com/pbakaus/impeccable) (Apache-2.0), installed at project scope in `.claude/skills/impeccable/`.
- **Animation skills:** [greensock/gsap-skills](https://github.com/greensock/gsap-skills) and selected [emilkowalski/skills](https://github.com/emilkowalski/skills) (both MIT), copied into `.claude/skills/` with their `LICENSE` files and pinned in `skills-lock.json`.
- **MCP servers** (`.mcp.json`): `playwright`, `context7`, `shadcn`, `chrome-devtools`.

## Pipeline

Run `/build-site <client brief>` in Claude Code. Seven phases run in order, one at a time: research, copy, design (the only pause: you choose one of three directions), build, responsive, security and QA. The rules, quality floor, motion budget and quality gates are in [`CLAUDE.md`](CLAUDE.md); each phase is a subagent in `.claude/agents/`.

## Commands

```bash
npm install
npm run dev
npm run build
npx impeccable detect src/
```

## Licences of third-party pieces

- Impeccable: Apache-2.0. GSAP skills and Emil Kowalski's skills: MIT. Keep each `LICENSE` file in its skill folder.
- GSAP: free Standard licence.
- React Bits and Animate UI components (Commons Clause): use them in client sites, never resell the components.
