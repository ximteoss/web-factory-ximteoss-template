# Web Factory — Claude Code orchestrator

This repository is a **template**. It turns a client brief (URLs, photos, Instagram, location, what the business does and how its people are) into a production-ready website. Client code never goes back into the template: each client lives in its own repository created from it.

## Stack

- React 19 + Vite + TypeScript (strict) + Tailwind CSS v4, in `src/`.
- Animation: GSAP (`gsap` + `@gsap/react`, with ScrollTrigger and SplitText) for scroll choreography, Lenis for smooth scroll, Motion (`motion`, imported from `motion/react`) for component-level springs and presence. CSS scroll-driven animations and View Transitions for the base tier. Always respect `prefers-reduced-motion`.
- Icons: Phosphor (`@phosphor-icons/react`). Never emojis as icons.
- Components: shadcn/ui and compatible registries (React Bits, Magic UI, Animate UI) through the `shadcn` MCP server or `npx shadcn@latest add`.
- Hosting: Cloudflare Workers Static Assets.
- Before using any library or API, check its current version and docs with the `context7` MCP server or the official documentation. Never rely on memory for versions.

## Design authority

**Impeccable (`.claude/skills/impeccable/`) is the only design authority for client websites.** Its rules win over any other design skill, plugin or habit. Do not use `frontend-design` or similar skills in this template.

- Do not run `/impeccable init` in the template itself: `PRODUCT.md` and `DESIGN.md` are per client and are written in phase 03.
- Phase 03 writes `PRODUCT.md` and `DESIGN.md` for the client and plans the page with Impeccable `shape`.
- Phase 04 runs Impeccable `critique` on the hero before building the rest; phase 05 runs `adapt`; phase 07 runs `audit`.
- The detector is `npx impeccable detect src/`.
- Motion craft comes from the GSAP skills (`gsap-*`) and Emil Kowalski's skills (`emil-design-eng`, `animate`, `choreograph`, `animation-performance`, `review-animations`, `find-animation-opportunities`), plus `motion-components` for the factory's conventions. Where they disagree with Impeccable, Impeccable wins.

## Quality floor (every site, no exceptions)

- Colours, fonts, spacing and radii come from tokens (Tailwind v4 `@theme` in `src/index.css`); no hard-coded one-off values in components.
- Never `transition: all`. Never animate `width`, `height`, `top` or `left`; animate only `transform`, `opacity`, `clip-path` and `filter`.
- `:focus-visible` styles on every interactive control.
- Every animation has a `prefers-reduced-motion` fallback with a static, fully visible end state.
- Content is visible and readable without JavaScript; animations only enhance it.
- Never invented metrics, testimonials, ratings or awards.
- Main container capped at 1920 px and centred.
- `overflow-x: clip` on `html` and `body`.

## Motion budget

The designer chooses a tier per site in phase 03; QA measures it in phase 07. Mobile gets motion too (lighter assets), never a static page.

1. **Base (every site):** CSS scroll-driven reveals (`animation-timeline: view()`), hover and press states, View Transitions.
2. **Premium (default for clients):** GSAP ScrollTrigger pinned or scrubbed sections, SplitText headings, Lenis smooth scroll (a single instance synced to ScrollTrigger), subtle image parallax, marquees. Animate only `transform`, `opacity`, `clip-path` and `filter`.
3. **Signature moment (one per site):** a canvas frame-scrub video (ffmpeg frames as AVIF/WebP, a poster fallback, a separate 9:16 sequence for phones), a shader background, or 3D.

## Icons

Phosphor by default, in `light` or `duotone` weight, chosen in phase 03. One icon family per site. Never emojis as icons. Never generic sparkles or star icons as decoration.

## Pipeline — `/build-site`

Run `/build-site <client brief>`. The phases always run **in order, one at a time, never in parallel**. Each phase is a subagent in `.claude/agents/`:

