# Pilot on one resource page

Use a Projects page in one consuming app to exercise the workflow. It gives the team a page header, search, a resource listing and a destructive action to review together, with enough variety to expose gaps in the shared components.

## Run the pilot

1. **Design** explores the project-list flow in Figma and reviews it with engineering. Capture the default, loading, empty and error states, the delete confirmation, and how the list adapts at narrow widths.
2. **Design and engineering** agree on light and dark tokens, the typography and density, and the interaction details. Translate them into the theme and review a few primitives together in the browser.
3. **Engineering** publishes and installs the appropriate registry items. Record which parts come from the shared system and keep project-specific data and business logic in the product.
4. **Design and engineering** use Claude Code or Codex to assemble and iterate on the route. Review the live preview together, including the empty and error states. Put reusable changes back into the shared system.
5. **Engineering** adds deterministic Playwright fixtures and checks. Cover search, the delete confirmation and cancel flow, desktop and mobile layouts, and both themes. **Design and engineering** review the baseline images and the working interactions.
6. **Design and engineering** record what they reused, any local variants, how long it took from agreed direction to first working preview, and where the workflow caused rework. Use that record to choose what to improve before the next page.

## Example agent brief

> Build the Projects resource page using the approved Figma frames and the repository's design rules. Inspect the existing app and shared registry first. Compose the page with AppShell, PageHeader and ResourceTable where they fit. Use the app's existing data and state patterns. Include search and the shared delete-confirmation pattern. Use semantic tokens, match the agreed narrow layout, and add deterministic Playwright checks for filtering and keyboard dismissal of the confirmation. Attach the live preview and list any gaps in the shared components.

## PR checklist

- [ ] Link the reviewed Figma frames and the working preview.
- [ ] List the shared components used and link any changes to the theme, component API or registry.
- [ ] Review desktop and mobile layouts in light and dark themes.
- [ ] Review loading, empty and error states, keyboard focus and destructive-action behavior.
- [ ] Run Playwright in CI and review any changed screenshot baselines.
- [ ] Confirm design and engineering review on the preview.
