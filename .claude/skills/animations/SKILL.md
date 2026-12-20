---
name: animations
description: Use when adding or changing scroll animations or hover effects (WOW.js and animate.css).
---
# Animations

- WOW.js is initialized inline in `index.html` L175-L177 (`new WOW().init();`).
- To animate on scroll, add `wow` plus an animate.css 3.5.2 class: `class="wow bounceInUp"`. Without `wow` the class does nothing.
- Classes in use: `bounceInRight`, `pulse`, `bounce`, `lightSpeedIn`, `rollIn`, `bounceInUp`, `bounceInDown`, `shake`.
- Hover pattern: 0.5s `transition`; team images use `transform: scale(1, 1.09)` with an orange bottom border (`css/style.css` L94-L101).
- Don't add new animation libraries. Consider `prefers-reduced-motion` (T-003).
