# AI design workflow

Our proposed workflow for designing in Figma and building with a shared shadcn/ui design system. Designers lead brand, creative direction and UX. Designers and engineers then work together in the browser, using real components to refine the product.

Figma is our workspace for exploration, user journeys, screen design and review. The versioned theme and component source define the implemented design system. Approved Figma decisions inform the first implementation and later changes.

## The workflow

| Step | What we do | What we carry forward |
| --- | --- | --- |
| 1. Explore in Figma | Compare directions, develop the visual identity, map journeys and design screens. Agree on color, type, spacing and radius. | Reviewed frames, interaction notes and named design tokens |
| 2. Build the foundation with shadcn Create | Choose a preset and translate the approved decisions into semantic CSS variables and primitive styles. | A versioned theme and component configuration |
| 3. Publish to a private shadcn registry | Package the theme, approved primitives, product components, layouts and blocks for reuse across apps. | Installable items under a namespace such as `@company` |
| 4. Give agents project context | Document design rules, component APIs, examples and approved paths. Give agents registry discovery where useful. | Product-repo instructions and a live component reference |
| 5. Compose and review in the browser | Use Claude Code or Codex to assemble real components. Designers and engineers review layout, content and behavior in working previews. | A reviewed preview and implementation diff |
| 6. Validate with Playwright | Test interactions, responsive layouts and keyboard flows. Compare screenshots with reviewed baselines in CI. | Passing checks and approved visual changes |

## Start here

- **Designers** can use the [Figma and shadcn guide](docs/figma-and-shadcn.md) to decide when a Figma kit will help and how to keep components aligned.
- **Design system maintainers** can use the [code-to-Figma guide](docs/code-to-figma.md) to see how Cloudflare generates editable components from code and how to pilot the approach with shadcn.
- **Engineers** can use the [implementation guide](docs/implementation.md) for the theme, private registry, agent setup and visual checks.
- **Product teams** can run the [first pilot](docs/pilot.md) on one resource page and use the included PR checklist.
- **Anyone introducing the workflow** can share the [public case studies](docs/case-studies.md) with the team.

## Ownership

- **Design** owns the creative direction, UX and visual review of working previews.
- **Engineering** owns the implementation, registry delivery and automated checks.
- **Design and engineering together** approve shared tokens, component variants and intentional changes to screenshot baselines.

This repository is a playbook with sample configuration and test snippets. Apply them in a product repository when running the pilot.
