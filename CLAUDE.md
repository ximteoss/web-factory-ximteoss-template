# Web Factory — Claude Code orchestrator

This repository is a **template**. It turns a client brief (URLs, photos, Instagram, location, what the business does and how its people are) into a production-ready website. Client code never goes back into the template: each client lives in its own repository created from it.

## Stack

- React 19 + Vite + TypeScript (strict) + Tailwind CSS v4, in `src/`.
- Animation: Motion (currently installed as `framer-motion`). GSAP only when it adds something Motion cannot do. Always respect `prefers-reduced-motion`.
- Icons: Lucide. Never emojis as icons.
- Components: shadcn/ui through the `shadcn` MCP server.
- Hosting: Cloudflare Workers Static Assets.
- Before using any library or API, check its current version and docs with the `context7` MCP server or the official documentation. Never rely on memory for versions.

## Design authority

**Hallmark (`.claude/skills/hallmark/`) is the visual authority for client websites.** Its rules win over any other design skill, plugin or habit. Do not use `frontend-design` or similar skills in this template.

## Pipeline — `/build-site`

Run `/build-site <client brief>`. The phases always run **in order, one at a time, never in parallel**. Each phase is a subagent in `.claude/agents/`:

| Phase | Subagent | Reads | Writes |
|---|---|---|---|
| 01 Research | `01-research` | client input | `harness/client-briefing.md` |
| 02 Copy | `02-copywriter` | briefing | `harness/copy-deck.md` |
| 03 Design | `03-designer` | briefing, copy deck | `harness/design-options.md`, then `harness/design-spec.md` |
| 04 Build | `04-architect` | spec, copy deck | `src/`, `public/` |
| 05 Responsive | `05-responsive` | spec, built site | `src/` fixes, `harness/responsive-report.md` |
| 06 Security | `06-security` | built site, dependencies | `src/`, `public/_headers`, `harness/security-report.md` |
| 07 QA | `07-qa-auditor` | everything | `harness/qa-report.md`, `harness/screenshots/` |

Hallmark requires two design reviews in fresh context: `04-architect` starts the read-only `hallmark-reviewer` subagent for the **hero review**, and `07-qa-auditor` starts it for the **finish review**. Each runs in the foreground, one at a time; no other agent may start subagents.

**The only pause is after phase 03's options:** the main session shows the dealt directions to the user and waits for their choice. Subagents cannot ask the user anything, so the main session owns that pause.

## Non-negotiable rules

1. **Facts are never invented.** Address, hours, menu, prices, phone, social handles: only from the client or verified public sources. A missing fact becomes `[PENDIENTE: <what is missing>]` in the copy and is listed in `harness/pending.md`.
2. **No fabricated proof.** No invented testimonials, ratings, customer counts, awards or years in business.
3. **Images:** first the client's own photos (with their permission), then openly licensed libraries (Hallmark's photo library or banks with a clear licence). Never a generic photo that pretends to be the client's venue.
4. **Research grounding:** inspect public URLs with the `playwright` MCP server. For sites behind a login (Instagram), use Claude in Chrome with the user's session, read-only, public client content only.
5. **No Lorem ipsum.** Copy that is not a fact may be written in the brand's tone; facts follow rule 1.
6. **No online ordering by default.** Booking is a call: the main call-to-action is a `tel:` link to the business, with the number visible. No cart, checkout, order, takeaway or delivery buttons. Online ordering is a paid extra, built only when the user explicitly asks for it.
7. **Clean state:** replace the Vite boilerplate in `src/` completely; every import, type and asset must resolve.

## Language and i18n

- Internal reasoning, file comments, agents and skills: English.
- Client-facing copy and metadata: the language(s) the user asks for; Spanish by default.
- Several languages: React Context + translation dictionaries in `src/i18n/`, plus an accessible language switcher in the navigation.

## Quality gates (nothing ships without them)

- `npm run build` with no errors; zero console errors.
- Hallmark `sloplint` with zero `FAIL`.
- Lighthouse mobile ≥ 90 in performance, accessibility, best practices and SEO.
- WCAG 2.2 AA: contrast, visible focus, keyboard navigation, descriptive `alt`.
- Local SEO: metadata, Open Graph, `schema.org` (`Restaurant` or `LocalBusiness`) JSON-LD, sitemap, Google Maps link.
- Responsive check at 375, 768, 1280 and 1920 px, with screenshots.

## Legal and security (Spain)

- Legal notice (LSSI-CE) and privacy policy (GDPR) pages, marked `[REVISAR: texto legal plantilla]` for human review.
- No analytics or non-essential cookies unless requested; if added, an AEPD-compliant consent banner.
- Self-hosted fonts only; never load fonts from Google's servers.
- Forms: only essential fields, Cloudflare Turnstile, no secret keys in browser code.
- Security headers (CSP, HSTS, `X-Content-Type-Options`, `Referrer-Policy`) in `public/_headers`.
- Secrets out of Git; never open or print `.env`. Run `npm audit` before delivery. Do not install unknown packages without telling the user.

## Always ask before

`git push`, any deployment, deleting anything outside `src/`, buying a domain, and anything the client will see.
