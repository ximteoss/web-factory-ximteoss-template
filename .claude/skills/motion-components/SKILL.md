---
name: motion-components
description: Motion and micro-interaction conventions for the factory's React sites (springs, scroll reveals, tactile feedback, reduced motion). Use when writing animated React components in this template. Hallmark's rules win if they conflict.
user-invocable: false
---

# Organic motion and micro-interactions

1. **Reduced motion first:** wrap the app in `<MotionConfig reducedMotion="user">`. Without that, no animation ships.
2. **Spring physics:** prefer tactile springs (`transition={{ type: "spring", stiffness: 280, damping: 26 }}`) over linear easings.
3. **Scroll reveals:** major sections may use `initial={{ opacity: 0, y: 20 }} whileInView={{ opacity: 1, y: 0 }} viewport={{ once: true, margin: "-60px" }}`. Never hide content that matters for SEO or for users without JavaScript.
4. **Tactile feedback:** subtle lift and press states (`whileHover={{ y: -3 }}`, `whileTap={{ scale: 0.98 }}`) on interactive cards and primary CTAs only.
5. **Restraint:** one idea per screen. If Hallmark's direction calls for less motion, use less.
6. Check the installed package (`framer-motion` or `motion`) and its current import path with Context7 before writing code.
