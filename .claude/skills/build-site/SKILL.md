---
name: build-site
description: Runs the 7-phase web factory pipeline (research, copy, design, build, responsive, security, QA) for a client, with Impeccable as design authority, GSAP/Lenis/Motion for motion and a tel:-only booking CTA.
argument-hint: "<client brief: URLs, Instagram, location, business, tone, languages>"
disable-model-invocation: true
---

# /build-site

Client input and constraints: $ARGUMENTS

Follow `CLAUDE.md`. Run the phases below **in order, one subagent at a time, never in parallel**. Before each phase, check that the previous phase's output file exists; if it does not, stop and tell the user.

1. **Research:** invoke the `01-research` subagent with the full client input. It writes `harness/client-briefing.md` and `harness/pending.md`.
2. **Copy:** invoke `02-copywriter` with the requested language(s). It writes `harness/copy-deck.md`.
3. **Design (the only pause):**
   1. Invoke `03-designer` in mode "options". It writes `harness/design-options.md` with three directions (palette, type pair, motion tier, signature moment, icon weight).
   2. Show the user the three directions and the recommendation, and ask them to choose one, ask for new options, or describe a custom direction. **Wait for the answer.**
   3. Invoke `03-designer` in mode "spec" with the user's choice. It writes `PRODUCT.md`, `DESIGN.md` and `harness/design-spec.md` (with per-section motion choreography for 375 and 1440 px).
4. **Build:** invoke `04-architect`. It builds the site and its motion in `src/` and `public/`, and runs Impeccable `critique` on the hero.
5. **Responsive:** invoke `05-responsive`. It polishes every section from 320 to 1920 px and writes `harness/responsive-report.md` and `harness/screenshots/responsive/`.
6. **Security:** invoke `06-security`. It hardens the code, headers and dependencies and writes `harness/security-report.md`.
7. **QA:** invoke `07-qa-auditor`. It runs every quality gate and writes `harness/qa-report.md` and `harness/screenshots/`.

When the pipeline ends, tell the user, in Spanish:
- what was built and the result of each quality gate;
- the full list of `[PENDIENTE: …]` facts and `[REVISAR: …]` legal texts;
- the next step.

Do not commit, push or deploy without the user's explicit confirmation.
