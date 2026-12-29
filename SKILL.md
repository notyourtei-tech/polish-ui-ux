---
name: polish-ui-ux
description: Improve or audit website and app UI/UX with a distinctive, product-appropriate visual hierarchy and usable interactions. Use whenever the user requests 改善UI UX、优化UI/UX、界面优化、去AI味、优化网页设计、提升视觉质感、改善用户体验, or asks for UI polish, redesign, UX refinement, or a design review of an existing frontend. Also use for new frontends when the user asks for anti-template styling. Implement improvements directly when asked to change a project; audit only when asked for feedback.
---

# UI/UX 去 AI 味

Make information architecture and visuals do the explanatory work. Prioritize usability and product identity over decorative polish.

## Workflow

1. Inspect the existing project, routes, design system, components, and actual user workflows. Read project instructions. If possible, capture the current interface at desktop and mobile sizes; use supplied screenshots or references when available.
2. Identify the product's audience, primary task, key interaction per screen, and highest-impact usability problems. Preserve required content, functionality, and brand constraints. Identify an intentional visual direction based on the product and existing assets, not a generic template.
3. Implement the requested scope. Prefer cohesive shared tokens and component changes over isolated styling patches. Keep changes reversible and avoid replacing the framework, altering backend behaviour, or changing business logic without a task-specific reason.
4. Review against the 18 principles below. Apply each where it helps; do not remove essential status text, accessible labels, meaningful icons, or visual affordances in the name of minimalism.
5. Validate by running the relevant build/tests and interacting with key flows when tools permit. Inspect rendered screens at representative desktop and mobile widths; fix overflow, poor hierarchy, illegible contrast, inconsistent alignment, and unintended overlap. Check keyboard focus, labels, loading/error/empty states, navigation, and interactive controls. Never claim checks that were not performed.
6. Summarize actual improvements, relevant test results, remaining limitations, and any consequential design assumptions. If the user asked for implementation, do not stop at recommendations unless access or requested scope prevents editing.

## 18 design principles

| Principle | Practical action |
|---|---|
| 1. Cut redundant copy | Remove descriptions that merely repeat headings or surrounding UI; retain necessary instructions. |
| 2. Avoid decorative eyebrow labels | Eliminate unnecessary pill badges and kicker text above headlines. Keep meaningful section labels. |
| 3. Communicate relationships through layout | Group related content using alignment, proximity, position, and hierarchy rather than explanatory prose. |
| 4. Make information visual | Use relevant charts, illustrations, photos, diagrams, or direct comparisons where clearer than words; provide accessible equivalents. |
| 5. Make selections tangible | Use previews, selectable tiles, swatches, or meaningful controls when they help users understand choices; retain keyboard access and clear selected states. |
| 6. Choose one primary focus per screen | Establish a dominant task or focal element; subordinate secondary actions. |
| 7. Reserve badges for meaningful signals | Use them for genuine states, changes, warnings, or distinguishing information, not decoration. |
| 8. Remove unnecessary nested boxes | Use whitespace and dividers to separate content instead of multiple layers of bordered containers. |
| 9. Break monotonous card grids | Let content priority determine group sizes and layout; preserve consistent dimensions when comparisons require them. |
| 10. Fit the product | Choose typography, color, imagery, shape, and interaction style according to the product's purpose and users. |
| 11. Reduce unnecessary shadows | Use elevation for real hierarchy and affordance, not on every component. |
| 12. Write for the user's situation | Prefer concise, actionable, context-aware language over generic marketing promises and robotic filler. |
| 13. Avoid gratuitous gradients and glow | Use a restrained intentional palette; retain gradients only where they have a justified visual or functional purpose. |
| 14. Avoid decorative emoji | Prefer consistent, purposeful icons or actual imagery; keep emoji when user content or product context warrants them. |
| 15. Never fabricate metrics | Use verified data, clearly labeled examples or placeholders, and honest empty states. |
| 16. Moderate corner radii | Select consistent radii appropriate to the product and element; avoid making every container a pill. |
| 17. Vary spacing intentionally | Use a coherent spacing scale; tighter proximity within groups and more space between unrelated sections. |
| 18. Use visual references | When available, inspect relevant examples or user references and extract design principles; create an original identity rather than copying a proprietary interface. |

## UX quality gate

- Make the main task obvious without requiring a tutorial. Use recognizable, functional controls, clear labels, and responsive feedback.
- Preserve all needed interactions and navigation. Account for disabled, loading, validation, error, success, and empty states.
- Use accessible contrast, readable type, visible focus, semantic labels, logical tab order, and usable touch targets.
- Use real data and meaningful imagery. Do not introduce fake testimonials, fabricated counters, decorative metadata, or nonfunctional buttons.
- Do not force a uniform restrained aesthetic onto games, playful tools, or products whose identity calls for expressive color, illustration, or animation. Remove gratuitous treatment, not deliberate design.

Source inspiration: nk49_, “Vibe Coding 去 AI 味的 18 个细节”, https://www.douyin.com/video/7723815526326014282 (the published text checklist). The workflow and UX verification practices are additional implementation guidance.
