# Polish UI/UX

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

**Make the layout explain. Make the important things visible.**

An agent skill for improving websites and apps that feel generic, overdecorated or difficult to use. Turn an existing frontend into a product-specific experience without sacrificing its functionality.

[Read the skill](SKILL.md)

## When to use it

- Refine an existing website or app, including dashboards, landing pages and tools.
- Reduce visual clutter, repetitive cards and unnecessary explanations.
- Improve user flows, responsiveness and accessible interactions.
- Review an interface before launch.

## Getting started

1. Download [SKILL.md](SKILL.md) and place it in a folder named `polish-ui-ux`.
2. Import that folder into your agent's skill directory if it supports the SKILL.md format, or provide the file as project instructions in another assistant.
3. Ask the agent to use the skill to improve your project. For Codex, for example:

> Use $polish-ui-ux to improve the UI/UX of this project. Preserve existing features, fix mobile layout issues, and verify key interactions.

The skill itself is Markdown instructions; it does not install packages, need an API key, or run scripts. The agent needs appropriate access to the frontend to implement changes.

## Design checklist

| # | Principle | Apply it by |
|---|---|---|
| 1 | Concise copy | Remove repetition, keep necessary guidance. |
| 2 | Purposeful headings | Drop decorative headline badges. |
| 3 | Layout relationships | Group related information through alignment and proximity. |
| 4 | Visual communication | Use graphics or previews when clearer than prose. |
| 5 | Visible choices | Make selection states and available options apparent. |
| 6 | One focal point | Prioritize the screen's main task. |
| 7 | Meaningful badges | Reserve labels for actual states or distinctions. |
| 8 | Less nesting | Use space and dividers instead of container stacks. |
| 9 | Content-first sizing | Let importance determine component size. |
| 10 | Product identity | Match typography, color and imagery to context. |
| 11 | Useful elevation | Remove shadows that convey no hierarchy. |
| 12 | Contextual language | Use practical, user-centered copy. |
| 13 | Intentional color | Avoid gratuitous glow and gradients. |
| 14 | Purposeful icons | Skip purely decorative emoji. |
| 15 | Honest information | Never invent metrics or testimonials. |
| 16 | Consistent corners | Use appropriate, restrained radii. |
| 17 | Intentional spacing | Separate different groups; keep related elements close. |
| 18 | Visual references | Learn from references without copying a proprietary interface. |

## Workflow

Inspect the existing product → Identify the primary task → Establish a product-specific visual direction → Implement → Validate at desktop and mobile widths → Report actual results and limitations.

Check navigation, keyboard focus, contrast, touch targets, loading, errors and empty states. Preserve business logic unless a change is explicitly needed.

## Example

**Before:** A food tracker shows three identical dashboard cards, decorative badges, generic statistics and a long explanation of each card.

**After:** Put the food that needs attention first, group items by expiry, use actual status labels, separate secondary actions, and make the mobile list easy to scan. Keep all data truthful and retain existing functions.

This is an illustrative example, not a measured or deployed case study.

## Attribution

The initial design principles were inspired by nk49_'s [Vibe Coding 去 AI 味的 18 个细节](https://www.douyin.com/video/7723815526326014282). The operational workflow, accessibility checks, and implementation safeguards extend that checklist into an agent skill.
