# Product design rules

Copy the rules below into the consuming repository's `AGENTS.md` and adjust them to match the product. Replace example paths and component names with actual ones. Link the canonical token source, component directory, registry/release, reference screens and real build/typecheck/test commands. Keep detailed examples in linked documentation so the instructions stay concise.

## Context and scope

- Inspect the existing source, component base and repository conventions before editing. Preserve the project's actual APIs.
- For a Figma task, record the exact frame/component URL, approved revision, target route and relevant themes/states. Use design context, variables and available code mappings alongside the screenshot.
- Reconcile differences between approved design intent and existing code explicitly. Bring consequential missing interaction decisions to design with a concrete proposed resolution.

## Components

- Check the app and shared registry for an existing component before creating one.
- Use shadcn primitives from `components/ui` and compose shared product components from them.
- Explain any primitive or shared API changes in the PR and update the component examples.

## Visual design

- Use semantic theme tokens for colors, type, spacing and radius.
- Use the approved typography roles, sizes and line heights for this product. Do not import another team's fixed font-size rule.
- Follow the product's existing density. Use cards where they group related content or actions.

## Product patterns

- Use PageHeader for resource pages, ResourceTable for listings and AppShell for shared navigation and layout.
- Use the shared loading, empty and error states and the established confirmation pattern for destructive actions.
- Put reusable changes in the shared component source and document how consumers can adopt them.

## Figma and shared releases

- Preserve semantic token names, aliases, modes and units. Document transformations between code and Figma.
- Update existing Figma main components and variables in place where possible; preserve identities and designer overrides. Treat removals/renames as migrations.
- Use current Code Connect template files for new mappings and validate their imports and prop values against source.
- Record component and token revisions. Registry consumers receive source copies; upgrades need reviewed diffs.
- Keep experimental design proposals separate from generated or published library assets.

## Validation

- Review the working screen at desktop and mobile widths in both themes.
- Verify keyboard navigation, focus visibility and important interactions.
- Run the relevant Playwright checks and review screenshot differences before updating baselines.
- Establish initial fidelity with designer review of the live implementation. Use browser screenshots as regression baselines in a consistent environment.
- Do not weaken assertions, remove checks or accept new snapshots solely to obtain a passing run.
- Report actual checks performed, remaining gaps and links to the preview and relevant source/design changes.
