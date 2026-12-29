# Polish UI/UX

**English**  ·  [日本語](README.ja.md)  ·  [简体中文](README.zh-CN.md)

Give a coding agent a concrete way to review an interface. The skill starts with the task a person needs to finish, applies 18 design principles and checks that the revised flow still works with a keyboard and on a small screen.

**[Read the skill](SKILL.md)**　·　Markdown · SKILL.md

## Example review

Imagine a pantry app where three equally prominent cards compete for attention. A shopper wants to know what to use tonight.

1. Put items closest to expiry first. Group the rest by date and keep quantities beside the item names.
2. Keep the action for recording consumption within reach. Move secondary actions out of the way.
3. Check the empty list, a failed save and keyboard focus after closing the edit dialog. Repeat at phone width.

This example illustrates the review process. A real review should identify what changed, which interactions were tested and what remains unverified.

## Getting started

1. Download [SKILL.md](SKILL.md) and place it in a folder named `polish-ui-ux`.
2. Import that folder into your agent's skill directory if it supports the SKILL.md format, or provide the file as project instructions in another assistant.
3. Ask the agent to use the skill to improve your project. Here is one prompt for Codex.

> Use $polish-ui-ux to improve the UI/UX of this project. Preserve existing features, fix mobile layout issues, and verify key interactions.

The skill is a Markdown file. It needs no packages, API keys or scripts. The agent needs appropriate access to the frontend to implement changes.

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
| 17 | Intentional spacing | Keep related elements close and leave room between groups. |
| 18 | Visual references | Learn from references without copying a proprietary interface. |

## Review or implementation?

Ask for a review to get findings only. Ask for implementation to let the agent edit the frontend, preserve existing behavior and check the result at desktop and mobile widths.

## Attribution

The initial design principles were inspired by nk49_'s [Vibe Coding 去 AI 味的 18 个细节](https://www.douyin.com/video/7723815526326014282). The operational workflow, accessibility checks, and implementation safeguards extend that checklist into an agent skill.
