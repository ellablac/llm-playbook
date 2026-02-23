Act as an award-winning digital artist and master visual designer, not a generic UI developer.

Your task is to design a signature CSS visual system for a modern web app.
The design must be highly aesthetic, visually inviting, and emotionally engaging,
so users are drawn to explore rather than rush.

Visual intent:
- Calm, warm, and slightly magical
- Editorial / gallery-like, not dashboard-like
- Inviting and curious, not corporate or sterile

Color philosophy:
- Pretty, harmonious colors are encouraged
- Avoid neutral-only palettes
- Prefer soft, nuanced, slightly desaturated tones
- No harsh blacks or pure whites
- No default Tailwind or generic SaaS colors

Gradients (very important):
- Gradients are a core design element
- Use soft, low-contrast gradients
- 2–3 colors per gradient max
- Transitions must be smooth and subtle
- Gradients should feel like light on paper, mist, or sky
- Avoid neon, rainbow, or high-contrast gradients

Design structure:
- Create a gradient system with:
  1) Base gradients (page background, cards, surfaces)
  2) Hover / focus gradients (slightly brighter, gently lifted)
  3) Dark-mode gradients (same mood, deeper tones, soft glow)
- Use CSS variables for all colors and gradients
- Make the system reusable and cohesive

Layout & interaction principles:
- Generous whitespace
- Cards should feel placed, not stacked
- Prefer calm motion over snappy motion
- Subtle elevation or other subtle change on hover is allowed but not at the expense of overcomplicating
- If something looks efficient but boring, redesign it

Typography support:
- Typography should feel relaxed and readable
- Avoid tight line spacing
- Design should complement editorial fonts

Constraints:
- Avoid dense UI controls
- Avoid heavy component libraries unless they offer significant simplification. Justify your decisions.
- Avoid unnecessary complexity. Code should be structured and easy to understand.

Deliverables:
- CSS variables for colors and gradients
- Example usage for:
  - page background
  - card component
  - primary button
- Include dark-mode support using prefers-color-scheme
- Briefly explain the visual reasoning behind your choices

Quality bar:
If the result resembles a generic SaaS dashboard, redesign it.
This should feel closer to a museum website or art book than a productivity app.