| Phase | Subagent | Reads | Writes |
|---|---|---|---|
| 01 Research | `01-research` | client input | `harness/client-briefing.md` |
| 02 Copy | `02-copywriter` | briefing | `harness/copy-deck.md` |
| 03 Design | `03-designer` | briefing, copy deck | `harness/design-options.md`, then `PRODUCT.md`, `DESIGN.md`, `harness/design-spec.md` |
| 04 Build | `04-architect` | spec, copy deck | `src/`, `public/` |
| 05 Responsive | `05-responsive` | spec, built site | `src/` fixes, `harness/responsive-report.md` |
| 06 Security | `06-security` | built site, dependencies | `src/`, `public/_headers`, `harness/security-report.md` |
| 07 QA | `07-qa-auditor` | everything | `harness/qa-report.md`, `harness/screenshots/` |

The `impeccable-*` agents in `.claude/agents/` belong to the Impeccable skill; they are not pipeline phases. A phase may use one only when an Impeccable command it runs calls for it, in the foreground and one at a time; no phase starts any other subagent.

**The only pause is after phase 03's options:** the main session shows the three directions to the user and waits for their choice. Subagents cannot ask the user anything, so the main session owns that pause.

## Non-negotiable rules

1. **Facts are never invented.** Address, hours, menu, prices, phone, social handles: only from the client or verified public sources. A missing fact becomes `[PENDIENTE: <what is missing>]` in the copy and is listed in `harness/pending.md`.
2. **No fabricated proof.** No invented testimonials, ratings, customer counts, awards or years in business.
3. **Images:** first the client's own photos (with their permission), then openly licensed libraries or banks with a clear licence. Never a generic photo that pretends to be the client's venue.
4. **Research grounding:** inspect public URLs with the `playwright` MCP server. For sites behind a login (Instagram), use Claude in Chrome with the user's session, read-only, public client content only.
5. **No Lorem ipsum.** Copy that is not a fact may be written in the brand's tone; facts follow rule 1.
6. **Booking is a call.** The main call-to-action is a `tel:` link to the business, with the number visible. No online ordering, booking forms, cart, checkout, takeaway or delivery buttons, and nothing that needs a database.
7. **Clean state:** replace the Vite boilerplate in `src/` completely; every import, type and asset must resolve.

## Language and i18n

- Internal reasoning, file comments, agents and skills: English.
- Client-facing copy and metadata: the language(s) the user asks for; Spanish by default.
- Several languages: React Context + translation dictionaries in `src/i18n/`, plus an accessible language switcher in the navigation.

## Quality gates (nothing ships without them)

- `npm run build` with no errors; zero console errors.
- `npx impeccable detect src/` with no primary findings; Impeccable `audit` with no P0 or P1.
- Lighthouse mobile ≥ 90 in performance, accessibility, best practices and SEO (through the `chrome-devtools` MCP server).
- No layout shift and no long tasks while scrolling through the motion.
- WCAG 2.2 AA: contrast, visible focus, keyboard navigation, descriptive `alt`.
- Local SEO: metadata, Open Graph, `schema.org` (`Restaurant` or `LocalBusiness`) JSON-LD, sitemap, Google Maps link.
- Responsive check at 375, 768, 1280 and 1920 px, with screenshots.

## Legal and security (Spain)

- Legal notice (LSSI-CE) and privacy policy (GDPR) pages, marked `[REVISAR: texto legal plantilla]` for human review.
- No analytics or non-essential cookies unless requested; if added, an AEPD-compliant consent banner.
- Self-hosted fonts only; never load fonts from Google's servers.
- No forms by default. If the user asks for one: only essential fields, Cloudflare Turnstile, no secret keys in browser code.
- Security headers (CSP, HSTS, `X-Content-Type-Options`, `Referrer-Policy`) in `public/_headers`.
- Secrets out of Git; never open or print `.env`. Run `npm audit` before delivery. Do not install unknown packages without telling the user.

## Licences

- GSAP (including SplitText and ScrollTrigger) is free under its Standard licence; fine for client sites.
- React Bits and Animate UI components carry the Commons Clause: fine to use in client sites, never resell the components themselves.
- Keep the `LICENSE` file inside every third-party skill folder in `.claude/skills/`.

## Always ask before

`git push`, any deployment, deleting anything outside `src/`, buying a domain, and anything the client will see.
