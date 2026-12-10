# Loopo

**A free, open-source dashboard design system.** React + Tailwind CSS v4 components, light and dark tokens, and a matching Figma kit. MIT licensed.

![Loopo dashboard](.github/loopo.webp)

Loopo is a warm analytics system: soft hairline cards, pill buttons, orange data and Geist type. It was built from a real analytics product's screens, so the tokens, components and pages already work together.

It is one of the 11 design systems in [Ingot UI](https://ingotui.com). This one is free and open source.

## What's inside

| Folder | What it is |
|---|---|
| `tokens/` | `loopo.css` (every `--fu-*` token, light and dark) and `theme.css` (the Tailwind v4 bridge that turns the tokens into utilities like `bg-fu-surface`) |
| `components/` | 29 hand-built components: button, input, select, switch, tabs, dialog, dropdown menu, tooltip, KPI card, data table, donut, charts, sidebar nav and more |
| `blocks/` | 329 components generated from the Loopo Figma file and checked against it: cards, tables, modals, drawers, popovers, charts, forms, menus |
| `templates/` | 18 full pages: overview, analytics, audience, campaigns, automations, revenue, reports, settings, sign in, sign up and more |
| `vue/` | Vue 3 ports of a few blocks |

All 378 React components are also on [ingotui.com/systems/loopo](https://ingotui.com/systems/loopo) with live previews in light and dark.

## Use it

**Copy a file.** Every file in `blocks/` and `templates/` is self-contained: icons are inlined, no package to install. Copy it into your project and render it.

**Hand-built components.** These use the tokens and Tailwind v4:

1. Copy `tokens/loopo.css` and `tokens/theme.css` into your app and import them in your global CSS, after `@import "tailwindcss";`.
2. Copy the components you need from `components/` (they import `./cx`, `./icons` and `./chart-kit`, so copy those too).
3. Install the one dependency for the interactive ones: `npm i @base-ui/react`.

**Or with the CLI** (same components, also works with the shadcn CLI):

```bash
npx ingotui init
npx ingotui add kpi-card data-table
```

**Dark mode.** Put `data-theme="dark"` or `class="dark"` on any ancestor.

**Fonts.** Loopo uses [Geist](https://vercel.com/font). Load Geist Sans and Geist Mono in your app.

## Figma

The full Loopo kit is free on Figma Community: components with variables, light and dark, and the dashboard pages.
[Loopo on Figma Community](https://www.figma.com/community/file/1707021146274870386/loopo-free-dashboard-ui-kit-figma-react-code)

## For AI coding agents

Ingot UI has an MCP server, so Claude Code, Cursor, Codex or any MCP client can build screens from Loopo with real components instead of guessing:

```bash
claude mcp add --transport http ingot-ui https://mcp.ingotui.com/mcp
```

Setup for other agents: [ingotui.com/mcp](https://ingotui.com/mcp). The free plan includes 50 calls a day.

## More systems

Loopo is the free one. [Ingot UI](https://ingotui.com) has 10 more dashboard design systems (finance, spend, security, AI agents, email, CCTV monitoring, AI evals and more), with 4,128 components in code and Figma.

## Licence

MIT, see [LICENSE](LICENSE). Use it in personal and commercial projects, client work and products you sell. The icons are redrawn from open-licence sets; their notices are in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

The names, emails and companies in the sample data are made up.

Made by [Ingot UI](https://ingotui.com). Issues and pull requests are welcome.
