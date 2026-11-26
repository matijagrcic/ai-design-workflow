# Public examples

Last verified: **2026-11-26**.

These public accounts demonstrate individual pieces of the proposed workflow. They document specific projects, libraries or experiments; they do not establish that every team at a company follows the same process or uses our exact stack. Use current product documentation for tool capabilities and plan access, since older case studies can retain outdated limits.

For our operating procedures, see [components to Figma](components-to-figma.md) and [Figma to components](figma-to-components.md).

## Figma tokens, component distribution and agent rules

**Visma Advantage, 2025–2026.** In a first-person case study, product designer Cătălin Șandru describes Advantage as one of three sibling design systems with separate codebases. Its tokens originate in Figma through Tokens Studio, are versioned in Git and become CSS through a build. Engineers install 49 themed components from a shadcn registry. Consumer-repo instructions guide agents toward existing components and semantic tokens. The author describes browser tests with Vitest and Playwright and visual regression with Chromatic. This is an implementer's account of one system, not an independent evaluation of Visma's entire development process. [Implementing designer's case study](https://catasandru.com/advantage-ds-case-study.html)

**Sitecore Blok.** Sitecore publishes components and a theme through its public `@blok` shadcn registry. Engineers can inspect the component source and see how Sitecore exposes registry discovery through shadcn MCP. [Blok documentation](https://blok.sitecore.com/) · [MCP setup](https://blok.sitecore.com/mcp) · [Source](https://github.com/Sitecore/blok)

**Cloudflare Kumo.** Cloudflare's code-based design system uses Base UI primitives, semantic tokens, a component registry, live documentation and an agent design skill. It syncs theme variables to Figma and uses a plugin with component-specific generators to create editable Figma variants. This is an architectural reference for a maintained generator, not a general React-to-Figma compiler. [Generator architecture](code-to-figma.md) · [Kumo Figma guide](https://kumo-ui.com/figma/) · [Design skill](https://kumo-ui.com/skill/) · [Cloudflare's internal AI engineering stack](https://blog.cloudflare.com/internal-ai-engineering-stack/)

## Designers iterating on a working product

**Vercel Ship 2025.** The team mapped the registration flow in Figma, used v0 and its design system to prototype registration, schedule and gallery interactions, then shared live prototypes on the first day. Vercel also describes how registries make existing components available to AI prototyping tools. [Ship case study](https://vercel.com/blog/designing-and-building-the-vercel-ship-conference-platform) · [Design engineering at Vercel](https://vercel.com/blog/design-engineering-at-vercel) · [AI prototyping with design systems](https://vercel.com/blog/ai-powered-prototyping-with-design-systems)

**Linear, March 2026.** During an interface refresh, the team used Claude Code to build an in-app tool for changing color tokens. Teammates tried palettes in the running product and imported the chosen values into Figma as JSON through a designer-built plugin. Feature flags supported incremental changes and comparison with the previous interface. This example shows that an approved change can originate in code and flow back to Figma. [Linear's design refresh](https://linear.app/now/behind-the-latest-design-refresh)

## Measuring component reuse

**Coinbase Code Connect experiment, September 2026.** Coinbase evaluated whether supplying mappings to production components improved one implementation task. It held the design, prompt and model constant and reset the codebase between runs. Across three runs, the reported averages were 22.3% less implementation time, 11.5% fewer tokens and 22.5% lower cost. These are results from a small, task-specific evaluation, not expected savings for every team. The useful practice is to evaluate component reuse and design adherence on your own tasks, with and without mappings and agent rules. [Coinbase experiment on Figma's blog](https://www.figma.com/blog/how-coinbase-used-code-connect-to-shrink-token-costs/) · [Coinbase design system agent resources](https://cds.coinbase.com/getting-started/ai-overview)

**Coinbase internal tool pilot, June 2026.** In a separate pilot, Coinbase gave an agent Figma screenshots, a reference implementation, rules and prompt templates. The first feature took four days against the team's usual two-to-four-week estimate. That figure included frontend and backend work and is a team-reported pilot result, not a controlled benchmark. Their write-up also retains human review and emphasizes repetitive features as the best initial scope. [Coinbase engineering write-up](https://www.coinbase.com/blog/automating-figma-to-code-at-coinbase)

## Visual validation in CI

**GitHub Primer.** Primer publishes product components such as PageHeader and DataTable. Its React testing guide describes Playwright visual regression and accessibility checks for component stories. [PageHeader](https://primer.style/product/components/page-header/) · [DataTable](https://primer.style/product/components/data-table/) · [Primer testing guide](https://github.com/primer/react/blob/main/contributor-docs/testing.md)

## What we take from these examples

- **Make ownership explicit.** Advantage starts token authoring in Figma; Linear's refresh experiments in the product and sends approved values back. Our workflow can support both entry points while keeping one reviewed, versioned implementation.
- **Give agents actual components and good examples.** Registry discovery, usage mappings and project rules solve different problems and work together.
- **Keep designers involved in working previews.** Moving into code changes the medium for iteration; design review continues.
- **Measure our pilot.** Track component reuse, visual and interaction defects, review effort and time to a reviewed preview. Use the published results as reasons to test the approach, not delivery promises.
