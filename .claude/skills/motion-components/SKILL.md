---
name: motion-components
description: The factory's motion conventions for React sites - GSAP + ScrollTrigger + SplitText, a single Lenis instance, Motion for component springs, CSS scroll-driven reveals, the 3-tier motion budget, reduced motion, and animated component registries (React Bits, Magic UI, Animate UI). Use when writing animated React components in this template. Impeccable's rules win if they conflict.
user-invocable: false
---

# Motion in the factory

Read `CLAUDE.md` (quality floor, motion budget) and the chosen tier in `harness/design-spec.md` first. Check every API below with Context7 before writing code; versions move.

## Which tool for what

| Need | Tool |
|---|---|
| Section reveals, simple fades on scroll (Base tier) | CSS `animation-timeline: view()` with `animation-range`, wrapped in `@supports` and `@media (prefers-reduced-motion: no-preference)` |
| Page and state changes | View Transitions API (`document.startViewTransition`) with a no-op fallback |
| Pinned / scrubbed sections, sequenced timelines, parallax, marquees (Premium tier) | GSAP + ScrollTrigger, via `useGSAP` from `@gsap/react` |
| Split headings | GSAP SplitText (`autoSplit`, revert on cleanup) |
| Smooth scroll | Lenis, one instance, synced to ScrollTrigger |
| Hover, press, layout and presence of a component | Motion (`motion/react`): springs, `whileHover`, `whileTap`, `AnimatePresence` |
| Signature moment | Canvas frame-scrub driven by a ScrollTrigger, shader or 3D, as the spec says |

Do not mix GSAP and Motion on the same element.

## Setup

1. **Reduced motion first.** Wrap the app in `<MotionConfig reducedMotion="user">`. Put every GSAP animation inside `gsap.matchMedia()` with a `(prefers-reduced-motion: no-preference)` branch; the reduce branch sets the static end state. Lenis is not started when reduce is on.
2. **GSAP in React.** `gsap.registerPlugin(useGSAP, ScrollTrigger, SplitText)` once at module level. Each animated component calls `useGSAP(() => { … }, { scope: ref })`; never create tweens outside it, so everything reverts on unmount. Use `contextSafe` for event handlers.
3. **Lenis.** One instance in a top-level provider: `lenis.on('scroll', ScrollTrigger.update)`, `gsap.ticker.add((t) => lenis.raf(t * 1000))`, `gsap.ticker.lagSmoothing(0)`; remove the ticker callback and call `lenis.destroy()` on unmount. Do not use ScrollSmoother alongside Lenis.
4. **No-JS content.** Hidden start states are set by script (`gsap.set`, `initial` in Motion), never by default CSS, so the page reads fully without JavaScript.

## Rules

- Animate only `transform`, `opacity`, `clip-path` and `filter`. Never `width`, `height`, `top`, `left`; never `transition: all`.
- Springs for interactive feedback (`{ type: "spring", stiffness: 280, damping: 26 }` as a starting point); custom easings (`power3.out`, `expo.out`) for scroll choreography. Durations: micro-interactions 120–250 ms, reveals 400–800 ms.
- Lift and press states (`whileHover={{ y: -3 }}`, `whileTap={{ scale: 0.98 }}`) on interactive cards and primary CTAs only.
- One signature moment per site. Restraint everywhere else.
- Phones get motion too: lighter assets, shorter pins, a 9:16 frame sequence for a frame-scrub; never pin longer than the content needs.
- `will-change` only during an animation, never left on permanently.
- Run `review-animations` and `animation-performance` on your work before handing over.

## Component registries

Install through the `shadcn` MCP server or `npx shadcn@latest add <registry-item>` (check the exact item name in the registry first), then restyle to the site's tokens and check its motion against the rules above.

- **React Bits** (`@react-bits`): text and background effects.
- **Magic UI**: marquees, number tickers, animated backgrounds.
- **Animate UI**: animated primitives and icons.

React Bits and Animate UI are licensed with the Commons Clause: fine to use in client sites, **never resell the components themselves** (for example as a template or component pack).
