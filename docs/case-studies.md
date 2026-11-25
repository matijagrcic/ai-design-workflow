# Public examples

These teams demonstrate individual pieces of the proposed workflow. Use the examples to compare ownership, tooling and validation choices for your own system.

## Figma tokens, component distribution and agent rules

**Visma Advantage.** Product designer Cătălin Șandru describes a design system spanning three sibling brands. Designers author tokens in Figma, a build turns them into CSS, and engineers install 49 themed components from a shadcn registry. A consumer-repo `AGENTS.md` tells agents how to use the registry and semantic tokens. The case study shows Claude Code adding a “Request quote” action with the approved button. The team runs browser checks with Vitest and Playwright and uses Chromatic for visual regression. [Implementing designer's case study](https://catasandru.com/advantage-ds-case-study.html)

**Sitecore Blok.** Sitecore publishes components and a theme through its public `@blok` shadcn registry. Engineers can inspect the component source and see how Sitecore exposes registry discovery through shadcn MCP. [Blok documentation](https://blok.sitecore.com/) · [MCP setup](https://blok.sitecore.com/mcp) · [Source](https://github.com/Sitecore/blok)

**Cloudflare Kumo.** Cloudflare's code-based design system uses Base UI primitives, semantic tokens, a component registry, live documentation and an agent design skill. Its Figma plugin generates design assets from the system, including variables, components and icons. This is a model for automating Figma library updates when maintaining them by hand becomes expensive. [Kumo documentation](https://kumo-ui.com/) · [Source and Figma plugin](https://github.com/cloudflare/kumo) · [Design skill](https://kumo-ui.com/skill/) · [Cloudflare's internal AI engineering stack](https://blog.cloudflare.com/internal-ai-engineering-stack/)

## Designers iterating on a working product

**Vercel Ship 2025.** The team mapped the registration flow in Figma, used v0 and its design system to prototype registration, schedule and gallery interactions, then shared live prototypes on the first day. Vercel also describes how registries make existing components available to AI prototyping tools. [Ship case study](https://vercel.com/blog/designing-and-building-the-vercel-ship-conference-platform) · [Design engineering at Vercel](https://vercel.com/blog/design-engineering-at-vercel) · [AI prototyping with design systems](https://vercel.com/blog/ai-powered-prototyping-with-design-systems)

**Linear.** During an interface refresh, the team used Claude Code to build an in-app tool for changing color tokens. Teammates tried palettes in the running product and imported the chosen values into Figma as JSON. Feature flags let the team compare changes with the previous interface as it worked. [Linear's design refresh](https://linear.app/now/behind-the-latest-design-refresh)

## Measuring component reuse

**Coinbase Code Connect experiment.** Coinbase evaluated whether giving an agent links to real production components improved one implementation task. The evaluation held the design, prompt and model constant and reset the codebase between runs. Across three runs it reported 22.3% less implementation time, 11.5% fewer tokens and 22.5% lower cost on average. [Coinbase experiment on Figma's blog](https://www.figma.com/blog/how-coinbase-used-code-connect-to-shrink-token-costs/) · [Coinbase design system agent resources](https://cds.coinbase.com/getting-started/ai-overview)

**Coinbase internal tool pilot.** In a separate production pilot, Coinbase gave an agent Figma screenshots, a reference implementation, rules and prompt templates. The first feature took four days against the team's usual two-to-four-week estimate. That figure included frontend and backend work. [Coinbase engineering write-up](https://www.coinbase.com/blog/automating-figma-to-code-at-coinbase)

## Visual validation in CI

**GitHub Primer.** Primer publishes product components such as PageHeader and DataTable. Its React testing guide describes Playwright visual regression and accessibility checks for component stories. [PageHeader](https://primer.style/product/components/page-header/) · [DataTable](https://primer.style/product/components/data-table/) · [Primer testing guide](https://github.com/primer/react/blob/main/contributor-docs/testing.md)
