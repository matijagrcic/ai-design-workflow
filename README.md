# AI design workflow

**Documentation checked: 26 November 2026.** Current capabilities are linked to primary sources in each guide. Recheck access, beta status and CLI behavior when adopting or upgrading the tools.

Our proposed workflow for designing in Figma and building with a shared shadcn/ui design system. Designers lead brand, creative direction and UX. Designers and engineers then work together in the browser, using real components to refine the product.

Figma is our workspace for exploration, user journeys, screen design and review. The versioned theme and component source define the implemented design system. Approved Figma decisions inform the first implementation and later changes.

## The workflow

| Step | What we do | What we carry forward |
| --- | --- | --- |
| 1. Explore in Figma | Compare directions, develop the visual identity, map journeys and design screens. Agree on color, type, spacing and radius. | Reviewed frames, interaction notes and named design tokens |
| 2. Establish the implemented foundation | Inspect existing components, or use shadcn Create for a starting preset. Map exact approved values to semantic tokens and styles. | A versioned theme, component APIs and token mapping |
| 3. Distribute shared components | Use a private shadcn registry for source distribution; use a versioned package where components need central updates. | Reviewed releases and an explicit consumer upgrade policy |
| 4. Give agents project context | Document design rules, component APIs, examples and approved paths. Give agents registry discovery where useful. | Product-repo instructions and a live component reference |
| 5. Compose and review in the browser | Use Claude Code or Codex to assemble real components. Designers and engineers review layout, content and behavior in working previews. | A reviewed preview and implementation diff |
| 6. Validate with Playwright | Test interactions, responsive layouts and keyboard flows. Compare screenshots with reviewed baselines in CI. | Passing checks and approved visual changes |

Designers can return to Figma at any point. When native canvas components help, maintain a companion library from the implemented system and map it back to code. This is a reviewed loop, not a one-time handoff or automatic bidirectional synchronization.

## Start here

- **Designers** can use the [Figma and shadcn guide](docs/figma-and-shadcn.md) to decide when a Figma kit will help and how to keep components aligned.
- **Teams sharing a Figma library** can follow the steps to invite designers, build screens with linked instances and accept published updates. [Share a published library with designers](docs/figma-and-shadcn.md#share-a-published-library-with-designers)
- **Components → Figma:** use the [export and native-library guide](docs/components-to-figma.md) for tokens, screen capture, reusable components, access requirements and update checks.
- **Figma → components:** use the [implementation and mapping guide](docs/figma-to-components.md) for design context, reuse, token transfer, current Code Connect templates and acceptance criteria.
- **Engineers** can use the [implementation guide](docs/implementation.md) for the theme, private registry, agent setup and visual checks.
- **Design system maintainers** can use the [custom-generator guide](docs/code-to-figma.md) when repeatable generation justifies Cloudflare-style tooling.
- **Product teams** can run the [first pilot](docs/pilot.md) on one resource page and use the included PR checklist.
- **Anyone introducing the workflow** can share the [public case studies](docs/case-studies.md) with the team.

## Ownership

- **Design** owns the creative direction, UX and visual review of working previews.
- **Engineering** owns the implementation, registry delivery and automated checks.
- **Design and engineering together** approve shared tokens, component variants and intentional changes to screenshot baselines.

For our default workflow, committed theme and component source define the shipped system. If a team chooses a versioned token repository instead, generate the theme from it and document that ownership. Keep proposed design changes distinguishable from approved implementation changes.

## What the tools do

| Tool or artifact | Responsibility |
| --- | --- |
| Figma | Exploration, screen design, collaborative review and optional native component library |
| shadcn Create and theme CSS | Starting configuration and implemented visual tokens |
| Registry or shared package | Distribution of approved components and patterns |
| Repository instructions, skills and MCP | Product rules, tool guidance and access to relevant design/component context |
| Code Connect | Mappings from Figma components to real code usage; see the [mapping guide](docs/figma-to-components.md#5-add-code-connect-when-repeated-implementation-justifies-it) |
| Browser previews and Playwright | Human design review, behavior checks and regression protection |

Start with one screen and a small component set. A paid Figma kit, custom generator and fully populated registry are optional, independent investments. This repository is a playbook with sample configuration, prompts and test snippets; it does not implement the application, registry or synchronization scripts. Apply its examples in a product repository when running the pilot.
