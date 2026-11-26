# Pilot on one resource page

Use a Projects page in one consuming app to exercise the workflow. It gives the team a page header, search, a resource listing and a destructive action to review together, with enough variety to expose gaps in the shared components.

Start with the existing product setup. Add a native Figma library, Code Connect or a custom registry only where it helps this pilot; no part of the pilot requires buying a Figma kit or generating every installed primitive.

## Run the pilot

1. **Design** explores the project-list flow in Figma and reviews it with engineering. Capture the default, loading, empty and error states, the delete confirmation, and how the list adapts at narrow widths.
2. **Design and engineering** agree on light and dark tokens, the typography and density, and the interaction details. Translate them into the theme and review a few primitives together in the browser.
3. **Engineering** publishes and installs the appropriate registry items. Record which parts come from the shared system and keep project-specific data and business logic in the product.
4. **Design and engineering** use Claude Code or Codex to assemble and iterate on the route. Review the live preview together, including the empty and error states. Put reusable changes back into the shared system.
5. **Engineering** adds deterministic Playwright fixtures and checks. Cover search, the delete confirmation and cancel flow, desktop and mobile layouts, and both themes. **Design and engineering** review the baseline images and the working interactions.
6. **Design and engineering** record what they reused, any local variants, how long it took from agreed direction to first working preview, and where the workflow caused rework. Use that record to choose what to improve before the next page.

## Exercise the two directions

Use [Figma to components](figma-to-components.md) for the Projects page. Record the approved frame, token mapping, reused imports, missing decisions and actual review results.

If designers need native primitives, use [Components to Figma](components-to-figma.md) for Button, Input and Badge. Validate the actual properties and bindings, publish the reviewed pilot library, place instances in a second file, then change one token in code and reconcile Figma. Republish the library and accept its update in the consumer file. Check that the new value arrived and those instances retain their links and label overrides. This tests maintenance as well as first-time generation.

Keep design-fidelity review separate from browser regression. Establish the first browser baselines only after the working result has been reviewed. Do not count a passing screenshot comparison as proof that the original design or interaction is correct.

## Example agent brief

> Build the Projects resource page using the approved Figma frames and the repository's design rules. Inspect the existing app and shared registry first. Compose the page with AppShell, PageHeader and ResourceTable where they fit. Use the app's existing data and state patterns. Include search and the shared delete-confirmation pattern. Use semantic tokens, match the agreed narrow layout, and add deterministic Playwright checks for filtering and keyboard dismissal of the confirmation. Attach the live preview and list any gaps in the shared components.

## PR checklist

- [ ] Link the reviewed Figma frames and the working preview.
- [ ] Record source, token and library revisions and any conversion assumptions.
- [ ] List the shared components used and link any changes to the theme, component API or registry.
- [ ] Review desktop and mobile layouts in light and dark themes.
- [ ] Review loading, empty and error states, keyboard focus and destructive-action behavior.
- [ ] Run Playwright in CI and review any changed screenshot baselines.
- [ ] Confirm design and engineering review on the preview.
- [ ] For library changes, verify stable component identities, overrides and current usage mappings.

Measure time to a reviewed preview, reuse, interaction defects, visual rework and review effort. Agree on a small improvement for the next page instead of treating outside case-study metrics as a delivery target.
